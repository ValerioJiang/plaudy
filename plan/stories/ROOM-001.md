# ROOM-001 — In-room meetings: diarize the mic track when no other track carries audio

## Context
`transcribe_tracks` (`handy/src-tauri/src/managers/session.rs:1097-1121`)
labels every mic track `"Me"` and never diarizes it, in a dual meeting and in
a solo mic session alike. That is right for a call (the mic is one known
person), wrong for a meeting held in a room: everyone at the table reaches
Plaudy through the mic, so the whole transcript reads as `"Me"`. On Windows
the system track is silence-filled (WIN-CAP-001), so an in-room meeting still
finalizes as a two-track `Meeting` whose system track is all zeros;
`archive_tracks` only drops zero-byte tracks (`session.rs:1211`), so it does
not help. PO request 2026-12-01: in-room meetings must come out with
`Speaker 1/2/…` instead of a single `"Me"`.

Rule this story implements: **a mic track is diarized (like a system track)
when no other archived track of the session carries audible audio**;
otherwise it keeps the `"Me"` label. "Audible" is decided on the decoded
samples before transcription, with one RMS-or-peak threshold constant (pick
the value from the existing loopback silence fill and document it next to
the constant).

## Files it may touch
- `handy/src-tauri/src/managers/session.rs` (`transcribe_tracks`, a small
  pure helper for "is this track audible", its unit tests)
- `handy/src-tauri/src/managers/diarization.rs` only if a helper is needed
  for the threshold; no change to `diarize`, `align`, `drop_bleed`
- `plan/stories/ROOM-001.worklog.md`
- `plan/BACKLOG.md`, `plan/ATTENTION.md` (status only)

Anything not listed here is a spec question, not a judgement call. No change
to capture, auto-capture, settings, UI, the DB schema or `EntrySource`.

## Interfaces it must respect
- IF-W03: no new OS cfg in `session.rs`. The rule is platform-neutral.
- Bounded-RAM finalize: still ONE decoded track resident at a time. Deciding
  whether the *other* tracks are audible must not hold them all in memory
  (stream the PCM from disk in chunks, or compute the flag while reading).
- `MIC_LABEL` stays `"Me"` for the call case; `drop_bleed` keeps running on
  the merged result unchanged (with no `"Me"` segments it is a no-op).

## Acceptance criteria
- [x] Unit: dual session, system track all zeros, mic track with speech →
      mic segments carry diarizer speaker ids, none labelled `"Me"`.
      Closed with the test name and `cargo test --lib session` output.
- [x] Unit: dual session, system track audible → mic labelled `"Me"`,
      system diarized (today's behaviour, regression guard).
- [x] Unit: the audibility helper — zeros, the loopback silence fill, and
      low-level noise below the threshold are all "not audible"; a speech-level
      signal is "audible".
- [x] `cargo test --lib` on Windows green, no count regression.
- [ ] macOS: `cargo test --lib` count unchanged vs `main` (PO, needs the Mac).
- [ ] Live (PO): a real in-room meeting with 2-3 people recorded from the tray
      on the laptop finalizes with ≥2 speaker chips in History; a Teams call
      still shows `"Me"` + remote speakers. Recipe and row ids in the worklog.

## PO answers (2026-12-01)
Q1: yes, solo mic sessions follow the same rule (diarized). Q2: the
4-speaker Sortformer ceiling is accepted for this story.

## Open questions for the PO (answered above)
1. **Solo mic sessions** (`--toggle-session`, source `Mic`): diarize them too
   under the same rule? The comment at `session.rs:1097` kept them undiarized
   for cost (C2: a 90-min dictation paying whole-track diarization). With
   Sortformer at ~10x real time that cost is ~9 min for 90 min of audio.
   Default if unanswered: **yes**, the rule applies to every session — one
   rule, no source special case.
2. **More than 4 people:** Sortformer stops at 4 voices; sherpa is macOS-only.
   Accept the ceiling for this story (default) or block on it?

## Out of scope
- Naming speakers across meetings (PROF-001). Re-diarizing rows already in
  the library. A manual "room mode" toggle in the UI. Echo cancellation.

## Size
S

## Routing
Run on: Opus 5.5 high — small change in the finalize path, but it must keep
the bounded-RAM invariant and the call case byte-identical.

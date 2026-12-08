# ROOM-001 — worklog

Written for someone who has never seen the conversation that produced this
story. Update it whenever you finish a step, hit a dead end, or get blocked,
and commit it with the code.

## State
Implemented 2026-12-01, self-reported. PO answered both questions (see spec).
Pending: macOS test run, live in-room run.

## Notes from the spec session
- Confirmed in code on 2026-12-01: `transcribe_tracks` labels every `Source::Mic`
  track `"Me"` (`session.rs:1101`), dual and solo; `archive_tracks` keeps any
  track of ≥2 bytes (`session.rs:1211`), so a silent Windows loopback track
  survives and the session is a `Meeting`.

## 2026-12-01 — implemented on branch ROOM-001 (not committed: PO commits)
- `session.rs`: new `pcm_is_audible(path)` streams the PCM in 30 ms frames and
  returns true at the first frame whose RMS clears `ActivityTap::LOUD_RMS`
  (0.005, the auto-capture floor). Windows loopback silence fill is exact
  zeros, so it reads as silent. Unreadable file → true (keeps "Me").
- `transcribe_tracks`: audibility computed per track (streamed, only when a mic
  track exists); a mic track is labelled "Me" only if ANOTHER track is
  audible, otherwise diarized. Solo mic is therefore diarized (PO Q1).
- Tests: `room_001_dual_session_with_silent_system_diarizes_the_mic`,
  `room_001_solo_mic_session_is_diarized`, `room_001_pcm_is_audible_thresholds`;
  existing `persist_labels_mic_as_me_in_a_dual_session_and_records_meeting_source`
  is the call-case regression guard and still passes.
- `cargo test --lib session` → `56 passed; 0 failed`.
- `cargo test --lib` (Windows) → `402 passed; 0 failed; 7 ignored`.
- `cargo fmt --check`: session.rs clean; pre-existing diffs only in
  `system_audio_windows.rs` (not touched by this story).
- Open: macOS test run (Mac), live in-room run with 2-3 people (PO).

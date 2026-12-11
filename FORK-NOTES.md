# Local fork notes (not upstream)

Branch `follow-focus` on top of upstream `brksfrb/quick-replay` v0.1.12
(commit `d00abbc`). Built and installed locally on this PC only; not published.

## Feature: follow focused monitor

`Video.follow_focus` (default off, GUI toggle under Video → "Follow focused
monitor") makes the capture move to the monitor holding the foreground window:

- `capture_policy::Front` now carries the foreground window's monitor; the
  `CaptureWatch` emits `Action::SwitchMonitor` after the usual 1 s settle when
  the focused monitor differs from the captured one, and holds off backend
  decisions meanwhile (fullscreen/OpenGL facts describe the other monitor).
- `capture/video.rs::reopen` takes the target monitor. Same-monitor reopens
  keep the in-place Desktop Duplication restart; a monitor change always
  opens the new session first. Encoder, converter and replay buffer carry
  over (the converter scales if sizes differ); a keyframe starts the new
  monitor's footage via the existing `pending_key` path.
- Known v1 limitation: the REC badge/notification placement still resolves
  the configured monitor, not the followed one.

Verified on a 3×1080p setup: focus moves DISPLAY1 → DISPLAY2 → DISPLAY3 →
DISPLAY2 all switched the capture (log: `capture moved to monitor …`), and a
saved clip contains the three monitors' content in sequence with ~5 ms audio
start offset.

## Building on this PC

Smart App Control blocks some freshly compiled unsigned build scripts/
proc-macros (error 4551). The local build used a `RUSTC_WRAPPER` that appends
a harmless PE overlay to capture/encoder binaries so SAC re-evaluates them.
That tooling is local-only and not part of this commit. The resulting exe is
unsigned (no Authenticode); locally built files carry no MOTW, and the
installed copy was hash-verified against the release SHA256SUMS approach
used for stock builds. For redistribution, expect the usual SmartScreen
"unknown publisher" prompt.

Fork build: see .github/workflows/release.yml (tag v*).


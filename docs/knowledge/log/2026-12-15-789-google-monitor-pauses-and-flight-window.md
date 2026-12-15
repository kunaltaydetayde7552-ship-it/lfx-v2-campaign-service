# 2026-12-15 — Google monitor pauses and flight-window pacing (#789)

**Fix** — The Google account monitor now keeps deliberately paused campaigns visible with
unknown pacing and no false zero-spend action item. For paceable campaigns, the expected daily
budget is clipped to the inclusive overlap between the requested metrics window and the
campaign's optional start/end dates; campaigns with no usable overlap remain unknown rather than
being paced against fabricated days. The implementation is covered by focused regression tests in
`internal/service/rules/monitor_google_test.go`.

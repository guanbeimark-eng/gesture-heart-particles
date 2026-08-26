# Changelog

All notable changes to this project are recorded here.

## 2026-08-26 — Project documentation and QR archive

- Added a public README with the live URL, feature inventory, deployment settings, privacy boundaries, known limitations, and customer-extension guidance.
- Added `AGENTS.md` so future coding agents preserve the fixed gesture semantics and repository boundary.
- Added technical context and QA/release documentation under `docs/`.
- Added machine-verified PNG and SVG QR codes for the production URL.
- No change to the application `index.html` in this documentation release.

## 2026-08-25 — Gesture mapping correction

- Fixed `fingerExtended()` returning `undefined` because of JavaScript automatic-semicolon insertion after a standalone `return`.
- Locked gesture priority to open palm -> explosion, fist -> Saturn, finger heart -> heart.
- Tightened the finger-heart rule so middle, ring, and pinky fingers must be folded.
- Changed the stabilization threshold from three to four consecutive frames.
- Verified synthetic gesture cases, desktop/mobile browser behavior, simulated camera startup, MediaPipe startup, public source hash, and GitHub Pages deployment.
- Published commit: `cc98aa4`.

## 2026-08-24 — Initial public deployment

- Created the independent public repository without modifying `heart-blessing-mobile`.
- Deployed the supplied single-file WebGL/MediaPipe application to GitHub Pages.
- Added root `.nojekyll`.
- Configured Pages to deploy from `main` and `/ (root)` with HTTPS enforced.
- Verified public HTTP 200, WebGL animation, mobile viewport behavior, camera-denied touch fallback, simulated camera, and MediaPipe initialization.


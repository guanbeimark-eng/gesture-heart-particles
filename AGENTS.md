# Repository Operating Rules

本文件用于未来的 Codex、自动化代理和人工维护者接手本仓库。

## Authoritative identity

- Repository: `guanbeimark-eng/gesture-heart-particles`
- Public site: `https://guanbeimark-eng.github.io/gesture-heart-particles/`
- Deployment: GitHub Pages, `main`, `/ (root)`, HTTPS
- Application source of truth: root `index.html`
- This repository is independent from `guanbeimark-eng/heart-blessing-mobile`. Never edit, deploy, reset, rename, or reuse that repository while working here.

## Locked behavior

Do not change these mappings unless the owner explicitly requests it:

1. Open palm -> mode `2` -> particle explosion.
2. Fist -> mode `1` -> Saturn.
3. Finger heart -> mode `0` -> 3D heart.

Classifier priority must remain open palm, then fist, then finger heart. A normal pinch alone is not a heart. The middle, ring, and pinky fingers must be folded for the finger-heart result. Gesture switching requires four consecutive matching frames.

Keep the `fingerExtended()` return expression on the same statement line. A standalone `return` followed by a newline triggers JavaScript automatic-semicolon insertion and breaks all extension checks.

## Change boundaries

- Preserve `index.html` as a directly deployable static application unless a deliberate architecture migration is approved.
- Keep `.nojekyll` at the repository root.
- Do not commit secrets, GitHub tokens, customer personal information, local absolute paths, temporary logs, browser profiles, caches, or generated dependency folders.
- Distinguish implemented functionality from roadmap ideas. Do not document a planned feature as complete without code and verification evidence.
- Preserve touch/click controls when changing camera or AI behavior.
- Preserve iOS/WeChat `playsinline` attributes and secure-context checks.
- Avoid introducing build-time dependencies unless they materially improve the product and remain compatible with GitHub Pages.

## Required verification before release

1. Parse the inline JavaScript and run `git diff --check`.
2. Test exact gesture mappings, including the `0.38` to `0.48` overlap where fist must win by priority.
3. Confirm no mode change occurs before the fourth stable frame.
4. Test desktop WebGL rendering and confirm animation frames differ.
5. Test a 390 x 844 mobile viewport with no horizontal or vertical overflow.
6. Test denied-camera behavior and verify touch still reaches Saturn and explosion.
7. Test simulated camera startup and MediaPipe initialization when possible.
8. After deployment, verify the Pages build succeeded, the public URL returns HTTP 200, and the public source is the intended version.

Real-device iPhone Safari, WeChat iOS, Android Chrome, and WeChat X5 testing must be labeled as real-device testing. User-Agent emulation is not equivalent.

## Release safety

- Read remote `main` before writing and preserve unrelated changes.
- Prefer a normal fast-forward Git push.
- If Git HTTPS transport fails but GitHub API works, Git Data API may be used only after checking the exact remote parent SHA; update `refs/heads/main` without force.
- Do not rewrite published history or force-update `main` for ordinary changes.
- Verify that documentation-only releases do not alter the deployed `index.html` blob.


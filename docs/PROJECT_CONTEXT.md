# Project Context

This document is the durable technical handoff for `gesture-heart-particles`.

## 1. Project identity and boundary

- Owner: `guanbeimark-eng`
- Repository: `https://github.com/guanbeimark-eng/gesture-heart-particles`
- Production URL: `https://guanbeimark-eng.github.io/gesture-heart-particles/`
- Visibility: Public
- Deployment source: `main` branch, repository root
- HTTPS: enforced by GitHub Pages
- Last application-code baseline before this documentation record: `cc98aa4`

This is a standalone successor project. `heart-blessing-mobile` is a different deployed repository and must remain untouched.

## 2. Product goal

The page is a mobile-first interactive particle experience that opens directly from a public HTTPS link or QR code. It combines a native WebGL particle renderer with optional front-camera hand-gesture control. Users who deny camera permission can still use touch controls.

The current experience has three visual modes:

- Mode `0`: rotating 3D heart with continuing pink particle drips.
- Mode `1`: particles gather into a 3D Saturn with a ring.
- Mode `2`: particles spread into a spatial explosion.

## 3. Application architecture

The application is fully contained in root `index.html`:

1. HTML surface: WebGL canvas, mirrored camera preview, entry overlay, status pill.
2. CSS: full-screen black background, safe-area-aware placement, mobile overlay styles.
3. WebGL setup: context creation, viewport/DPR sizing, additive blending, particle buffers and shader programs.
4. Shape generation and animation: heart, Saturn and explosion targets are blended over time.
5. Drip renderer: a second particle population falls independently and is strongest in heart mode.
6. Interaction: canvas click cycles modes; pointer movement changes presentation orientation.
7. Camera and MediaPipe: front-camera request, video readiness, MediaPipe Hands loading, gesture classification and stabilization.
8. Lifecycle: foreground playback recovery and stream cleanup on page exit.

Important functions in `index.html`:

- `resize()` — canvas dimensions and DPR.
- `setMode()` / `nextMode()` — visual mode assignment and touch/click cycling.
- `render()` — animation loop and WebGL drawing.
- `loadMediaPipe()` — MediaPipe script fallback loading.
- `requestCamera()` — progressive camera constraints.
- `waitVideo()` — video readiness with timeout.
- `distance()` / `fingerExtended()` — landmark geometry helpers.
- `classifyGesture()` — exact gesture-to-mode mapping.
- `stabilizeGesture()` — four-frame switching gate.
- `initHands()` / `handLoop()` — camera, MediaPipe and inference loop.
- `enterExperience()` — user-gesture entry point.

## 4. Performance constants

Current values:

| Setting | Mobile | Desktop |
|---|---:|---:|
| Core particles | 9,500 | 19,000 |
| Drip particles | 1,400 | 2,800 |
| DPR cap | 1.35 | 2 |
| Hand inference interval | about 70 ms | about 45 ms |

MediaPipe is configured for one hand with `modelComplexity: 0`, detection confidence `0.55`, and tracking confidence `0.50`.

## 5. Exact gesture semantics

The classifier order is intentional and must remain stable:

```text
open palm first
  extendedCount >= 3
  -> return 2

fist second
  extendedCount === 0 and pinch > 0.38
  -> return 1

finger heart third
  pinch < 0.48
  middle, ring and pinky not extended
  -> return 0

otherwise
  -> return -1
```

`pinch` is thumb-tip to index-tip distance divided by palm size. Palm size is wrist-to-middle-MCP distance with a minimum of `0.04`.

The order resolves the overlap between fist and heart thresholds. For example, a closed hand with `pinch = 0.42` must be classified as fist because the fist rule is evaluated first.

`fingerExtended()` must return its distance comparison as one JavaScript statement. Do not place a newline directly after `return`.

`stabilizeGesture()` requires the same non-negative candidate for four consecutive frames before calling `setMode()`.

## 6. Camera and MediaPipe flow

1. The user clicks or taps “点击进入”.
2. The page requires a secure context; the production Pages URL satisfies this.
3. `requestCamera()` tries four constraint sets, beginning with a 320 x 240, 15–20 FPS, user-facing preference and ending with `video: true`.
4. The stream is assigned to the muted inline video element.
5. `waitVideo()` waits up to eight seconds for dimensions and usable video state.
6. The camera preview becomes visible.
7. MediaPipe `hands.js` loads from jsDelivr, with unpkg as the script fallback.
8. MediaPipe assets are currently located through jsDelivr.
9. The inference loop sends frames only when the video is ready and no previous inference is busy.

Failure states:

- `NotAllowedError`: prompt the user to allow camera permission.
- `NotReadableError`: report that another application may be using the camera.
- Other startup errors: report failure and preserve click controls.
- MediaPipe script load failure: preserve click controls.

On visibility return, the page attempts `video.play()` if a stream already exists. On `pagehide`, all stream tracks are stopped.

## 7. Network and privacy model

The static page has no application server, account system, analytics layer or application-defined upload endpoint. Camera frames are processed in the browser by MediaPipe. Network requests are still made to:

- GitHub Pages for the application.
- jsDelivr for MediaPipe script and runtime assets.
- unpkg only when the primary MediaPipe script fails to load.

Because the repository is public, customer names, private messages, access credentials and unpublished business data must not be committed without an explicit public-content decision.

## 8. Deployment and recovery

Required Pages settings:

```text
Source: Deploy from a branch
Branch: main
Folder: / (root)
```

Normal release path:

```text
inspect remote main
-> make narrow change
-> run gesture and browser tests
-> commit
-> push main
-> wait for pages-build-deployment
-> verify production HTTP 200 and intended source
```

If Git HTTPS repeatedly resets but the GitHub API remains available, use the Git Data API only as a guarded fallback: verify the exact current parent, create blobs/tree/commit, and fast-forward `refs/heads/main` without force.

## 9. Verified baseline and evidence boundary

The application baseline `cc98aa4` passed:

- inline JavaScript syntax validation;
- synthetic gesture-priority tests;
- four-frame stabilization test;
- desktop WebGL animation test;
- 390 x 844 mobile viewport and overflow test;
- iPhone/WeChat User-Agent camera-denied touch fallback;
- simulated 320 x 240 camera startup;
- MediaPipe startup;
- public Pages source and HTTP validation.

These are automated desktop-browser tests. They are not proof of real-device behavior on every iPhone, Android device, WeChat iOS WebView or WeChat X5 build.

## 10. Known gaps and roadmap

Not fully implemented or not fully verified:

- full model/WASM multi-CDN fallback;
- continuous frozen-video detection and automatic camera reacquisition;
- track-ended recovery after the browser or OS revokes the stream;
- two-hand 🫶 recognition;
- comprehensive real-device matrix;
- per-customer configuration, music, name, date and blessing content;
- custom domain and short-link routing;
- automated generation of customer pages and QR codes.

## 11. Safe customization model

For multiple customers, prefer separate directories rather than repeatedly replacing the production root:

```text
demo/index.html
customer001/index.html
customer002/index.html
```

Each directory can receive its own page title, names, messages, date, music, colors and QR code. Keep the root page as the stable demo unless the owner explicitly changes that policy.

## 12. Future change checklist

- Confirm the requested change belongs to this repository.
- Read `AGENTS.md`, this file and `docs/QA_AND_RELEASE.md`.
- Verify remote `main` before editing.
- Preserve the fixed gesture mapping unless explicitly told otherwise.
- Preserve touch fallback and HTTPS camera requirements.
- Avoid secrets and private customer data in the public repository.
- Run syntax, gesture, browser and public Pages verification.
- Update README, project context and changelog when behavior changes.


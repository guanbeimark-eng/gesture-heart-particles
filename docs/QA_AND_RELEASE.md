# QA and Release Record

## Production endpoint

- URL: `https://guanbeimark-eng.github.io/gesture-heart-particles/`
- Expected response: HTTP 200
- Expected content type: `text/html; charset=utf-8`
- Pages source: `main`, `/ (root)`
- HTTPS enforced: yes

## Application baseline

- Public application commit: `cc98aa4e4b03bf00e281f28dcac04719b7bd69d4`
- Public `index.html` SHA-256 at release verification: `9fcb57a75b7e853e7104df7875182b7eeb1125adc490bdee9b5e5c5be6e9565a`
- Page title: `Gesture Heart Particles`

## Completed automated checks

### Source and structure

- Complete HTML document with one opening and closing `html` and `body`.
- One inline JavaScript block parsed successfully.
- No detected application-defined upload, WebSocket, redirect or navigation logic.
- Root `.nojekyll` present.

### Gesture logic

Synthetic landmark tests passed for:

1. Open palm with four extended fingers -> mode `2`.
2. Three extended fingers -> mode `2`.
3. Closed fist -> mode `1`.
4. Closed hand at `pinch = 0.42` -> mode `1`, proving fist wins the threshold overlap.
5. Finger heart with folded middle/ring/pinky -> mode `0`.
6. Unrecognized partial gesture -> `-1`.
7. No mode application after three matching frames; application on the fourth frame.

### Browser regression

Desktop scenario:

- 1440 x 900 viewport.
- WebGL context available.
- Canvas fills viewport.
- Two screenshots taken 500 ms apart produced different hashes, confirming animation.
- No document overflow.
- No console or page errors after excluding the browser's unrelated favicon request in the test harness.

Mobile WeChat-style denied-camera scenario:

- 390 x 844 viewport.
- iPhone/WeChat User-Agent and touch input.
- DPR behavior matched the mobile cap.
- `playsinline` and `webkit-playsinline` present.
- Permission rejection displayed the expected status.
- Touch switched to Saturn and then particle explosion.
- No overflow, console errors or page errors.

Simulated camera scenario:

- Fake camera stream attached successfully.
- Video reached ready state 4.
- Video dimensions were 320 x 240.
- MediaPipe reached “摄像头手势控制已开启”.
- No page errors.

### Public deployment

- GitHub Pages build completed successfully.
- Production page returned HTTP 200 over HTTPS.
- Downloaded public source matched the intended working source hash.
- Public browser regression repeated successfully.

## QR code verification

- QR payload: `https://guanbeimark-eng.github.io/gesture-heart-particles/`
- PNG dimensions: 1200 x 1200.
- Error correction: H.
- Quiet zone: four modules.
- PNG was decoded with an independent JavaScript QR decoder; decoded value matched the production URL exactly.
- SVG is included for print-quality scaling.

## Evidence limitations

- The mobile checks used desktop browser emulation and a simulated camera.
- Real-device iPhone Safari, WeChat iOS, Android Chrome and WeChat X5 behavior still needs physical-device confirmation.
- Successful MediaPipe initialization does not prove recognition accuracy under all lighting, skin tones, backgrounds, camera angles or device performance levels.
- A QR decoder test proves the encoded URL is correct; print quality must still be checked after resizing, recoloring or placing the QR code in product artwork.

## Release checklist

Before every behavior-changing release:

- [ ] Remote `main` and current Pages status inspected.
- [ ] `index.html` JavaScript parses.
- [ ] `git diff --check` passes.
- [ ] Fixed gesture priority tests pass.
- [ ] Four-frame stabilization test passes.
- [ ] Desktop WebGL animation test passes.
- [ ] 390 x 844 mobile overflow test passes.
- [ ] Camera-denied touch fallback passes.
- [ ] Camera/MediaPipe startup test passes when available.
- [ ] Documentation and changelog updated.
- [ ] Pages build completes successfully.
- [ ] Public URL returns HTTP 200.
- [ ] Public source matches the intended release.


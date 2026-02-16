# Drowsiness Detector (Browser)

A single-page, real-time drowsiness detector that runs entirely in the browser. It uses face landmarks to estimate eye- and mouth-aspect ratios (EAR/MAR), tracks events, and triggers an alarm when the drowsiness score crosses a threshold.

## Features
- Real-time face detection + 68-point landmarks (face-api.js)
- EAR/MAR calculation for eye-closure and yawning signals
- Drowsiness score with visual alerts and audio beep
- On-screen HUD with metrics, waveform, and logs
- 100% local processing (no video upload)

## Tech
- HTML/CSS/JS (single file)
- face-api.js (CDN)
- Models loaded from CDN: `@vladmandic/face-api` (TinyFaceDetector + FaceLandmark68TinyNet)

## Run locally
Camera access requires a secure context (HTTPS) or `localhost`.

Option A: Open via a local server (recommended)
1. If you already use XAMPP, open: `http://localhost/Drowsiness%20detector/detector.html`
2. Allow camera permission in the browser.
3. Click "START CAMERA".

Option B: Any local server
- Serve this folder with your favorite static server and open the URL in the browser.

## Controls
- START CAMERA: begins detection
- STOP: stops detection and alarm

## Tuning
Thresholds are defined near the top of the script:
- `EAR_THRESH` (eye closure)
- `MAR_THRESH` (yawning)
- `EYE_CONSEC`, `YAW_CONSEC` (consecutive frames)
- `SCORE_THRESH` (alarm trigger)

## Notes
- Best results with good lighting and a clear, front-facing view.
- The alarm uses the Web Audio API and may require a user gesture to start audio in some browsers.

## License
Add your preferred license here.

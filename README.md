# AirTouch Legacy

Turn any TV or second monitor into a touch screen using camera hand tracking, with ESP32-CAM support planned.

**Live demo:** https://dodavagame-bot.github.io/airtouch-legacy/

## What it is

AirTouch Legacy is a real working web app. A camera tracks your index fingertip and moves a large on-screen cursor smoothly. Pinching your thumb and index finger together clicks the panel or button under the cursor. Holding the pinch is a drag state. Opening your hand releases.

The control surface includes Media, Lights, Camera, Files, Settings, and a live Clock panel. Panels highlight when the cursor hovers over them and activate on a pinch click, with a status line showing: No hand / Tracking / Pinch click.

## How to use

1. Open the live demo.
2. Press **START CAMERA** and click **Allow** in the browser camera prompt.
3. Show one hand to the camera.
4. Move your index finger to aim the cursor.
5. Pinch thumb and index finger to click. Hold the pinch to drag. Open your hand to release.

Mouse and touch work as a fallback at all times. If the MediaPipe CDN cannot load, the app shows a clear error and the fallback still works.

## Second-monitor / TV setup

1. Connect the TV or second monitor.
2. Drag the browser window onto that screen.
3. Press **FULLSCREEN FOR TV**.
4. Press **START CAMERA**, allow access, and use hand gestures from in front of the screen.

## Privacy

Camera video stays local in your browser. AirTouch Legacy never uploads your video. Hand tracking runs on your own device.

## ESP32-CAM roadmap

Planned hardware path:

`ESP32-CAM -> Wi-Fi MJPEG stream -> AirTouch -> TV / second monitor`

Parts:

- ESP32-CAM board with OV2640 camera
- 5V USB power supply
- FTDI / USB programmer for flashing
- Small tripod or mount
- TV or second monitor
- Optional: a phone camera as an alternative tracking camera

The app includes a stream URL input. Enter an address such as `http://192.168.1.50:81/stream` to load the ESP32-CAM MJPEG stream into the preview area.

Honest current status: hand tracking runs on the webcam feed in the browser. The ESP32-CAM stream is currently display / roadmap in the preview; direct tracking from that stream depends on browser same-origin / CORS canvas access and mixed-content rules for http streams on an https page.

## Tech

- HTML, CSS, and JavaScript in `index.html`
- `getUserMedia` for local camera access
- MediaPipe Hands and Camera Utils via jsDelivr CDN
- Fullscreen API for TV / second-monitor mode
- No external images and no AI-generated images; icons are simple line SVG drawn in code

## AI disclosure

AI built the initial version in the browser at Nemour's request. No Hackatime time is claimed for this initial version. Nemour will edit, learn from, and extend the project in VS Code.

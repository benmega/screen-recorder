# Screen Recorder

A lightweight client-side screen recording app. No backend, no accounts, no uploads. Record your screen directly in the browser, with your webcam as an overlay bubble and optional microphone audio, and save locally.  

## Features  
- Start, pause, and stop recording  
- Record full screen, app window, or browser tab (whatever the browser's share picker offers)  
- Webcam overlay with adjustable size, shape, and corner  
- Capture quality of 480p, 720p, 1080p, or 1440p  
- Export recordings as `.webm`  
- Privacy-first: recordings never leave your device  

## Usage  
1. Open the app in your browser: open `docs/index.html`, or serve the `docs/` folder from a static host  
2. Adjust the options below, then click **RECORD**. The browser asks you to choose what to share, then for camera access (and microphone access, if the microphone is on)  
3. Use **Pause** / **Resume** while recording (a live preview of the combined video is shown), and **Stop** when finished. The file downloads automatically as `screen-recording-<UTC timestamp>.webm`  

## Options
Set on the setup page, before recording:

- **Quality** slider: 480p, 720p (default), 1080p or 1440p. The size is requested from the browser at 30 fps, and the recording uses the size the browser actually returns.
- **Overlay size** slider: 25% to 60% of the recording height. Default 40%.
- **Overlay shape**: click the camera bubble in the preview to cycle circle (default), rectangle and rounded.
- **Overlay position**: click a corner of the preview. Default bottom-left.
- **Microphone**: click the microphone button to turn it on or off. Default on.

Your choices are kept in the tab's `sessionStorage` (key `recorderSettings`), so they survive a reload but are forgotten when the tab is closed.

## Things to know
- A camera is required. There is no screen-only mode.
- Only microphone audio is recorded. Audio from the shared screen or tab is not captured.
- Video is encoded at a fixed 1 Mbps whatever the quality setting. The codec is VP9 with Opus if the browser supports it, then VP8 with Opus, then the browser's default WebM encoding.
- If screen sharing or camera access is declined or fails, nothing is recorded and the app stays on the recording page without showing an error (the details go to the browser console). Click **Stop** to return to the setup page.
- The app does not react to the browser's own stop-sharing control. End a recording with **Stop**.

## Requirements  
- A modern browser (Chrome, Edge, Firefox) with MediaRecorder API support  
- A camera, and permission for the page to share your screen and use the camera and microphone  
- No installation needed  

## Project layout
There is no build step: `docs/` is the whole app, so it can be served as-is from any static host, including GitHub Pages with the source set to the `docs` folder.

- `docs/index.html`: the setup page and the recording page
- `docs/script.js`: the `ScreenRecorder` class (the screen and camera are drawn onto an off-screen canvas, and `MediaRecorder` records that canvas stream plus the microphone track when the microphone is on) and the setup and recording page logic
- `docs/styles.css`: styles

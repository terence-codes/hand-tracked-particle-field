# Hand-Tracked 3D Particle Field

A self-contained browser experience that turns hand gestures into smooth changes in a glowing 3D particle field. The page uses Three.js for rendering and MediaPipe Hands for webcam-based gesture detection.

## Features

- 3,600 animated particles rendered as glowing sword-shaped sprites.
- Three formations: swirling vortex, rising streaks with a halo, and radial burst.
- Smooth transitions, particle trails, and hand-controlled tilt.
- Small mirrored webcam preview with tracking status and an explicit camera toggle.

## Run locally

The webcam requires a secure browser context. `localhost` is supported; opening `index.html` directly from disk may prevent camera access.

1. Open PowerShell in this project folder.
2. Start a local-only web server:

   ```powershell
   py -m http.server 8000 --bind 127.0.0.1
   ```

3. Open <http://localhost:8000/index.html> in your browser.
4. Click **Enable camera** and allow camera access when prompted. Press **Ctrl+C** in PowerShell to stop the server.

Python's launcher may be named `python` instead of `py` on some systems.

## Gesture controls

- **1 extended finger:** swirling vortex
- **2 extended fingers:** rising streaks
- **3 or more extended fingers:** radial burst
- **Open palm:** expand the particle field
- **Fist or pinch:** pull particles inward
- **Hand position:** tilt and rotate the field

You can also explore the formations by changing gestures while the camera is enabled.

## Privacy and security

The camera starts only after you click **Enable camera**; audio is not requested. Hand tracking runs in the browser, and this project contains no code that uploads webcam frames to an application server. The page loads Three.js and MediaPipe from jsDelivr, so those dependencies are fetched from that CDN. Review and trust external dependencies before use.

This repository is private, but repository privacy does not secure your computer or GitHub account. Use a unique password and enable two-factor authentication on GitHub.

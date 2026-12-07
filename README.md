# Hand-Tracked 3D Particle Field

A self-contained browser experience that turns hand gestures into smooth changes in a glowing 3D particle field. It uses Three.js for rendering and MediaPipe Hands for webcam-based gesture detection.

## Features

- 3,600 animated particles rendered as glowing sword-shaped sprites.
- Three formations: swirling vortex, rising streaks with a halo, and radial burst.
- Smooth transitions, particle trails, and hand-controlled tilt.
- Mirrored webcam preview with tracking status and an explicit camera toggle.

## Run on your own computer

Each person who wants to try the project must run their own copy on their own computer. This does not start a server on the project author's computer or give anyone access to it.

The webcam requires a secure browser context. From the project folder on your own computer:

1. Open PowerShell.
2. Start a loopback-only web server:

   ```powershell
   py -m http.server 8000 --bind 127.0.0.1
   ```

3. Open the local address printed by the server in your browser. The address uses a loopback address, which refers only to the computer running the server. Do not share a live local server address as a public demo link.
4. Click **Enable camera** and allow access when prompted. Press **Ctrl+C** in PowerShell to stop your local server.

If the `py` command is unavailable, try `python -m http.server 8000 --bind 127.0.0.1`.

## Gesture controls

- **1 extended finger:** swirling vortex
- **2 extended fingers:** rising streaks
- **3 or more extended fingers:** radial burst
- **Open palm:** expand the particle field
- **Fist or pinch:** pull particles inward
- **Hand position:** tilt and rotate the field

## Privacy and access

The camera starts only after the user clicks **Enable camera**; audio is not requested. Hand tracking runs in the browser, and the project contains no code that uploads webcam frames to an application server. Three.js and MediaPipe are loaded from jsDelivr, so those dependencies are fetched from that CDN.

This GitHub repository is private. Only you and people you explicitly invite can access the code. A private repository does not secure your computer or GitHub account; use a unique password and enable two-factor authentication. If you want others to get the code, invite them to the private repository or deliberately change its visibility. Sharing the source does not require sharing a live local server.

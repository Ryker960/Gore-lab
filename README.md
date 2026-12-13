# GORE LAB

A browser-based 3D physics-lab prototype built with Three.js and WebXR.

## Run it
1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/ (root)**, then Save.
4. After GitHub Pages finishes deploying, open the Pages URL in a supported browser. On Meta Quest, open it in Quest Browser and press **Enter VR**.

## Controls
- Desktop: WASD / arrow keys to move, mouse to look, click a body part to grab it.
- VR: use controller trigger/select near a body part to grab; move your hand away to pull. Push your controllers against nearby surfaces for the early arm-push movement prototype.
- Use **Spawn test ape** or **Reset room** to restore the test dummy.
- **Toggle anatomy** shows or hides the simplified educational skeleton and organ shapes.

## Multiplayer prototype
- One player chooses a room code and presses **Host room**.
- Other players enter that same code and press **Join**.
- The prototype uses PeerJS peer-to-peer connections for room joining and basic player-position updates. Both players need a compatible network/browser. This is an early prototype; full shared physics, voice chat, moderation tools, and reliable room discovery are not implemented yet.

## Notes
- The anatomy is intentionally stylized and non-photorealistic.
- This is an early prototype. Gorilla Tag-style arm-push locomotion and multiplayer physics need further tuning and testing on actual Quest hardware.
- Three.js and PeerJS are loaded from public CDNs, so an internet connection is required.

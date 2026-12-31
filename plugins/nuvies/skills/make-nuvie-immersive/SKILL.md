---
name: make-nuvie-immersive
description: "Add or improve optional WebXR immersion, tracked hand controls, controllers or headset camera views in a Nuvie. Use when changing the VR experience itself, not when only uploading a VR ZIP."
---

# Make a Nuvie immersive

For an original URL, first use **Turn a link or project into a Nuvie** to resolve the exact base and permissions. Start from the requested version via **Extend a Nuvie** or the supplied local source. Keep the standard game or experience intact. If the user already supplied a finished VR build for upload, preserve it and use **Preview and publish a Nuvie**.

- Reuse one simulation, scene, assets, lighting and world scale. Add an optional XR view with a stable pose, deliberate camera switching and reachable controls. Preserve the original view when requested. Do not turn a flat screenshot into a substitute for head tracking.
- Feature-detect `navigator.xr` and `isSessionSupported('immersive-vr')` inside the player. Request the session from a user gesture. Preserve a usable flat view on unsupported devices, refusal and session end. The private player controls permission delegation. Never weaken the sandbox.
- Make essential interactions discoverable without a keyboard. Map physical gestures and controllers to the same actions. Handle release, tracking loss and re-entry. Keep summoning a menu independent of pausing or acting on the scene. Restore normal input, render loop and camera on exit.
- Test ordinary touch and desktop controls plus available simulated XR entry, two eyes, input, recenter and exit. Separate simulated checks from actual device testing. WebXR detection in Studio cannot establish comfort, tracking quality or performance on a physical headset.
- For requested preview uploads, follow **Preview and publish a Nuvie**. Report whether VR was detected, and whether testing requires a connected headset. Do not mirror a private upload to a different host.

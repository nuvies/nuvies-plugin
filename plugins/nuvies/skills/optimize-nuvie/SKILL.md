---
name: optimize-nuvie
description: "Profile and improve an existing Nuvie for mobile, WebGL, desktop or VR. Use for slow loading, frame drops, interaction latency or rendering artifacts in a Nuvies project."
---

# Optimize a Nuvie

- Reproduce the issue on a fixed view, route and interaction. Record the starting build, viewport, renderer and device or emulator. Compare the same workload before and after. For motion artifacts sample a short sequence instead of one still frame.
- Separate download and decode time from frame cost. Check long frames, draw calls, texture memory, shader compilation and input handling where tooling allows. Compare idle, held inputs, repeated actions and camera motion. In XR measure the stereo path separately and check for duplicate render loops.
- Change the measured bottleneck while retaining art direction and behavior. Possible choices include batching repeated geometry, reducing texture resolution by target, adaptive pixel ratio or moving redundant work outside the render loop. Retain existing graphics settings and fallbacks. Resolve depth issues at the geometry or camera level.
- Exercise the first interaction, key cameras and ordinary mobile path again. Provide comparable measurements and identify untested targets. Avoid extrapolating simulated timings to a real Quest or phone.
- Preserve the source and work on a separate edit. Follow **Preview and publish a Nuvie** when asked to return a private Studio preview.

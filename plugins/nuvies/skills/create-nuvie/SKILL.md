---
name: create-nuvie
description: "Design and build a new interactive web experience for Nuvies from an idea. Use for original work, including “crie um Nuvie”. For an existing project use the adaptation or extension skill."
---

# Create a Nuvie

- Start with the action the audience will discover and the visible consequence. Pick a timeline, an open-ended experience or a loop to suit the idea. A fixed duration is optional.
- Use an isolated work directory. For a Studio sample, use `connection_status` and, if connected, `download_zip` with `basis="starter"` and no IDs. A local draft can start without an account.
- Ship one static entry point at root `index.html` with local relative dependencies. The player runs it in a sandboxed cross-origin frame. Put the work’s controls inside the experience and leave account, library, share and publication controls to Nuvies. Avoid reliance on parent DOM access, external requests, cookies or persistence.
- Check the first action, reset path, small portrait and landscape screens, touch targets and pointer/keyboard behavior. Gate audio behind a gesture. Report what you tested.
- When asked to deliver a package, follow **Turn into a Nuvie**. When asked to put it in Studio, follow **Preview and publish a Nuvie**. Local creation alone does not authorize uploading.

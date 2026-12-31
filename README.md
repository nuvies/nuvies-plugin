# Nuvies 1.1

Search interactive works without signing in. Connect your Nuvies creator account to inspect projects and create private extensions. A single plugin covers discovery, editing, private previews and release handoff.

## Try it

- What can I explore in VR on Nuvies?
- Which of my published originals can I open for extensions?
- Create a private version of https://nuvies.tv/w/cargo-crane-operator with a three-step beginner challenge. Keep the controls and credit the original creator. Send the private preview link.
- Add a new objective to my last private preview. Keep the earlier version.

## Install from GitHub

### Codex

    codex plugin marketplace add nuvies/nuvies-plugin
    codex plugin add nuvies@nuvies-catalog

Start a new conversation. Select Nuvies and ask what you can explore in VR. For private work, connect through the client’s OAuth flow.

### Claude Code

    claude plugin marketplace add nuvies/nuvies-plugin
    claude plugin install nuvies-explorer@nuvies-catalog

The Claude client keeps the original Nuvies Explorer identifier. All clients use the same Nuvies integration.

### Cursor and other MCP clients

Use Streamable HTTP with https://nuvies.tv/mcp/studio and a client that supports OAuth with PKCE and dynamic client registration.

## Connecting

Install the plugin in your client or connect the Streamable HTTP server at https://nuvies.tv/mcp/studio with OAuth. One connection is enough. Check the client and the redirect destination on nuvies.tv before allowing access. Use the creator account associated with the project. You can revoke a grant at https://nuvies.tv/studio?agents. Never paste credentials in a prompt.

You can read, edit and test projects privately. Studio requests a separate confirmation for publication, removal and source sharing. New original versions start closed. In Creator studio, choose Allow extensions on a published original you own. Only do this if you can authorize reuse of every included file. Turning access off stops new extensions. Copies already downloaded and existing publications remain.

The server edits the ZIP in Studio. File patches avoid transferring unchanged assets. MCP requests are limited to 1 MiB. The website accepts complete ZIPs up to 88 MiB. WebXR requires a compatible headset. An automated check cannot certify hardware behavior.

[Setup, privacy and support](https://nuvies.tv/studio-plugin/) · [Studio](https://nuvies.tv/studio?list) · [Extension terms](https://nuvies.tv/static/extension-terms.html)

## License and attribution

Published by Diego ZoracKy for [Nuvies](https://nuvies.tv/). The [license](LICENSE) applies only to client configuration, manifests, skills and documentation. It grants no rights to the Nuvies name, logos, backend or catalog works.

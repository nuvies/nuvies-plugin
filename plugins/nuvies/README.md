# Nuvies 1.1 for Codex

Search interactive works without signing in. Connect your Nuvies creator account to inspect projects and create private extensions. A single plugin covers discovery, editing, private previews and release handoff.

## Try it

- What can I explore in VR on Nuvies?
- Which of my published originals can I open for extensions?
- Create a private version of https://nuvies.tv/w/cargo-crane-operator with a three-step beginner challenge. Keep the controls and credit the original creator. Send the private preview link.
- Add a new objective to my last private preview. Keep the earlier version.

## Install from GitHub

    codex plugin marketplace add nuvies/nuvies-plugin
    codex plugin add nuvies@nuvies-catalog

Start a new conversation. Select Nuvies and ask what you can explore in VR. For private work, connect through the client’s OAuth flow.

## Connecting

Install the plugin in your client or connect the Streamable HTTP server at https://nuvies.tv/mcp with OAuth. One connection is enough. Check the client and the redirect destination on nuvies.tv before allowing access. Use the creator account associated with the project. You can revoke a grant at https://nuvies.tv/studio?agents. Never paste credentials in a prompt.

You can read, edit and test projects privately. Studio requests a separate confirmation for publication, removal and source sharing. Studio preselects Allow extensions for new eligible originals and versions based on other works. Keep it selected only if you can authorize reuse of every included file. Review the setting at publication or change it later in Creator studio. Updates carry forward your last choice. Turning access off stops new extensions. Copies already downloaded and existing publications remain.

The server edits the ZIP in Studio. File patches avoid transferring unchanged assets. MCP requests are limited to 1 MiB. The website accepts complete ZIPs up to 88 MiB. WebXR requires a compatible headset. An automated check cannot certify hardware behavior.

[Setup, privacy and support](https://nuvies.tv/studio-plugin/) · [Studio](https://nuvies.tv/studio?list) · [Extension terms](https://nuvies.tv/static/extension-terms.html)

The MIT license applies to this plugin package. Nuvies trademarks, hosted services, accounts and creator works remain separate.

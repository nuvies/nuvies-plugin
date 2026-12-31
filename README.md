# Nuvies

Find interactive web experiences by what you want to do. Pause a rocket launch, explore Rio or drive across the Golden Gate Bridge in VR. The plugin looks up public works on Nuvies, compares how they play and helps you plan a new version with its original credits.

## Try it

- What can I explore in VR on Nuvies?
- Find a rocket launch I can pause and explore.
- Which Nuvies by Jared Friedman can I extend?
- How could I add VR to Cargo Ship Crane Operator and keep its credits?

## Connection

The public catalog is available at https://nuvies.tv/mcp over Streamable HTTP. Add this address in a compatible MCP client. No key, sign-in or installation script is needed. The plugin bundle adds two skills for discovery and package preparation. Use the plugin folder at plugins/nuvies in the marketplace repository. See [installation and examples](https://nuvies.tv/plugin/).

## Install from GitHub

Pick one client. If you already connected the public catalog directly, use just one connection to avoid duplicate tools.

### Claude Code

    claude plugin marketplace add nuvies/nuvies-plugin
    claude plugin install nuvies-explorer@nuvies-catalog

### Codex CLI

    codex plugin marketplace add nuvies/nuvies-plugin
    codex plugin add nuvies@nuvies-catalog

Start a new session and ask, “Which Nuvies support VR?”

### Cursor

Use the [Streamable HTTP configuration](https://nuvies.tv/plugin/) to connect the public catalog directly.

## What it can do

- **search_nuvies** finds public works by topic, interaction, creator, device and support for extensions.
- **get_nuvie** returns one public work by slug, its creator, interactions, device information and link.
- **get_nuvie_build_guide** returns package requirements, Studio steps and optional WebXR guidance. For an extension it checks whether the public source supports new versions.

When asked, a client with local file support can help prepare a ZIP from material you own or have permission to use. An invited creator can test it privately in Studio. The public server has no upload, publication, account or private project tools. No changes are made to a work by looking it up.

## Privacy Policy

The only network destination configured by this plugin is the Nuvies public MCP endpoint. It receives search keywords, filters, public identifiers and protocol metadata. Results come from the Nuvies catalog. The plugin includes no hooks, local services, background jobs or telemetry. The MCP tools do not transmit project files. Your assistant provider processes chats and attachments under its own policies. Do not include secrets or personal data in searches.

[Privacy](https://nuvies.tv/plugin/privacy/) · [Terms](https://nuvies.tv/plugin/terms/) · [Help](https://nuvies.tv/plugin/support/)

## License and attribution

Published by Diego ZoracKy for [Nuvies](https://nuvies.tv/). The [license](LICENSE) applies only to client configuration, manifests, skills and documentation. It grants no rights to the Nuvies name, logos, backend or catalog works.

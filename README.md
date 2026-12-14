# 3D Builder for Claude

Make scroll-driven 3D websites from a conversation with Claude. Connect your 3D Builder account, then ask Claude to browse the templates, start a project, adapt it to your brand, follow the build and publish it to a `name.3dbuilder.dev` address.

3D Builder is a product of 3D Websites: https://3dbuilder.dev. Help and the full tool list: https://3dbuilder.dev/claude. Privacy policy: https://3dbuilder.dev/privacy .

## What this plugin contains

- **An MCP server connection** (`.mcp.json`) to `https://3dbuilder.dev/mcp`. This is the only network address the plugin talks to. You sign in on 3dbuilder.dev (Google or email and password) and choose Allow; Claude then holds a sign-in token for your account only. Tokens last one hour and refresh for up to 30 days. "Sign out everywhere" in your 3D Builder profile ends every connection.
- **A skill** (`skills/build-3d-website`) that tells Claude the order of steps and to ask before it spends credits or publishes.
- **A command** (`/3d-builder:new-site`) that starts the conversation.

The plugin runs no local code, installs no packages, reads no files from your computer and sends nothing except the tool calls below.

## Tools

Read only: `get_account`, `list_templates`, `get_template`, `list_projects`, `get_project`, `check_site_address`, `get_site_status`.
Change things: `create_project_from_template`, `create_project`, `send_message`, `stop_build`, `publish_site`.

## Templates and credits

Four templates are free for everyone: Crema Club, COPPERLINE, Root & Bloom and ORBITA. All other templates are premium and open on the Starter, Pro and Studio plans. A template used as it is costs no credits. Adapting a template, building from a description and change messages use credits (1 credit is 1 US cent of AI cost). A new account gets 30 free credits and needs no card. Plans: https://3dbuilder.dev/pricing.

## Install

Install the plugin from the Claude plugin directory once it is listed. You can also connect the server by hand in Claude Code: `claude mcp add --transport http 3d-builder https://3dbuilder.dev/mcp`. In Claude on the web or desktop, add `https://3dbuilder.dev/mcp` under Settings, then Connectors.

## Support

info@3dbuilder.dev, from the email address on your account.

## License

MIT, see LICENSE.

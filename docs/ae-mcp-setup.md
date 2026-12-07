# After Effects MCP setup

The actual bridge used was [Dakkshin/after-effects-mcp](https://github.com/Dakkshin/after-effects-mcp). Install it separately; follow its current README if details change.

## Install

Prerequisites: licensed AE, Node.js (supported LTS recommended), npm, Git and an MCP-capable client.

~~~powershell
git clone https://github.com/Dakkshin/after-effects-mcp.git
cd after-effects-mcp
npm install
npm run build
npm run install-bridge
~~~

The last command copies the bridge into Adobe's scripts location and may need permission for that location. Inspect the upstream installer and target the correct AE version. Enable scripting file/network access if required. In AE open Window > mcp-bridge-auto.jsx and enable Auto-run commands.

## Connect

Merge this into a client using JSON MCP settings, with the real absolute path:

~~~json
{"mcpServers":{"AfterEffectsMCP":{"command":"node","args":["C:/path/to/after-effects-mcp/build/index.js"]}}}
~~~

For Codex CLI:

~~~powershell
codex mcp add AfterEffectsMCP -- node "C:/path/to/after-effects-mcp/build/index.js"
~~~

Use your client's current configuration mechanism. Reconnect, inspect exposed schemas and run read-only project inspection first. The client launches the stdio server; npm start is the upstream manual start command. Do not assume another bridge's tool names.

## Use

Read back the active project path, composition, duration and frame rate. Save one canonical AEP and copy a checkpoint before writes. Target intended layers only. Verify native frames, duration and saved path afterward. See [AE methods](after-effects.md) and [Dynamic Link](dynamic-link.md).

If execution times out, inspect project state and bridge logs before retrying: scripts can execute late. Check the panel's command-file location and Auto-run state against server configuration. Avoid duplicate mutations.

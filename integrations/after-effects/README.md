# Supplied AE bridge panel

`mcp-bridge-auto.jsx` is the exact desktop file explicitly supplied by the user on 8 December 2026. It is included as an exception to this guide's normal links-only tool policy. No other external repository is vendored.

Upstream: https://github.com/Dakkshin/after-effects-mcp . See LICENSE.upstream for the upstream MIT notice (copyright 2025 Dakkshin). This snapshot may contain local modifications; it is not asserted to be byte-identical to upstream.

Follow ../../docs/ae-mcp-setup.md (from the repository root, docs/ae-mcp-setup.md) for the Node MCP server installation and client configuration. This JSX is the AE-side panel, not a standalone MCP server. Keep server and panel command/result paths consistent.

Install through AE's supported ScriptUI Panels location for your installed version, or run as a script where supported. Open the MCP Bridge Auto panel, enable Auto-run commands and allow scripting file access in AE when required. In AE 2025+ this panel's own UI notes say a floating window is used. Use Check for Commands Now for a read-only probe before editing. Inspect the source for the exact file transport location; do not hardcode another user's home path into client settings.

Do not expose the file transport to untrusted writers. It executes editing commands in the local AE session. Do not publish local command/result files containing project data or pending jobs.

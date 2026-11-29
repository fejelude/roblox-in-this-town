# Local Codex + Roblox Studio MCP setup

Follow the [official Roblox Studio MCP guide](https://create.roblox.com/docs/studio/mcp) and [OpenAI MCP guide](https://developers.openai.com/codex/mcp). Use the built-in local server, not an unofficial server or cloud executor.

1. Open updated Roblox Studio and save a separate local working copy of the intended place. Open Codex on the same computer in your video project.
2. In Studio Assistant, open Manage MCP Servers, enable Studio as MCP server and choose Quick connect → Codex CLI if shown. Roblox documents Codex CLI support. Preserve unrelated MCP configuration.
3. If quick connect is unavailable, consult the official guide for the installed platform launcher. Codex CLI supports `codex mcp add <name> -- <command> <args>`; verify the actual official installed path before registering. Do not download replacement binaries or add unofficial servers.
4. Restart if needed. Use `codex mcp list` or `/mcp` in Codex CLI to inspect servers; check Studio's connected-client indicator. Keep sandbox and approval prompts enabled.

## Read-only preflight
- Invoke `$roblox-in-this-town` (see [skill discovery](https://developers.openai.com/codex/skills)).
- Discover actual MCP tools and schemas; use list_roblox_studios if offered. Confirm place name, place ID if available, and instance ID. Stop on ambiguity. Check the target again after reconnecting.
- Inspect a small part of the scene and capture an initial viewport image if supported. Do not mutate the place during preflight. If capture is unavailable or black, troubleshoot before production.
- Check Python, FFmpeg and FFprobe; inspect the existing toolkit and TOOLS.md. No automatic installs. Prefer a project-local virtual environment and local voice; disclose online transfers and request approval for packages or model downloads.
- Verify rig requirements before proposing changes to AvatarJointUpgrade. Confirm permission for the smallest reversible test in the user's local copy. Save and restore actual camera, viewport and quality settings.
- No account credentials, Open Cloud configuration, third-party scripts, blanket approvals or network-exposed bridges are needed for ordinary local video production.

If MCP is unavailable, offer a story/shot plan without claiming Studio edits. If a toolkit is missing, build it incrementally and pass the two-sentence smoke test in acceptance.md. The skill itself is not a renderer.

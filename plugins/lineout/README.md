# Lineout plugin

The Lineout plugin for Claude Code, Codex, Cursor, Kiro and other agents that read the [Agent Plugins](https://agent-plugins.org) format. It bundles two things:

- **`lineout` MCP server**: Lineout's `/api/mcp` endpoint. Through it, your agent can list your teams, projects and diagrams, read and edit diagram pages live, manage share links and search the AWS, Google Cloud, Azure and generic icon sets.
- **`diagrams` skill**: how to turn a description or infrastructure code (Terraform, CDK, CloudFormation, Kubernetes, docker-compose) into a well laid out Lineout diagram, and how to edit existing diagrams safely. Agents use it automatically when you ask for a diagram, and in Claude Code it's also `/lineout:diagrams`.

The folder has a manifest for each format: `.claude-plugin/plugin.json` and `.mcp.json` for Claude Code, and `plugin.json` and `mcp.json` (Agent Plugins 1.0.0) for Codex, Cursor and Kiro. Each agent reads only its own, so the server and the skill load once.

## Install

### Claude Code

```bash
claude plugin marketplace add lineout-app/plugins
claude plugin install lineout@lineout
```

Then run `/mcp` in Claude Code, pick `plugin:lineout:lineout` and authenticate.

If you added the server by hand before (`claude mcp add ... lineout`), remove it with `claude mcp remove lineout`. If it points to a different URL, Claude Code lists the tools twice. If it points to the same URL, Claude Code connects only once but uses your copy instead of the plugin's, which doesn't send the `X-Lineout-Plugin` header, so the server can't tell you when the plugin is out of date.

### Codex

```bash
codex plugin marketplace add lineout-app/plugins
```

Then open the Plugins directory, choose the `lineout` marketplace and install Lineout.

### Cursor

Cursor loads local plugins from `~/.cursor/plugins/local/`:

```bash
git clone https://github.com/lineout-app/plugins ~/lineout-plugins
mkdir -p ~/.cursor/plugins/local
ln -s ~/lineout-plugins/plugins/lineout ~/.cursor/plugins/local/lineout
```

### Kiro

In the Powers panel, choose **Add Custom Power**, then **Import power from a repository URL**, and enter `https://github.com/lineout-app/plugins/tree/main/plugins/lineout`.

### Other agents

Add a remote MCP server at `https://dashboard.lineout.app/api/mcp` (Streamable HTTP, with OAuth sign-in), and copy `skills/diagrams` into your agent's skills folder.

### Signing in

Every agent opens Lineout's consent page at `https://dashboard.lineout.app` in your browser when it first connects. Approved connections are listed, and can be disconnected, under **Settings → Connected apps**.

## Updates

Every Lineout release publishes a new version of the plugin. When the installed plugin is older than the Lineout server, the server says so in its tool results and the agent passes it on.

Claude Code doesn't update plugins from third-party marketplaces on its own until you turn it on: run `/plugin`, open **Marketplaces**, select `lineout` and choose **Enable auto-update**. Claude Code then checks for updates a few minutes into each session. Run `/reload-plugins` to load an update in the current session. To update by hand:

```bash
claude plugin marketplace update lineout
claude plugin update lineout@lineout
```

In other agents, update the plugin from their plugin manager, or pull the clone you linked.

## Develop

```bash
claude --plugin-dir packages/plugin
claude plugin validate packages/plugin --strict
```

In this folder, `.mcp.json` takes the server's origin from the `lineout_url` setting (**Lineout URL**), which defaults to `https://dashboard.lineout.app`. To work against a local dev server, add the marketplace from a clone of the Lineout app repository (`claude plugin marketplace add ./`) and install with `--config lineout_url=http://localhost:3000`. Pass it explicitly, because installing from the command line may leave it unset. To switch an existing install, uninstall and install again with the new URL, or run `/plugin configure lineout@lineout` in Claude Code, then authenticate again.

`mcp.json` has the production URL written in, because Agent Plugins allows no settings in a server's URL. Codex installs from a clone of the app repository with `codex plugin marketplace add ./`; to try another agent against a dev server, add the server by hand.

The skill lives in `skills/diagrams/`: `SKILL.md` (workflow and safety rules), `layout.md` (spacing, grouping and arrow rules), `rendering.md` (rendering pages to images with the `lineout` CLI from `packages/python`, to check layouts by eye and to produce image files) and `examples/serverless-api.json` (a valid page to copy from).

The skill uses the `lineout` CLI when it's installed. Install it with `uv tool install "lineout-cli[jpg]"`. To develop against local changes instead, run `pnpm build:python` in the app repository, then `uv tool install --editable "./packages/python[jpg]"`. The tool descriptions and the format guide that `get_format_guide` returns live in the app, in `lib/server/mcp/`.

Don't change versions by hand. `pnpm release` in the app repository writes the release version into both `plugin.json` files, into the `X-Lineout-Plugin` header in `.mcp.json` and the `X-Lineout-Agent-Plugin` header in `mcp.json` (the server compares them with its own version) and into the minimum CLI version in `rendering.md`. The release workflow then copies this folder to `lineout-app/plugins`, writes `https://dashboard.lineout.app` into the copy's `.mcp.json` in place of `lineout_url` and removes the setting from `.claude-plugin/plugin.json`, because claude.ai ignores a plugin server whose URL uses a setting, and checks that `mcp.json` points at the same server.

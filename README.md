# Lineout plugins

Plugins for [Lineout](https://lineout.app), a collaborative editor for cloud architecture diagrams. The `lineout` plugin bundles Lineout's MCP server and a skill for drawing and editing diagrams, for Claude Code, Codex, Cursor, Kiro and other agents that read the [Agent Plugins](https://agent-plugins.org) format.

## Claude Code

```bash
claude plugin marketplace add lineout-app/plugins
claude plugin install lineout@lineout
```

Then run `/mcp` in Claude Code, pick `plugin:lineout:lineout` and authenticate.

## Codex

```bash
codex plugin marketplace add lineout-app/plugins
```

Then open the Plugins directory, choose the `lineout` marketplace and install Lineout.

## Cursor

Cursor loads local plugins from `~/.cursor/plugins/local/`:

```bash
git clone https://github.com/lineout-app/plugins ~/lineout-plugins
mkdir -p ~/.cursor/plugins/local
ln -s ~/lineout-plugins/plugins/lineout ~/.cursor/plugins/local/lineout
```

## Kiro

In the Powers panel, choose **Add Custom Power**, then **Import power from a repository URL**, and enter `https://github.com/lineout-app/plugins/tree/main/plugins/lineout`.

## Other agents

Install the skill with the [`skills`](https://github.com/vercel-labs/skills) CLI, which knows where GitHub Copilot, Windsurf, Gemini CLI and many other agents keep their skills:

```bash
npx skills add lineout-app/plugins
```

Then add a remote MCP server at `https://dashboard.lineout.app/api/mcp` (Streamable HTTP, with OAuth sign-in).

## Signing in

Every agent opens Lineout's consent page in your browser when it first connects. Approved connections are listed, and can be disconnected, under **Settings → Connected apps** in Lineout. See [plugins/lineout](plugins/lineout/README.md) for details.

To render diagrams to images locally, the skill uses the `lineout` command from [`lineout-cli`](https://pypi.org/project/lineout-cli/):

```bash
uv tool install "lineout-cli[jpg]"
```

`plugins/lineout` is published from the Lineout app repository with every Lineout release, so changes made to it here are overwritten.

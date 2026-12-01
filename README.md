# Zero plugins

The Zero plugin for Claude Code and Codex. It connects to Zero's hosted server
at `https://guard.zero.ps/mcp` and adds the Zero routing skill. Nothing runs
locally, and you sign in with your Zero account in the browser.

You need a Zero account. Setup for every client, including Claude and ChatGPT
apps, is at <https://zero.ps/connect>.

If you already have a `zero-plugins` marketplace, it carries this plugin: skip
the `marketplace add` line below.

## Claude Code

```sh
claude plugin marketplace add Igniter/zero-plugins
claude plugin install zero@zero-plugins --scope user
```

Restart Claude Code, run `/mcp`, choose the Zero server and sign in.

## Codex

```sh
codex plugin marketplace add Igniter/zero-plugins
codex plugin add zero@zero-plugins
```

Restart Codex and sign in to Zero from its MCP settings.

## One connection

Use the plugin or a direct Zero connection, not both. Codex shows every Zero
tool twice, and Claude Code ignores the plugin's own connection in favour of the
direct one. If you added Zero directly before, remove it once the plugin is
installed: `claude mcp remove --scope user z` or `codex mcp remove z` (use the
name you chose).

## Updates

Claude Code: `claude plugin marketplace update zero-plugins`, then
`claude plugin update zero@zero-plugins`. Codex:
`codex plugin marketplace upgrade zero-plugins`, then
`codex plugin add zero@zero-plugins`. Restart afterwards.

This repository is published automatically from Zero's source. Report problems
through Zero or at <https://zero.ps/connect>.

# Zero plugins

The Zero plugin for Claude Code (Codex: see below). It connects to Zero's hosted server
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

Don't use this plugin in Codex yet. Codex shows only part of the tools a
plugin's server offers, which leaves out `z` and the Room tools. Connect Zero
directly instead, then ask Zero to run `z_setup`:

```sh
codex mcp add z --url https://guard.zero.ps/mcp
codex mcp login z
```

If you installed the plugin in Codex, remove it: `codex plugin remove zero@zero-plugins`.

## One connection

In Claude Code, use the plugin or a direct Zero connection, not both: Claude
Code ignores the plugin's own connection in favour of the direct one. If you
added Zero directly before, remove it once the plugin is installed:
`claude mcp remove --scope user z` (use the name you chose).

## Updates

Claude Code: `claude plugin marketplace update zero-plugins`, then
`claude plugin update zero@zero-plugins`, and restart.

This repository is published automatically from Zero's source. Report problems
through Zero or at <https://zero.ps/connect>.

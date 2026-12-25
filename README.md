# KONGMY plugins

Plugins for AI assistants, by [KONGMY](https://kongmy.dev).

| Plugin | What it does |
|---|---|
| [second-brain](plugins/second-brain) | Connects your AI to your Second Brain account. You need an invited account to sign in. |

## Install

**Claude (web and desktop):** open Customize, then Plugins. Choose Add, then Add marketplace, and enter `kongmy-dev/plugins`. Pick a plugin and choose Add.

**Claude Code:**

```bash
claude plugin marketplace add kongmy-dev/plugins
claude plugin install second-brain@kongmy
```

**ChatGPT workspaces:** an admin opens Plugins in the Admin Console, chooses Add, then Import marketplace, and enters `https://github.com/kongmy-dev/plugins`.

The files under `plugins/` are published automatically. Changes made here by hand are overwritten.

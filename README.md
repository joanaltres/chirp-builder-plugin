# Chirp Builder plugin: move your Custom GPTs into Chirp Builder

This folder is the Chirp Builder plugin for AI apps. It has two parts:

- **The Chirp Builder connector** (`https://www.chirpbuilder.com/mcp/import`), which signs in to your Chirp Builder account. It's an import-only connection: Chirp Builder lets it read your Chirps, make new draft Chirps and add files and pictures to the drafts an import made with this connection, and nothing else.
- **The skill** `import-gpts-to-chirp-builder`: your AI app finds every GPT in a folder on your computer (bundles inside bundles are fine), works out each one's name, description, instructions, conversation starters, knowledge files and picture, shows you the list, then imports the GPTs one at a time as **private draft Chirps**. It ends with a report of anything it wasn't sure about.

You say something like: _"Move all my GPTs in Documents\GPTs to Chirp Builder."_

## What's here

| Path                                           | What it is                                                              |
| ---------------------------------------------- | ----------------------------------------------------------------------- |
| `skills/import-gpts-to-chirp-builder/SKILL.md` | The skill (the same file is in both plugins)                            |
| `claude/chirp-builder/`                        | The Claude plugin: `.claude-plugin/plugin.json`, `.mcp.json`, `skills/` |
| `codex/chirp-builder/`                         | The Codex plugin: `.codex-plugin/plugin.json`, `.mcp.json`, `skills/`   |
| `.claude-plugin/marketplace.json`              | The Claude marketplace listing                                          |
| `.agents/plugins/marketplace.json`             | The Codex marketplace listing                                           |

**Updates:** this plugin is published from Chirp Builder's own repository, and changes come from there. Each new version raises `version` in both `plugin.json` files: Claude and Codex keep you on the version you installed until the number changes.

## Install

When Chirp Builder asks what the app may do, choose **Create and edit**. The import never needs to publish or delete anything, so it's safer to connect without those rights, even though the connection is import-only.

**Claude Code in the terminal:**

1. `/plugin marketplace add joanaltres/chirp-builder-plugin`
2. `/plugin install chirp-builder@chirp-builder`
3. Run `/mcp`, choose the **chirp-builder** entry (it may show as `plugin:chirp-builder:chirp-builder`) and sign in to Chirp Builder.

**Claude Code in VS Code:** type `/plugins` to open **Manage plugins**, add `joanaltres/chirp-builder-plugin` on the **Marketplaces** tab, install **chirp-builder** from the **Plugins** tab, then run `/mcp` and sign in to Chirp Builder.

**The Claude desktop app** (its Code tab): add the marketplace and install **chirp-builder** in the app's plugin manager, then connect **chirp-builder** under Connectors and sign in to Chirp Builder.

**Codex** (CLI, or Codex in the ChatGPT desktop app):

1. `codex plugin marketplace add joanaltres/chirp-builder-plugin`
2. `codex plugin add chirp-builder@chirp-builder`
3. `codex mcp login chirp-builder` and sign in to Chirp Builder.

Codex without plugins (for example the IDE extension): copy `skills/import-gpts-to-chirp-builder` into `%USERPROFILE%\.agents\skills\` (Windows) or `~/.agents/skills/`, then run `codex mcp add chirp-builder --url https://www.chirpbuilder.com/mcp/import` and `codex mcp login chirp-builder`.

## Where it works, honestly

- **Works fully:** Claude Code, and Codex (the CLI, the IDE extension, and Codex in the ChatGPT desktop app). They can read a folder on your computer and run the upload command.
- **Claude's Cowork:** it can work with files on your computer, but it's not tested yet. Its uploads need network access to `www.chirpbuilder.com` and to Chirp Builder's file storage.
- **Codex:** its default sandbox has no network. When it asks to run the upload command, approve it, or allow network access.
- **claude.ai on the web, the Claude desktop Chat tab, and ChatGPT's chat (on the web or in the desktop app):** they can't read a folder on your computer. Attach each GPT's files in the chat, or prepare your GPT folders by hand and use **Import** in Chirp Builder instead (the Import page explains how).
- **Reading PDFs and Word files:** your AI app uploads each original file and Chirp Builder reads it, so your computer needs no extra tools. An app that can't run the upload command reads each file itself and sends its text instead, which is slower, and pictures over about 20 KB are listed for you to add in Chirp Builder.

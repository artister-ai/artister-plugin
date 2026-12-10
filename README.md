# Artister

Write and grow your blog with AI. [Artister](https://artister.ai) keeps your direction, thoughts, works and drafts together, and AI helps develop ideas and does much of the writing under your direction. You approve every post, by you and labelled made with AI, then post it on your own Substack.

This is the Artister plugin: the Artister skill and the connector to `https://artister.ai/mcp`. You sign in with your Artister account when your app first connects.

## Install

The easiest way, in any AI app (Claude, ChatGPT, Gemini and others): ask it to

> Read and follow https://artister.ai/install.md to install Artister.

It follows [`install.md`](./install.md), walks you through each step your app needs (adding the plugin or the skill, connecting, signing in), then checks it works by listing your projects. Signing in opens a browser window; anyone can sign in with their email. Step-by-step guides for each app are at [artister.ai/install](https://artister.ai/install).

### From this repository

In Claude Code:

```
/plugin marketplace add artister-ai/artister-plugin
/plugin install artister@artister
```

In Codex:

```
codex plugin marketplace add artister-ai/artister-plugin
```

then install **Artister** from the plugins directory.

The same plugin is also a zip, for apps that take an uploaded plugin (Claude, ChatGPT): [artister.ai/install/artister-plugin.zip](https://artister.ai/install/artister-plugin.zip).

## What the tools can do

The connector (`https://artister.ai/mcp`, 21 tools) is a private workspace for someone's blog. In plain words, what the AI can do through it:

- **Read:** list the owner's projects, posts, thoughts and works, read a project's direction, style and workflow, and check credits (`list_projects`, `get_project`, `list_posts`, `list_thoughts`, `list_works`, `get_work`, `get_credits`).
- **Create and change:** create a project, update its direction, style or workflow, add and edit thoughts, works and post drafts (`create_project`, `update_project`, `add_thought`, `update_thought`, `add_work`, `update_work`, `add_post`, `update_draft`).
- **Images:** make an image with AI (`generate_image`, which uses the owner's credits), or import or save one for a post (`import_image`, `save_image`).
- **Delete:** remove a draft, a thought or a work when the owner asks (`remove_draft`, `remove_thought`, `remove_work`). A removed item is not recoverable.

What no tool can do: approve or publish a post, send anything to Substack or to anyone else, pay or move money, change who has access, or delete a project. Those stay with the owner, signed in on Artister. Nothing is posted to a reader without the owner approving it first.

## What's inside

```
install.md                        the install steps your AI app follows
.claude-plugin/plugin.json        the plugin, for Claude
.claude-plugin/marketplace.json   this repository as a marketplace, for Claude
.codex-plugin/plugin.json         the plugin, for Codex and ChatGPT
.agents/plugins/marketplace.json  this repository as a marketplace, for Codex
.mcp.json                         the connector, https://artister.ai/mcp
skills/artister/SKILL.md          the Artister skill
```

## Questions

[hello@artister.ai](mailto:hello@artister.ai) · [Privacy](https://artister.ai/privacy) · [Terms](https://artister.ai/terms)

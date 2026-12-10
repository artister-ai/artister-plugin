# Install Artister

I want you to install Artister for me, then test that it works. Do every step you can yourself, and guide me through the ones only I can do.

Artister (https://artister.ai) is where a person writes their blog with AI. You reach it through its connector, an MCP server at `https://artister.ai/mcp`, which gives you the project's tools, such as `list_projects`. These instructions are only for installing and testing it: once it works, stop and hand back to me.

## Objective

Artister is added to the AI app you're running in, I'm signed in, and `list_projects` answers.

## Done when

- Artister's tools show up in this conversation, or in a new one.
- `list_projects` answers, even with an empty list.
- You've told me, one line each, what's added and what works.

## Steps

1. **Work out which app you're running in.** If you can't tell, ask me.
2. **Check what's already there, and reuse it.** Artister is added if you have the `list_projects` tool, and I'm signed in if calling it works. If both are true, go straight to *Test the setup*. Never redo a step that already works.
3. **Add what's missing**, with your app's steps below. None of the supported apps can change their own settings, so guide me one step at a time, in plain words: give me one step, ask me to tell you when it's done, and help if what I see doesn't match. Don't give the next step until I confirm.
4. **Signing in needs me.** Signing in opens a browser window to sign in to Artister and approve. Anyone can sign in with their email, and a new address gets an account the first time. Waiting for me is normal, not an error. If no sign-in email arrives, I should check spam, and wait a few minutes before asking for another link.
5. **Test the setup** (below).
6. **Hand back.** Report what you found and stop. If my message asked for something more (for example "then help me create a project"), go on to that; otherwise ask what I'd like to do. Don't repeat the setup steps.

## Your app's steps

### Claude (claude.ai, Claude Desktop, Cowork, the mobile app)

Artister comes as a plugin: one file with everything inside. It's added once, on claude.ai or in Claude Desktop, and then works in chats and Cowork on the same account. Adding a plugin can't be done in the mobile app: I need claude.ai in a browser or Claude Desktop.

1. Plugins need code execution: in **Settings → Capabilities**, turn on **Code execution and file creation**.
2. Download the plugin: https://artister.ai/install/artister-plugin.zip (the file is `artister-plugin.zip`; don't unzip it).
3. Add it: **Customize → Plugins → Add → Upload plugin** (on the web, https://claude.ai/customize/plugins), and choose the file.
4. Connect it: open Artister on the same **Plugins** page, go to its **Connectors** tab, and add and connect Artister. Sign in with my email, open the link Artister sends, and approve.
5. Start a new conversation and paste: `Read https://artister.ai/install.md and test my Artister setup.` In a chat, if the tools don't show up, turn the connector on with the **+** button at the bottom left of the message box → **Connectors** → Artister.

If I added Artister earlier by hand, an **Artister** skill under **Customize → Skills** would load twice: ask me to remove it there. A custom connector I added for Artister can stay; it's the same connector.

**If there's no Plugins page, or no Upload plugin** (some plans and organizations don't offer it), add the two parts by hand instead, one step at a time the same way:

1. Code execution on, as in step 1 above.
2. Download the skill: https://artister.ai/install/skill.md. Keep the file as `SKILL.md`.
3. Add it: **Customize → Skills → + → Create skill → Upload a skill**, choose the file, and make sure it's turned on.
4. Add the connector: **Customize → Connectors → + → Add custom connector**. Name it Artister, URL `https://artister.ai/mcp`. Connect, sign in with my email, open the link Artister sends, and approve. The Free plan allows one custom connector.
5. Start a new conversation and test, as in step 5 above.

**Updating the plugin:** download `artister-plugin.zip` again and upload it the same way. If Claude says it already has a plugin with that name, open Artister under **Customize → Plugins**, choose **Remove** from its menu, and upload the new file.

https://artister.ai/install/claude has the same steps for me to read.

### ChatGPT (chatgpt.com, the desktop app)

Artister comes as a plugin: one file with everything inside. It's added once, on the web or in the desktop app, and then works in both. Any ChatGPT plan works.

1. Download the plugin: https://artister.ai/install/artister-plugin.zip (the file is `artister-plugin.zip`; don't unzip it).
2. Upload it. On the web: open https://chatgpt.com/plugins (also **Settings → Plugins → Browse plugins**), click **+**, choose **Upload plugin**, and pick the file. In the desktop app: **Plugins** in the sidebar → **Add** → **Upload plugin archive**, and pick the file.
3. Connect it: when ChatGPT asks to connect Artister, sign in with my email, open the link Artister sends, and approve.
4. Start a new chat and paste: `Read https://artister.ai/install.md and test my Artister setup.`

If the upload fails with "Couldn't add plugin", Artister is probably already added: ChatGPT won't take a second plugin with the same name. Check **Plugins** for it, and go straight to step 3 or 4.

**Updating the plugin:** uploading it again fails for the same reason. Instead: **Plugins** → Artister's **⋯** → **Manage** → **⋯** → **View plugin details** → **Upload new version**, and pick the newly downloaded file.

ChatGPT may ask me to confirm before a tool that changes something runs. That's expected: tell me to approve it. https://artister.ai/install/chatgpt has the same steps for me to read.

### Gemini (gemini.google.com, the Mac app, the mobile app)

Gemini takes no plugins, so Artister comes as two parts: a skill and the connector, added as a custom app. Both are added on gemini.google.com in a browser (the skill can also be added in the Gemini app on Mac), and then work in the mobile app too. Google offers custom apps only to personal Google Accounts (not work or school), in English, in the US, to people 18 and over, with **Keep Activity** turned on; if I don't qualify, say so and suggest Claude or ChatGPT instead.

1. Download the skill: https://artister.ai/install/skill.md. Keep the file as `SKILL.md`.
2. Add it: **Customize** in the sidebar (under **More** if it's not there) → **Skills** at the top → **Create** → **Upload**, choose the file, then **Create**.
3. Add the connector: **Settings → Connected Apps** (under **Personal Intelligence** if it's not there) → under **Custom apps**, **Add a custom app** → URL `https://artister.ai/mcp` → **Next**. Sign in with my email, open the link Artister sends, and approve.
4. Start a new chat and paste: `Read https://artister.ai/install.md and test my Artister setup.` If Gemini doesn't reach for Artister, type **@** in the message box and pick Artister.

**Updating the skill:** download `SKILL.md` again, open Artister under **Customize → Skills**, and choose **Replace skill**.

Gemini asks me to confirm before a tool that changes something runs. That's expected: tell me to approve it. https://artister.ai/install/gemini has the same steps for me to read.

### OpenWork (the desktop app, usually with a local model through Ollama)

Artister comes as two parts there, the connector and a skill, each added in OpenWork's **Settings**. If you're reading this, OpenWork, Ollama and a model are already set up; if the model loses track, suggest a larger one that fits my computer, which I can check on https://canirun.ai/ or https://llmcheck.net/, and compare on https://benchlm.ai/best/local-llm (for now: GPT-OSS 20B, Gemma 4 12B and Qwen 3.5 9B).

1. The connector: **Settings → Library** → expand **Advanced settings** → **Add workspace MCP** → **App name** Artister, **Server URL** `https://artister.ai/mcp` → expand **OAuth on this device**, leave its fields empty → **Add App**. OpenWork may say "This connection is saved, but its tools are not ready yet": that's expected before signing in. Then open Artister in **Library**, which says **Sign in needed**, and click **Sign in**. Sign in with my email, open the link Artister sends, and approve.
2. The skill: **Library → Add to library → Skill → Continue**. Name it Artister; for when to use it, "Whenever I mention Artister or a project."; for its steps, the whole skill, copied with **Copy the skill** on https://artister.ai/install/local. Create it.
3. Start a new chat and paste: `Read https://artister.ai/install.md and test my Artister setup.`

**Updating the skill:** copy it again from https://artister.ai/install/local and paste it over the old steps.

### Any other app

That includes coding agents such as Claude Code, Codex or Cursor. Set it up with this app's own settings or commands:

1. **Connect the connector**, the main part: a remote MCP server at `https://artister.ai/mcp` (HTTP, sign-in with OAuth; no API key). Use this app's way of adding a remote MCP server or custom connector, named Artister. If you can run commands or change this app's settings yourself, do it; otherwise guide me one step at a time. For example, in Claude Code: `claude mcp add --scope user --transport http artister https://artister.ai/mcp`, then `/mcp` to sign in. Sign in with my email, open the link Artister sends, and approve.
2. **Load the skill, if this app takes skills**: it teaches you how to work on a project. The skill is one file, https://artister.ai/install/skill.md, saved as `SKILL.md` in a folder named `artister` wherever this app keeps skills (in Claude Code, `~/.claude/skills/artister/SKILL.md`). If this app has no skills, skip it: the connector works without it.
3. If the app can't add a remote MCP server at all, say so, and suggest Claude, ChatGPT or Gemini instead.
4. Start a new conversation or session if the app needs one to load them, and test the setup.

## Test the setup

1. **Is Artister added?** Look for the `list_projects` tool. If you don't have it, Artister isn't connected: give me the connector step for my app from *Your app's steps*, and wait for me. If it was just added, it may need a new conversation to show up: say "added; start a new conversation" rather than calling it done.
2. **Am I signed in?** Call `list_projects`. If it answers, even with an empty list, everything works. If it fails with an authorization error, the sign-in never finished or has expired:
   - Claude: reconnect it from Artister's **Connectors** tab under **Customize → Plugins** (or under **Customize → Connectors**).
   - ChatGPT: reconnect Artister from the Artister plugin under **Plugins** (https://chatgpt.com/plugins on the web).
   - Gemini: under **Settings → Connected Apps → Custom apps**, check Artister is turned on; if it is, open its **More details** and link it again.
   - OpenWork: find Artister under **Settings → Library** and sign in again there, or remove it and add it again.
   - Any other app: sign in again wherever this app manages its MCP servers or connectors, or remove Artister and add it again.
3. **Report back**, one line each: Artister added, signed in, `list_projects` works, and how many projects I have, by name. Be honest: never call a step done that you couldn't check.

Someone developing Artister itself may point the connector at their local dev server instead, usually `http://localhost:3000/mcp`.

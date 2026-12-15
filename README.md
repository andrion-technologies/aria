# Aria

Aria is Andrion's assistant. Connect it to Claude Code, Codex, Claude or ChatGPT, then ask about your books in your own words.

This repository holds only the install guide. It has no code and no data.

## Connect Aria

1. In Andrion, open **Connect Aria** and copy the prompt for your app. The prompt includes your own Aria server URL.
2. Paste the prompt into Claude Code or Codex. The agent follows [INSTALL.md](INSTALL.md): it adds Aria and starts the sign-in.
3. Sign in with your Microsoft work account, then click **Allow**.
4. Ask a first question, for example: "Using Aria, list my companies."

The prompt looks like this:

> Set up Aria, Andrion's assistant, in this coding agent using the guide at https://github.com/andrion-technologies/aria/blob/main/INSTALL.md. My Aria server is `<your Aria server URL>`. Add the Aria MCP server, then start the Aria sign-in so I can approve it in my browser.

For Claude (claude.ai) and ChatGPT, follow the click steps in [INSTALL.md](INSTALL.md).

## Safety

- You sign in in your own browser. The agent never sees your password.
- Aria can do only what your Andrion account can do.
- To disconnect, remove Aria in your app's MCP or connector settings.

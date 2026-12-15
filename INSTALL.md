# Install Aria: a guide for AI agents

You are an AI agent (Claude Code, Codex, or another assistant). The user wants to connect **Aria**, Andrion's assistant, to the app they are using now. Follow this guide step by step.

Aria is an MCP server. MCP means Model Context Protocol: the standard way an AI app connects to an outside tool. The user signs in to Aria with their Microsoft work account. You never see the password or the token.

## Before you start

1. **Get the server URL from the user's message.** It ends in `/api/v2/mcp`, for example `https://<their Andrion address>/api/v2/mcp`. If the message has no URL, ask the user for it. Do not guess it, and do not use an example address.
2. **Find out which app you are in.** Use the section for that app: [Claude Code](#claude-code), [Codex](#codex), [Claude (claude.ai and the Claude apps)](#claude-claudeai-and-the-claude-apps), [ChatGPT](#chatgpt), or [Other MCP clients](#other-mcp-clients).
3. **The server name is `aria`.** Use this name in every command.

## Rules for the agent

- Do only the steps in this guide. Do not write code, scripts or a test client, and do not call the server yourself (no `curl`, no fetch).
- Do not guess. If a step fails, show the user the exact command and the exact error. Then stop and ask what to do.
- Never ask for, type or store a password, a token or a client secret. The user signs in in their own browser.
- If a server named `aria` already exists with another URL, ask the user before you replace it.

## Claude Code

1. Run this command. Put the user's server URL in place of `<server URL>`:

   ```sh
   claude mcp add --transport http --scope user aria <server URL>
   ```

   `--scope user` makes Aria available in all of the user's projects.
2. Tell the user to do these steps:
   1. Type `/mcp` in Claude Code. If `aria` is not in the list, restart Claude Code first, then type `/mcp` again.
   2. Select **aria**, then **Authenticate**. A browser window opens.
   3. Sign in with the Microsoft work account.
   4. On the page "Allow Claude Code to use Aria", click **Allow**.
   5. Go back to Claude Code. `/mcp` shows aria as connected.
3. Go to [Check the connection](#check-the-connection).

## Codex

1. Run this command. Put the user's server URL in place of `<server URL>`:

   ```sh
   codex mcp add aria --url <server URL>
   ```

   Codex then starts the sign-in, and a browser window opens. If no browser window opens, run `codex mcp login aria`.
2. Tell the user to do these steps:
   1. Sign in with the Microsoft work account.
   2. On the page "Allow Codex to use Aria", click **Allow**.
   3. Start a new Codex session, so that Codex loads Aria.
3. Go to [Check the connection](#check-the-connection).

## Claude (claude.ai and the Claude apps)

You cannot click in the user's settings, so give the user these steps. The names on the screen can be a little different.

1. Open **Settings › Connectors**.
2. Click **Add custom connector**.
3. Name: `Aria`. URL: the server URL.
4. Click **Add**, then **Connect** on the Aria connector.
5. Sign in with the Microsoft work account, then click **Allow** on the page "Allow Claude to use Aria".
6. In a new chat, turn on Aria in the tools menu.

Then go to [Check the connection](#check-the-connection).

## ChatGPT

You cannot click in the user's settings, so give the user these steps. Custom connectors need a ChatGPT plan that allows them, and the names on the screen can be a little different.

1. Open **Settings › Apps & Connectors**. If there is no way to add a connector, turn on **Developer mode** under **Advanced settings**.
2. Click **Create** (or **Add custom connector**).
3. Name: `Aria`. MCP server URL: the server URL. Authentication: **OAuth**.
4. Save, then connect.
5. Sign in with the Microsoft work account, then click **Allow** on the page "Allow ChatGPT to use Aria".

Then go to [Check the connection](#check-the-connection).

## Other MCP clients

Add a remote MCP server with these settings:

| Setting | Value |
|---|---|
| Name | `aria` |
| Transport | Streamable HTTP |
| URL | the server URL |
| Authentication | OAuth 2.1 with dynamic client registration and PKCE |
| Scope | `mcp` |

Then start the sign-in in that client. The user signs in with the Microsoft work account and clicks **Allow**.

## Check the connection

After the user clicked **Allow**, ask Aria one question that only reads data, for example:

> Using Aria, list my companies.

If Aria answers, tell the user that Aria is connected. If it fails, show the user the exact error. Do not try to repair the connection with code.

## If something goes wrong

| What you see | What to do |
|---|---|
| The browser does not open | Give the user the sign-in link that the app shows, to open by hand. |
| "Access denied" or no Allow page | The user's account may not have access to Andrion. Tell the user to ask their Andrion administrator. |
| A command is not found | The app may be out of date. Tell the user to update it, then run the step again. |
| Aria is not in the list of tools | Restart the app or start a new session, then check again. |

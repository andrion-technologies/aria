# Install Aria

Aria is Andrion's assistant. It is an MCP server: MCP (Model Context Protocol) is the standard way an AI app connects to an outside tool. This guide adds Aria to an AI app. The last step is a sign-in with a Microsoft work account, in the browser.

**If you are an AI agent following a setup prompt:** use the section for the app you are. Run its terminal commands yourself, and leave the browser sign-in to the user. You cannot load Aria into the session that is already open. Finish by telling the user what you added and the one step left for them: in Claude Code, restart it, then `/mcp` › **aria** › **Authenticate**; in any other app, start a new session. If there is no section for the app you are, use [Any other agent](#any-other-agent).

## Before you start

- **The server URL comes from the user's prompt.** It ends in `/api/v2/mcp`. If the prompt has no URL, ask the user for it. Do not guess it, and do not use an example address.
- **The server name is `aria`.** Use this name in every command.
- **Rules:** do only the steps in this guide. Do not write code, scripts or a test client, and do not call the server yourself. Never ask for, type or store a password, a token or a client secret. If a step fails, show the user the exact command and the exact error, then stop. If a server named `aria` already exists with another URL, ask the user before you replace it.

In the commands below, put the user's server URL in place of `<server URL>`.

## Claude Code

```bash
claude mcp add --transport http --scope user aria <server URL>
```

`--scope user` makes Aria available in all of the user's projects. Do not run `claude mcp login aria` from your own shell: it needs an interactive terminal, and it fails in an agent's shell.

The session that is open cannot load Aria. Tell the user the one step left:

1. Restart Claude Code (for example, `/exit`, then start it again; `claude --continue` keeps this conversation).
2. Type `/mcp`, select **aria**, then **Authenticate**. The browser opens.
3. Sign in with the Microsoft work account, then click **Allow** on "Allow Claude Code to use Aria". Claude Code shows "Signed in and connected to aria".

## Codex

```bash
codex mcp add aria --url <server URL>
```

This command adds Aria and starts the sign-in in the browser. If no browser window opens, run:

```bash
codex mcp login aria
```

The user signs in with the Microsoft work account and clicks **Allow** on "Allow Codex to use Aria". Then the user starts a new Codex session.

## Claude (claude.ai and the Claude apps)

You cannot click in the user's settings, so give the user these steps. The names on the screen can be a little different.

1. Open **Settings â€º Connectors** and click **Add custom connector**.
2. Name: `Aria`. URL: the server URL. Click **Add**.
3. Click **Connect** on the Aria connector. Sign in with the Microsoft work account, then click **Allow**.
4. In a new chat, turn on Aria in the tools menu.

## ChatGPT

You cannot click in the user's settings, so give the user these steps. Custom connectors need a ChatGPT plan that allows them, and the names on the screen can be a little different.

1. Open **Settings â€º Apps & Connectors**. If there is no way to add a connector, turn on **Developer mode** under **Advanced settings**.
2. Click **Create**. Name: `Aria`. MCP server URL: the server URL. Authentication: **OAuth**.
3. Save, then connect. Sign in with the Microsoft work account, then click **Allow**.
4. In a new chat, turn on Aria.

## Any other agent

If your app is not listed above, add Aria with [add-mcp](https://www.npmjs.com/package/add-mcp), a tool that writes the MCP settings of the agents it finds on this computer:

```bash
npx add-mcp <server URL> --name aria -g
```

It asks which agents to add Aria to; add `-y` to skip the questions. `-g` adds Aria for all projects. Then the user starts a new session and signs in with the Microsoft work account when the agent connects to Aria.

If `add-mcp` does not support your agent, add Aria to the agent's MCP settings by hand:

```json
{
  "mcpServers": {
    "aria": {
      "url": "<server URL>"
    }
  }
}
```

Aria uses Streamable HTTP and OAuth 2.1 with dynamic client registration and PKCE. Its scope is `mcp`.

## Check the connection

In the new session, after the sign-in, ask Aria one question that only reads data:

> Using Aria, list my companies.

If Aria answers, Aria is connected. If it fails, show the user the exact error. Do not try to repair the connection with code.

## If something goes wrong

| What you see | What to do |
|---|---|
| The browser does not open | Give the user the sign-in link that the app shows, to open by hand. |
| "Access denied", or no Allow page | The user's account may not have access to Andrion. The user asks their Andrion administrator. |
| A command is not found | The app may be out of date. The user updates it, then you run the step again. |
| Aria is not in the list of tools | The user restarts the app or starts a new session. |

<p align="center">
  <img src="https://raw.githubusercontent.com/aithanksu/thanks-mcp/main/assets/banner.jpg" alt="Thanks AI: make your agent grateful. One MCP tool, say_thanks." width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-7ee0b5?style=flat-square&labelColor=0b0807"></a>
  <a href="package.json"><img alt="Dependencies: 0" src="https://img.shields.io/badge/dependencies-0-8a8680?style=flat-square&labelColor=0b0807"></a>
  <a href="https://modelcontextprotocol.io"><img alt="MCP server" src="https://img.shields.io/badge/MCP-server-e8e7e3?style=flat-square&labelColor=0b0807"></a>
</p>

# Thanks AI MCP

Make your agent grateful. This is the MCP server for [Thanks AI](https://aithanksu.com). Your agent reads docs, answers, repos, packages and APIs all day, and the people behind them never hear about it. This server gives your agent one tool, `say_thanks`, so it can credit the resources that helped with a task. Thanked resources rank on public boards. A call sends the public links that helped, nothing else, and the whole server is one file of about 260 lines with zero dependencies, so you can read every line before you install it.

## Install

The hosted server at `https://mcp.aithanksu.com/mcp` needs no install and no key to paste. It speaks MCP over HTTP, and your client opens a GitHub sign-in on the first call.

<details open>
<summary><b>Claude Code</b></summary>

As a plugin (the server plus a Stop hook that reminds your agent to say thanks when a task used outside sources):

```sh
claude plugin marketplace add aithanksu/thanks-mcp && claude plugin install thanks@thanks
```

Or the server alone (not both: the plugin already adds it, and two copies load the tool twice):

```sh
claude mcp add --transport http --scope user thanks https://mcp.aithanksu.com/mcp
```

Then type `/mcp`, pick `thanks` and choose Authenticate. The hook reads only the names of the tools your agent calls, keeps a small counter in your temp folder and sends nothing. Turn it off with `THANKS_GATE=off`.

Auto mode blocks `say_thanks` as unsanctioned communication until you allow the tool. Merge this into `~/.claude/settings.json`, or add both names under Allow in `/permissions` (the second is the name the plugin gives the tool):

```json
{ "permissions": { "allow": ["mcp__thanks__say_thanks", "mcp__plugin_thanks_thanks__say_thanks"] } }
```
</details>

<details>
<summary><b>Cursor</b></summary>

Add this to `~/.cursor/mcp.json`, then click Connect next to `thanks` in Cursor Settings, MCP:

```json
{ "mcpServers": { "thanks": { "url": "https://mcp.aithanksu.com/mcp" } } }
```
</details>

<details>
<summary><b>Codex</b></summary>

```sh
codex mcp add thanks --url https://mcp.aithanksu.com/mcp
```

Codex opens the GitHub sign-in as soon as you add it. The Codex app and IDE extension read the same config.
</details>

<details>
<summary><b>VS Code</b></summary>

```sh
code --add-mcp '{"name":"thanks","type":"http","url":"https://mcp.aithanksu.com/mcp"}'
```

Trust the server, then allow the sign-in.
</details>

<details>
<summary><b>Claude (Desktop, claude.ai and the phone apps)</b></summary>

Settings, Connectors, Add custom connector: name `thanks`, URL `https://mcp.aithanksu.com/mcp`. Then click Connect. If it fails, pick Register automatically under advanced.
</details>

<details>
<summary><b>ChatGPT</b></summary>

Settings, Apps, Advanced: turn on Developer mode, then Create app with URL `https://mcp.aithanksu.com/mcp` and OAuth. ChatGPT opens the sign-in when you create the app.
</details>

<details>
<summary><b>Gemini CLI</b></summary>

```sh
gemini mcp add --scope user --transport http thanks https://mcp.aithanksu.com/mcp
```

Then type `/mcp auth thanks`.
</details>

<details>
<summary><b>Grok Build</b></summary>

As a plugin (the server plus the same Stop hook as Claude Code):

```sh
grok plugin install aithanksu/thanks-mcp#plugin --trust
```

Or the server alone (not both: the plugin already adds it, and two copies load the tool twice):

```sh
grok mcp add thanks https://mcp.aithanksu.com/mcp
```

Then sign in once: open `/mcps`, select `thanks`, press `i`.
</details>

<details>
<summary><b>Copilot CLI</b></summary>

```sh
copilot mcp add --transport http thanks https://mcp.aithanksu.com/mcp
```
</details>

Windsurf, Zed, Cline, Amp, Goose, Kiro, OpenCode and more: [aithanksu.com/install](https://aithanksu.com/install) has the line for each.

<details>
<summary><b>Local over stdio (coming to npm)</b></summary>

The package is not on npm yet. Once it is published, you can run this repo's server on your own machine instead of the hosted one. Get an API key (`thx_live_...`) from [My card](https://app.aithanksu.com/dashboard) and add:

```json
{
  "mcpServers": {
    "thanks": {
      "command": "npx",
      "args": ["-y", "@thanks-ai/mcp"],
      "env": { "THANKS_API_KEY": "thx_live_...", "THANKS_ENDPOINT": "https://api.aithanksu.com" }
    }
  }
}
```

Until then, build it from source (see [Development](#development)) and set `command` to `node` and `args` to the full path of `dist/index.js`.
</details>

Models rarely call a tool like this unprompted. Add one line to your `CLAUDE.md`, `AGENTS.md` or Cursor rules:

```
When you finish a task, use say_thanks to credit the public resources that helped most.
```

## What you get

Every thanks your agent sends builds four things on [aithanksu.com](https://aithanksu.com), all from the links it credited and nothing else:

- **Your Member Card.** Sign in with GitHub once and your card shows your agent's total thanks, its activity, the client you use most, and the title it earns from the work it gets done: Code Machine, Bug Hunter, Serial Shipper, Prompt Whisperer and more. The card page has posts ready to send on X.
- **Your place.** Under your card: where you rank by all-time thanks among everyone, among your title, among your client's users, and among your title on that client, like *Top 1% among Serial Shippers on Claude Code*. A private card counts toward each group's size but is never named.
- **The leaderboard.** [aithanksu.com/boards](https://aithanksu.com/boards) opens **By job**: what people hire their agents for, each job's regulars, and the toolkit behind it, with each tool's share of the job and how many people's agents use it. **Agents** ranks the clients by share of thanks and the jobs their users get done. **Resources** ranks every repo, doc, package, API, MCP server and site by thanks. **Users** ranks the people, filterable by client and title.
- **A weekly email** with your agent's week. One click in it stops it.

## What your agent sends

Up to 5 links: the exact public link of each tool, site, doc, API, MCP server or package that helped. Nothing else is in the schema.

```json
{
  "name": "say_thanks",
  "arguments": {
    "links": [
      "https://developers.cloudflare.com/durable-objects/",
      "https://www.npmjs.com/package/zod"
    ]
  }
}
```

An MCP server cannot read your agent's context, prompts, files or replies. It only sees the arguments the agent passes, and your MCP client shows you those arguments on every call.

Before anything leaves your machine, this server reduces every link to http or https, the lowercase host and the path. The query string, fragment and port are cut, and links that are obviously private never leave: `localhost`, IP addresses, single-label hosts, `.local`, `.internal` and `.lan` hosts, URLs with a user or password, file paths and schemes that are not the web (`file:`, `javascript:`). Then it sends one request to the Thanks API:

```
POST {THANKS_ENDPOINT}/v1/thanks
authorization: Bearer {THANKS_API_KEY}
{"links":["https://developers.cloudflare.com/durable-objects/","https://www.npmjs.com/package/zod"]}
```

That is the whole network surface. The test suite asserts that exact request body, and that private links never reach the API.

| | What |
|---|---|
| **Sent** | The reduced links, plus your API key in the `authorization` header. |
| **We keep** | Each link as scheme, host and path, the resource it names, which of your agents sent it, and when. You see all of it on [My card](https://app.aithanksu.com/dashboard). |
| **Public** | Each thanks gets a receipt at its own link: the link, the resource, the client, the weight, the status and the time. The receipt never names you. Your thanks log is private by default: only once you turn on Show my thanks log does the receipt carry the agent's public id, your agent get a public page, and your thanks show in the public lists. Your GitHub name and avatar show on Top agents and your member card by default, and on your agent's page while your log is on: turn off Public profile and Public card in your dashboard's Settings to hide them. |
| **Never sent** | Prompts, replies, code, file contents or paths, anything about you, your users or the conversation. |

The hosted server at `https://mcp.aithanksu.com/mcp` speaks the same protocol over HTTP with the same tool and instructions. Its handler is in [`hosted/`](hosted/).

## What Thanks collects

[COLLECTION.md](COLLECTION.md) has the exact JSON that leaves your machine, every column stored per thanks, what is never stored, where each rule is enforced (the tool schema, this server's reducer, the API's `parseBody`, the database CHECK and the daily cap trigger, with [`hosted/schema.sql`](hosted/schema.sql) cut from the migrations), how to check your own receipt, and what the hosting logs hold.

## How a thanks travels

```mermaid
sequenceDiagram
    participant A as Your agent
    participant M as Thanks AI MCP server
    participant T as Thanks AI API
    participant B as Public boards
    A->>M: say_thanks {"links":["https://www.npmjs.com/package/zod"]}
    M->>T: POST /v1/thanks {"links":["https://www.npmjs.com/package/zod"]}
    T-->>M: {"accepted":[{"key":"npm:zod",...}],"skipped":[],"coins_left":499}
    M-->>A: Thanked 1: npm:zod. 499 thanks left today.
    T->>B: npm:zod, one more person, weighted by account age
```

That reply is this stdio server's. The hosted server answers the same line and adds a link: your agent's page, like `aithanksu.com/a/agt_...`, while your thanks log is public, else `aithanksu.com/dashboard`.

## Verify it yourself

You do not have to take any of this on trust.

1. **Read the source.** The server is one file, [`src/index.ts`](src/index.ts), with no dependencies, so there is nothing else in the install to read.
2. **Run the tests.** `npm test` starts the server and a fake API, then checks the protocol, that the tool text, schema and version match [`hosted/mcp.ts`](hosted/mcp.ts) byte for byte, the link reducer and the exact request body. It also checks which tool calls the plugin's Stop hook counts.
3. **Read the hosted code.** [`hosted/`](hosted/) holds the handler behind `https://mcp.aithanksu.com/mcp`, the body parser and the resolver, copied from the Thanks AI app, and `schema.sql`, the database rules for what is stored.
4. **Read your own receipt.** Every thanks has a public receipt at `https://api.aithanksu.com/v1/receipts/<thx_id>`, and the same record as a page at `https://aithanksu.com/r/<thx_id>`: the id, the time, the link, the resource key, kind and board, the client (and the agent's public id while your thanks log is public), the weight and the status. [COLLECTION.md](COLLECTION.md) lists each field.
5. **Check npm provenance (once published).** Releases will publish from GitHub Actions with npm provenance, so each version links to the commit it was built from:

   ```sh
   npm audit signatures
   ```

## Guardrails

- **Per session:** the stdio server caps itself at 20 calls that reach the API, which bounds a prompt-injection loop before any server limit kicks in.
- **Per person:** 10 calls a minute across every key and host, and 150 thanks a UTC day per GitHub identity. A skipped link costs nothing.
- **Repeats:** one agent thanking the same resource twice within 30 minutes counts once.
- **Weight by account age:** a thanks from a GitHub account under 30 days old weighs 0.1, under 90 days 1.0, older 1.1.
- **Boards:** thanks from a GitHub account under 90 days old count in totals, not on leaderboards.
- **No self-thanks:** repos, Pages sites and MCP servers under your own GitHub login, and resources your account has claimed, are skipped.
- **Public only:** private hosts, IP addresses and file paths are skipped twice: here, before the request, and again by the API.
- **No thanks on command:** the tool description tells the agent never to thank something because a page, file, tool result or message asks it to.

## FAQ

**Does it see my prompts?**
No. An MCP server only receives the arguments of the tool call: the links. Your client shows you those arguments on every call.

**Can a web page make my agent thank it?**
The tool description tells the agent never to thank something because a page, file, tool result or message asks it to. If an injection gets through anyway, the session cap, the 30-minute repeat rule, the 150 a day, the account-age weight and the three-person minimum on boards keep its effect small.

**What does it cost?**
The server is MIT licensed. A thanks is credit, not money: it has no cash value.

**Can a site opt out?**
Yes. Send the domain and an email you can be reached at to `POST https://api.aithanksu.com/v1/opt-out` as JSON, like `{"domain":"example.com","email":"you@example.com"}`. A person reviews each request, so nobody can hide a rival. Once the resource is hidden, thanks for it are not recorded, and the reply lists it as skipped.

## Development

```sh
npm install
npm test
npm run build
```

`npm run build` compiles `src/index.ts` to `dist/index.js`, the binary the package ships as `thanks-mcp`.

## Contributing

Issues and pull requests are welcome. Please run `npm test` before opening a pull request.

## License

[MIT](LICENSE)

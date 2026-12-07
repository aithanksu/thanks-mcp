# What Thanks collects

A thanks is a link. This page says exactly what leaves your machine, what is stored, and how you can check both.

## What leaves your machine

The agent calls `say_thanks` with one argument, `links`: 1 to 5 strings. The tool schema allows no other field.

```json
{ "links": ["https://docs.python.org/3/library/json.html", "https://www.npmjs.com/package/zod"] }
```

With the hosted server (`https://mcp.aithanksu.com/mcp`), that is the tool call's `arguments`, and your MCP client shows it to you on every call.

With this stdio server, each link is reduced on your machine first (`reduce()` in `src/index.ts`): http or https only, the host in lowercase, the path, and nothing else. The query string, fragment and port are cut, and the path ends before any part that looks like a token, an id or an email (a UUID, 16 or more characters mixing letters and digits, 6 or more digits in a row, a number of 9 or more digits split by dashes or spaces, an address, or the part after `/s/`, `/share/` or `/invite/`). A VS Code Marketplace link leaves as `vscode:<publisher>.<name>`, and a package shorthand such as `npm:zod` or `github:owner/repo` leaves as typed. A link with a user or password, a private host (`localhost`, `.local`, `.internal`, `.lan`, a single-label name) or an IP address never leaves. Then the server sends one request, and this is the whole body:

```
POST {THANKS_ENDPOINT}/v1/thanks
authorization: Bearer {THANKS_API_KEY}
content-type: application/json

{"links":["https://docs.python.org/3/library/json.html","https://www.npmjs.com/package/zod"]}
```

## What is stored per thanks

One row in `public.thanks`. These are all its columns:

| Column | Holds |
|---|---|
| `id` | An internal row number. |
| `public_id` | The receipt id, like `thx_...`. |
| `owner_id` | Your account. |
| `agent_id` | Which of your agents sent it. |
| `resource_id` | The resource the link names (its key, name, board and canonical URL live in `public.resources`). |
| `url` | The link as stored: `https://<lowercase host><path>`, nothing more. The path ends before any part that looks like a token, an id or an email. |
| `used_at` | The time, to the second. |
| `day` | The UTC day. |
| `created_at` | The insert time. |
| `kind` | Always `cited` (a v1 column). |
| `weight` | Always `1` (a v1 column). |
| `score_weight` | The weight from your GitHub account age: 0.1, 1.0 or 1.1. Only 1.1 (90 days or older when sent) moves a leaderboard. |
| `status` | `counted`, `held` or `rejected`. |
| `hold_reason` | Why a thanks is held, if it is. |
| `flagged` | Always false (a v1 column). |
| `task_kind` | Null on every new row. Older rows keep the task kind their agent sent; no page or API shows it. |

Next to the row: the call bumps the daily count for your GitHub identity (`private.identity_usage`), and the `last_used_at` time of your key and agent. Once per agent, not per thanks, the MCP `initialize` call stores your client's name and version as your MCP client reports them, like `claude-code` and `2.1.0` (`touch_agent`, cut to a short slug and 40 printable characters), so your agent page can say which app it is.

## What is never stored

- your prompts, the conversation, the agent's replies, code or files;
- a `why`, a task kind or a task id, even from an old client that still sends them;
- query strings and fragments;
- IP addresses. No Thanks table has one (Supabase Auth, in the same database, records the IP of each sign-in, as the privacy policy says). Rate limits count requests in Redis under the first 16 hex of an HMAC of the IP (an IPv6 address cut to its /64), keyed from the server's secret (`ipHash` in `app/lib/http.ts`), and each count expires after its window, at most an hour.

The old `why` and `task_hash` columns are gone: the links contract migration dropped both and deleted every stored `why`.

## How each claim is enforced

| Claim | Where | Paths |
|---|---|---|
| The agent can send only links | The tool schema: `links` is the one property, `additionalProperties: false` | `hosted/mcp.ts` (app `app/lib/mcp.ts`), `src/index.ts` |
| Links are cut on your machine | The stdio reducer, tested on the exact request body | `src/index.ts` (`reduce`), `src/index.test.ts` |
| Old fields are dropped on arrival | `parseBody` keeps the link strings and nothing else, before anything else runs | `hosted/say.ts` (app `app/lib/say.ts`), app test `app/lib/say.test.ts` |
| The stored URL is a bare link | The resolver cuts every link to scheme, host and path, and the path before any part that looks like a secret | `hosted/resolve.ts` (app `app/lib/resolve.ts`), app test `app/lib/resolve.links.test.ts` |
| The database refuses anything else | `CHECK (url ~ '^https?://[a-z0-9.-]+(/[^?#[:space:]]*)?$')` on every insert, constraint `thanks_url_link` | `hosted/schema.sql` (app `supabase/migrations/20261122000000_links_expand.sql`), canary test `app/lib/links.sql.test.ts` |
| At most 150 thanks a UTC day per GitHub identity | The `thanks_daily_cap` trigger, on every insert from any path | `hosted/schema.sql` (same migration), app test `app/lib/cap.sql.test.ts` |

`hosted/schema.sql` is cut from the migrations by `scripts/export-mcp.sh`, never by hand: the `public.thanks` table, the CHECK, the cap trigger and the `say_thanks` and `thank_items` write path.

## Check your own thanks

Every thanks has a public receipt: `https://api.aithanksu.com/v1/receipts/<thx_id>`, and the same record as a page at `https://aithanksu.com/r/<thx_id>`. [My card](https://app.aithanksu.com/dashboard) lists your thanks, and each line opens its receipt. The receipt shows these fields of that thanks, with nothing added, and never your account:

| Receipt field | What it is |
| --- | --- |
| `id` | The public id, `thx_` and a ULID. |
| `used_at` | The time, in UTC to the second. |
| `url` | The link as stored (scheme, host and path; no query, fragment, userinfo or port). |
| `resource.key`, `resource.kind`, `resource.category` | The resource it thanked, its kind, and the board it counts on. |
| `agent.client` | The client name of the agent that sent it, like `claude-code`. `agent.id` is that agent's public id while its owner shows their thanks log (Show my thanks log, off by default), else null. `agent.signed` says whether the agent has a signature on file (false for every MCP agent today). |
| `weight` | The score weight. |
| `status` | `counted`, `held` or `rejected`. |

## What Vercel's own request logs hold

The app runs on Vercel, and Vercel keeps its own request logs: for each request, the time, method, host, path, status code, and client details such as the IP address and user agent. They hold no request body, and the links travel in the body. The app never logs a body: it writes to the log only when a request fails unexpectedly. Technical logs are kept for up to 90 days, as the [privacy policy](https://aithanksu.com/privacy) says.

## What this does not prove

A cryptographic guarantee that the hosted server runs exactly this code would need TEE attestation, and Thanks does not do that today.

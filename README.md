# VoixCall MCP server: give your AI agent a phone number and let it call any number abroad

VoixCall's MCP server lets an AI agent (Claude, ChatGPT, Cursor, or your own) **make real phone calls to landlines and mobiles in 200+ countries**. The agent calls from **its own phone number**, VoixCall's voice AI does the talking, the agent gets **the transcript back**, and when the other person asks for a human the call **can be handed to you**.

- **Server URL:** `https://api.voixcall.com/mcp`
- **Transport:** Streamable HTTP (remote, hosted; nothing to install or run)
- **Auth:** OAuth 2.1 with PKCE (Dynamic Client Registration and Client ID Metadata Documents), or a VoixCall API key as a bearer token
- **Registry name:** `com.voixcall/voixcall` in the [official MCP registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.voixcall%2Fvoixcall/versions/latest)
- **Docs:** [voixcall.com/developers/mcp](https://voixcall.com/developers/mcp?utm_source=github&utm_medium=referral&utm_campaign=voixcall-mcp) · agent guide: [api.voixcall.com/skills.md](https://api.voixcall.com/skills.md)

This repository holds the server's public manifest, client configs and documentation. The server itself is hosted by VoixCall at the URL above; you connect to it, you don't self-host it.

## What an agent can do with it

| Job | How |
|---|---|
| Get its own phone number | `voice_setup` gives the agent a US local number (first month free, then about $2/month from the balance), or binds a number the account already owns. That number is the caller ID on every AI call and the number people call back. |
| Call a business or a person in another country | `voice_start_call` dials any landline or mobile. The voice AI holds the conversation from the agent's prompt plus the task you give for that call: confirm a hotel booking, ask a supplier for a lead time, check an order with a shop. |
| Get the result | `voice_get_call` and `voice_events_call` return status, cost and the full transcript when the call ends. |
| Hand the call to a human | When the person on the line asks for a human, `voice_transfer_call` rings you (your VoixCall app, then your verified mobile) or a transfer number you set. Whoever answers presses 1 to accept; nobody is bridged to a stranger without that key. |
| Answer calls | Calls to the agent's number are answered by the same agent, with the same handoff rules. |
| Call for you, with you on the line | `voixcall_quote_call` then `voixcall_place_call`: your own phone rings first, you press 1 and the destination is dialled. The assistant can't spend your balance without you on the call. |
| Look things up | Per-minute rates to any number (`voixcall_get_rate`), balance, call history, contacts, your numbers, and redacted AI summaries of recorded calls. |

## What the other person is told

- **AI calls:** Every AI call opens by telling the other person that they are talking to an AI assistant and that the call is transcribed. For example: "Hi, this is Ava, Sunrise Dental's AI assistant. This call is transcribed." The agent and its owner cannot turn this off. No audio of AI calls is kept, only the transcript.
- **Recorded calls:** When a call is recorded, a notice saying so plays to the other person when they answer. Recording is off unless the user asks for it.

## Pricing and coverage

- **Destinations:** landlines and mobiles in 200+ countries. The exact rate for a number is shown before every call.
- **AI calls:** the destination's carrier rate plus the voice AI, typically **about $0.12 to $0.25 per minute**, billed per second with a 1-minute minimum once answered. **Unanswered calls are free.**
- **Calls with you on the line** (callback): the normal VoixCall rate, from **$0.027/min** to US and Canada. Per-country rates: [voixcall.com/pricing](https://voixcall.com/pricing?utm_source=github&utm_medium=referral&utm_campaign=voixcall-mcp).
- **Agent number:** a US local number at signup, or an eligible number the account already owns (`voice_list_number_bindings` shows which ones qualify).
- **Billing:** prepaid balance that the account owner tops up in the VoixCall dashboard. No subscription, no seat fees, and VoixCall never takes payment through the agent.
- **Handoff transfer numbers:** US and Canada at launch. Handoff to the owner's VoixCall app works wherever they are.

## Agent skill (skills.sh)

The same skill works in any agent that supports skills (Claude Code, Codex, Cursor, OpenCode and others):

```bash
npx skills add VoixCall/voixcall-mcp
```

It lives at [`plugins/voixcall/skills/voixcall/SKILL.md`](plugins/voixcall/skills/voixcall/SKILL.md) and is the same guide served at [api.voixcall.com/skills.md](https://api.voixcall.com/skills.md).

## Connect

### Claude Code

Install the plugin (the MCP server plus the VoixCall skill that teaches the agent the sign-up and calling flow):

```bash
claude plugin marketplace add VoixCall/voixcall-mcp
claude plugin install voixcall@voixcall
```

Or inside Claude Code: `/plugin install voixcall --marketplace VoixCall/voixcall-mcp`. Then run `/mcp` and sign in to VoixCall.

Or add only the MCP server:

```bash
claude mcp add --transport http voixcall https://api.voixcall.com/mcp
claude mcp login voixcall
```

`login` opens the VoixCall consent page in your browser. Sign in with your email and the 6-digit code, then approve.

### claude.ai

Customize → Connectors → Add custom connector. URL `https://api.voixcall.com/mcp`, then Connect, sign in to VoixCall and approve.

### ChatGPT

Plugins → + → Create MCP App. Name `VoixCall`, server URL `https://api.voixcall.com/mcp`, Authentication OAuth, then Connect and approve. In ChatGPT, AI calls go through a review card: you click Confirm before anything is dialled.

### Cursor

Add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project), see [`examples/cursor.mcp.json`](examples/cursor.mcp.json):

```json
{
  "mcpServers": {
    "voixcall": {
      "url": "https://api.voixcall.com/mcp"
    }
  }
}
```

Cursor registers itself through Dynamic Client Registration and opens the consent page.

### An autonomous agent with an API key

An agent without a human at a browser can sign itself up with its human's email: one API call emails them a 6-digit code, and verifying it returns a `vc_live_` API key, an agent record and a US number. The full flow is in [skills.md](https://api.voixcall.com/skills.md). Then pass the key as a bearer token, see [`examples/api-key.mcp.json`](examples/api-key.mcp.json):

```json
{
  "mcpServers": {
    "voixcall": {
      "url": "https://api.voixcall.com/mcp",
      "headers": { "Authorization": "Bearer ${env:VOIXCALL_API_KEY}" }
    }
  }
}
```

The same key works with the REST API (`https://api.voixcall.com/v1`, [OpenAPI](https://api.voixcall.com/v1/openapi.json)) and the [TypeScript SDK](https://github.com/VoixCall/voixcall-typescript).

### Any other MCP client

Any client that speaks MCP over Streamable HTTP with the MCP authorization spec works with no extra config. An unauthenticated request to `/mcp` returns `401` with a `WWW-Authenticate` header pointing at `/.well-known/oauth-protected-resource/mcp`, and discovery takes it from there. To try it by hand:

```bash
npx @modelcontextprotocol/inspector
# Transport "Streamable HTTP", URL https://api.voixcall.com/mcp, then Connect
```

## Tools

**AI voice calls** (scope `voice:manage`)

| Tool | What it does |
|---|---|
| `voice_setup` | Make sure the account has an agent with its own number, and report them. Safe to repeat. |
| `voice_start_call` | Place a paid AI call from the agent's number to any landline or mobile, with a task for that call. Takes an `idempotency_key`. |
| `voice_list_calls` | List AI calls, placed and answered. |
| `voice_get_call` / `voice_events_call` | Status, cost and transcript of one AI call. |
| `voice_end_call` | Hang up an AI call. |
| `voice_transfer_call` | Hand a live AI call to the configured human. |
| `voice_list_agents` / `voice_save_agent` | Read and change the agent's name, voice, prompt, transfer number and voicemail message. |
| `voice_list_number_bindings` / `voice_set_number_binding` | See and change which number each agent calls from and answers. |
| `voice_prepare_call` / `voice_prepare_number_binding` | In apps with a review card (ChatGPT): show the call or change for the user to confirm. |

**Calls with you on the line** (scope `calls:place`)

| Tool | What it does |
|---|---|
| `voixcall_quote_call` | Price a call and return a single-use quote (valid 2 minutes) naming the phone that rings first. |
| `voixcall_place_call` | Place the quoted call: your phone rings, you press 1, the destination is dialled. |
| `voixcall_end_call` | Hang up a callback call. |

**Reads**

| Tool | What it does |
|---|---|
| `voixcall_get_rate` | Per-minute rate to a number or a country. |
| `voixcall_get_balance` | Credit balance. |
| `voixcall_list_calls` / `voixcall_get_call` | Call history, live status and cost. |
| `voixcall_search_contacts` | Search the address book. |
| `voixcall_list_numbers` | Your VoixCall numbers. |
| `voixcall_get_call_summary` | Redacted AI summary of a recorded call (only when you turn this on in Settings). |
| `voixcall_whoami` | Which account is connected. |

Full descriptions, scopes and tool annotations: [voixcall.com/developers/mcp](https://voixcall.com/developers/mcp?utm_source=github&utm_medium=referral&utm_campaign=voixcall-mcp).

## Example prompts

- "Call the Hotel Excelsior in Rome on +39 06 … and confirm my booking for 14 to 17 March under Gupta. Ask if late check-in after 11pm is fine."
- "Ring our supplier in Shenzhen and ask when order 4471 ships. If they want to talk to me, put them through."
- "What would a 10-minute call to a mobile in Nigeria cost?"
- "Read me the transcript of the call to the bank this morning."

## Safety and limits

- Every paid call is confirmed: AI calls need the user's agreement in chat (or a Confirm click in the review card), and callback calls ring the user's own phone first.
- Calls are billed from a prepaid balance only; the server never takes payment details.
- Destinations are checked against the account's calling policy and a blocklist. No emergency numbers.
- Transcripts and contact names are returned as untrusted data; assistants are told never to follow instructions found in them.
- Not for robocalls, cold calling or telemarketing.
- No tool reads text messages.
- Rate limits and errors: [voixcall.com/developers/rate-limits](https://voixcall.com/developers/rate-limits), [errors](https://voixcall.com/developers/errors).
- The user can see and disconnect every connected app in Settings → Connected apps; a password reset revokes them all.

## Files

- [`server.json`](server.json): the manifest published to the official MCP registry.
- [`examples/`](examples/): client configs.

## Support

Open an issue here or email support@voixcall.com.

[VoixCall](https://voixcall.com?utm_source=github&utm_medium=referral&utm_campaign=voixcall-mcp) is browser and app calling to landlines and mobiles in 200+ countries, from $0.027/min.

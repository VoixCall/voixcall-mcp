# VoixCall plugin for Claude Code

Gives Claude its own phone number and lets it call any landline or mobile in 200+ countries. VoixCall's voice AI holds the conversation, Claude gets the transcript, and the call can be handed to you when the other person asks for a human.

The plugin contains the VoixCall MCP server (`https://api.voixcall.com/mcp`, sign-in with OAuth) and one skill that explains how to use it. A VoixCall account is required, and calls are charged to its prepaid balance.

## What the other person is told

- **AI calls:** Every AI call opens by telling the other person that they are talking to an AI assistant and that the call is transcribed. The agent and its owner cannot turn this off. No audio of AI calls is kept, only the transcript.
- **Recorded calls:** When a call is recorded, a notice saying so plays to the other person when they answer. Recording is off unless the user asks for it.

## What it does not do

- It does not read text messages or login codes.
- It does not call on its own initiative: Claude is told to confirm the destination, the task and the cost with you before a paid AI call.
- It cannot buy credit; you add that yourself at app.voixcall.com.

## Install

```bash
claude plugin marketplace add VoixCall/voixcall-mcp
claude plugin install voixcall@voixcall
```

Then run `/mcp` and sign in to VoixCall.

Privacy: https://voixcall.com/privacy · Support: https://voixcall.com/support · Full documentation: https://voixcall.com/developers/mcp

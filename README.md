# Summo plugin for AI agents

Connect an AI agent to your [Summo](https://summo.cash) wallet through Summo's MCP server at
`https://mcp.summo.cash`. The agent can read your balances, positions and activity, and file requests across
the whole account: sends, swaps, perpetual futures, prediction bets and collecting winnings, Earn deposits, and
payments to local bank QR codes. Your phone approves each request, by tap or automatically up to an agent budget
you set. The agent never holds a key.

This is an [Agent Plugins](https://agent-plugins.org) v1 package: `plugin.json`, `mcp.json` and one skill,
`skills/summo/SKILL.md`. It is configuration only, with no code to run.

## Example prompts

- "What's in my Summo wallet, and how did my positions do this week?"
- "Swap 50 USDC to ETH."
- "Open a 2x long on BTC with $20, with a stop loss 5% below."
- "Pay this QR code for 20,000 pesos."
- "Put 100 USDC into Earn."

## Install in Hermes Agent

```bash
hermes plugins install boazeb/summo-agent-plugin --no-enable
hermes plugins enable summo
```

Then get an access code in the Summo app: go to **More**, then **Connected agents**, tap **Enter sign-in
code**, then **No sign-in page? Get an access code**. Name the agent and approve with Face ID. The app shows the
code once. Put it in `~/.hermes/.env`:

```bash
SUMMO_ACCESS_CODE=your-access-code
```

Start a new Hermes session to load the server. Anyone with the code can act as that agent, so keep it private.

## Other agents

Claude, ChatGPT and Codex sign in to `https://mcp.summo.cash` with OAuth, no access code needed. The steps for
each are at [summo.cash/docs/agents](https://summo.cash/docs/agents). Any MCP client that reads Agent Plugins
packages can use `mcp.json` with `SUMMO_ACCESS_CODE` set.

## Safety

- The agent holds no key and can't move funds on its own. Every money action is a request that your phone
  approves, by tap or automatically up to the agent budget you set in the app.
- A request waits up to 12 hours for you, then expires and nothing is sent.
- Pause or disconnect an agent at any time in the app, under **More**, then **Connected agents**.
- In Hermes, the package marks the server `untrusted`, so Hermes asks before each Summo tool call (once, for the
  session, or always) and refuses them in unattended runs such as cron. To let scheduled runs use Summo, set
  `trust: full` for the `summo` server in `~/.hermes/config.yaml`; Summo's own approval on your phone still
  applies.

## Data handling

Every tool call goes to `mcp.summo.cash`. Summo keeps the requests an agent files in your account, where you see
and approve them, and records tool usage (the tool called, its outcome and the agent app's name) for reliability
and product analytics. The access code stays in your agent's environment; this package holds no credentials. See
Summo's [privacy policy](https://summo.cash/privacy).

## License

MIT, see [LICENSE](LICENSE).

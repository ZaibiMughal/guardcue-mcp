# GuardCue MCP server

GuardCue checks the website you built with Claude, Lovable, Bolt, Cursor or any other AI tool, the way a stranger would, and explains every problem in plain English with the exact fix to paste back into your AI tool.

This MCP server lets your AI tool do the whole loop for you: check the live site, read the problems worst first, apply the fix, and confirm on the live site that it worked.

- Website: [guardcue.com](https://guardcue.com)
- Server address: `https://api.guardcue.com/api/v1/mcp` (Streamable HTTP)
- Sign in: OAuth, with your GuardCue email. There is no key to copy.
- Plans: the free check on guardcue.com needs no account. Connecting an AI tool through MCP is part of the monthly plans, see [pricing](https://guardcue.com/pricing).

## Tools

| Tool | What it does |
|---|---|
| `check_site` | Checks a website you own for problems that could cost you money or let a stranger read your customers' information. Returns a handle to ask about afterwards. |
| `list_problems` | Lists what is wrong, worst first, and says plainly when something could not be checked at all. |
| `how_to_fix` | Gives the exact wording to fix one problem, written for the tool you built the app with. |
| `is_it_fixed` | After a change, checks one problem again straight away and answers in words, without using up a check. |
| `check_branch` | Checks the code on a branch before it is merged and compares it with the live site: what it fixed, what is still there, what it adds (on plans that include it). |

## Connect it

### Claude Code

```bash
claude mcp add --transport http guardcue https://api.guardcue.com/api/v1/mcp
```

Start Claude Code, type `/mcp`, choose `guardcue`, then `Authenticate`, and sign in with your GuardCue email.

### Cursor (now Grok Build)

Open Cursor Settings, then Customize, then MCPs, press New MCP Server, choose User, and replace the contents of `mcp.json` with:

```json
{"mcpServers":{"guardcue":{"url":"https://api.guardcue.com/api/v1/mcp"}}}
```

Back in Customize, press `Authenticate` next to guardcue.

### VS Code (Copilot)

Run `MCP: Add Server`, choose `HTTP`, paste `https://api.guardcue.com/api/v1/mcp`, name it `guardcue`, and choose User Configuration.

### Lovable

Open Connectors, choose Add custom, then MCP server, name it GuardCue, paste the address above, leave sign in on OAuth and press Add & authorize.

Step by step guides with screenshots for each tool: [guardcue.com/connect](https://guardcue.com/connect).

## Try it

Once connected, ask your AI tool:

- "Use GuardCue to check my site."
- "Fix the worst problem GuardCue found, then check it again."

## Safety

GuardCue only reads. It never changes your site or your code itself: your AI tool makes each change, with you watching, and GuardCue confirms the result. Checks run only on sites you have shown you own.

## Research

- [We checked 200 live Lovable apps](https://guardcue.com/research/live-lovable-apps)
- [We scanned 50 apps built with AI tools](https://guardcue.com/research/fifty-apps)

## Registry

GuardCue is listed in the official [MCP Registry](https://registry.modelcontextprotocol.io) as `com.guardcue/guardcue`. `server.json` in this repository mirrors that listing.

## License

The documentation in this repository is MIT licensed. The GuardCue service itself is not open source.

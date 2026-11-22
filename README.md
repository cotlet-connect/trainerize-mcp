# Trainerize API integration and MCP server: connect Trainerize to ChatGPT, Claude and any AI agent

Trainerize API integration and MCP server, unofficial, by Cotlet. Your AI works in your own signed-in Trainerize account: clients, programs, workouts, check-ins, nutrition, messages and payments, on the same screens your login opens. No developer and no Trainerize API key needed. Cotlet is independent and is not affiliated with Trainerize.

**Does Trainerize have an API or an MCP server?** Trainerize has an official MCP server in its paid FitMetrics add-on ($149 a month plus $0.10 per AI action and $0.01 per MCP call, per Trainerize's FAQ, checked 22 Nov 2026), which connects Claude and ChatGPT and asks before it writes. Its API and webhooks need the Studio or Enterprise plan or FitMetrics, with 180 days of history. Trainerize has an official Zapier app on any plan and no Make or n8n app. Its export covers the client contact list and PDFs of workouts or programs, not workout history or body stats.

## What personal trainers and coaches ask their AI to do in Trainerize

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Last week's lifts before you program | "Show what Sarah lifted on each exercise last week before I write next week's program." | Before each program |
| Monthly progress report | "Write each client's monthly progress report: PRs, strength gains and nutrition adherence." | Monthly |
| Check-in replies | "Draft replies to this week's check-ins. I approve each one before it is sent." | Weekly |
| Missed workouts | "List clients who missed a workout this week and draft a short message to each. Send nothing yet." | Weekly |
| Failed payments | "List clients with a failed payment this month and draft a reminder for each." | Weekly |
| Program from a spreadsheet | "Build this 12-week program in Trainerize from my spreadsheet." | When you write a program |
| Start a group | "Add these 15 clients from the CSV and assign the Fall Shred program to all of them." | When a group starts |
| Workout history out | "Export Sarah's workout history, body measurements and progress photos to a spreadsheet and a folder." | When a client asks or leaves |
| Client data in a spreadsheet | "Put this week's completed workouts and check-ins per client in a spreadsheet." | Your own endpoint, called from Google Sheets |
| New client from GoHighLevel | "Add the client who just paid as a Trainerize client with the starter program." | Your own endpoint, called from GoHighLevel or Make |
| Invoices for Xero | "Download this month's invoices and transactions for my bookkeeper." | Monthly |
| Leaving Trainerize | "Export all my programs and clients before I move to another platform." | Once |

Your AI asks you before it messages a client, assigns a program or changes anything. Payments stay in your hands: Cotlet refuses payments.

## Your own Trainerize API, built with Cotlet

Trainerize's API needs the Studio or Enterprise plan or the paid FitMetrics add-on. With Cotlet you build your own: your AI does the job once in your Cloud Browser, you save it as an endpoint, and you call it from Google Sheets, GoHighLevel, Make, n8n, Zapier, your own code.

Examples you can build in a few minutes (none of them exists until you build it):

| Endpoint you build | What it returns or does |
|---|---|
| `workouts-this-week` | completed and scheduled workouts per client, with the program |
| `client-progress` | a client's lifts, body stats and check-ins for a period |
| `missed-workouts` | clients who missed scheduled workouts in a period |
| `check-ins` | this week's check-in answers per client |
| `failed-payments` | clients with a failed or overdue payment |
| `new-clients` | clients added in a period, with their trainer |
| `add-client` | adds a client and assigns the program you name (writes only after you allow it) |

Call it with your Cotlet API key, JSON in and JSON out:

```bash
curl -X POST https://cotlet.dev/api/v1/custom/workouts-this-week \
  -H "Authorization: Bearer $COTLET_API_KEY" -H "Content-Type: application/json" -d '{}'
```

Limits: one call runs up to 90 seconds, writes wait for your consent, payments are blocked. Start here: https://cotlet.dev/app/custom-api/new?app=trainerize

## Connect in 2 minutes

Sign up at https://cotlet.dev, sign in to Trainerize once in your Cloud Browser, then add Cotlet to your AI.

### Claude

Settings → Connectors → Add custom connector, paste `https://cotlet.dev/mcp/v1` and sign in with Cotlet.dev.

### ChatGPT

Open Plugins in ChatGPT, choose Create as a plugin, paste `https://cotlet.dev/mcp/v1` and sign in with Cotlet.dev. No API key needed.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Trainerize tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"trainerize":{"command":"uvx","args":["trainerize-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t trainerize-mcp .
docker run -i --rm -e COTLET_API_KEY trainerize-mcp
```

Tools: `trainerize_guide`, `trainerize_status`, `trainerize_open`, `trainerize_read`, `trainerize_click`, `trainerize_type`, `trainerize_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install trainerize-mcp        # or run it once: uvx trainerize-mcp connect
trainerize-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 trainerize_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 trainerize_agent.py status    # is Trainerize ready in your Cotlet.dev account
python3 trainerize_agent.py guide     # Trainerize screens and sign-in link
python3 trainerize_agent.py read      # open Trainerize, read the page, close the browser
python3 trainerize_agent.py tools     # list Cotlet.dev tools
python3 trainerize_agent.py serve     # start the stdio MCP server (same as no argument)
```

## Questions from Trainerize trainers
**Does Trainerize have an API?**

Yes, on the Studio and Enterprise plans or with the paid FitMetrics add-on, with 180 days of history and a token from support. With Cotlet you build your own endpoints on any plan, in your signed-in account.

**Does Trainerize have an official MCP server for Claude or ChatGPT?**

Yes, in the paid FitMetrics add-on ($149 a month plus usage, per Trainerize's FAQ, checked 22 Nov 2026). Cotlet is an unofficial alternative that works on any Trainerize plan, in the ChatGPT and Claude apps and in any MCP client, and asks before it changes anything.

**Can I automate Trainerize with Make or n8n?**

Trainerize has an official Zapier app and no Make or n8n app. With Cotlet you build your own endpoints and call them from Make, n8n or GoHighLevel.

**How do I connect Trainerize to GoHighLevel?**

Use Trainerize's Zapier app for new clients, or build your own endpoints with Cotlet, for example `add-client` and `check-ins`, and call them from GoHighLevel workflows.

**Can Claude see what my client lifted last week before I write the program?**

Yes. Your AI reads the client's workout history in your account and shows each lift next to the program you are writing.

**Can ChatGPT write monthly progress reports from Trainerize data?**

Yes. It reads each client's lifts, body stats and nutrition logs and drafts the report for you to check.

**Can AI draft my weekly check-in replies?**

Yes. It drafts a reply to each check-in and sends it only after your OK.

**How do I export workout history, body measurements and progress photos?**

Trainerize's export covers the client list and PDFs, not workout history or body stats. Your AI reads them from the screens your login opens and saves them to a spreadsheet and a folder.

**How do I import a program from a spreadsheet?**

Your AI builds the program in the workout builder from your spreadsheet, exercise by exercise, and shows you before saving.

**How do I get Trainerize client data into Google Sheets every week?**

Build a `workouts-this-week` or `check-ins` endpoint with Cotlet and call it from Google Sheets on a schedule.

## Find it on

- [Trainerize API with Cotlet](https://cotlet.dev/integrations/api/trainerize?utm_source=github&utm_medium=readme&utm_campaign=trainerize&utm_content=find)
- [Does Trainerize have an API or MCP server?](https://cotlet.dev/api-mcp-status/trainerize?utm_source=github&utm_medium=readme&utm_campaign=trainerize&utm_content=find)
- [PyPI package trainerize-mcp](https://pypi.org/project/trainerize-mcp/)

## More fitness apps on Cotlet

- [TrueCoach MCP](https://github.com/cotlet-connect/truecoach-mcp)
- [Everfit MCP](https://github.com/cotlet-connect/everfit-mcp)
- [TrainHeroic MCP](https://github.com/cotlet-connect/trainheroic-mcp)
- [PushPress MCP](https://github.com/cotlet-connect/pushpress-mcp)
- [Exercise.com MCP](https://github.com/cotlet-connect/exercise-com-mcp)
- [ClubReady MCP](https://github.com/cotlet-connect/clubready-mcp)

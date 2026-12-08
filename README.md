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

Or with Docker:

```bash
docker build -t trainerize-mcp .
docker run -i --rm -e COTLET_API_KEY trainerize-mcp
```

Tools: `trainerize_guide`, `trainerize_status`, `trainerize_open`, `trainerize_read`, `trainerize_click`, `trainerize_type`, `trainerize_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install.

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

## What you can ask your AI to do in Trainerize

These are real jobs Trainerize users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Trainerize account.

### Clients and onboarding

#### How do I connect Trainerize to GoHighLevel so a new client, their payment and their onboarding forms flow without typing anything twice?

Yes. Trainerize has a Zapier app but no native GoHighLevel link. With Cotlet, an automation checks GoHighLevel for new paid contacts every 15 minutes in the cloud, adds each as a Trainerize client and copies their form answers into the notes. Nothing is added until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Take the new GoHighLevel contact Sam Reyes, add them as a client in Trainerize and copy their onboarding answers into the client notes. Show me first."

As an API endpoint: Yes. Save the client creation as an endpoint in Cotlet and call it from n8n, Make or Zapier when GoHighLevel gets a new paid contact.

#### How do I make Zapier create a Trainerize client the moment someone pays in Stripe, including a 30 day free trial?

Yes. Trainerize has its own Stripe payments add-on and a Zapier app. With Cotlet, your agent adds the paid Stripe customer as a client in your signed-in Trainerize and assigns the program. Zapier or Make can call it for each payment. Nothing changes until you say yes.

Ask your agent: "Read this week's new Stripe customers, add each as a Trainerize client and assign my starter program. Show me the list before adding."

As an API endpoint: Yes. Save the client creation as an endpoint in Cotlet and call it from Zapier, Make or n8n whenever Stripe reports a payment.

#### How do I bulk import clients from a CSV and assign the same program to all of them at once in Trainerize?

Yes. Trainerize imports clients from a CSV file and can bulk assign actions. With Cotlet, your agent cleans your file, imports the clients in your signed-in account and assigns the same program to each. Nothing changes until you say yes.

Ask your agent: "Import this client CSV into Trainerize and assign the 8 week starter program to every new client. Show me the cleaned list first."

#### How do I connect Typeform or DocuSign to Trainerize so waivers and check-in forms go out and come back by themselves?

Yes. Trainerize has waivers, PAR-Q and e-consultation forms. With Cotlet, an automation checks daily in the cloud which new clients have no signed waiver or form, sends it and copies the answers into the client notes. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "List Trainerize clients added this month with no signed waiver or PAR-Q and draft the message that sends each one the form."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier.

### Programs and workouts

#### Can Claude look at what my client lifted last Monday before I write next week's program in Trainerize?

Yes. With Cotlet, Claude opens the client's logged workouts in your signed-in Trainerize, reads sets, reps and weights for last week and tells you what went up, what stalled and what was skipped, before you write the next one.

Ask your agent: "Read Sam Reyes's logged workouts from last week in Trainerize and tell me which lifts progressed, stalled or were skipped."

As an API endpoint: Yes. Save the weekly read as an endpoint in Cotlet and call it every Sunday from n8n, Make or Zapier to email you a summary.

#### Can AI build a whole 12 week program in Trainerize, not just one workout at a time?

Yes. Trainerize has an AI Workout Builder for one workout from written instructions. With Cotlet, your agent plans the 12 weeks and builds each workout in the program, signed in in your Trainerize account. Nothing is changed until you say yes. After that it builds the whole program itself.

Ask your agent: "Build a 12 week, 4 day strength program in Trainerize for a beginner with a gym, one workout per day. Show me the plan before building."

#### How do I import a program I wrote in a spreadsheet into Trainerize instead of clicking every exercise?

Yes. Trainerize has Master Programs and a progression spreadsheet editor. With Cotlet, your agent reads your spreadsheet and builds the same workouts in a Master Program in your signed-in account, exercise by exercise. Nothing changes until you say yes.

Ask your agent: "Read my Google Sheet with the 8 week program and build the same workouts in a Trainerize Master Program. Show me the exercise match first."

#### Can AI set macros and write a meal plan for a client in Trainerize from their goals?

Yes. Trainerize has a Smart Meal Planner and a Flexible Meal Planner on its own. With Cotlet, your agent reads the client's goals and profile in your signed-in account, proposes macros and builds the meal plan for you to check. Nothing changes until you say yes.

Ask your agent: "Read Sam Reyes's goals and profile in Trainerize, propose daily macros and draft a one week meal plan. Show me before saving."

### Check-ins and messages

#### Can an AI draft my weekly check-in replies to Trainerize clients so I only approve them?

Yes. With Cotlet, your agent reads each client's check-in, workouts and nutrition in your signed-in Trainerize and drafts a short reply in your voice. Nothing is sent until you say yes.

Ask your agent: "Read this week's Trainerize check-ins and draft a short reply to each client in my tone. Do not send anything."

As an API endpoint: Yes. Save the draft step as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier.

#### Can an AI agent message every Trainerize client who missed a workout this week?

Yes. Trainerize tracks compliance and has automated messages. With Cotlet, your agent lists the clients with a missed workout this week in your signed-in account and drafts a personal message for each. Nothing is sent until you say yes.

Ask your agent: "List Trainerize clients who missed a scheduled workout this week and draft a short, kind message to each. Do not send yet."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier.

#### Can Claude or ChatGPT reply to client comments on workouts and nutrition logs in Trainerize?

Yes. With Cotlet, Claude or ChatGPT reads new comments on workouts and nutrition logs in your signed-in Trainerize and drafts a reply for each. Nothing is sent until you say yes.

Ask your agent: "Read the new client comments on workouts and food logs in Trainerize and draft a short reply to each. Do not send them."

#### How do I schedule one auto-message to all clients at once instead of editing every client's calendar in Trainerize?

Yes. Trainerize has business-level automated messages and program auto-messages. With Cotlet, your agent adds the same message on the same day to each client's calendar in your signed-in account when the built-in options do not fit. Nothing changes until you say yes.

Ask your agent: "Schedule this message to every active Trainerize client for next Monday at 8 am. Show me the client list before scheduling."

#### How do I send a recurring weekly check-in form to every client automatically and get notified when it is filled in Trainerize?

Yes. Trainerize can send check-in forms and e-consultation forms. With Cotlet, an automation checks weekly in the cloud who has not filled in the form, sends them a reminder and lists the new answers for you. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "List Trainerize clients who have not filled in this week's check-in form and draft a short reminder for each."

As an API endpoint: Yes. Turn the form check into an endpoint in Cotlet and call it each Thursday from n8n, Make or Zapier.

### Reports and data

#### Can ChatGPT write each client's monthly progress report (PRs, strength gains, nutrition) from their Trainerize data?

Yes. Trainerize has a Client Insights Dashboard. With Cotlet, ChatGPT reads each client's workouts, measurements and nutrition in your signed-in account and writes a short monthly report, with the data your login shows.

Ask your agent: "Write a one page monthly progress report for Sam Reyes from Trainerize: PRs, strength gains, body measurements and nutrition compliance."

As an API endpoint: Yes. Save the report as an endpoint in Cotlet and call it on the first of each month from n8n, Make or Zapier.

#### How do I get my Trainerize client data into Google Sheets automatically every week?

Yes. Trainerize's Zapier app has triggers such as New Client and Habit Completed. With Cotlet, your agent reads each client's workouts and check-ins in your signed-in account and adds rows to Google Sheets, signed in in the same Cloud Browser. Nothing is added until you say yes.

Ask your agent: "Read this week's workout compliance for every Trainerize client and add a row per client to my Google Sheet."

As an API endpoint: Yes. Save the weekly read as an endpoint in Cotlet and call it every Sunday from n8n, Make or Zapier.

#### How do I export all my clients' workout history, body measurements and progress photos from Trainerize?

Yes. Trainerize itself exports the client list as CSV and workouts as PDF, and says workout history and measurements cannot be exported. With Cotlet, your agent reads them client by client from your signed-in account into a spreadsheet, with links to progress photos.

Ask your agent: "Read every Trainerize client's workout history and body measurements and give me one spreadsheet, plus a list of links to their progress photos."

As an API endpoint: Yes. Save the export as an endpoint in Cotlet and call it every month from n8n, Make or Zapier to keep a backup.

#### How can a client take their own data with them when they leave their coach on Trainerize?

Partly. Trainerize says client-specific data such as workout history and body measurements cannot be exported. With Cotlet, a coach's agent reads one client's history from your signed-in account and gives it to them as a spreadsheet or PDF, with the data your login shows.

Ask your agent: "Collect Sam Reyes's workout history, body measurements and weights from Trainerize into one spreadsheet I can give to them."

#### How do I move my programs and clients from Trainerize to another platform without rebuilding everything?

Partly. Trainerize exports the client list as CSV and programs as PDF only. With Cotlet, your agent reads your Master Programs exercise by exercise into a spreadsheet and, if you want, builds them in the other platform, signed in in the same Cloud Browser. Nothing changes until you say yes.

Ask your agent: "Read my Trainerize Master Programs, list every workout and exercise with sets and reps in one spreadsheet and show me the first program."

### Payments and integrations

#### Can AI tell me which Trainerize clients had a failed payment and send them a reminder?

Yes. Trainerize has an Invoices section per client and a failed payment help article. With Cotlet, your agent lists clients with a failed payment in your signed-in account and drafts a reminder for each. Nothing is sent until you say yes.

Ask your agent: "List Trainerize clients with a failed payment this month and draft a short, polite reminder message for each. Do not send."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier.

#### How do I send my Trainerize invoices to Xero or QuickBooks without downloading PDFs one by one?

Yes. With Cotlet, your agent reads invoices in your signed-in Trainerize and enters them in Xero or QuickBooks, signed in in the same Cloud Browser, with the amount, client and date. Nothing is added until you say yes.

Ask your agent: "Read last month's Trainerize invoices and list each with client, date and amount. Then enter them in Xero after I approve the list."

As an API endpoint: Yes. Save the invoice read as an endpoint in Cotlet and call it monthly from n8n, Make or Zapier.

#### Why is MyFitnessPal not syncing with Trainerize, and how do I connect Garmin, Samsung Health or Whoop?

Partly. Trainerize connects MyFitnessPal, Garmin and Google Health Connect itself and lists current sync problems on a Known Issues page. With Cotlet, your agent checks the client's Connect tab and the Known Issues page and tells you what is off. Clients still connect their own accounts.

Ask your agent: "Check Sam Reyes's integration status in Trainerize and the Known Issues page and tell me why MyFitnessPal data is not showing."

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

## More fitness apps on Cotlet

- [TrueCoach MCP](https://github.com/cotlet-connect/truecoach-mcp)
- [Everfit MCP](https://github.com/cotlet-connect/everfit-mcp)
- [TrainHeroic MCP](https://github.com/cotlet-connect/trainheroic-mcp)
- [PushPress MCP](https://github.com/cotlet-connect/pushpress-mcp)
- [Exercise.com MCP](https://github.com/cotlet-connect/exercise-com-mcp)
- [ClubReady MCP](https://github.com/cotlet-connect/clubready-mcp)

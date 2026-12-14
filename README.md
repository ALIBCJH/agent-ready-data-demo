# Manufacturer data, sold per record to AI agents

A two-minute demo of an agent-facing layer for a manufacturer data API:
a pay-per-record API, an MCP server on top of it, and the data owner's revenue view.

[![Watch the demo video (1 min 22 s, no sound, captions on screen)](poster.png)](https://cdn.jsdelivr.net/gh/ALIBCJH/agent-ready-data-demo@main/demo.webm)

**[▶ Watch the video](https://cdn.jsdelivr.net/gh/ALIBCJH/agent-ready-data-demo@main/demo.webm)** (1 min 22 s, no sound, captions on screen)

> **Sample data.** All 500 companies and contacts in the demo are invented, and the
> traffic and revenue figures on the dashboard are simulated. It is an independent
> demo and is not affiliated with any data provider.

## What the video shows

1. **An agent buys records.** A real Claude session finds CNC shops in Ohio through an MCP server: 7 calls, 24 credits, $0.24.
2. **The owner gets paid.** Each call appears on the data owner's dashboard with what it earned, per customer and per day.
3. **Plans run out.** When a plan's credits are used up, the API answers with an upgrade message the agent passes on.

## How it is built

- **A thin layer.** The MCP server only calls the REST API and holds no data access of its own.
- **One key per agent.** Each caller passes its own API key through, so existing authentication, rate limits and licence terms stay the single point of control.
- **Priced by record type.** Looking up filters is free, a search costs 1 credit per listing, and a full record with named contacts costs 5. Listings carry no contacts.
- **Costs in the tool descriptions.** The model can see what each call costs and budgets its own spending.
- **Two transports.** stdio for desktop assistants and streamable HTTP for hosted use.

Built by Simon Juma. This repository holds only the video and its page; the demo's
source code is available on request.

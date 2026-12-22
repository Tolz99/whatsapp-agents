# WhatsApp agents for small businesses

> Closed source. This repo describes agents I built and run in production. No code lives here.

Small businesses already run on WhatsApp. So instead of another dashboard, these agents live where the team already talks. Each one is a Claude agent with one narrow job.

## The operations agent

A WhatsApp member of the team that answers questions about the business from real data.

- Ask "how did we do yesterday?" and it pulls the numbers from Otto, works them in Python and answers with the figures it used
- Send it a Word document with an instruction ("add the technical steps to section 3") and it sends back an edited draft, and it can answer reviewer comments inside the file as Word comments
- Understands voice notes
- Read-only by default; anything that changes something waits for an explicit yes, and a spoken yes never counts

## The ordering bot

Customers browse the menu in a WhatsApp chat, check their delivery area and get a payment link. The shop gets the paid order.

## The ads agent

Runs Meta ads by chat. It proposes the audience, budget, creative and dates; nothing goes live until the owner replies YES.

## Design rules I keep

1. One agent, one job
2. Read-only unless a human says yes, every time
3. Show the numbers behind every answer
4. Keep a record of what each agent did, so mistakes can be traced

## Stack

Claude Agent SDK · TypeScript · Baileys (WhatsApp Web) · Meta ads · Fly.io

<!-- Add a short screen recording of each agent in a chat, with phone numbers and names blurred -->

---
Built by [Talal](https://github.com/Tolz99). I build agents like these for other businesses: [ottofnb.com](https://ottofnb.com)

# Vincent Salter

AI and product engineer. Computer Science graduate (BSc, University of Hertfordshire) who builds LLM features for
startup products and takes them all the way to production. Looking for an AI engineer or product engineer role at
a London startup.

## What I'm building

### Booking assistant on a self-hosted open-weight model
**[Live demo: pivix.app](https://pivix.app) · [Code](https://github.com/Vincent-Salter/booking-assistant)**

A chat assistant that takes bookings for a made-up skin clinic. It runs on **Qwen3-4B**, served by llama.cpp from my
own 4-vCPU server, so no conversation is sent to an outside AI provider. The model proposes and the code decides:
every tool call is checked against the live diary, details the client never gave are refused, and a person confirms
before anything is booked.
- A 30-case evaluation suite reports pass rates with confidence intervals.
- LoRA fine-tuning is in progress.

### Dekl: an AI document SaaS
**[dekl.uk](https://dekl.uk)**

I founded, designed and built Dekl alone, and it is live. It writes business documents (quotes, proposals, invoices,
contracts) from a plain-English description or the customer's own Word template, and delivers them as Word or PDF.
- **The AI only writes the wording.** The Claude API drafts it through structured JSON outputs; prices are worked
  out in tested code.
- **AI assistants can use it.** An MCP server with OAuth 2.1 sign-in lets assistants such as Claude work in a
  user's account.
- **The usual SaaS parts:** credits and subscriptions through Stripe, and multi-tenant data isolation.
- **The stack:** Python, FastAPI and PostgreSQL, with 800+ automated tests.

The code is private because Dekl is a live product with customer accounts. I'm happy to walk through it in an
interview.

## Tools I use

Python · TypeScript · FastAPI · PostgreSQL · Node.js · Claude API · MCP · Qwen3 · MLX · llama.cpp · LoRA · Docker ·
Caddy · systemd

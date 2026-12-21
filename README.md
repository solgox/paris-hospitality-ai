# Paris + Mike: hospitality software with a 24/7 AI receptionist

> Bookings, folio, invoicing and GDPR for hospitality venues (restaurants, bars, small hotels), plus **Mike**, an assistant that answers guests at any hour in Dutch, English and Spanish.

*Showcase repo: no product source code here. The code is private.*

## The problem
Small hospitality businesses lose bookings when nobody answers (nights, peak hours), and run on tools built for either giants or spreadsheets. Staff end up retyping the same answers and reconciling bookings across channels by hand.

## What it does
- **Mike, the AI receptionist**: answers questions, takes and cancels bookings inside the chat; reception can join the thread. Languages: NL / EN / ES, configurable per business. Channels in the code: web widget, WhatsApp, Instagram, Messenger, webhook.
- **Reservations**: public booking engine, cancel and reschedule.
- **Folio and fiscal invoicing**: invoice series, VAT, tourist tax, credit notes.
- **OTA / iCal sync** to avoid double bookings.
- **Staff roles and permissions**, and **GDPR** controls (export/erase restricted to the owner).
- **Safe by construction**: one isolated instance (container + own database) per business; demos have outbound messaging switched off; Mike says "I don't know" instead of inventing prices or hours.

## Architecture (high level)
```mermaid
flowchart LR
  G[Guest<br/>web · WhatsApp · Instagram] --> M[Mike assistant]
  M --> B[Booking & folio engine]
  S[Reception staff] --> B
  OTA[OTA / iCal feeds] <--> B
  B --> DB[(Dedicated database<br/>per business)]
  subgraph I[One isolated instance per business]
    M
    B
    DB
  end
  CP[Jarvis control plane] -->|immutable image deploys · health checks| I
```

## Demo
Recorded on a **demo instance with fictional data** ("Trattoria del Sole"): the booking page and Mike's chat widget.
Mike's replies are deliberately *not* recorded: they call a paid language model and we don't burn budget for a GIF. A live walkthrough is available on request.

![Demo instance tour](media/demo-instance-tour.gif)

## Stack
Node.js · PostgreSQL · Docker (immutable images per release) · LLM gateway with budgets · Stripe/Mollie payment adapters.

## Evidence (measured 2026-12-21)
| Fact | Value | Source |
|---|---|---|
| Commits | **947** (2026-06-22 → 2026-12-18) | `git rev-list --count HEAD` |
| Test files | **648** `*.test.js` | `find test -name '*.test.js'` |
| Test cases | **~4,400** (approximate grep of `test(`/`it(`) | grep over `test/` |
| Mike languages | `nl`, `en`, `es` | `src/bot-langs.js` |
| Tenant classes | full PMS and `booking_only` (the latter intentionally exposes no staff/folio API) | gate tests in `test/` |

## Honest status
**Pilot / demo stage. No verified paying customers.** The running instances are demos with fictional data. We name no customers.

## Want this for your restaurant, bar or small hotel?
**info@solgox.com** · [solgox.com](https://solgox.com) · [All projects](https://github.com/solgox)

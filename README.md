# Rate Con Parser: Gmail → Claude → Google Sheets → Telegram

An n8n workflow for trucking companies. It reads broker rate confirmation PDFs from Gmail, extracts the load data with Claude, validates it in code, logs every load to Google Sheets and sends the dispatcher a Telegram summary. Problem loads (missing appointment, revised rate con, missing weight) are flagged for review.

![Workflow](screenshots/workflow.png)

## The problem

Dispatchers receive rate confirmations from many brokers, each with its own layout. Every one has to be read and typed into the TMS or a spreadsheet by hand: broker, load number, stops, appointments, equipment, weight, rate. It's slow, and easy to miss things like a changed delivery date on a revised rate con or a "TBD" appointment.

## What it does

1. **Schedule Trigger** runs every minute.
2. **Get New Rate Con Emails** finds emails with `rate confirmation` in the subject, a PDF attachment, and no `rate-con-processed` label.
3. **Extract from File** turns the PDF into text.
4. **Extract Rate Con Data** (Claude Haiku) returns structured JSON: broker, load #, revision flag, equipment, temperature, commodity, weight, total rate with breakdown, every stop with address, date, time and reference, and a list of warnings.
5. **Validate Rate Con Data** (code) parses the JSON safely, fills missing fields with `null`, converts `"$2,450.00"` to `2450`, adds its own checks (missing rate, no pickup, no delivery) and builds the Telegram message.
6. **Flag Duplicate Loads** + **Is Duplicate?** detect repeats of the same load in one batch (e.g. an original email and a forward).
7. **Log Rate Con to Google Sheets** writes one row per load (append or update by Load #).
8. **Notify Dispatcher on Telegram** sends ✅ *Rate con logged* or ⚠️ *Rate con needs review* with a list of what to check.
9. **Mark Email as Processed** adds the `rate-con-processed` label to every email, including duplicates.

![Google Sheets log](screenshots/sheet.png)

![Telegram alerts](screenshots/telegram.png)

## Test results

Tested on 5 rate confirmations from fictional brokers with different layouts (in `test-data/`, with an answer key in `expected_results.md`). All 5 were extracted correctly:

| Rate con | Challenge | Result |
|---|---|---|
| Lakeshore, LFB-784512 | Clean standard layout | ✅ OK, no warnings |
| Prairie Line, 33019-B | Two pickups, reefer temp, rate split into line haul + fuel + extra stop | $3,360 total, both pickups, 34°F flagged |
| Bluestem, BTS-20461 | Delivery appointment TBD, PO pending, tarps | ⚠️ flagged, nothing invented |
| Redwood, RCL 55-0193 | Plain text instead of tables, "$2,450.00 all-in", approximate weight | Parsed, approximate weight flagged |
| Granite Peak, GPF-11872 | **Revised** rate con: delivery moved, layover added, weight blank | Revised = Yes, new date 01/06, $1,850, missing weight flagged |

## Design decisions and problems solved

| Problem | Solution |
|---|---|
| The Gmail Trigger skipped emails that arrived close together and ignored emails received before activation | Replaced with **Schedule Trigger + Gmail "Get Many"** and a `-label:rate-con-processed` search filter. Every unprocessed email is picked up, including a backlog |
| The same email must never be processed twice | The "processed" label is added **at the end**. If any step fails, the email stays unlabeled and is retried on the next run, so nothing is lost |
| Duplicates in one batch (original + forward) created duplicate rows and alerts | Duplicates are **flagged, not removed**: they skip Sheets and Telegram but still get the "processed" label. Across runs, Sheets uses **append or update by Load #** |
| A hand-written JSON Schema confused the model (it echoed the schema instead of filling it) | The model returns plain JSON from an example in the prompt; a **Code node validates and normalizes it**. Invalid output never crashes the workflow: it is logged as `❌ Parse error` |
| The same clean rate con was sometimes flagged, sometimes not | **Temperature 0** and explicit rules for when to warn |
| Warnings were noisy (detention, invoicing, standard terms) | Prompt rule: warn only about things the dispatcher must act on |
| Telegram HTML breaks on `&` or `<` in addresses | All text is escaped in code before sending |

## Tech stack

- **n8n** (self-hosted): Schedule Trigger, Gmail, Extract from File, Basic LLM Chain, Code (JavaScript), If, Google Sheets, Telegram
- **Anthropic Claude Haiku 5.5** via API, temperature 0
- **Gmail API**, **Google Sheets API** (OAuth2), **Telegram Bot API**

## Cost

One rate confirmation is roughly 2,600 input tokens plus a short JSON answer. With Claude Haiku 5.5 that is well under $0.001 per rate con, about $1 per 1,000.

## How to use

1. Import `workflow.json` into n8n (Workflows → Import from File).
2. Add credentials: Anthropic API, Gmail OAuth2, Google Sheets OAuth2, Telegram bot token.
3. In Gmail, create the label `rate-con-processed` and select it in **Mark Email as Processed**.
4. Create a Google Sheet with the columns:
   `Received, Broker, Load #, Revised, Pickups, Deliveries, Equipment, Weight (lbs), Rate (USD), Rate Breakdown, Warnings, Status`
   and select it in **Log Rate Con to Google Sheets**.
5. In **Notify Dispatcher on Telegram**, replace `YOUR_CHAT_ID` with your chat ID.
6. To test, email yourself the PDFs from `test-data/` with `Rate Confirmation` in the subject, then run the workflow.

## Known limitations

- **One attachment per email** (`attachment_0`). A second rate con in the same email is ignored.
- **Text-based PDFs only.** Scanned rate cons would need OCR or a vision model.
- **Google OAuth in Testing mode** expires every 7 days. For production, use the client's own Google Workspace (internal app) or n8n Cloud.

## Possible next steps

- Handle multiple attachments per email
- Read scanned PDFs with Claude's vision
- Push confirmed loads straight into a TMS via its API
- Telegram "Approve / Reject" buttons before a load is created

## Author

Oleksandr Redchuk: AI automation with n8n and Claude, with hands-on experience as a Driver Manager in US trucking. https://www.upwork.com/freelancers/~01632824e93ad1f093

*All companies, people and numbers in this project are fictitious.*

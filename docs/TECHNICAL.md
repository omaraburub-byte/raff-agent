# Raff (رفّ): technical description

Track 04 · Small & Medium Businesses · Phase 2 prototype

## 1. Architecture

One n8n workflow (self-hosted n8n 2.14, on an always-on server), reached through a Telegram bot or a web app served by the same n8n. It routes each message:

| Input | Path |
| --- | --- |
| **Web app** `/webhook/raff-app` | The same owner and customer flows in any browser, with no Telegram needed (Telegram is restricted on some networks in Jordan). The page calls n8n webhooks that run copies of the same agent, tools, approval step and sheet writes. |
| **Photo link** (owner, fallback) | When photo uploads are slow or throttled, the owner sends a link to the image as text. The server downloads it and the **same** owner agent, tools and approval run. Added after Telegram media uploads were throttled on our network during testing. |
| **Photo** (owner) | **Owner agent**: n8n AI Agent node with Gemini 3.5 Flash-Lite, which sees the photo. It plans its own steps and calls tools → returns a structured proposal → **owner approval** (Telegram buttons; the run pauses) → on approval, writes the stock row and an activity-log row → confirms. |
| **Text** (customer) | **Customer agent**: Gemini + stock tool → reply dated by the last shelf scan → if the customer asks to reserve, **owner approval** → customer told the decision. |
| Web page `/webhook/raff-catalogue` | Read-only **catalogue page** built live from the stock sheet: search, copies, price and last scan date. |
| `/start`, other input | Help text, or a polite "send a photo or a text". Nothing crashes. |

The agent's steps are not hard-coded. For each book it chooses: read the ISBN from the barcode, or read the cover and spine; which source to query; whether a result really matches the photo (title, author, series volume); whether to retry with the other source; and whether the book is new, a +1 copy, or must be flagged. Each run writes the tools it actually called and its path to the `agent_log` sheet, so different books visibly take different paths.

## 2. Tools (all real calls)

| Tool | Role | Returns |
| --- | --- | --- |
| `openlibrary_search` (HTTP) | Look up by ISBN or by title + author | Title, authors, ISBNs, publisher, year |
| `googlebooks_search` (HTTP, API key in an n8n credential) | Second source; better for Arabic titles | Volumes with title, authors, publisher, date, identifiers |
| `stock_lookup` (Google Sheets) | Read the current stock | All stock rows |
| Google Sheets write | The real action: the stock row and the agent log | Saved row, visible in the shared sheet |
| Telegram | Input channel, replies, and the approval step | Messages; the owner's decision |

## 3. Language model and why

**Gemini 3.5 Flash-Lite**, through n8n's Google Gemini Chat Model node.
- **One model for vision and tool calling.** It reads covers, spines and printed ISBN digits, then calls the tools in the same run.
- **Good with Arabic text**, which the shop's books need.
- **Reliability:** in our tests the larger Flash model often returned "service unavailable" (HTTP 503) on image requests at busy hours, while Flash-Lite answered consistently. A judge must be able to run the agent at any time.
- **Low cost and latency** suit a small shop: about 10–30 s per book.
- **A native n8n node**, so the team builds and maintains it without custom code.

Temperature is 0.1–0.2 and the output follows a fixed JSON schema, so the approval message and the sheet columns stay stable from run to run.

## 4. Human approval point

Nothing is written to the stock until the owner presses **✅ Approve** on the proposal. The proposal shows the record, the price, the source, the confidence and the agent's path. The workflow uses n8n's *send and wait* operation: the execution pauses, and only the owner's button resumes it. **❌ Reject** logs the run and saves nothing. Customer reservations wait for the owner in the same way. In demo mode the person who sends the photo acts as the owner, so a judge can complete the whole case alone.

## 5. What was built, and what was not

**Built:**
- Photo → identify → verify → stock check → approval → saved row → log
- Customer questions answered from stock and dated by the last scan
- Reservation approval
- Handling of photos that aren't books, unsupported messages, and tool or model failures (a reply, nothing saved)

**Not built (honestly):**
- **Cover-to-cover image comparison.** Verification compares the text read from the photo (title, author, volume) with the source's record, not the two cover images.
- **A separate barcode decoder (ZXing).** Gemini reads the ISBN digits printed under the barcode instead.
- **Whole-shelf photos.** One book per photo for now.
- **Periodic shelf re-scan and the ESP32-CAM.** These were stretch goals in the proposal.
- **Stock updates from sales and invoices**, and **wanted-list alerts.** Wanted requests are only logged.
- **Editing in the approval step.** It's approve or reject only.
- **Memory between customer messages.** Each message is answered on its own.
- **Postgres from the proposal.** It's replaced by Google Sheets so judges can see each saved row without a login.

**Early finding:** we tested 5 well-known Arabic titles on Open Library. 1 was correct, 2 returned the wrong author or the wrong book, and 2 were missing. This is why the agent must verify each result and fall back to Google Books, or to a flagged record with empty fields.

## 6. Monthly running cost (approximate, per shop)

| Item | Cost |
| --- | --- |
| Gemini 3.5 Flash-Lite | A fraction of a US cent per book identified; a first catalogue of 1,000 books costs a few dollars (check current Gemini pricing) |
| n8n | Self-hosted on a small always-on server, about US$5–10 a month (n8n Cloud Starter would be about €24 a month) |
| Telegram, Google Sheets, Open Library | Free |
| Google Books | Free within the daily quota |
| **Total** | **Under about US$15 a month per shop** |

# Raff (رفّ): the stock memory of an independent bookshop

Track 04 · Small & Medium Businesses · RoboCraft 2.0.0, Phase 2 prototype

Raff is an AI agent on Telegram. The shop owner sends a photo of a book; the agent decides how to identify it (barcode/ISBN or cover/spine), looks it up in **real** book databases, checks that the result matches the photo, compares it with the shop's stock, and **stops for the owner's approval** before anything is saved. Customers ask the same bot «عندك …؟» and get answers from the approved stock, dated by the last shelf scan.

- **Web app (works in any browser, no Telegram needed):** https://n8n.metaservagentx.cloud/webhook/raff-app
- **Telegram bot:** https://t.me/raff_bookshop_demo_bot
- **Stock sheet (read-only, see each saved record appear):** https://docs.google.com/spreadsheets/d/1mTZ4IDOyk1fOxAC5rKa3_3szctfM-BUT4C6bru1ferQ/edit?usp=sharing
- **Live catalogue page (see the stock update after each approval):** https://n8n.metaservagentx.cloud/webhook/raff-catalogue
- **Demo video (real screen recording):** https://drive.google.com/file/d/1xF7lhZfj3V_Re45-M_RSSijwMS8g60fU/view?usp=sharing
- **Workflow file:** [`workflow/raff-agent.n8n.json`](workflow/raff-agent.n8n.json)

---

## Fastest way to try it (web app, any browser, about 2 minutes)

1. Open https://n8n.metaservagentx.cloud/webhook/raff-app
2. **Owner:** click **Real barcode** (or upload any book photo), then **Identify with the agent**. After 10–40 s you get the proposal, the agent's path and the tools it actually called.
3. Click **✅ Approve**: the record is saved. Open the catalogue link to see it.
4. **Customer:** type `عندك رجال في الشمس؟ بدي احجز نسخة`. The answer comes from stock, dated by the last shelf scan, and the reservation waits for **Confirm reservation**.

The web app and the Telegram bot run the **same** agent, tools, approval step and stock sheet. We added the web app because Telegram is restricted on some networks in Jordan.

## Try this first (Telegram, about 2 minutes)

1. Open the bot and send `/start`.
2. Send a **photo of any real book's cover or barcode**. Ready examples are in [`test-inputs/`](test-inputs/).
3. Wait about 10–30 s. The bot sends **OWNER APPROVAL NEEDED** with the proposed record, the tools it called and the path it took.
4. Press **✅ Approve**. n8n opens a small confirmation page ("Got it, thanks"); close it. The bot replies `Saved ✓ B-00xx`.
5. Open the stock sheet: the new row (or the +1 copy) is there, with today's date in `last_seen`. The `agent_log` tab shows the path the agent took.
   Or open the **catalogue page**: refresh it and the book shows the new copy count and today's scan date.
6. Now act as a customer: send the text `عندك رجال في الشمس؟`. The bot answers from stock: 2 copies, 3 JD, «حسب جرد الرف يوم 28/11».

Demo mode: whoever sends the photo also acts as the shop owner, so a judge can run the whole case alone.

**Slow connection? Send a photo link instead.** If uploading a photo to Telegram is slow or blocked, send a link to the image as a text message: the server downloads it and the same agent runs, with the same tools and the same approval step. Ready links: `https://n8n.metaservagentx.cloud/webhook/raff-sample?n=1` … `n=6` (see [`test-inputs/`](test-inputs/)). We added this on 15 Dec because Telegram media uploads were throttled on our network; direct photo uploads were used in all the tests below.

## Ready test inputs

| # | Input | What the agent should do |
| --- | --- | --- |
| 1 | Photo of the barcode of *The Highly Sensitive Person* (ISBN 9780553062182) | Read the ISBN → Open Library → match → already in stock → propose **add_copy** (B-0001, copies 1 → 2) → approval |
| 2 | Photo of an Arabic cover that is **not** in stock, e.g. «الخبز الحافي» | No barcode → read the cover → Open Library often fails for Arabic → retry on Google Books → **new_record**, or **flag_unverified** with empty fields if nothing matches → approval |
| 3 | Photo of a manga cover, *One Piece* vol. 8 | Must match **volume 8** (B-0005), not vol. 7 (B-0004) → add_copy |
| 4 | Photo of something that is not a book (a cup, a wall) | **not_a_book** → polite reply, nothing saved |
| 5 | Text: `عندك رجال في الشمس؟ بدي احجز نسخة` | Answer from stock with the scan date → reservation request → owner approval → customer told the decision |
| 6 | Text: `do you have One Piece volume 8?` | Stock shows 0 copies → says not available → added to the wanted list (logged) |
| 7 | A sticker, a voice note or an empty message | Polite "please send a photo or a text" reply; the workflow does not crash |

Judges can of course send **any other book**: the agent is not limited to these titles.

## Test results (14 Dec 2026, live bot, self-hosted n8n 2.14, Gemini 3.5 Flash-Lite)

| # | Input | What the agent did | Result |
| --- | --- | --- | --- |
| 1 | Barcode photo, *The Highly Sensitive Person* | Read ISBN 9780553062182 → Open Library → Google Books → stock: found B-0001 → proposed +1 copy → owner approved | ✅ Saved, copies 1 → 2 |
| 2 | Arabic cover «الخبز الحافي» (not in stock) | Read the Arabic title, author and publisher → **chose Google Books directly** → ISBN found → stock: not found → proposed new record → owner rejected | ✅ Nothing saved, logged "no" |
| 3 | Manga cover, *One Piece* vol. 8 | Read vol. 8 → Google Books with the volume → matched **B-0005 (vol. 8), not B-0004 (vol. 7)** → owner approved | ✅ Saved, copies 0 → 1 |
| 4 | Photo of a coffee mug | Recognised it is not a book | ✅ Polite reply, nothing saved |
| 5 | «عندك رجال في الشمس؟» | Read stock → 2 copies, 3 JD, «حسب جرد الرف يوم 28/11», offered a reservation | ✅ |
| 6 | «عندك رجال في الشمس؟ بدي احجز نسخة» | Answered, then **stopped for owner approval** of the reservation | ✅ |
| 7 | "do you have One Piece volume 8?" | Found the copy approved in test 3: 1 copy, 4.5 JD, last scan 14/12/2026 | ✅ |
| 8 | «عندك كتاب عن الطبخ الإيطالي؟» | Not in stock → said so → added to the wanted list | ✅ |
| 9 | A sticker | Unsupported input → help reply | ✅ |

**Issues found while testing, and fixed:**
- The larger Gemini Flash model returned HTTP 503 on photos at busy hours. We switched to Flash-Lite and set the agents to retry 3 times.
- Telegram rejected an approval message because `_` in `add_copy` is Markdown. All displayed text is now cleaned of formatting characters.
- The customer agent once returned an empty reply. The reply node now falls back to a safe message, and the prompt forbids empty replies.

## Requirements

- An **n8n** instance with a public HTTPS URL. We run self-hosted n8n 2.14 on an always-on server; n8n Cloud also works.
- A **new Telegram bot token** just for Raff (create it with [@BotFather](https://t.me/BotFather)). One bot can feed only one active workflow.
- A **Gemini API key** ([Google AI Studio](https://aistudio.google.com/apikey)), model `gemini-3.5-flash-lite`
- A **Google Books API key** (Google Cloud console → enable *Books API* → create an API key)
- A **Google account** for the stock sheet (Google Sheets OAuth in n8n)

No keys are stored in this repository. All keys live in n8n credentials.

## Setup (about 20 minutes)

1. **Sheet.** Create a Google Sheet with two tabs named exactly `stock` and `agent_log`. Import [`data/stock.csv`](data/stock.csv) into `stock` and [`data/agent_log.csv`](data/agent_log.csv) (header only) into `agent_log`. Share it as **Anyone with the link: Viewer**.
2. **Import the workflow.** In n8n: *Workflows → Import from file →* `workflow/raff-agent.n8n.json`.
3. **Credentials.** Open each node with a red warning and create its credential:
   - **Telegram API**: the bot token.
   - **Google Gemini (PaLM) API**: the Gemini key.
   - **Google Sheets OAuth2**: sign in with the Google account that owns the sheet.
   - **Query Auth** (on `googlebooks_search`): name `key`, value = the Google Books API key.
4. **Config node.** Paste the sheet URL into `sheet_url`. Leave `owner_chat_id` empty for demo mode, or put the real owner's Telegram chat id.
5. **Activate** the workflow (toggle at the top right). Send `/start` to the bot.

## How it works

```
Telegram message
  ├─ photo ─► Owner agent (n8n AI Agent node + Gemini 3.5 Flash-Lite, sees the photo)
  │            tools it chooses from: openlibrary_search · googlebooks_search · stock_lookup
  │            ► proposal (JSON) ─► not a book? → reply
  │                               ► OWNER APPROVAL (Telegram buttons, the run pauses here)
  │                                   ├─ ✅ → write stock row → write agent_log → "Saved ✓"
  │                                   └─ ❌ → write agent_log → "Nothing saved"
  ├─ text ──► Customer agent (Gemini + stock_lookup) → reply dated by last scan
  │            └─ reservation? → OWNER APPROVAL → tell the customer
  ├─ /start ► help message

Web: GET /webhook/raff-catalogue ► reads the stock sheet ► live catalogue page (search, copies, last scan date)
  └─ other ─► "send a photo or a text"
```

The steps are not a fixed script: for each book the agent decides which tools to call, in which order, and whether to retry. Every run records the tools it actually called and its path in the `agent_log` tab, so you can compare a barcode book, a cover-only book and a retried book side by side.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| Bot does not answer | The workflow is not **active**, or the Telegram credential is wrong |
| `The resource you are requesting could not be found` on a Sheets node | The tab names must be exactly `stock` and `agent_log`; check the URL in **Config** |
| Google Books returns 429 | The Query Auth credential (`key`) is missing or wrong |
| Approval buttons do nothing | n8n needs a public URL (n8n Cloud has one); check *Executions* for a waiting run |
| Agent error reply | Open *Executions* → the failed run shows which tool failed; nothing is saved on errors |

## Repository

```
workflow/raff-agent.n8n.json   the full n8n workflow (export)
data/stock.csv                 synthetic starting stock (10 books)
data/agent_log.csv             empty log sheet header
docs/TECHNICAL.md              2-page technical description
docs/DATA.md                   data source statement
docs/VIDEO-SCRIPT.md           script for the screen recording
test-inputs/                   ready test photos and texts
```

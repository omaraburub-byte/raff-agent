# Video script (target 6–8 minutes, hard limit 10)

Record a real screen recording, not slides: Telegram (desktop or web) on the left, the Google Sheet on the right, and the n8n editor in a second tab. Do one take per case; cut only the waiting.

| Time | On screen | Say (one line) |
| --- | --- | --- |
| 0:00–0:40 | The stock sheet; B-0001 *The Highly Sensitive Person* shows 1 copy | "A bookshop's records and shelves drift apart. Raff is an agent that keeps the stock list true, with the owner in control." |
| 0:40–1:00 | n8n editor: the AI Agent node and its three tools | "One n8n AI Agent node with Gemini. It chooses its own tools: Open Library, Google Books and the stock sheet." |
| **Case 1: barcode, +1 copy** | | |
| 1:00–1:20 | Send a photo of the HSP barcode to the bot | "The owner sends a photo. No instructions, just the photo." |
| 1:20–2:00 | The **OWNER APPROVAL NEEDED** message: path, tools, add_copy 1 → 2 | "It read the ISBN, found it on Open Library, saw it's already in stock, and proposes +1 copy. **It stops here and waits for me.**" |
| 2:00–2:30 | Press ✅ Approve → "Saved ✓" → the sheet: copies is now 2, last_seen is today | "Only after approval is the record written. Here's the row." |
| **Case 2: Arabic cover, no barcode** | | |
| 2:30–3:30 | Send a photo of an Arabic cover that isn't in stock → the approval message shows Open Library failing, then a Google Books retry | "No barcode, so it read the cover. Open Library didn't match, so it **decided** to retry on Google Books." |
| 3:30–4:00 | Press ❌ Reject → "Nothing saved" → the sheet is unchanged → `agent_log` shows "no" | "If I reject, nothing is saved, but the attempt is logged." |
| **Case 3: unexpected input** | | |
| 4:00–4:30 | Send a photo of a cup | "Not a book: it says so and saves nothing." |
| **Case 4: customer** | | |
| 4:30–5:30 | Text «عندك رجال في الشمس؟ بدي احجز نسخة» → the reply with «حسب جرد الرف يوم 28/11» → the owner gets a reservation approval → press ✅ → the customer is told | "Customers get answers from approved stock, dated by the last shelf scan. The reservation waits for the owner." |
| 5:30–6:15 | The `agent_log` tab: 3–4 rows with different `tools_called` and paths | "Every run took a different path. That's the agent deciding, not a fixed pipeline." |
| 6:15–6:45 | The README's "Try this first" section | "Judges can run all of this with the README and the live bot." |

**Checklist before recording:**
- Reset B-0001 to 1 copy.
- Clear `agent_log`.
- Run each case once beforehand.
- Hide any keys or credential screens.
- Use a full-HD screen and record the audio.

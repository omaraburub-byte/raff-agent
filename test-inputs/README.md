# Test inputs

## Photos (owner path)
The four images here are **synthetic test covers rendered by the team** (not photos of real copies). The barcode is a valid EAN-13 for ISBN 9780553062182. You can also replace them with phone photos of real books: one book per photo, with no people or shop names in frame.

| File | What to photograph |
| --- | --- |
| `1-hsp-barcode.jpg` | The back of *The Highly Sensitive Person*, with the barcode and ISBN digits visible |
| `2-arabic-cover.jpg` | The front cover of an Arabic book that is **not** in `data/stock.csv` |
| `3-manga-vol8.jpg` | A manga cover with the volume number visible |
| `4-not-a-book.jpg` | Anything that is not a book (a cup, a wall) |
| `5-real-hsp-back.jpg` | **Real team photo:** back of *The Highly Sensitive Person* (Citadel edition, ISBN 978-0-8065-4552-3) |
| `6-real-nightwing-cover.jpg` | **Real team photo:** cover of *Nightwing: Fallen Grayson* (DC), no barcode visible |

Judges can also send any book photo of their own.

## Texts (customer path)
See `customer-messages.txt`. Paste each line into the bot as its own message.

## Photo by link (for slow or throttled uploads)
The workflow serves these images at `https://<your-n8n>/webhook/raff-sample?n=1` … `n=6`. Send that link to the bot as a text message: the server downloads the image and the same agent processes it.

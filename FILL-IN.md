# Fill-in list (birthday reception)

**This repo is public.** Anyone can read it, and git history keeps anything you commit. Do **not** put a GCash number, GCash QR, phone number or private home address here. The GCash number below is a placeholder. Leave it out of the public repo. Send it to guests privately.

Edit the `CONFIG` block (`<script>` near the bottom of `index.html`).

| Field | Now | Fill in |
|---|---|---|
| `start` | `2026-12-12T12:30:00+08:00` (placeholder) | Real date and reception start, Philippine time (+08:00) |
| `events[0]` | "Your venue name here", "Venue address, City, Philippines" | Venue name, address, map text (`mapQuery`), time |
| `program` | Sample times | Real times (format `9:30 AM`) |
| `giftOptions[1]` | `09XX XXX XXXX` | Prefer to leave out. See the warning |
| `rsvpNote` | "reply by December 1, 2026" | Real deadline |
| `rsvpPhone`, `rsvpMessenger`, `rsvpViber` | empty (buttons hidden) | Only if you accept a public contact |
| `SHEET_URL` | **DONE** - set to the Apps Script `/exec` URL; replies are saved to the Google Sheet | Already filled in. Clear it to go back to the copy / text / Messenger / Viber flow. Setup steps are in `JIMAVI/sheets-rsvp/SETUP.md`, kept outside this public repo |

Plain HTML to edit by hand: `<noscript>` block (date, venue, deadline, contact line) and the `<meta>` tags in `<head>`. `og:url` and `og:image` already point to https://bermudezjimmel.github.io/avree-birthday/.

Images: `images/og-image.png` is the link preview card (text "First Birthday"). `images/avree-1.jpg` to `avree-8.jpg` are not added. Order is in `images/README.txt`. Do not add `gcash-qr.png`.

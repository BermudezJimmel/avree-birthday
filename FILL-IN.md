# Fill-in list (birthday reception)

**This repo is public.** Anyone can read it, and git history keeps anything you commit. Do **not** put a phone number or private home address here. The gift QR (`images/gift-qr.png`) is public on purpose: Jim chose to show it. It shows the account name and the last 4 digits only. To remove it, delete the file and the `qr` line in `giftOptions[1]`.

Edit the `CONFIG` block (`<script>` near the bottom of `index.html`).

| Field | Now | Fill in |
|---|---|---|
| `start` | **DONE** `2027-01-16T11:00:00+08:00` (Saturday, January 16, 2027, 11:00 AM) | The party ends at 1:00 PM (`endTime` is start + 2 hours). Update both if the time changes |
| `events[0]` | **DONE** Jollibee Deparo Bagumbong Drive Thru, time `11:00 AM to 1:00 PM`, `mapUrl` = https://maps.app.goo.gl/FkGZKejgkFxCSUES8, `wazeUrl` uses the map coordinates, `note` = parking is limited | Check the street address line (`address`). It was not on the map link, so confirm it |
| `program` | 11:00 AM, 11:45 AM, 12:30 PM (sample steps that fit the 11:00 AM to 1:00 PM party) | Real steps (format `9:30 AM`) |
| `giftOptions[1]` | **DONE** QR image `images/gift-qr.png`, line "Scan with your banking app". No number is shown | Replace the image to change the account |
| `MUSIC_ID` | **DONE** `TCp-0kOHij8` (YouTube). Plays in a loop after the guest opens the curtain. A small button mutes it | Change the id in the music block of `index.html` to use another video. If YouTube is blocked the page works without music |
| `rsvpNote` | "reply by December 1, 2026" | Real deadline |
| `rsvpPhone`, `rsvpMessenger`, `rsvpViber` | empty (buttons hidden) | Only if you accept a public contact |
| `SHEET_URL` | **DONE** - set to the Apps Script `/exec` URL; replies are saved to the Google Sheet | Already filled in. Replies also work with Messenger or Viber if you fill those in. The "Copy my reply" button was removed. Setup steps are in `JIMAVI/sheets-rsvp/SETUP.md`, kept outside this public repo |

Plain HTML to edit by hand: `<noscript>` block (date, venue, deadline, contact line) and the `<meta>` tags in `<head>`. `og:url` and `og:image` already point to https://bermudezjimmel.github.io/avree-birthday/.

Images: `images/og-image.png` is the link preview card (text "First Birthday"). `images/avree-1.jpg` to `avree-8.jpg` are not added. Order is in `images/README.txt`. `images/gift-qr.png` is the MariBank QR card, cropped to the white card only (no referral code).

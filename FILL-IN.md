# Fill-in list (birthday reception)


Edit the `CONFIG` block (`<script>` near the bottom of `index.html`).

| Field | Now | Fill in |
|---|---|---|
| `start` | **DONE** `2027-01-16T11:00:00+08:00` (Saturday, January 16, 2027, 11:00 AM) | The party ends at 1:00 PM (`endTime` is start + 2 hours). Update both if the time changes |
| `events[0]` | **DONE** Jollibee Deparo Bagumbong Drive Thru, time `11:00 AM to 1:00 PM`, `mapUrl` = https://maps.app.goo.gl/FkGZKejgkFxCSUES8, `wazeUrl` uses the map coordinates, `note` = parking is limited | Check the street address line (`address`). It was not on the map link, so confirm it |
| `program` | 11:00 AM, 11:45 AM, 12:30 PM (sample steps that fit the 11:00 AM to 1:00 PM party) | Real steps (format `9:30 AM`) |
| `MUSIC_ID` | **DONE** `TCp-0kOHij8` (YouTube). Plays in a loop after the guest opens the curtain. A small button mutes it | Change the id in the music block of `index.html` to use another video. If YouTube is blocked the page works without music |
| `rsvpNote` | "reply by December 31, 2026" | Real deadline |
| `rsvpPhone`, `rsvpMessenger`, `rsvpViber` | empty (buttons hidden) | Only if you accept a public contact |
| `SHEET_URL` | **DONE** - set to the Apps Script `/exec` URL; replies are saved to the Google Sheet | Already filled in. Replies also work with Messenger or Viber if you fill those in. The "Copy my reply" button was removed. Setup steps are in `JIMAVI/sheets-rsvp/SETUP.md`, kept outside this public repo |

Plain HTML to edit by hand: `<noscript>` block (date, venue, deadline, contact line) and the `<meta>` tags in `<head>`. `og:url` and `og:image` already point to https://bermudezjimmel.github.io/avree-birthday/.

Images: `images/og-image.png` is the link preview card (text "First Birthday"). `images/avree-1.jpg` to `avree-10.jpg` are the baby photos.

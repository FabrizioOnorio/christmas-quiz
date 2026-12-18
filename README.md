# Il Quizzone di Natale

A static Christmas quiz for GitHub Pages, with a Google Sheet as the scoreboard.

| File | What it is |
|---|---|
| `index.html` | The quiz. Send this link to the family. |
| `classifica.html` | The live scoreboard: one row per player, best score first, with the same place for the same score, auto-refresh every 15 s. Good on a phone or on the TV. |
| `share.png` | The picture chat apps show when the link is sent (with the English title in the `og:` tags of both pages). |
| `config.js` | The only file to edit: the sheet URL, and whether the last page links to the scoreboard. |
| `Code.gs` | The Apps Script that sits on the Google Sheet. Not served by Pages; it lives in Google. |

## Setup

### 1. The sheet (about 5 minutes)
1. Create a new Google Sheet, e.g. "Quizzone punteggi".
2. **Extensions → Apps Script**. Delete what's there, paste in `Code.gs`, save.
3. **Deploy → New deployment** → type **Web app**.
   - Execute as: **Me**
   - Who has access: **Anyone**
4. Approve the permissions. Thanks to `@OnlyCurrentDoc`, it only asks for this one spreadsheet.
5. Copy the **Web app URL** (ends in `/exec`).

The script creates a tab called `Punteggi` on the first score.

### 2. The site
1. Paste the URL into `config.js` → `sheetUrl`.
2. Push the five files to a GitHub repo, then **Settings → Pages → Deploy from branch → main / root**.
3. Quiz: `https://<you>.github.io/<repo>/` · Scoreboard: `https://<you>.github.io/<repo>/classifica.html`

## Good to know
- Two languages: players pick 🇮🇹 Italiano or 🇳🇴 Norsk on the first screen (remembered on the phone, shared with `classifica.html`). A flag switches at any moment (on the corner of the picture in the quiz, beside the numbers in the classifica), mid-quiz included, without losing progress. Questions and words live in `STOPS`, `VERDICTS` and `TEXT` in `index.html`, each with an `it` and a `no` version; the right answer sits at the same place in both.
- The questions: eight both families can answer, one Norwegian (*Tre nøtter til Askepott*) and one Italian (panettone). Keep it at **10 questions**: the sheet script only accepts scores 0–10.
- A children's quiz (up to about 10 years old) is picked on the first screen, «Grandi / Bambini». Same stops and pictures, an easier question with three answers at each: the `kid` part of every stop in `STOPS`. The card of a children's quiz carries a tag, and so does its row in the classifica. For that row the quiz sends `kids: true` with the score, and `Code.gs` has to store it and give it back with each row (`{ name, score, kids }`); until it does, the classifica shows no tag.
- The two Santas are Henrik and Fabrizio, drawn in `face()` in `index.html` (hair, beard, eyes, glasses in `LOOK`). After each answer the picture zooms on them; the zoom spots are in `FACES`.
- Sounds: every stop has one when you arrive (sleigh bells in Lapland, hooves on the roof, the fire in the living room, a carol on a music box at the stars, the crib and the tree) and one when you leave (the slide down the chimney, the kitchen door), plus a chime for a right answer, «Jingle Bells» at the end and a few notes on the card. There are no sound files: they are made in the browser, in `CUES` in `index.html`, one entry per stop (`roof`, `go-roof`, …). They start with the tap on «Parti»; the 🔔 on the picture's corner turns them off, and the phone remembers it. An iPhone with the silent switch on plays nothing.
- The ending is three pages: the last scene (present delivered, merry Christmas, no score), then the result as a collectable card (name, score, a picture of the Christmas type, its title and a line about it; the silver score plate glints), then the classifica. At the bottom of the card page, beside the button to the classifica, «Scarica» makes a PNG of it (`cardImage()`, drawn on a canvas with the same measures as the `.card` styles, so change the two together): a phone opens its share sheet, a computer downloads the file. The four card pictures are in `CARD_ART` and the lines in `VERDICTS`, both in `index.html`.
- On a TV or a laptop (landscape, 900 px or wider) both pages grow with the screen, and the quiz puts the picture beside the question. Keys 1–4 or A–D answer a question.
- Each phone remembers where it is in the quiz: back, reload or a closed tab resumes at the same question (answers can't be changed), and a phone that finished opens on the first page again, with an empty name box and buttons to its card and to the classifica (those only show once the phone has played). A finished name can't play again: the sheet remembers it, so another try needs a new name, or delete the row. `?nuovo` at the end of the link (e.g. `…/christmas-quiz/?nuovo`) wipes the phone's run completely.
- The phone keeps the card of every game it finished (one per name). With more than one, the button on the first page opens the whole collection, where each card has its own «Scarica» button, and a tap on a card opens it on its own. `?nuovo` empties the collection too.
- One row per name: a name that has played never gets a second score. The same phone can play again under another name, and that is a new row.
- Names are capped at 24 characters, scores must be 0–10, and the script stops accepting new players after 200 rows.
- To remove a player, delete their row in the sheet.
- **Changed `Code.gs`?** Deploy → Manage deployments → edit → Version: *New version*. Otherwise the old code keeps running.
- **To shut it off:** Manage deployments → Archive. The URL stops working at once.
- Anyone with the link can read the ranking (names and scores) and could send a fake score. Nothing else is reachable.

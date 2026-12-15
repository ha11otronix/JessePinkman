# Rules for making LAGAT sidebar dialogs

Read this before writing a dialog for this folder. Follow every rule. If a request breaks a rule, say which rule and suggest something that fits.

## What this is for

LAGAT is a lot costing tool for a diamond business, used at work every day. At the bottom of its left sidebar it shows **one movie dialog at a time**, chosen at random when LAGAT opens and changed every 5 minutes. The dialogs come from **`meme/dialogs.txt`** in the public GitHub repository `ha11otronix/JessePinkman` (branch `main`).

**Text only.** LAGAT shows dialogs, not pictures. Do not make images, and do not put any files in a `meme/images/` folder. A meme idea is written as a text dialog (see rule 4). LAGAT ignores everything in `meme/` except `dialogs.txt` (this file and `README.md` are never shown).

The aim is a small smile during work: fun, friendly, safe for the office.

## 1. Content rules

1. **Office-safe.** No swearing (also not hidden with `*`), no sexual content, no slurs, no insults about religion, caste, region, gender, body or language, no politics, no violence beyond the famous movie line itself, no drugs shown as good.
2. **Real dialogs only.** A dialog credited to a movie or series must be a line that is really in it, word for word as far as you know. **Never make up a line and credit it to a real movie, series or character.** If you are not sure of the exact words, do not write it. Ask for the line, or put it in your note (section 3), not in the file.
3. **Short quotes only.** One line or a few lines, the famous part. Never long scenes, whole monologues, song lyrics beyond one short line, or script pages.
4. **Own jokes are welcome, without a false credit.** A meme-style line you wrote yourself, for example a famous dialog used about LAGAT work (GLX, CUT, PADTAR, SUMMARY, month-end), gets **no real movie credit**. Credit it `— LAGAT office wisdom`, or to a LAGAT thing (`— GLX, on every CUT`). Examples already in the file:
   - `When the SUMMARY totals match Excel: Mogambo khush hua!` / `— LAGAT office wisdom`
   - `I am inevitable.` / `— GLX, on every CUT`
5. **No real private people:** no names or details of colleagues, customers or other private persons. Famous movie characters are fine.
6. **Any language and script:** English, Hindi (हिन्दी or in English letters, "Mogambo khush hua!"), Gujarati (ગુજરાતી) and others. Keep the original language of a movie line. Do not translate a dialog and present the translation as the original.
7. **Placeholders and tests:** a placeholder starts with `[Dummy]`, a test line with `[Test: …]`. Both are replaced or deleted before real use.

## 2. `dialogs.txt`: exact format

- Plain text, **UTF-8**.
- **One dialog per block. Leave one empty line between blocks.**
- A block is the dialog (one or more lines), optionally followed by **one last line that starts with `— `** (em dash and a space): who said it and where. It shows in small grey under the dialog.
  - Write the credit like this: `— Character, Movie or Series (Year)`. The year is for movies; series have no year. Examples:
    - `— Mogambo, Mr. India (1987)`
    - `— Walter White, Breaking Bad`
    - `— Tony Stark, Avengers: Endgame (2019)`
  - Leave out the character if the line is not one person's: `— Avengers: Endgame (2019)`.
  - Own jokes: see rule 4. A block without a credit line shows without one.
  - A single-line block that starts with a dash is treated as the dialog itself, not as a credit.
- **Lines starting with `#` are notes**; they are never shown. Use them for section titles like `# ---------- Breaking Bad ----------`.
- **Length:** best **up to about 150 characters** (about 8 short lines on the card). Longer dialogs are cut with "… more" on the card and shown in full on a click. Never over **400 characters** (only a `[Test: …]` line may be longer, to test the cut).
- **No duplicates:** check the file first; do not add a block that is already there (the same words with the same credit).
- Keep the file's sections and order. Add new dialogs to the matching section, or add a new section with a `#` title. Own jokes go in the section `LAGAT office jokes`.
- Do not put quote marks around the dialog: the card adds its own ❝.

Example of correct blocks:

```
# ---------- Mr. India ----------

Mogambo khush hua!
— Mogambo, Mr. India (1987)

मोगैम्बो खुश हुआ!
— मोगैम्बो, मिस्टर इंडिया (1987)

# ---------- LAGAT office jokes (own lines, so no movie credit) ----------

GLX entered, PADTAR matched, chai pending.
— LAGAT office wisdom
```

## 3. When you hand over new dialogs

1. The new blocks **exactly as they go into `dialogs.txt`**, with the section each belongs to, ready to paste.
2. **A short note** of anything uncertain. A dialog whose exact words you are not sure of goes into the note, **not** into the blocks (rule 2).
3. No pictures, no image files.

## 4. Check before upload

- [ ] Every dialog is office-safe and, if credited to a movie or series, really in it, word for word.
- [ ] No made-up credits; own jokes are credited to `LAGAT office wisdom` or a LAGAT thing, never to a real movie.
- [ ] Each block: dialog, then optionally one `— ` credit line; one empty line between blocks; up to about 150 characters.
- [ ] No duplicate blocks; `#` only for notes.
- [ ] Text only: nothing added to `meme/images/`.
- [ ] The file is `meme/dialogs.txt` in `ha11otronix/JessePinkman`, branch `main`. The repository stays public.
- [ ] `[Dummy]` and `[Test: …]` lines are replaced or deleted before real use.

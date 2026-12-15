# Sidebar dialogs and memes (dummy content)

This folder is what goes into the public GitHub repository **ha11otronix/JessePinkman**. LAGAT reads it from there and shows one dialog or picture at a time at the bottom of its left sidebar (SPEC 4.12).

## Uploading

Copy **`dialogs.txt`** and the **`images`** folder to the **top of the repository** (not inside another folder):

```
JessePinkman/
  dialogs.txt
  images/
    When the SUMMARY totals match Excel.png
    Say my name - animated.gif
    ...
```

This `README.md` does not need to be uploaded. The repository must stay **public**: LAGAT reads it without a key.

## Adding your own

- **Dialogs:** open `dialogs.txt` (on github.com: the pencil icon) and add a block:
  ```
  Kuch bhi likho, kisi bhi script mein.
  — Character, Movie (Year)
  ```
  Leave an empty line between blocks. The `—` line is optional. Lines starting with `#` are notes and are never shown.
- **Pictures:** upload them into `images/`. **PNG, JPG or GIF** (animated GIFs move), **at most 1 MB** each. The file name, without `.png`, `.jpg` or `.gif`, is shown under the picture, so name the file like its caption, for example `Monday after month-end.jpg`.
- New dialogs and pictures show up in LAGAT the next time it is started with internet.

## What is in here now

- `dialogs.txt`: dialogs from Mr. India, the Avengers films, Breaking Bad and Game of Thrones. The **Golmaal, Hungama, Hulchul and Chup Chup Ke** lines are **`[Dummy]` placeholders**: replace them with the real dialogs you like. There are also three **`[Test: …]`** lines (no movie line, Gujarati script, a long dialog) for trying LAGAT; delete them when the real content is in.
- `images/`: 11 **placeholder** pictures made for testing: coloured backgrounds with meme-style text (no movie stills). They cover a square, a wide and a tall picture, Hindi script, and two animated GIFs. Replace them with your own memes whenever you like.

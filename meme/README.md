# Sidebar dialogs

This folder is the **`meme`** folder of the public GitHub repository **ha11otronix/JessePinkman**. LAGAT reads `dialogs.txt` from there and shows one dialog at a time at the bottom of its left sidebar (SPEC 4.12). **Text only:** pictures are not used.

## Where it goes

The repository holds this folder as **`meme/`** (branch `main`):

```
JessePinkman/
  meme/
    dialogs.txt
    rule.md
    README.md
```

Keep the names `meme` and `dialogs.txt` exactly like this. The repository must stay **public**: LAGAT reads it without a key. Only `dialogs.txt` is shown; `rule.md` and this `README.md` are for people and AI.

**Remove the `meme/images/` folder from the repository.** Pictures are no longer used. LAGAT then also deletes the pictures it saved earlier, at its next start with internet.

## Adding your own

**Using AI to write dialogs?** Give it [`rule.md`](rule.md) first: office-safe, real quotes only, own jokes without a movie credit, and the exact `dialogs.txt` format.

- Open `meme/dialogs.txt` (on github.com: the pencil icon) and add a block:
  ```
  Kuch bhi likho, kisi bhi script mein.
  — Character, Movie (Year)
  ```
  Leave an empty line between blocks. The `—` line is optional. Lines starting with `#` are notes and are never shown.
- New dialogs reach LAGAT the next time it is started with internet (downloaded in the background, then shown at random from the next change).

## What is in here now

- `dialogs.txt`: 45 dialogs: Mr. India, the Avengers films, Breaking Bad, Game of Thrones, and **LAGAT office jokes** (meme-style lines about LAGAT work, credited to "LAGAT office wisdom"). There are also three **`[Test: …]`** lines (no movie line, Gujarati script, a long dialog) for trying LAGAT; delete them when you no longer need them.
- `rule.md`: the rules for writing new dialogs, for you and for AI.

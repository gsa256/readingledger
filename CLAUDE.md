# Reading Ledger site

Public, read-only class reading ledgers at https://readingledger.org, served by GitHub Pages from this repo (`main` branch, repo root). `CNAME` holds the custom domain.

- `/index.html` sends visitors to `/honey/`. When more classes are added, it becomes a list of classes, each in its own folder (`/<class>/index.html`, `data.json`, `covers/`).
- `/honey/` is the Honey Ledger. `index.html` is the page; it only reads `data.json` (no logins, no database, no editing from the page).

## Privacy rules

- This repo is public. Never put a real student name anywhere: not in data, code, commit messages or this file.
- Readers are numbered: ids `s01`-`s21` with names `"1"`-`"21"` (shown as "Student 17"), plus `lead` ("Lead") and `associate` ("Associate").

## honey/data.json

One JSON object; arrays have one record per line.

- `updated`: YYYY-MM-DD, set to today on every change (shown in the footer).
- `settings.students`: class size fallback; the page shows the number of `readers` when there are any.
- `readers`: `{id, name, order}`; the dropdown follows `order`.
- `books`: `{id, title, author, series?, shelf, total?, cover?}`. `id` is a kebab-case slug of the title. `shelf` is `reader` for books logged from students' reading (`library` / `wish` exist for a classroom shelf and wish list). `total` = books in the series when the entry is a whole series. `cover` = `covers/<id>.jpg`.
- `reads`: `{reader, book, rating?, count?, next?, date?}`. `count` = books read when the entry is a whole series; `next` = next unread book. The book must exist in `books`.
- `suggestions`: `{reader, rank, title, author, total?, start, why, cover?}` for the Reader Ledger's Suggested tab. Base them on the reader's highest-rated reads; delete one once that series is read and add the read.
- `updates`: `{date, at, text, reader?}` for the Updates tab, newest first by `date` then `at`. Post one line whenever books, ratings or progress change.

## Weekly update

Students tell Student #17 their finished books and ratings; the owner pastes the list to Claude. Add any new `books` (try an Open Library cover, check title and author match before saving, leave `cover` out rather than guess), add or update `reads`, post `updates`, bump `updated`, then commit with a short message (numbers only, no names) and push. The site refreshes within a minute or two.

Never invent page counts, ratings or series details the owner didn't give.

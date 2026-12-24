# lotr

Content of the app "The Lord of the Rings: Saga". The app reads these files live from the branch `main`: a push here
changes the released app at once. Paths and file names are fixed in the app; do not move or rename them.

| Folder | Holds |
|---|---|
| `wikis/<language>/<article>.md` | One article. The same file names in each of the 11 languages; `en` is the source. Articles the released app does not list yet are not shown by it |
| `wiki_meta/<language>/descriptions.json` | The one-sentence description of each article shown in lists |
| `images/<article>/<number>.jpg` | Pictures. `0.jpg` is the cover, the others stand in the text as `![](<article>/<number>.jpg)` |
| `playlist/image/` | Covers of the video lists |
| `images/CREDITS.md` | Authors of the pictures whose licence asks for the name |

Rules of the article texts:

- `<53>` at the start of a paragraph is its indent. It stays in every language.
- `####` lines are captions or quotes under a picture, `---` stands under a `#` heading.
- Picture links, number of headings and number of `<53>` marks are equal in all languages.
- Pictures: JPEG, at most 2000 px on the long side. New ones: cover 900x1200, pictures in the text 1600x900.

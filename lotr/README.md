# lotr

Content of the app "The Lord of the Rings: Saga". The app reads these files live from the branch `main`: a push here
changes the released app at once. Paths and file names are fixed in the app; do not move or rename them.

| Folder | Holds |
|---|---|
| `wikis/<language>/<article>.md` | One article. The same 130 file names in each of the 11 languages; `en` is the source |
| `wiki_meta/<language>/descriptions.json` | The one-sentence description of each article shown in lists |
| `images/<article>/<number>.jpg` | Pictures. `0.jpg` is the cover, the others stand in the text as `![](<article>/<number>.jpg)` |
| `playlist/image/` | Covers of the video lists |

Rules of the article texts:

- `<53>` at the start of a paragraph is its indent. It stays in every language.
- `####` lines are captions or quotes under a picture, `---` stands under a `#` heading.
- Picture links, number of headings and number of `<53>` marks are equal in all languages.
- Pictures: JPEG, at most 2000 px on the long side.

# lotr

Content of the app "The Lord of the Rings: Saga". The app reads these files live from the branch `main`: **a push here
changes the released app at once.** Before each push run the command below; push only after `No fault`.

| Folder | Holds | Written by |
|---|---|---|
| `content/articles/<file>.json` | One article: id and names | hand |
| `content/categories.json` | The categories, one per line, and which articles each holds, in order | hand |
| `wikis/<language>/<file>.md` | The text of an article; `en` is the source | hand |
| `images/<file>/<number>.jpg` | Its pictures; `0.jpg` is the cover | hand |
| `images/CREDITS.md` | Authors of the pictures whose licence asks for the name | hand |
| `playlist/image/` | Covers of the video lists; path and file names are fixed in the app, never move or rename them | hand |
| `index/1/<language>.json` | The lists the app reads | the command |
| `wiki_meta/<language>/descriptions.json` | Short descriptions, only for older versions of the app. They stay as they are; a new article gets no line here | nobody |

Languages, all eleven everywhere: en, de, es, fr, it, ja, ko, pt, ru, tr, zh.

## The command

From the folder of the app's repository, with the folder of this repository behind it:

    dart tool/content.dart <folder of this repository>

It checks everything, then writes the lists. If there is a fault it names the file and writes nothing. With `--check` in
front of the folder it only checks, also whether the lists fit. It does not look at `playlist/image/`.

A `HINT` or a `NOTE` stops nothing. After `NOTE lotr/content/articles/<file>.json: the article stands in no category.`
add the article to one in `content/categories.json`, or leave it so on purpose.

The command looks at the texts of an article only when `content/articles/<file>.json` is there.

## A new article

1. `git pull`, so that the command compares with what is live.
2. Choose `<file>`: only a to z, A to Z and digits, as `blueWizards`. Take the next free id: one more than
   the highest in `index/1/en.json`, articles and categories each for themselves. Several new ones at once count on from
   there, because the list changes only when the command runs. An id and a file name never change and are never used
   again. 131 to 175 are given, in this order: `gimli`, `oneRing`, `theShire`, `smaug`,
   `battleOfTheHornburg` (135), `boromir`, `faramir`, `eowyn`, `theoden`, `eomer` (140), `denethorII`,
   `grimaWormtongue`, `merry`, `pippin`, `treebeard` (145), `tomBombadil`, `bard`, `shelob`,
   `durinsBane`, `moria` (150), `rivendell`, `rohan`, `minasTirith`, `battleOfThePelennorFields`, `battleOfFiveArmies`
   (155), `battleOfAzanulbizar`, `morgoth`, `balrogs`, `ents`, `orcs` (160), `urukHai`, `hobbits`, `dwarves`, `isengard`,
   `lothlorien` (165), `mountDoom`, `erebor`, `mirkwood`, `baradDur`, `helmsDeep` (170), `shadowfax`, `anduril`,
   `palantiri`, `beorn`, `elendil` (175).
3. Write `content/articles/<file>.json`:

       {"id": 130, "names": {"en": "Blue Wizards", "de": "Blaue Zauberer", ...}}

4. Write the eleven texts `wikis/<language>/<file>.md` and put the pictures into `images/<file>/`.
5. Add `<file>` to its categories in `content/categories.json`. A new category is a new line there:

       {"id": 4, "names": {"en": "White Council", ...}, "articles": ["galadriel", "cirdan", "elrond", "gandalf"]}

   Its English name must differ from all others. The app hides a category with fewer than four articles that are not
   retired; one `NOTE` names all of these with their count.
6. Run the command. Then in the top folder of this repository:
   - `git add lotr`. Without it new files are left out: `git diff` does not show them, `git commit -am` does not take them.
   - Look at `git status` and `git diff --cached`, then `git commit`.
   - `git status` must show nothing left under `lotr/`. Only then `git push`.

To correct a name: change it in `content/`, then step 6. To take an article out: add `"retired": true` to
its file and keep all its files. Never delete an article or a category.

Further names, such as Strider for Aragorn, go into `"search"`: beside `"names"` in the article's file, or in the
category's line in `content/categories.json`. One list for all languages: `"search": ["Strider", "Streicher"]`. They only
help the search to find the entry; the app never shows them. Leave the field out if there are none. If the entry already
has a `"search"`, add the name to that list: a second `"search"` would replace the first without a word.

## Texts and pictures

- `<53>` at the start of a paragraph is its indent. It stays in every language.
- `####` lines are captions or quotes under a picture, `---` stands under a `#` heading.
- Picture links, number of headings and number of `<53>` marks are equal in all languages.
- A picture stands in the text as `![](<file>/1.jpg)`. The app shows it in 16:9; for another shape write the size behind
  the name: `![](<file>/3.jpg#900x1200)`.
- Picture names: letters and digits, with a single `-`, `_`, `.` or `/` between them, as `<file>/map-2.jpg`.
- Pictures: JPEG, at most 2000 px on the long side. New ones: cover 900x1200, pictures in the text 1600x900.

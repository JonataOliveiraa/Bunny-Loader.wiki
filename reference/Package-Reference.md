<!-- crumb --><sub>Reference</sub><!-- /crumb -->

Every package has a `manifest.json` at its top level. Bunny Loader reads it
before anything else, to show the package in the launcher and to know how to
load it. This page lists every field it understands, the files the launcher
reads next to it, and the Markdown those files are written in. [Mod
structure](Mod-Structure#the-manifest) explains the important fields with an
example, and [Sharing your mod](Sharing-Your-Mod#giving-your-mod-a-page) shows
what the page fields look like in the app.

## Identity and loading

| Field | Type | |
|---|---|---|
| `uid` | text | **Required.** The package's identity: a lowercase UUID, such as `24f03eb3-c4c8-44cf-bddf-9e62105abe24`. It is also the name of the package's folder once installed. Two packages with the same `uid` are the same package, so one replaces the other. A package without a valid `uid` does not install. |
| `id` | text | **Required.** The internal name: letters, numbers and `_`, starting with a letter, up to 64 characters. The code is `<id>.dll` or `<id>.cs`, other mods find yours by it, and translation keys start with `Mods.<id>.`. |
| `name` | text | **Required.** The name shown in the launcher. |
| `version` | text | **Required.** The version shown in the launcher, such as `1.0.0`. In multiplayer it must match exactly between players. |
| `type` | text | `mod` (the default), `texture` or `font`. Decides the group the package goes to. |
| `blVersion` | number | **Required.** The package format: `3`. Without it, or with an older number, the package counts as an old format and is refused. |
| `dependencies` | list of text | The mods that must load before this one, by `id` or `uid`. If one of them is not turned on or fails, this one is turned off for that game ([Log messages](Log-Messages#dependencies)). |
| `gameVersion` | list of numbers | The game versions the package was made for. Informative: Bunny Loader does not check it. |

## The page in the launcher

| Field | Type | |
|---|---|---|
| `authors` | list | Who made it, in order. Each entry is a name (`"You"`) or an object with `name`, `role` (such as `"Art"`), `avatar` (a picture in the package's `authors/` folder), `color` (`#RRGGBB`, for the name) and `link`. Without an `avatar`, Bunny Loader looks for `authors/<name>.png` and for the name in lowercase with hyphens (`authors/potato-labs.png`), and without a picture it draws the name's first letter. |
| `author` | text | The older, short form of `authors`: one name. |
| `category` | text | A tag on the package's card. `Textura`, `Armas`, `Jogabilidade`, `Cheat`, `Utilidade` and `Itens` get their own color and icon; anything else shows as a plain tag. The default is `Mod`. |
| `summary` | text | One line on the package's card. |
| `localizedNames`, `localizedSummaries` | objects | The name and the summary in other languages, by the game's culture code: `{ "pt-BR": "...", "zh-Hans": "..." }`. |
| `description` | text | The page's text when the package has no `description.md`, in the same [Markdown](#markdown-in-the-page-files). The file is the better choice. |
| `license` | text | The license's short name, such as `MIT`. The full text goes in `license.md`, shown in the **License** tab. |
| `links` | list | Buttons on the page: `[{ "title": "Source code", "url": "https://..." }]`. |
| `pages` | list | Extra tabs, each one showing a Markdown file of the package: `[{ "title": "Guide", "file": "guide.md" }]`. |
| `updated` | text | The date of this version, `YYYY-MM-DD`. |
| `featured` | true or false | Asks for a place among the featured mods on the launcher's **Home** tab. |
| `theme` | object | The page's colors and background; see below. |

## `theme`

Colors are `#RRGGBB` or `#AARRGGBB`, and they only apply inside the package's
own page; the rest of the launcher keeps its colors. An empty field keeps the
launcher's color.

| Field | |
|---|---|
| `accent` | The chosen tab, links, section titles and the highlight of the changelog. |
| `panel` | The background of the page's panels. |
| `text` | Body text. |
| `heading` | Markdown headings. |
| `button` | The background of the page's buttons (download, remove, export, links). |
| `buttonText` | The text of those buttons. |
| `background` | The background behind the page: a color, or a picture from the package (`background.png`; a `.gif` animates). |
| `backgroundMode` | `cover` (fills the screen, cropping) or `tile` (repeats, like a texture). |
| `backgroundScale` | In `tile` mode, how many screen points each pixel of the picture takes. `2` by default. |
| `backgroundDim` | From `0` to `1`: how much the background darkens so the text stands out. `0` by default. |

## Files next to the manifest

These are not fields, but the launcher reads them from the same place:

| File | |
|---|---|
| `icon.png` | The square picture on the card, on the page and in the game's menus, such as **Mod Configuration**. Without one, the launcher shows the category's icon. `icon.gif` animates in the launcher, while the game keeps `icon.png`. |
| `banner.png` | The wide cover at the top of the page, about 3.4 to 1. `banner.gif` animates; `.webp` and `.jpg` work too. |
| `description.md` | The **Description** tab. `description_<culture>.md`, such as `description_pt-BR.md`, is used for that language. |
| `changelog.md` | The **Changelog** tab, with a card for each version. `changelog_<culture>.md` is used for that language. |
| `license.md` | The **License** tab. |
| `authors/` | The authors' pictures. |
| `thumbnails/` | The pictures of the page's gallery. |

## Markdown in the page files

The text of the page is Markdown: `description.md` and its translations,
`changelog.md`, `license.md`, the files of the extra tabs listed in `pages`,
and the manifest's `description` field. Bunny Loader draws it itself, in the
launcher's pixel font, so the forms on this page are all it understands. HTML
is not one of them: a tag such as `<img>` or `<p align="center">` shows as
plain text, and what it is usually written for has its own form below, such as
`::: center` for centering. Comments, `<!-- like this -->`, never show.

### Text

| Write | To get |
|---|---|
| `**bold**` or `__bold__` | Bold text, in the heading color |
| `*italic*` or `_italic_` | Italic text |
| `~~struck~~` | Struck-through, faded text |
| `==highlighted==` | Text on a band of the accent color |
| `` `code` `` | Monospaced text on a dark band |
| `[c/FF8800:any text]` | The text in that color, given as six hex digits; it may hold other formatting |
| `[the text](https://example.com)` | A link that opens in the browser |
| `https://example.com` or `<https://example.com>` | The same link, showing the address |

Links open only for `http`, `https` and `mailto` addresses; a link to anything
else takes the accent color and does nothing. A backslash before a character
that means something, such as `\*` or `\[`, shows the character itself.

Lines that follow one another join into one paragraph, and an empty line starts
the next. A line that ends in two spaces or in `\` breaks there instead.

### Blocks

| Write | To get |
|---|---|
| `#` to `######` at the start of a line | A heading; levels 1 and 2 have a bar of the accent color under them |
| `-`, `*` or `+` at the start of a line | A list; indent a line by two spaces to start a list inside an item |
| `1.` or `1)` | A numbered list, counting from the first number written |
| `- [x] done` and `- [ ] to do` | A checklist |
| `>` at the start of each line | A quote |
| A line of three backticks or tildes, the code, and the same line again | A code block, with the language written after the backticks in its corner; long lines scroll sideways |
| `---`, `***` or `___` alone on a line | A dividing line |

A table is written as on GitHub: a row of titles between bars, a row of
dashes under it, and the rows of cells. In the row of dashes, `:--` aligns that
column to the left, `:-:` to the center and `--:` to the right. A bar inside a
cell is written `\|`.

### Callouts

A quote whose first line is a tag in brackets becomes a colored box:

```markdown
> [!WARNING] Back up your world
> The first load converts the chests of older versions.
```

The tags are `[!NOTE]` (blue), `[!TIP]` (green), `[!IMPORTANT]` (purple),
`[!WARNING]` (yellow) and `[!CAUTION]` or `[!DANGER]` (red), in capitals or
not; an unknown tag makes a note. The box is titled with the kind (Note, Tip
and so on) unless the line has text after the tag, as above.

### Pictures

`![caption](images/sword.png)` alone on a line draws a picture of the package,
in a frame, with the caption under it in small letters. The path starts at the
package's top folder, the one with `manifest.json`; internet addresses,
absolute paths and `..` are refused. PNG, JPG and WEBP work, and a GIF
animates when the file is 4 MB or less. When the file is missing, the caption
shows in brackets in its place.

Without a size, the picture is drawn at a whole multiple of its own size, up
to four times, as long as it fits the width of the page, so pixel art stays
sharp. A picture wider than the page shrinks to fit.

Inside a line of text, the same form draws a small picture as tall as the
letters, like an emoji: `Craft it from ![](images/ore.png) Frost Ore.`

When the package is in the online catalog, its page shows before the
download, and the pictures its Markdown files point to go with the page. Each
one has to be 4 MB or less, with a path made of letters, numbers, spaces, `.`,
`_`, `-` and `/`.

### Picture size and placement

Attributes go between braces right after the picture:
`![The boss](images/boss.png){width=50% align=center}`.

| Attribute | |
|---|---|
| `width` or `w` | The width in screen points (`dp`; `px` means the same here), or in `%` of the page's width. |
| `height` or `h` | The height, the same way. With only one of the two, the other follows the picture's proportions; with both, the picture is stretched to them. |
| `align` | `left` (the default), `center` or `right`. |
| `float` | `left` or `right`: the picture goes to that side and the next block, a paragraph, a list or a `::: group`, sits beside it. It takes 40% of the width unless `width` says otherwise, and never more than 60%. |

Shorter forms do the same: `{64x32}` gives width and height, `{x48}` only the
height, `{50%}` or `{120}` the width, and `{center}` the alignment. Attributes
are separated by spaces, commas or semicolons, and `width:50%` is the same as
`width=50%`. A picture is never wider than the page. In a picture inside
text, only sizes in points count, such as `{h=24}`.

### Item and buff icons

`[i:757]` draws, inside the text, the icon of the game's item number 757, the
Terra Blade, and `[b:1]` the icon of buff number 1, Obsidian Skin. The numbers
are the ones in `ItemID` and `BuffID`. A size in braces works as for pictures,
such as `[i:757]{32}`, and tModLoader's forms with options, such as
`[i/s10:757]`, are accepted with the options ignored.

The icons come with Bunny Loader, so they cover the game's own items and
buffs. A mod's item has no number to write here; its icon goes in as a picture
of the package, such as `![](images/glacier-blade.png)`. A number with no
icon shows the tag as it was typed.

### Centered, folded and framed blocks

The blocks between a line `::: name` and a line `:::` take a shape from the
name, and the rest of the opening line is their title:

| Name | |
|---|---|
| `center` | Centers the text and the pictures inside. |
| `spoiler` or `details` | A bar with the title that opens and closes the content with a tap; it starts closed. |
| `group` | Nothing visible: the blocks inside count as one, so a floating picture sits beside all of them. |
| Any other word | A framed panel with the title on top. |

```markdown
::: spoiler How do I start the Frost Moon?
Use a Naughty Present at night.
:::
```

These blocks can go inside one another. The launcher also understands
Portuguese names for the words on this page, such as `centro`, `largura` and
`dica`.

### Version cards in the changelog

In `changelog.md`, a heading of level 1 or 2 that starts with a version number
becomes a card that opens and closes:

```markdown
## 1.2.0 - 2026-12-01 - The winter update
- The Glacier Blade throws three shards.
```

The date, written `YYYY-MM-DD`, and the title after it are optional, and
`v1.2.0` or `[1.2.0]` work as well. The first card starts open, and so does the
card of the installed version, which also gets a **Current** tag. A level-1
heading before the first version, such as `# Changelog`, is hidden, since the
tab already says it.

### A whole description

This `description.md` uses most of the above:

```markdown
::: center
![](images/logo.png){width=80%}
:::

Weapons forged from [c/7FD4FF:everlasting ice]. Every recipe starts with
[i:664] Ice Blocks and a [i:2161] Frost Core.

![The Glacier Blade](images/glacier-blade.gif){float=left width=40%}
::: group
### Glacier Blade
Its hits inflict [b:44] **Frostburn**, and a full swing throws three shards.
- Damage: 58
- Sold by the Goblin Tinkerer
:::

> [!TIP]
> Ice Elementals drop Frost Cores in Hardmode.

::: spoiler Recipes
| Item | Made from |
|---|---|
| Glacier Blade | 20 Ice Blocks, 1 Frost Core |
| Frost Bow | 15 Ice Blocks, 1 Frost Core |
:::
```

<!-- nav -->

---

<p align="center"><a href="Bunny-Loader-vs-tModLoader">← Bunny Loader vs tModLoader</a> &nbsp;·&nbsp; <a href="Log-Messages">Log messages →</a></p>
<!-- /nav -->

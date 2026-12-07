# Templates and Laser Files

## Built-in templates

The app comes with templates for both programs:

| Tag type | Logo spot |
|----------|-----------|
| Basic Number Tag | No |
| Basic Pedigree Tag | No |
| Pedigree + Brand Tag | Yes |
| Blank Brand Tag Opt1 | Yes (needs the Aribau Rounded Bold font) |
| Blank Brand Tag Opt2 | Yes |

LightBurn has separate Mac and Windows template sets, because LightBurn places text slightly differently on each. The app picks the set for the computer it runs on.

## Using your own templates

In Setup, choose **Use my own file/folder…**:

- **xTool:** pick your `.xs` template file.
- **LightBurn:** pick a folder laid out like the built-in one, with `Mac/` and `Windows/` subfolders of `.lbrn2` files.

**Use built-in** switches back.

Your template must keep the same placeholder text so the app knows where each line goes:

| Placeholder | Filled with |
|-------------|-------------|
| `SIRE` (LightBurn: `Sire`) | Top |
| `ID/#` (LightBurn: `ID#`) | Middle |
| `DAM` (LightBurn: `Dam`) | Bottom |
| `####` | Number |
| `Farm Name Goes Here` | Farm Name |
| `LOGO` box | Brand logo |

## Brand logos

- Must be an **SVG made of filled shapes**. An export from xTool Creative Space works.
- It's scaled to fit the template's logo spot and centered.
- Templates with a logo spot won't build without one.

## What goes into the files

**xTool (`.xs`)**

- One canvas per tag, all colors in one file (up to 100 tags per file).
- Text is split into single letters, like xTool's *Split characters*.
- Each color gets its own laser profile; the text and logo use it.

**LightBurn (`.lbrn2`)**

- Up to 12 tags per file, tag *n* on layer C*n*.
- Text stays editable LightBurn text (Helvetica Bold), with a hidden outlined backup copy.
- Empty slots are cleared.

## Not supported yet

- LightBurn: several pages in one file, and the T1 color label.
- PDF order sheets.

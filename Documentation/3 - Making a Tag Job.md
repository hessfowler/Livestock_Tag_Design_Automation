# Making a Tag Job

Everything happens in the **Tag Jobs** tab.

## 1. Home

Shows recent files, with **Open in xTool** and **Show in Finder/Explorer**.

Click **New tag job…** and choose the order sheet (`.xlsx`, `.csv` or `.tsv`). See [Order Sheets](4%20-%20Order%20Sheets.md) for the columns it needs.

## 2. Setup

- Choose **xTool** or **LightBurn**.
- Choose the **tag type** (template): Basic Number Tag, Basic Pedigree Tag, Pedigree + Brand Tag, Blank Brand Tag Opt1 or Opt2.
- If the order has no color column, pick one color for all tags.
- Any colors the app can't match are listed so you can fix them.
- If the tag type has a logo spot, choose the **logo SVG**. See [Templates and Laser Files](5%20-%20Templates%20and%20Laser%20Files.md#brand-logos).

## 3. Gallery

Every tag is drawn exactly as it will go into the laser file. Check them all.

Click a tag to change its text, color or laser settings. Changed settings are marked **CUSTOM OVERRIDE**. You can also save them as that color's new default.

## 4. Save

Click **Looks good — save**. The app writes the laser file(s) and shows them on the Home screen.

If any tag has a problem (missing color, text too long, no logo), **nothing is written** until it's fixed.

### How big orders are split

| Program | Tags per file | File names |
|---------|---------------|------------|
| xTool | 100 (one canvas per tag) | `Name (1 of 2).xs`, `Name (2 of 2).xs` |
| LightBurn | 12 | `Name (1 of 9).lbrn2`, … |

Tags stay in order across the files.

## 5. Burn

- **xTool:** open the `.xs` file. Each canvas is one tag. Processing is already set to *User defining / One by one / By layer ON / Smart ON*, and each color has its own laser profile.
- **LightBurn:** open the `.lbrn2` file. Tag *n* is on layer C*n* with its own settings. Layers 00 and 27 are set not to burn.

The tag outline and the red *Color: …* label are guides only and are not burned.

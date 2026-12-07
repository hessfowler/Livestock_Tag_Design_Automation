# Order Sheets

Order sheets can be Excel (`.xlsx`), `.csv` or `.tsv`. One row is one tag.

## Columns

| Column | Goes on the tag as | Used by |
|--------|--------------------|---------|
| **Top** | Sire line | Pedigree tags |
| **Middle** | ID / number (large) | Pedigree tags |
| **Bottom** | Dam line | Pedigree tags |
| **Number** | The number | Basic Number Tag |
| **Farm Name** | Farm name | Templates with a farm name |
| **Tag Color (dropdown)** | Selects the laser settings | All |

Older column names still work: Sire, ID, Dam, "Top/Sire", and so on.

Example:

| Top | Middle | Bottom | Tag Color (dropdown) |
|-----|--------|--------|----------------------|
| SIRE NAME | 101 | DAM NAME | Red/White |
| SIRE NAME | 102 | DAM NAME | Yellow/Black |

## Rules

- **Blank cell:** that line is left off the tag.
- **Missing column** the template needs: the job is blocked.
- **Notes in [brackets]** are ignored.
- A note row above the headers is fine; the app finds the header row.
- A "Logo (email with this file)" column is treated as a note only.
- Rows with no color and no tag text are skipped.

## Tag colors

- Use the color names from the Tag Color Settings tab, e.g. `Red/White`.
- "Light Green/Black" and "Light Blue/Black" are accepted for Lt. Green and Lt. Blue.
- A bare color like `Red` matches the one color that starts with it (`Red/White`). If two colors start with it, the tag is flagged for you to pick.
- If the sheet has no color column, choose one color for all tags in Setup.

## Text that's too long

- The ID/number is stretched or narrowed to fill the tag width.
- Other text is narrowed only when too long (down to half width). Past that, the tag is refused so you can shorten it.

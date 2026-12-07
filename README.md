# Tag Automation

Desktop app (Electron, Mac and Windows) that turns livestock ear-tag orders into ready-to-burn laser files for **xTool Creative Space** (`.xs`) and **LightBurn** (`.lbrn2`), using per-color laser processing settings.

It is meant to be installed on the **Laser PC**, the computer that runs xTool or LightBurn. Everything it needs and makes stays on that computer.

The app has three tabs:

| Tab | What it does |
|-----|--------------|
| **Tag Jobs** | Import an order sheet, preview every tag, and write the laser files. |
| **Clients & Orders** | Client and order records plus customer emails (replaces the old NocoDB/Airtable setup). |
| **Tag Color Settings** | Edit power, speed, passes and lines/cm for each tag color, per laser software. |

## Download and install

Get the Mac (`.dmg`) or Windows (`.exe`) installer from the [Releases page](../../releases/latest). The installers aren't kept in the repository because they're over GitHub's 100 MB file limit.

User guides are in [`docs/`](docs):

1. [Installing](docs/1%20-%20Installing.md)
2. [Tag Color Settings](docs/2%20-%20Tag%20Color%20Settings.md)
3. [Making a Tag Job](docs/3%20-%20Making%20a%20Tag%20Job.md)
4. [Order Sheets](docs/4%20-%20Order%20Sheets.md)
5. [Templates and Laser Files](docs/5%20-%20Templates%20and%20Laser%20Files.md)
6. [Clients and Orders](docs/6%20-%20Clients%20and%20Orders.md)
7. [Troubleshooting](docs/7%20-%20Troubleshooting.md)

## Building from source

```bash
npm install
npm start          # build + open the app
npm test           # run the tests
npm run typecheck  # TypeScript check only
npm run make-app   # build "Tag Automation.app" on the Desktop (re-run after changes; icon: build/icon.png)
npm run make-dmg   # Mac installer: release/Tag Automation-<version>.dmg
npm run make-exe   # Windows x64 installer: release/Tag Automation Setup <version>.exe (built on the Mac)
```

> This npm version blocks package install scripts, so Electron's app download doesn't unpack on its own. If `npm start` says "Electron failed to install correctly", run `npm install-scripts approve electron` and then `npm rebuild electron`. Or unpack the cached download from `~/Library/Caches/electron` into `node_modules/electron/dist` with `ditto -x -k`, then write `Electron.app/Contents/MacOS/Electron` to `node_modules/electron/path.txt`.

## Tag color laser settings

### Factory defaults

Stored in `src/core/factory-presets.json`, not in code.

| Software | Power % | Speed (mm/s) | Passes | Lines/cm |
|----------|---------|--------------|--------|----------|
| xTool (default) | 100 | 115 | 2 | 100 |
| LightBurn (default) | 100 | 115 | 1 | 100 |

Colors that differ from those defaults:

| Color | xTool | LightBurn |
|-------|-------|-----------|
| Black/White | 115 lines/cm | default |
| Turquoise/Black | 115 lines/cm | default |
| Orange/Black | 115 lines/cm | default |
| White/Black | 1 pass | 2 passes |

All other colors use the defaults: Red/White, Purple/White, Pink/Black, Lt. Green/Black, Lt. Blue/Black, Green/White, Gold/Black, Blue/White, Brown/White, Yellow/Black. "Light Green/Black" and "Light Blue/Black" are accepted as aliases.

### How settings are resolved

- **Precedence:** job/tag override → color preset → software default → nothing. If nothing is found, the tag is blocked; values are never invented.
- A color stores only the values that differ from its software's default.
- A color can be switched off per software (`availableIn`, the "Used" box).
- **LightBurn** lines/cm is written as LightBurn's line interval (100 lines/cm = 0.1 mm).

### Where the operator's settings are saved

`tag-color-presets.json` in Electron's app-data folder (macOS: `~/Library/Application Support/Fowler Tag Automation/`, the app's original name, kept so settings survive the rename). **Export/Import** in the Tag Color Settings tab uses the same format, so it doubles as a backup and a way to copy settings to another computer.

## Workflow (Tag Jobs tab)

1. **Home**: recent files with *Open in xTool* and *Show in Finder*. Click **New tag job…** and pick the order (.xlsx, .csv or .tsv).
2. **Setup**: pick xTool or LightBurn and the tag type (template). If the order has no color column, pick one color for all tags; colors it can't match are listed to fix. Choose the logo SVG if the tag type has a logo spot.
3. **Gallery**: every tag drawn from the exact shapes that go into the file. Click a tag to change its text, color or laser settings (marked CUSTOM OVERRIDE). You can also save those settings as the color's new default.
4. **Looks good — save**: writes the laser file(s). Nothing is written if any tag has a problem.

### Order sheets

- Headers: **Top / Middle / Bottom** (or **Number**) and **Tag Color (dropdown)**. Older names (Sire, ID, Dam, "Top/Sire"…) still work.
- Placeholders are replaced with order fields: `SIRE`→**Top**, `ID/#`→**Middle**, `DAM`→**Bottom**, `####` (Basic Number Tag)→**Number**, `Farm Name Goes Here`→Farm Name. LightBurn placeholders Sire / ID# / Dam map the same way.
- Notes in brackets are ignored, the header row is found even below a note row, the "Logo (email with this file)" column is only a note, and rows with no color and no tag text are skipped (`src/core/orderImport.ts`).
- A **blank cell** leaves that line off the tag. A **missing column** blocks the job.
- A bare tag color ("Red") matches the one configured color starting with it ("Red/White"). If two colors start with it, it's flagged instead.

## Templates

Both template sets are built into the app from `templates/`:

- `templates/xtool/XCS Tag Templates.xs`
- `templates/lightburn/Mac/*.lbrn2` and `templates/lightburn/Windows/*.lbrn2` (the app uses the set for the computer it runs on)

Tag types: Basic Number Tag, Basic Pedigree Tag, Pedigree + Brand Tag, Blank Brand Tag Opt1, Blank Brand Tag Opt2.

To change a template permanently, replace it there and rebuild the app. To use another one without rebuilding, pick *Use my own file/folder…* in Setup (a LightBurn folder needs the same `Mac/` and `Windows/` layout); *Use built-in* switches back.

## xTool output (`.xs`)

- **One file for all colors**, one canvas per tag in order. xTool holds at most **100 canvases per file**, so bigger orders become `Name (1 of 2).xs`, `Name (2 of 2).xs`, 100 tags each.
- Each color (and each custom override) gets its own XCS laser profile. The text and brand logo use it; the tag outline and the red *Color: …* label beside each tag are ignored (not burned).
- Every canvas gets Processing settings *User defining / One by one / By layer ON / Smart ON*.
- Every text box is split into single letters (like xTool's *Split characters*). Letters are drawn from the installed Helvetica Bold; the app checks it matches the template's font first.
- **File mapping:** `.xs` is a zip. In `profiles.json`: `power` = Power %, `speed` = mm/s, `repeat` = passes, `density` = lines/cm.
- **Brand logo:** an SVG made of filled paths (an xTool Creative Space export works), scaled to fit the template's logo spot and centered. Templates with a logo spot refuse to build without one.
- **Layout** (both pedigree templates), measured from reference tags: Sire 7.6 mm letters with the baseline at 53.4 mm; ID 42.6 mm tall filling exactly 68 mm wide; Dam 8.8 mm letters with the baseline at 111.5 mm. On the logo template the logo is a 16.9 mm box at 26.6 mm from the top. The ID is stretched or narrowed to fill the width, but never wider than natural Helvetica. Other text is only narrowed when too long (down to 50%), then refused. These numbers live in `src/xtool/template-fields.json` (`scaleX`, `scaleY`, `baselineMm`, `fill`, `logoBoxes`) and override the XCS placeholders.

## LightBurn output (`.lbrn2`)

- Tag *n* goes to slot *n* and layer C*n*, in order. Colors can be mixed on one page; each layer gets its own tag's power, speed, passes and interval.
- Text stays **live LightBurn text** (Helvetica Bold) at the template's size and spot. Numbers are stretched or narrowed to fill 68 mm; Sire/Dam are narrowed past 64 mm and Farm Name past 72 mm. Each text box gets a freshly drawn backup outline, positioned the way the chosen template set (Mac/Windows) has LightBurn place it.
- The logo is fitted to the template's LOGO box. Empty slots lose their placeholders. Layers 00 and 27 stay non-output.
- Orders over 12 tags are saved as several files of 12, in order: `Name (1 of 9).lbrn2`, …

## Clients & Orders

Served by the app itself on port 8091 (`src/main/crmServer.ts`), on this computer and over Tailscale for phone access (PIN sign-in). Records live only on this computer; Gmail, the PIN and the import can only be changed here, not from a phone. Records are saved to `clients-orders.json` with logos and order files in `client-files/`, both in the app-data folder. Customer emails are sent through Gmail with an app password; Gmail settings are kept in `crm-settings.json`. Existing NocoDB data can be imported once (`src/main/nocodbImport.ts`).

## Project layout

| Path | Contents |
|------|----------|
| `src/core/` | Pure logic with tests: types, settings resolver, color-name matching, preset editing, order import, job plan, CRM records/emails |
| `src/xtool/` | `.xs` writer, text outlines, fonts, logo SVG, preview, `template-fields.json` |
| `src/lightburn/` | `.lbrn2` writer, geometry, XML |
| `src/main/` | Electron main process, preset storage, job runners, CRM server/storage, mailer, preload |
| `src/renderer/` | UI: Tag Jobs (`job.ts`), Tag Color Settings and tabs (`app.ts`), Clients & Orders page (`crm.html`) |
| `templates/` | Built-in xTool and LightBurn templates |
| `test/fixtures/` | Test files (sample logo) |
| `scripts/` | Build helpers for the Mac app and DMG |
| `docs/` | User guides |

## Known gaps

- `Blank Brand Tag Opt1` uses **Aribau Rounded Trial Bold**; only the Regular weight is installed, so that template is refused until the Bold font is installed.
- LightBurn: multiple pages in one file and the T1 color label aren't done yet. Both wait for a multi-page sample saved by LightBurn, so the file format isn't guessed.
- Not built yet: a general layout engine, PDF order import.

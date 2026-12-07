# Tag Color Settings

Every tag color has laser settings for each program (xTool and LightBurn):

| Setting | Meaning |
|---------|---------|
| Power % | Laser power |
| Speed | mm per second |
| Passes | How many times the laser goes over the design |
| Lines/cm | Fill density. In LightBurn this becomes the line interval (100 lines/cm = 0.1 mm) |

Edit them in the **Tag Color Settings** tab.

## Factory defaults

These are the settings a new install starts with. **Test them on your own laser and tags and adjust.** Different lasers and tag brands need different settings.

| Program | Power % | Speed (mm/s) | Passes | Lines/cm |
|---------|---------|--------------|--------|----------|
| xTool | 100 | 115 | 2 | 100 |
| LightBurn | 100 | 115 | 1 | 100 |

Colors that differ from those defaults:

| Color | xTool | LightBurn |
|-------|-------|-----------|
| Black/White | 115 lines/cm | default |
| Turquoise/Black | 115 lines/cm | default |
| Orange/Black | 115 lines/cm | default |
| White/Black | 1 pass | 2 passes |

All other colors use the defaults: Red/White, Purple/White, Pink/Black, Lt. Green/Black, Lt. Blue/Black, Green/White, Gold/Black, Blue/White, Brown/White, Yellow/Black.

## How the app picks a setting

For each tag, the app uses the first value it finds:

1. A **custom override** set on that tag in the Gallery
2. The **color's** own setting
3. The **program default**

If none is found, the tag is blocked. The app never guesses a laser setting.

A color stores only the values that differ from the program default. If you change the default, every color without its own value follows it.

## Turning a color off

Untick **Used** for a color to hide it for that program. For example, a color you only burn on the xTool can be switched off for LightBurn.

## Backups

**Export presets…** saves all your color settings to a file. **Import presets…** loads them back, on the same or another computer. Do this after you dial in your settings.

The live settings are stored in `tag-color-presets.json`:

- **Mac:** `~/Library/Application Support/Fowler Tag Automation/`
- **Windows:** `%APPDATA%\Fowler Tag Automation\`

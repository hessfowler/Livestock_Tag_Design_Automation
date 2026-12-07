# Troubleshooting

| Problem | Fix |
|---------|-----|
| Mac: "Apple could not verify…" | Right-click the app → **Open** → **Open**. Or System Settings → Privacy & Security → **Open Anyway**. |
| Windows: "Windows protected your PC" | Click **More info** → **Run anyway**. |
| A tag is blocked: no laser setting | The color has no value and neither does the program default. Fill it in under Tag Color Settings. |
| A color isn't matched | Use the exact name from Tag Color Settings, or fix it in Setup. A bare name like `Red` fails if two colors start with it. |
| A color is missing for xTool or LightBurn | Its **Used** box is unticked for that program in Tag Color Settings. |
| "Missing column" | The order sheet doesn't have a column the template needs. See [Order Sheets](4%20-%20Order%20Sheets.md). |
| Text refused as too long | Shorten it in the sheet or in the Gallery. |
| Font error / template refused | Install Helvetica Bold (Windows). Blank Brand Tag Opt1 also needs Aribau Rounded **Bold**. |
| Logo template won't build | Choose a logo SVG in Setup. |
| Logo looks wrong or empty | The SVG must be filled shapes, not lines or embedded pictures. Export it from xTool Creative Space. |
| Emails aren't sent | Set up Gmail in Clients & Orders → Setup with an app password, not your normal password. |
| Phone can't connect | Check Tailscale is on for both the phone and the Laser PC, and Tag Automation is open on the Laser PC. |
| Lost settings after reinstalling | Use **Import presets…** with your exported file. Settings normally survive reinstalls. |

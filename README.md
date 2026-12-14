<div align="right"><b>English</b> · <a href="README.zh-CN.md">中文说明</a></div>

# Vice City Photo Album

A single-file web tool that extracts and exports the in-game phone photos from GTA VI fan-port save folders (VODKA / LarpCity line), as original JPGs — no re-encoding, no quality loss.

Pure frontend: one HTML file, zero dependencies, no build step, no backend. Double-click it and it works, or use the hosted version.

![Empty state](docs/ui.png)

## What it does

- Scans a save's `storage` folder for photo slot files (`GA411_` / `GA412_` / `GA811_` / `GA812_` prefixes)
- Carves the embedded original JPEG out of each slot (byte-for-byte, highest possible fidelity)
- Preview, landscape/square filters, sort by in-game shot time or by name
- Multi-select + select-all + batch export to a folder of your choice (one dialog, once)
- **Favorites**: keep the original JPG bytes inside your browser — they survive save switches and restarts
- **Exported badge**: photos you've exported through this tool get a small tag, so you don't export twice

## Browser support (tested)

| Browser | Status | Notes |
|---|---|---|
| Chrome / Edge (desktop) | ✅ Full | Native folder access, remembered across visits, batch export to a folder in one dialog |
| Firefox (desktop) | ⚠️ Works (degraded) | Classic folder-picker fallback: re-pick the folder each session, exports arrive as individual downloads |
| Safari (macOS) | ⚠️ Works (degraded) | Same fallback path |
| Opera / other Chromium | ✅ Full | Same engine as Chrome |
| Mobile browsers | ⚠️ Works (degraded) | Same fallback path |

"Degraded" means everything works — browsing, previews, favorites, filters, sorting, single/batch export — except two things only modern Chromium can do: remembering the folder across sessions, and writing exports straight into a folder you pick once (degraded export = sequential downloads, which browsers handle fine).

## How to use

1. Open `index.html` in **Chrome or Edge** (or the hosted page)
2. Click **Connect save folder** and pick the `storage` folder inside your save
3. Can't find it? Click the collapsed guide on the empty state for a 4-step walkthrough

Save folder layout (relative path, works on any machine):

```
<save root>/data/<numeric id>/storage/
```

You should see files like `GA411_...` / `GA412_...` / `GA811_...` / `GA812_...` inside. **Pick the `storage` folder itself, not its parent.**

## Good to know

- **Asked to re-authorize every time you open the tool?** From Chrome/Edge 122, the permission popup offers **"Allow on every visit"** — tick it and the browser remembers, no more prompts. Older versions ask once per session; that's the browser's security model, not a bug.
- **Local and hosted versions don't share data.** Browser storage is per-origin: `file://` and `https://…github.io` are different origins, so favorites and the remembered folder are separate — pick the folder again, once, per version.
- **Favorites live in your browser** (IndexedDB). Clearing browser data clears them. For a durable backup, use Export.
- **No network.** Photos only move between your browser and your disk. The tool has no server and uploads nothing.
- Data notes: slots are 960×536 (landscape) and 536×536 (square); no evidence the save format ever produces portrait shots, so there is no portrait filter.

## Format notes (from hands-on analysis)

- Slot files start with an `ASAV` header (`41534156`); JPEG data starts at offset `396` (0x18C)
- JPEG extent: from the first `FF D8 FF` to the last `FF D9`
- A JSON blob (in-game shoot time, dimensions, uid) sits in the zero-padding tail after the JPEG — the "newest" sort uses the in-game time
- In Chrome/Edge, `Uint8Array.indexOf(Uint8Array)` is unreliable — scan for `FFD8FF` byte by byte
- On `file://`, `isSecureContext === true`, so `showDirectoryPicker` is available

## Author & license

Made by **chakbing** · <https://github.com/chakbing>

Code under the [MIT License](LICENSE).

## Disclaimer

This is an **unofficial, non-commercial fan project**, not affiliated with, endorsed by, or sponsored by Rockstar Games, Take-Two Interactive, or any subsidiaries.

Grand Theft Auto, GTA, GTA VI, Vice City, Leonida and related names/marks are trademarks of their respective owners. This project does not include or distribute any Rockstar game files, textures, music, fonts, or official assets; all visuals in the UI are drawn in code.

Use requires a legitimately owned copy of the game, and compliance with local law and the game's terms of service.

# RemeyTools

**Small, fast, native Windows tools I made because the ones I had kept getting in my way.**

| Tool | What it does | Measured |
| --- | --- | --- |
| [QuickSnap](https://github.com/RemusZapodeanu/QuickSnap) | Region screenshot straight to the clipboard | Screens start dimming within 25 ms; about 4 MB of private memory |
| [Searchy](https://github.com/RemusZapodeanu/Searchy) | A search bar for apps, files, folders and Windows settings | About 10 ms to search ~970,000 files and folders with all 32 CPU threads at 100% |
| [Vitals](https://github.com/RemusZapodeanu/Vitals) | Temperatures and sensors, with no update prompts | About 14 MB of private memory |

Native C++ / Win32, one `.exe` under 1 MB each, no telemetry. The interfaces are in Romanian.

Vitals reads AMD hardware only and needs the [PawnIO](https://pawnio.eu) driver for the processor temperature; see its README for what it supports.

Figures measured on the author's PC (Ryzen 9 9950X); yours will vary.

made by Remey

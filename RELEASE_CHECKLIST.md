# Owner release checklist

- [x] Owner approved the Pokédex Helper name and unofficial-project disclaimer.
- [x] Record MIT for original application code, CC0 for original artwork and separate upstream notices.
- [ ] Review the exact source tarball and its .files.txt manifest. Use a fresh repository made from the reviewed archive. The earlier private Git history contains previously tracked sprite assets and a research archive.
- [ ] Review the ZIP, SHA-256, bundled notices and clean first-run behavior. The release source list excludes ROMs, BIOS, SAVs, personal backups, browser profiles, emulator binaries, diagnostic logs, downloaded research, local tools and old sprite sheets.
- [x] In-game saves, resuming play, and Platinum registration: working per maintainer confirmation.
- [x] Trades and Pal Park: working per maintainer confirmation in their setup.
- [x] Portable auto-update: working per maintainer confirmation.
- [x] Version 1.2.2 approved and published with Windows and Linux portable builds.

These are project status notes, not a platform-by-platform test report. Recheck the relevant items when changing save handling, emulator integration, or packaging.

## Asset inventory

All paths below are relative to runtime/resources/app/art. Route stage IDs select plates in field-art.js. Section thumbnails remain visible when collapsed. The campaign and current-stage summaries follow the active route. The search empty state uses grassland.

| File | Examples in the route |
| --- | --- |
| grassland.svg | Twinleaf, Solaceon and evolution goals |
| woodland.svg | Floaroma to Eterna and HG/SS |
| cave.svg | Victory Road and Pearl |
| coast.svg | Pastoria, Canalave and FireRed/LeafGreen |
| mountain.svg | Spear Pillar and Diamond |
| snow.svg | Snowpoint approach |
| volcano.svg | Emerald and Stark Mountain postgame |
| ruins.svg | Old Chateau, legendary postgame and historical events |

symbols.svg contains grass, cave, water, fishing, honey, headbutt, evolution, egg, trade, gift, special, event, sync, backup, restore, launch, route, settings, upload and download. Their consumers are acquisition rows, synchronization status, sidebar actions and the backup history. notebook.svg appears in the sidebar. notebook.ico supplies the Windows window and EXE icon at 16, 24, 32, 48, 64, 128 and 256 pixels.

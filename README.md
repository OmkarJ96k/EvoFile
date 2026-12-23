# EvoFile

Lua patch files by region/variant.

| Folder | Variant | Bundle ID |
|---|---|---|
| `VIETNAM/` | PUBG Mobile Vietnam (VNG) | `vn.vng.pubgmobile` |
| `GLOBAL/` | PUBG Mobile Global | `com.tencent.ig` |
| `KORIAN/` | PUBG Mobile Korea | `com.pubg.krmobile` |
| `TAIWAN/` | PUBG Mobile Taiwan | `com.rekoo.pubgm` |
| `EVOLUTION-repo/` | BGMI | `com.pubg.imobile` |
| `PUBG-FLASH/` | PUBG Mobile Flash | `com.tencent.igfit` |
| `BGMI-AIR/` | BGMI Air | `com.krafton.bgmilite` |

Each version folder holds `config.json` and `1.lua`. The app reads
`config.json` to find the Lua file, its download URL and the target path inside
the game's data container. Identical copies of `1.lua` are kept in the
repository root and in every version folder.

All seven game versions — including their main card and the BRUTAL / SAFE /
YOUTUBER cards — use:

- `fileName`: `1.lua`
- `targetPath`: `Documents/@1/`
- installed path: `Documents/@1/1.lua`

The app creates the `@1` folder inside the game's Documents folder when it is
missing. An existing target file is backed up before it is replaced.

Current file: `1.lua` — 487082 bytes, SHA-256
`f491361db893ef4c3e3098f9f4b6c0ded8b993ef8b2163e7935ff8787cfd7104`.

## Updating

1. Replace `1.lua` in the repository root and in every version folder.
2. Keep `fileName` set to `1.lua`, `targetPath` set to `Documents/@1/`, and
   `targetBundleID` equal to the game's bundle ID.
3. Opening a game page rechecks the config and remote file. A changed version,
   size or ETag makes the patch installable again.

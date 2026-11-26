# Yu-Gi-Oh! Duel Monsters GX - Mezase Duel King!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BYGJ-r0-6475f01cdc5618d0.html)** · **[Save Format Map](Yu-Gi-Oh-Duel-Monsters-GX-Mezase-Duel-King-Save-map)**

- **Full Release Title:** Yu-Gi-Oh! Duel Monsters GX - Mezase Duel King! (Japan)
- **Game Code / Family:** `BYGJ` / `BYG`
- **Release Key:** `BYGJ-r0-6475f01cdc5618d0`
- **Engine / SDK Community:** `comm-014`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BYGJ-r0-6475f01cdc5618d0-boot.png) ![Loaded](screenshots/BYGJ-r0-6475f01cdc5618d0-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Yu-Gi-Oh! Duel Monsters GX - Mezase Duel King! Save Map](Yu-Gi-Oh-Duel-Monsters-GX-Mezase-Duel-King-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/yu-gi-oh-duel-monsters-gx-mezase-duel-king/yu-gi-oh-duel-monsters-gx-mezase-duel-king.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/yu-gi-oh-duel-monsters-gx-mezase-duel-king/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `21` · **Caller Chains:** `8` · **Python-Verified Checksums:** `2`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BYGE` (`BYGE-r0-0c2f606986c84d58`, header family `BYG`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 5,882,956 B (5.61 MiB) (17.53%) | 2,780 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 27,671,476 B (26.39 MiB) (82.47%) | 2,721 |
| **Total ROM Size** | 33,554,432 B (32.00 MiB) | 5,501 |
| **Coverage %** | **17.53%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,654 / 5,501 (48.25%) | — |

- **Top Identified Formats:** `audio.konami-sample` (209 · 4,809,324 B (4.59 MiB)) · `gfx.gba-palette` (2,570 · 1,073,440 B (1.02 MiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x010401FC` | 16,514,564 B (15.75 MiB) | `7.569` bits/B | 1 |
| `0x007A8820` | 149,236 B (145.7 KiB) | `7.884` bits/B | 0 |
| `0x00F5A0BC` | 105,736 B (103.3 KiB) | `7.430` bits/B | 0 |
| `0x00BAA728` | 72,600 B (70.9 KiB) | `5.822` bits/B | 0 |
| `0x00B87EA8` | 65,024 B (63.5 KiB) | `5.894` bits/B | 0 |

- **Download Asset Map:** [`BYGE-r0-0c2f606986c84d58.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BYGE-r0-0c2f606986c84d58.asset-map.json.gz) (345,205 B (337.1 KiB))

```sh
gzip -dk BYGE-r0-0c2f606986c84d58.asset-map.json.gz && gbakit map verify rom.gba BYGE-r0-0c2f606986c84d58.asset-map.json
gbakit assets export rom.gba --asset-map BYGE-r0-0c2f606986c84d58.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`8,382` ASCII strings · `33` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `1` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `59` ROM pointer tables (`≥32` entries, `5` `≥200`) · `973` relative `u32` TOCs · `198` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x027c2c`, `0x0c7cf8`, `0x0dbc60` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0dd54c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x24a118`, `0x378a82`, `0x38dd1e`, `0x1832d7c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

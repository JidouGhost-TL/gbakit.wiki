# ESPN X-Games Skateboarding

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AXSP-r0-48a6a7bf74872ba1.html)** · **[Save Format Map](ESPN-X-Games-Skateboarding-Save-map)**

- **Full Release Title:** ESPN X-Games Skateboarding (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `AXSP` / `AXS`
- **Release Key:** `AXSP-r0-48a6a7bf74872ba1`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AXSP-r0-48a6a7bf74872ba1-boot.png) ![Loaded](screenshots/AXSP-r0-48a6a7bf74872ba1-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[ESPN X-Games Skateboarding Save Map](ESPN-X-Games-Skateboarding-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/espn-x-games-skateboarding/espn-x-games-skateboarding.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/espn-x-games-skateboarding/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `15` · **Caller Chains:** `3` · **Python-Verified Checksums:** `2`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AXSE` (`AXSE-r0-dda490a021f2e083`, header family `AXS`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,016,364 B (992.5 KiB) (12.12%) | 2,895 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 120,000 B (117.2 KiB) (1.43%) | 1 |
| **Unknown** | 7,252,244 B (6.92 MiB) (86.45%) | 2,833 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 5,729 |
| **Coverage %** | **13.55%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,873 / 5,729 (50.15%) | — |

- **Top Identified Formats:** `audio.konami-sample` (99 · 753,897 B (736.2 KiB)) · `gfx.gba-palette` (2,794 · 243,968 B (238.2 KiB)) · `compress.bios-rle` (1 · 18,307 B (17.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0056BD40` | 2,584,064 B (2.46 MiB) | `5.981` bits/B | 0 |
| `0x001DCD18` | 59,776 B (58.4 KiB) | `4.560` bits/B | 0 |
| `0x00261F28` | 47,128 B (46.0 KiB) | `6.482` bits/B | 0 |
| `0x0020C154` | 40,264 B (39.3 KiB) | `7.210` bits/B | 0 |
| `0x001B8184` | 38,984 B (38.1 KiB) | `7.171` bits/B | 0 |

- **Download Asset Map:** [`AXSE-r0-dda490a021f2e083.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AXSE-r0-dda490a021f2e083.asset-map.json.gz) (352,487 B (344.2 KiB))

```sh
gzip -dk AXSE-r0-dda490a021f2e083.asset-map.json.gz && gbakit map verify rom.gba AXSE-r0-dda490a021f2e083.asset-map.json
gbakit assets export rom.gba --asset-map AXSE-r0-dda490a021f2e083.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`28` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `9` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `75` ROM pointer tables (`≥32` entries, `3` `≥200`) · `12` relative `u32` TOCs · `463` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0cd982`, `0x0fd29e`, `0x0fef66`, `0x10393c` · ARM SWI 0x25 (`0xEF000025`): `0x4b4130`, `0x639530`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

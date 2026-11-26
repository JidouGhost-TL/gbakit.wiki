# Dragon Ball Z - Taiketsu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BDBE-r0-544c79fed8695745.html)**

- **Full Release Title:** Dragon Ball Z - Taiketsu (USA)
- **Game Code / Family:** `BDBE` / `BDB`
- **Release Key:** `BDBE-r0-544c79fed8695745`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BDBE-r0-544c79fed8695745-boot.png) ![Loaded](screenshots/BDBE-r0-544c79fed8695745-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x086fde38)
- **Button Sequence:** `DOWN, DOWN, UP, R, L, R`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x0300148D` · **ROM Table Address:** `0x086fde38`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BDBE
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `203` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 437,818 B (427.6 KiB) (5.22%) | 1,047 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 64,191 B (62.7 KiB) (0.77%) | 1 |
| **Unknown** | 7,886,599 B (7.52 MiB) (94.02%) | 771 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,819 |
| **Coverage %** | **5.98%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,239 / 1,819 (68.11%) | — |

- **Top Identified Formats:** `audio.engine-sw-sample` (48 · 297,126 B (290.2 KiB)) · `gfx.gba-palette` (997 · 140,384 B (137.1 KiB)) · `gba.rom-header` (1 · 192 B) · `compress.bios-huffman` (1 · 116 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00212473` | 6,152,398 B (5.87 MiB) | `5.671` bits/B | 0 |
| `0x0008F900` | 1,098,696 B (1.05 MiB) | `6.918` bits/B | 1 |
| `0x001DF778` | 161,336 B (157.6 KiB) | `6.982` bits/B | 0 |
| `0x0001F040` | 54,832 B (53.5 KiB) | `6.513` bits/B | 0 |
| `0x00067570` | 29,920 B (29.2 KiB) | `6.381` bits/B | 0 |

- **Download Asset Map:** [`BDBE-r0-544c79fed8695745.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BDBE-r0-544c79fed8695745.asset-map.json.gz) (106,724 B (104.2 KiB))

```sh
gzip -dk BDBE-r0-544c79fed8695745.asset-map.json.gz && gbakit map verify rom.gba BDBE-r0-544c79fed8695745.asset-map.json
gbakit assets export rom.gba --asset-map BDBE-r0-544c79fed8695745.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`11` ASCII strings · `11` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `7` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `23` ROM pointer tables (`≥32` entries, `3` `≥200`) · `69` relative `u32` TOCs · `188` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x7062c0`, `0x768916`, `0x797582`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Neoromance Game - Harukanaru Toki no Naka de

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ARNJ-r0-2e1893a8adbad391.html)**

- **Full Release Title:** Neoromance Game - Harukanaru Toki no Naka de (Japan)
- **Game Code / Family:** `ARNJ` / `ARN`
- **Release Key:** `ARNJ-r0-2e1893a8adbad391`
- **Engine / SDK Community:** `comm-013`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ARNJ-r0-2e1893a8adbad391-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0805d668)
- **Button Sequence:** `R, R, A, A, DOWN, DOWN`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03007C88` · **ROM Table Address:** `0x0805d668`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ARNJ
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1906` · RLE (`0x30`): `0` · Compressed Pointer Tables: `6` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `ARNJ` (`ARNJ-r1-7d82a3da02e205b5`, header family `ARN`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 4,833,205 B (4.61 MiB) (57.62%) | 2,391 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 49,256 B (48.1 KiB) (0.59%) | 1 |
| **Unknown** | 3,506,147 B (3.34 MiB) (41.80%) | 1,937 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,329 |
| **Coverage %** | **58.20%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,426 / 4,329 (56.04%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (2,001 · 4,804,347 B (4.58 MiB)) · `gfx.gba-palette` (388 · 27,776 B (27.1 KiB)) · `compress.bios-huffman` (1 · 890 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0016D420` | 281,312 B (274.7 KiB) | `6.337` bits/B | 0 |
| `0x00714020` | 268,508 B (262.2 KiB) | `7.088` bits/B | 0 |
| `0x000E1338` | 265,720 B (259.5 KiB) | `6.553` bits/B | 0 |
| `0x006CDD2C` | 221,908 B (216.7 KiB) | `6.982` bits/B | 0 |
| `0x000A2C4C` | 216,048 B (211.0 KiB) | `5.361` bits/B | 0 |

- **Download Asset Map:** [`ARNJ-r1-7d82a3da02e205b5.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ARNJ-r1-7d82a3da02e205b5.asset-map.json.gz) (196,254 B (191.7 KiB))

```sh
gzip -dk ARNJ-r1-7d82a3da02e205b5.asset-map.json.gz && gbakit map verify rom.gba ARNJ-r1-7d82a3da02e205b5.asset-map.json
gbakit assets export rom.gba --asset-map ARNJ-r1-7d82a3da02e205b5.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`190` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `22` · Huffman `0x13`: `13` · RLE `0x14/15`: `29`
- **Scene & Packaging Footprint:** `19` ROM pointer tables (`≥32` entries, `6` `≥200`) · `4` relative `u32` TOCs · `145` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x001b20`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0cf358`, `0x116086`, `0x116292`, `0x13daac`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

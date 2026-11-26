# Tokyo Xtreme Racer Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BTZE-r0-fd9542217ea2f00c.html)**

- **Full Release Title:** Tokyo Xtreme Racer Advance (USA)
- **Game Code / Family:** `BTZE` / `BTZ`
- **Release Key:** `BTZE-r0-fd9542217ea2f00c`
- **Engine / SDK Community:** `comm-026`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BTZE-r0-fd9542217ea2f00c-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x083c1284)
- **Button Sequence:** `LEFT, A, DOWN, B, UP, SELECT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03007427` · **ROM Table Address:** `0x083c1284`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BTZE
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 84,096 B (82.1 KiB) (2.01%) | 238 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 122,220 B (119.4 KiB) (2.91%) | 1 |
| **Unknown** | 3,987,988 B (3.80 MiB) (95.08%) | 220 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 459 |
| **Coverage %** | **4.92%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 267 / 459 (58.17%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (237 · 83,904 B (81.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0021004C` | 433,272 B (423.1 KiB) | `6.410` bits/B | 0 |
| `0x00090B08` | 388,352 B (379.2 KiB) | `3.308` bits/B | 1 |
| `0x000F0C08` | 360,688 B (352.2 KiB) | `4.602` bits/B | 0 |
| `0x0004E3AC` | 266,324 B (260.1 KiB) | `2.385` bits/B | 0 |
| `0x003844DC` | 212,636 B (207.7 KiB) | `6.733` bits/B | 0 |

- **Download Asset Map:** [`BTZE-r0-fd9542217ea2f00c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BTZE-r0-fd9542217ea2f00c.asset-map.json.gz) (28,928 B (28.2 KiB))

```sh
gzip -dk BTZE-r0-fd9542217ea2f00c.asset-map.json.gz && gbakit map verify rom.gba BTZE-r0-fd9542217ea2f00c.asset-map.json
gbakit assets export rom.gba --asset-map BTZE-r0-fd9542217ea2f00c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`94` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `9` ROM pointer tables (`≥32` entries, `3` `≥200`) · `0` relative `u32` TOCs · `254` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0147cc`, `0x01495c`, `0x014b20` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x014b18`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

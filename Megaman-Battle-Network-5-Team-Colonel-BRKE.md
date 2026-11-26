# Megaman - Battle Network 5 - Team Colonel

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BRKE-r0-7df7cf6ac0236351.html)**

- **Full Release Title:** Megaman - Battle Network 5 - Team Colonel (USA) (Virtual Console)
- **Game Code / Family:** `BRKE` / `BRK`
- **Release Key:** `BRKE-r0-7df7cf6ac0236351`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BRKE-r0-7df7cf6ac0236351-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08134834)
- **Button Sequence:** `A, B, SELECT, START, LEFT, RIGHT, UP, DOWN, L, R`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03003151` · **ROM Table Address:** `0x08134834`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BRKE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BRKE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BRKE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1184` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BRKE` (`BRKE-r0-d4b7aefc3918c9f8`, header family `BRK`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 519,902 B (507.7 KiB) (6.20%) | 2,533 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 10,376 B (10.1 KiB) (0.12%) | 1 |
| **Unknown** | 7,858,330 B (7.49 MiB) (93.68%) | 2,315 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,849 |
| **Coverage %** | **6.32%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,614 / 4,849 (53.91%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (337 · 294,230 B (287.3 KiB)) · `gfx.gba-palette` (2,192 · 217,504 B (212.4 KiB)) · `compress.bios-huffman` (2 · 5,000 B (4.9 KiB)) · `audio.m4a-song-table` (1 · 2,976 B (2.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0055D0C4` | 407,100 B (397.6 KiB) | `6.103` bits/B | 0 |
| `0x007A121F` | 378,201 B (369.3 KiB) | `6.658` bits/B | 0 |
| `0x005C23B8` | 324,472 B (316.9 KiB) | `6.194` bits/B | 0 |
| `0x006888A8` | 162,084 B (158.3 KiB) | `5.841` bits/B | 0 |
| `0x00157BFC` | 135,316 B (132.1 KiB) | `6.508` bits/B | 0 |

- **Download Asset Map:** [`BRKE-r0-d4b7aefc3918c9f8.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BRKE-r0-d4b7aefc3918c9f8.asset-map.json.gz) (287,189 B (280.5 KiB))

```sh
gzip -dk BRKE-r0-d4b7aefc3918c9f8.asset-map.json.gz && gbakit map verify rom.gba BRKE-r0-d4b7aefc3918c9f8.asset-map.json
gbakit assets export rom.gba --asset-map BRKE-r0-d4b7aefc3918c9f8.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x26) (`4` ASCII strings · `5` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `4` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `71` ROM pointer tables (`≥32` entries, `9` `≥200`) · `33` relative `u32` TOCs · `192` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **e-Reader Link**, **Battle Chip Gate**, **Wireless Adapter (RFU_V1024)**
- **e-Reader Link:** Game-side e-Reader Link / Card-e compatible title
- **Battle Chip Gate:** Capcom Battle / Progress / Beast Chip Gate link-port toy adapter
- **Wireless Adapter (RFU_V1024):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1024` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x1431b0`, `0x143270`, `0x14340c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x14327c`, `0x143898`, `0x14398c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x1bc670`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x1bc67c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x1bc688`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x185406`, `0x185e52`, `0x1a4312`, `0x1b6cec` · SDK signatures: `MBOOT` at `0x1bc680`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

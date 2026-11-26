# Megaman - Battle Network 4 - Blue Moon

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B4BE-r0-63ea187c792f4bfc.html)**

- **Full Release Title:** Megaman - Battle Network 4 - Blue Moon (USA)
- **Game Code / Family:** `B4BE` / `B4B`
- **Release Key:** `B4BE-r0-63ea187c792f4bfc`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/B4BE-r0-63ea187c792f4bfc-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0804814c)
- **Button Sequence:** `A, B, SELECT, START, LEFT, RIGHT, UP, DOWN, L, R`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03002244` · **ROM Table Address:** `0x0804814c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B4BE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/B4BE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/B4BE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1096` · RLE (`0x30`): `0` · Compressed Pointer Tables: `6` · SDK Save Tags: `SRAM_V113`, `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 842,740 B (823.0 KiB) (10.05%) | 2,330 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 35,940 B (35.1 KiB) (0.43%) | 1 |
| **Unknown** | 7,509,928 B (7.16 MiB) (89.53%) | 2,048 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,379 |
| **Coverage %** | **10.47%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,412 / 4,379 (55.08%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (452 · 529,159 B (516.8 KiB)) · `gfx.gba-palette` (1,873 · 254,336 B (248.4 KiB)) · `compress.bios-rle` (1 · 36,363 B (35.5 KiB)) · `compress.bios-huffman` (2 · 19,034 B (18.6 KiB)) · `audio.m4a-song-table` (1 · 3,656 B (3.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00162780` | 408,864 B (399.3 KiB) | `7.414` bits/B | 0 |
| `0x001DB24C` | 179,812 B (175.6 KiB) | `7.483` bits/B | 0 |
| `0x00113AA4` | 169,748 B (165.8 KiB) | `7.474` bits/B | 0 |
| `0x00323A48` | 157,572 B (153.9 KiB) | `7.039` bits/B | 0 |
| `0x00640020` | 131,076 B (128.0 KiB) | `5.978` bits/B | 0 |

- **Download Asset Map:** [`B4BE-r0-63ea187c792f4bfc.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B4BE-r0-63ea187c792f4bfc.asset-map.json.gz) (262,704 B (256.5 KiB))

```sh
gzip -dk B4BE-r0-63ea187c792f4bfc.asset-map.json.gz && gbakit map verify rom.gba B4BE-r0-63ea187c792f4bfc.asset-map.json
gbakit assets export rom.gba --asset-map B4BE-r0-63ea187c792f4bfc.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x26) (`8` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `16` · RLE `0x14/15`: `26`
- **Scene & Packaging Footprint:** `61` ROM pointer tables (`≥32` entries, `4` `≥200`) · `21` relative `u32` TOCs · `271` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **e-Reader Link**, **Battle Chip Gate**
- **e-Reader Link:** Game-side e-Reader Link / Card-e compatible title
- **Battle Chip Gate:** Capcom Battle / Progress / Beast Chip Gate link-port toy adapter
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x110c84`, `0x110d44`, `0x110ed0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x110d50`, `0x11135c`, `0x111450`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0b1840`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x5d8ae8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x03de74`, `0x03de78`, `0x03de7c`, `0x03de80`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

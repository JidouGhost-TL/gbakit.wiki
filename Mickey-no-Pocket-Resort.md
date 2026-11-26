# Mickey no Pocket Resort

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BM4J-r0-ebc7c794f288b2dd.html)**

- **Full Release Title:** Mickey no Pocket Resort (Japan)
- **Game Code / Family:** `BM4J` / `BM4`
- **Release Key:** `BM4J-r0-ebc7c794f288b2dd`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BM4J-r0-ebc7c794f288b2dd-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080366e4)
- **Button Sequence:** `UP, DOWN, LEFT, RIGHT, A, B, L, R, START, SELECT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03000018` · **ROM Table Address:** `0x080366e4`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BM4J
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `138` · RLE (`0x30`): `0` · Compressed Pointer Tables: `16` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,287,005 B (1.23 MiB) (15.34%) | 929 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,667,792 B (1.59 MiB) (19.88%) | 1 |
| **Unknown** | 5,433,811 B (5.18 MiB) (64.78%) | 828 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,758 |
| **Coverage %** | **35.22%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 980 / 1,758 (55.75%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (134 · 850,085 B (830.2 KiB)) · `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `gfx.gba-palette` (791 · 173,632 B (169.6 KiB)) · `audio.m4a-song-table` (1 · 880 B) · `gba.rom-header` (1 · 192 B) · `studio.is-asc03` (1 · 72 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0053A828` | 417,792 B (408.0 KiB) | `4.845` bits/B | 1 |
| `0x00154020` | 280,892 B (274.3 KiB) | `7.421` bits/B | 0 |
| `0x0037A9D8` | 202,752 B (198.0 KiB) | `1.032` bits/B | 2 |
| `0x0034A1B8` | 198,656 B (194.0 KiB) | `1.126` bits/B | 2 |
| `0x0011E48C` | 163,736 B (159.9 KiB) | `6.625` bits/B | 8 |

- **Download Asset Map:** [`BM4J-r0-ebc7c794f288b2dd.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BM4J-r0-ebc7c794f288b2dd.asset-map.json.gz) (105,455 B (103.0 KiB))

```sh
gzip -dk BM4J-r0-ebc7c794f288b2dd.asset-map.json.gz && gbakit map verify rom.gba BM4J-r0-ebc7c794f288b2dd.asset-map.json
gbakit assets export rom.gba --asset-map BM4J-r0-ebc7c794f288b2dd.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`15` ASCII strings · `200` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `27` · LZ77 `0x11/12`: `38` · Huffman `0x13`: `19` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `47` ROM pointer tables (`≥32` entries, `2` `≥200`) · `1` relative `u32` TOCs · `347` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x003b88`, `0x003bc0`, `0x003d20` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000814`, `0x003fb4`, `0x02cb04`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x02fbce`, `0x0929c2`, `0x0fbf5a`, `0x1132da`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

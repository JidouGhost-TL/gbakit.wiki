# Pinky Monkey Town

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/APNJ-r0-d8b60a1934e34dcc.html)**

- **Full Release Title:** Pinky Monkey Town (Japan)
- **Game Code / Family:** `APNJ` / `APN`
- **Release Key:** `APNJ-r0-d8b60a1934e34dcc`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/APNJ-r0-d8b60a1934e34dcc-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08226168)
- **Button Sequence:** `R, SELECT, UP, B, START, DOWN`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x0300562F` · **ROM Table Address:** `0x08226168`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify APNJ
```

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 698,275 B (681.9 KiB) (16.65%) | 742 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,938,592 B (1.85 MiB) (46.22%) | 1 |
| **Unknown** | 1,557,437 B (1.49 MiB) (37.13%) | 627 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,370 |
| **Coverage %** | **62.87%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 767 / 1,370 (55.99%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (214 · 608,931 B (594.7 KiB)) · `gfx.gba-palette` (525 · 81,600 B (79.7 KiB)) · `rom.multiboot` (1 · 7,240 B (7.1 KiB)) · `audio.m4a-song-table` (1 · 312 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001A9984` | 248,188 B (242.4 KiB) | `7.098` bits/B | 1 |
| `0x0020C5C4` | 93,552 B (91.4 KiB) | `6.811` bits/B | 0 |
| `0x001EE158` | 79,624 B (77.8 KiB) | `5.662` bits/B | 2 |
| `0x0015191F` | 62,977 B (61.5 KiB) | `6.347` bits/B | 0 |
| `0x000A0618` | 55,040 B (53.8 KiB) | `2.370` bits/B | 0 |

- **Download Asset Map:** [`APNJ-r0-d8b60a1934e34dcc.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/APNJ-r0-d8b60a1934e34dcc.asset-map.json.gz) (75,821 B (74.0 KiB))

```sh
gzip -dk APNJ-r0-d8b60a1934e34dcc.asset-map.json.gz && gbakit map verify rom.gba APNJ-r0-d8b60a1934e34dcc.asset-map.json
gbakit assets export rom.gba --asset-map APNJ-r0-d8b60a1934e34dcc.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`20` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `20` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `15` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `10` ROM pointer tables (`≥32` entries, `3` `≥200`) · `0` relative `u32` TOCs · `157` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x001bd8`, `0x034874`, `0x034928` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x034da8`, `0x034ec4`, `0x034f0c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x03566e`, `0x0569f8`, `0x060b70`, `0x0631a8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

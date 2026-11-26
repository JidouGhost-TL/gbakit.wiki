# Titeuf - Mega Compet

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BTCF-r0-96e79ebf8237368f.html)**

- **Full Release Title:** Titeuf - Mega Compet (France)
- **Game Code / Family:** `BTCF` / `BTC`
- **Release Key:** `BTCF-r0-96e79ebf8237368f`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BTCF-r0-96e79ebf8237368f-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x083d37e2)
- **Button Sequence:** `L, R, A, B, LEFT, UP, RIGHT, DOWN`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03002445` · **ROM Table Address:** `0x083d37e2`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BTCF
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 13,088 B (12.8 KiB) (0.31%) | 179 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 133,867 B (130.7 KiB) (3.19%) | 1 |
| **Unknown** | 4,047,349 B (3.86 MiB) (96.50%) | 176 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 356 |
| **Coverage %** | **3.50%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 182 / 356 (51.12%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (178 · 12,896 B (12.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000E4CC0` | 1,519,968 B (1.45 MiB) | `7.189` bits/B | 0 |
| `0x00060E60` | 453,224 B (442.6 KiB) | `6.101` bits/B | 0 |
| `0x0028B1C8` | 304,620 B (297.5 KiB) | `7.573` bits/B | 0 |
| `0x002E074C` | 247,700 B (241.9 KiB) | `0.988` bits/B | 0 |
| `0x0038EFF0` | 141,952 B (138.6 KiB) | `7.995` bits/B | 0 |

- **Download Asset Map:** [`BTCF-r0-96e79ebf8237368f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BTCF-r0-96e79ebf8237368f.asset-map.json.gz) (24,068 B (23.5 KiB))

```sh
gzip -dk BTCF-r0-96e79ebf8237368f.asset-map.json.gz && gbakit map verify rom.gba BTCF-r0-96e79ebf8237368f.asset-map.json
gbakit assets export rom.gba --asset-map BTCF-r0-96e79ebf8237368f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`2` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `15` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `17` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `22` ROM pointer tables (`≥32` entries, `0` `≥200`) · `57` relative `u32` TOCs · `77` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x040710`, `0x0ba764`, `0x0fd690`, `0x0fefbe`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

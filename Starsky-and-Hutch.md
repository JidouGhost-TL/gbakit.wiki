# Starsky & Hutch

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AYHE-r0-751657d72c8c747c.html)**

- **Full Release Title:** Starsky & Hutch (USA)
- **Game Code / Family:** `AYHE` / `AYH`
- **Release Key:** `AYHE-r0-751657d72c8c747c`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AYHE-r0-751657d72c8c747c-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0816f6b0)
- **Button Sequence:** `LEFT, RIGHT, A, B, R, L`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03007E18` · **ROM Table Address:** `0x0816f6b0`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AYHE
```

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 749,231 B (731.7 KiB) (17.86%) | 576 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 18,912 B (18.5 KiB) (0.45%) | 1 |
| **Unknown** | 3,426,161 B (3.27 MiB) (81.69%) | 422 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 999 |
| **Coverage %** | **18.31%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 626 / 999 (62.66%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (130 · 629,120 B (614.4 KiB)) · `compress.bios-rle` (2 · 67,823 B (66.2 KiB)) · `gfx.gba-palette` (443 · 52,096 B (50.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0020A42B` | 2,036,213 B (1.94 MiB) | `5.093` bits/B | 0 |
| `0x0002DD38` | 570,612 B (557.2 KiB) | `6.465` bits/B | 1 |
| `0x000000C0` | 182,832 B (178.5 KiB) | `6.347` bits/B | 0 |
| `0x00183D28` | 111,072 B (108.5 KiB) | `6.232` bits/B | 0 |
| `0x00171804` | 36,088 B (35.2 KiB) | `1.739` bits/B | 0 |

- **Download Asset Map:** [`AYHE-r0-751657d72c8c747c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AYHE-r0-751657d72c8c747c.asset-map.json.gz) (54,292 B (53.0 KiB))

```sh
gzip -dk AYHE-r0-751657d72c8c747c.asset-map.json.gz && gbakit map verify rom.gba AYHE-r0-751657d72c8c747c.asset-map.json
gbakit assets export rom.gba --asset-map AYHE-r0-751657d72c8c747c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`110` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `18` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `5` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `1,134` ROM pointer tables (`≥32` entries, `59` `≥200`) · `168` relative `u32` TOCs · `206` OAM metasprite hits · FourCC archives: `PACK`, `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Static Password Lookup Table (`static_password_table`)
- **Static Password Table(s):** `0xeef08`
- **Password UI Strings:** `enter passcode`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x081eb8`, `0x09aa88`, `0x0a8d8e`, `0x0e49d6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

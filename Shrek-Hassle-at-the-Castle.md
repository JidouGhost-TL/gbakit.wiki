# Shrek - Hassle at the Castle

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AH4E-r0-e716bce02239bfc8.html)**

- **Full Release Title:** Shrek - Hassle at the Castle (USA) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `AH4E` / `AH4`
- **Release Key:** `AH4E-r0-e716bce02239bfc8`
- **Engine / SDK Community:** `comm-037`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AH4E-r0-e716bce02239bfc8-boot.png) ![Loaded](screenshots/AH4E-r0-e716bce02239bfc8-loaded.png) ![Live VRAM Tiles](screenshots/AH4E-r0-e716bce02239bfc8-vram.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 2), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Level Warp / All Chapters Unlocked
- **Button Sequence:** `SELECT, SELECT, B, B, A, A, RIGHT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02002000`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Donkey audio chime and Level Warp chapter select unlocked

```sh
gbakit cheat verify ASHE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ASHE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ASHE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `567` · RLE (`0x30`): `0` · Compressed Pointer Tables: `3` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `963` non-zero tiles · `25` active palettes · VRAM ROM matches: `0/109` · PRAM ROM matches: `2/4`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,128,189 B (1.08 MiB) (26.90%) | 1,212 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,493,432 B (1.42 MiB) (35.61%) | 1 |
| **Unknown** | 1,572,683 B (1.50 MiB) (37.50%) | 974 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,187 |
| **Coverage %** | **62.50%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,233 / 2,187 (56.38%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (784 · 826,381 B (807.0 KiB)) · `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `gfx.gba-palette` (425 · 38,560 B (37.7 KiB)) · `audio.m4a-song-table` (1 · 912 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000B9500` | 338,436 B (330.5 KiB) | `7.031` bits/B | 0 |
| `0x0005FF20` | 329,952 B (322.2 KiB) | `7.307` bits/B | 0 |
| `0x00128CC4` | 90,608 B (88.5 KiB) | `7.012` bits/B | 0 |
| `0x0010BF24` | 87,024 B (85.0 KiB) | `7.219` bits/B | 0 |
| `0x00025234` | 80,212 B (78.3 KiB) | `6.484` bits/B | 0 |

- **Download Asset Map:** [`AH4E-r0-e716bce02239bfc8.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AH4E-r0-e716bce02239bfc8.asset-map.json.gz) (110,306 B (107.7 KiB))

```sh
gzip -dk AH4E-r0-e716bce02239bfc8.asset-map.json.gz && gbakit map verify rom.gba AH4E-r0-e716bce02239bfc8.asset-map.json
gbakit assets export rom.gba --asset-map AH4E-r0-e716bce02239bfc8.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`6` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `22` · LZ77 `0x11/12`: `30` · Huffman `0x13`: `10` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `3` `≥200`) · `0` relative `u32` TOCs · `262` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x3aef4`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00a8e4`, `0x01a1cc`, `0x01a6f8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x031c6c`, `0x031cd0`, `0x031d40`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x032baa`, `0x0611e0`, `0x19c542`, `0x1f8182`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

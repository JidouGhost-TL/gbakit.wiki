# Charlotte's Web

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BCJE-r0-6536f6cd411f99d7.html)**

- **Full Release Title:** Charlotte's Web (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `BCJE` / `BCJ`
- **Release Key:** `BCJE-r0-6536f6cd411f99d7`
- **Engine / SDK Community:** `comm-029`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BCJE-r0-6536f6cd411f99d7-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08e5f918)
- **Button Sequence:** `SELECT, LEFT, R, L, UP, DOWN`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03000050` · **ROM Table Address:** `0x08e5f918`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BCJE
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `8384` · RLE (`0x30`): `0` · Compressed Pointer Tables: `6` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 524,453 B (512.2 KiB) (3.13%) | 1,899 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 84,820 B (82.8 KiB) (0.51%) | 1 |
| **Unknown** | 16,167,943 B (15.42 MiB) (96.37%) | 1,782 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 3,682 |
| **Coverage %** | **3.63%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,959 / 3,682 (53.20%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,861 · 264,992 B (258.8 KiB)) · `compress.bios-lz77` (36 · 257,621 B (251.6 KiB)) · `audio.m4a-song-table` (1 · 1,648 B (1.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00AB781C` | 5,454,992 B (5.20 MiB) | `5.569` bits/B | 1 |
| `0x008DD200` | 333,384 B (325.6 KiB) | `5.710` bits/B | 0 |
| `0x00606C20` | 318,304 B (310.8 KiB) | `6.090` bits/B | 0 |
| `0x003A3020` | 233,440 B (228.0 KiB) | `6.690` bits/B | 0 |
| `0x0046E020` | 196,100 B (191.5 KiB) | `6.601` bits/B | 0 |

- **Download Asset Map:** [`BCJE-r0-6536f6cd411f99d7.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BCJE-r0-6536f6cd411f99d7.asset-map.json.gz) (215,299 B (210.3 KiB))

```sh
gzip -dk BCJE-r0-6536f6cd411f99d7.asset-map.json.gz && gbakit map verify rom.gba BCJE-r0-6536f6cd411f99d7.asset-map.json
gbakit assets export rom.gba --asset-map BCJE-r0-6536f6cd411f99d7.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`2,033` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `13` · LZ77 `0x11/12`: `28` · Huffman `0x13`: `16` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `99` ROM pointer tables (`≥32` entries, `18` `≥200`) · `214` relative `u32` TOCs · `335` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0xbee448`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0xbee674`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0bd26e`, `0x178984`, `0x1ddab0`, `0x9c1f80`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

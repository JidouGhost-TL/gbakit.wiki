# Three-in-One Pack - Risk + Battleship + Clue

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B66E-r0-5bfe969143d0fe20.html)**

- **Full Release Title:** Three-in-One Pack - Risk + Battleship + Clue (USA)
- **Game Code / Family:** `B66E` / `B66`
- **Release Key:** `B66E-r0-5bfe969143d0fe20`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B66E-r0-5bfe969143d0fe20-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x08260804)
- **Button Sequence:** `LEFT, A, DOWN, B, UP, SELECT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x030027B1` · **ROM Table Address:** `0x08260804`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B66E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/B66E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/B66E_reaction.png) |

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `B66E` (`B66E-r1-5b7d27e6fa58fc84`, header family `B66`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 151,711 B (148.2 KiB) (3.62%) | 200 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 392,412 B (383.2 KiB) (9.36%) | 1 |
| **Unknown** | 3,650,181 B (3.48 MiB) (87.03%) | 169 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 370 |
| **Coverage %** | **12.97%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 224 / 370 (60.54%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (5 · 108,831 B (106.3 KiB)) · `gfx.gba-palette` (194 · 42,688 B (41.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00300710` | 516,544 B (504.4 KiB) | `7.633` bits/B | 0 |
| `0x001A4378` | 418,888 B (409.1 KiB) | `6.469` bits/B | 0 |
| `0x002719CC` | 363,836 B (355.3 KiB) | `7.629` bits/B | 0 |
| `0x0020A7E0` | 326,200 B (318.6 KiB) | `6.196` bits/B | 0 |
| `0x002CA728` | 221,128 B (215.9 KiB) | `7.644` bits/B | 0 |

- **Download Asset Map:** [`B66E-r1-5b7d27e6fa58fc84.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B66E-r1-5b7d27e6fa58fc84.asset-map.json.gz) (23,233 B (22.7 KiB))

```sh
gzip -dk B66E-r1-5b7d27e6fa58fc84.asset-map.json.gz && gbakit map verify rom.gba B66E-r1-5b7d27e6fa58fc84.asset-map.json
gbakit assets export rom.gba --asset-map B66E-r1-5b7d27e6fa58fc84.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`32` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `32` · Huffman `0x13`: `14` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `5` ROM pointer tables (`≥32` entries, `1` `≥200`) · `15` relative `u32` TOCs · `143` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x01f9ea`, `0x1d89de`, `0x278d66`, `0x29b612`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

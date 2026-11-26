# 3 Game Pack! - Mouse Trap + Simon + Operation

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B3OE-r0-0c15414d8df2c220.html)**

- **Full Release Title:** 3 Game Pack! - Mouse Trap + Simon + Operation (USA)
- **Game Code / Family:** `B3OE` / `B3O`
- **Release Key:** `B3OE-r0-0c15414d8df2c220`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B3OE-r0-0c15414d8df2c220-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x0828fff4)
- **Button Sequence:** `LEFT, A, DOWN, B, UP, SELECT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03001F22` · **ROM Table Address:** `0x0828fff4`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B3OE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/B3OE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/B3OE_reaction.png) |

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 167,110 B (163.2 KiB) (3.98%) | 204 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,503,783 B (1.43 MiB) (35.85%) | 1 |
| **Unknown** | 2,523,411 B (2.41 MiB) (60.16%) | 202 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 407 |
| **Coverage %** | **39.84%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 211 / 407 (51.84%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (2 · 131,485 B (128.4 KiB)) · `gfx.gba-palette` (200 · 34,720 B (33.9 KiB)) · `compress.bios-rle` (1 · 713 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001E1B0C` | 399,068 B (389.7 KiB) | `6.573` bits/B | 0 |
| `0x00252748` | 213,124 B (208.1 KiB) | `6.951` bits/B | 0 |
| `0x00152248` | 189,272 B (184.8 KiB) | `4.898` bits/B | 0 |
| `0x001C293C` | 127,408 B (124.4 KiB) | `6.242` bits/B | 0 |
| `0x00101FE8` | 125,720 B (122.8 KiB) | `3.835` bits/B | 0 |

- **Download Asset Map:** [`B3OE-r0-0c15414d8df2c220.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B3OE-r0-0c15414d8df2c220.asset-map.json.gz) (26,373 B (25.8 KiB))

```sh
gzip -dk B3OE-r0-0c15414d8df2c220.asset-map.json.gz && gbakit map verify rom.gba B3OE-r0-0c15414d8df2c220.asset-map.json
gbakit assets export rom.gba --asset-map B3OE-r0-0c15414d8df2c220.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `5` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `3` ROM pointer tables (`≥32` entries, `0` `≥200`) · `1` relative `u32` TOCs · `147` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a996c`, `0x21842e`, `0x23cbee`, `0x248de4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

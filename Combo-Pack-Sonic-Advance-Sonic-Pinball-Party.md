# Combo Pack - Sonic Advance + Sonic Pinball Party

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BW5E-r0-ec51663053a8b8df.html)**

- **Full Release Title:** Combo Pack - Sonic Advance + Sonic Pinball Party (USA) (En,Ja,Fr,De,Es+En,Ja,Fr,De,Es,It)
- **Game Code / Family:** `BW5E` / `BW5`
- **Release Key:** `BW5E-r0-ec51663053a8b8df`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/BW5E-r0-ec51663053a8b8df-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080c6ddc)
- **Button Sequence:** `UP, DOWN, LEFT, RIGHT, A, B, L, R, START, SELECT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x0300119C` · **ROM Table Address:** `0x080c6ddc`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BW5E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BW5E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BW5E_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `313` · RLE (`0x30`): `57` · Compressed Pointer Tables: `9` · SDK Save Tags: `FLASH512_V133`, `FLASH512_V133`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,993,274 B (1.90 MiB) (11.88%) | 1,890 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 4,145 B (4.0 KiB) (0.02%) | 1 |
| **Unknown** | 14,779,797 B (14.10 MiB) (88.09%) | 1,675 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 3,566 |
| **Coverage %** | **11.91%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,038 / 3,566 (57.15%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (279 · 1,446,473 B (1.38 MiB)) · `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `gfx.gba-palette` (1,536 · 231,072 B (225.7 KiB)) · `compress.bios-rle` (72 · 50,929 B (49.7 KiB)) · `audio.m4a-song-table` (1 · 2,464 B (2.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00B30380` | 867,456 B (847.1 KiB) | `4.769` bits/B | 0 |
| `0x00A61EE0` | 844,928 B (825.1 KiB) | `2.925` bits/B | 0 |
| `0x009878A8` | 637,584 B (622.6 KiB) | `2.656` bits/B | 0 |
| `0x006B3DA0` | 478,496 B (467.3 KiB) | `2.463` bits/B | 0 |
| `0x0091E73C` | 413,940 B (404.2 KiB) | `2.792` bits/B | 0 |

- **Download Asset Map:** [`BW5E-r0-ec51663053a8b8df.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BW5E-r0-ec51663053a8b8df.asset-map.json.gz) (192,901 B (188.4 KiB))

```sh
gzip -dk BW5E-r0-ec51663053a8b8df.asset-map.json.gz && gbakit map verify rom.gba BW5E-r0-ec51663053a8b8df.asset-map.json
gbakit assets export rom.gba --asset-map BW5E-r0-ec51663053a8b8df.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`33` ASCII strings · `200` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `17` · LZ77 `0x11/12`: `12` · Huffman `0x13`: `10` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `57` ROM pointer tables (`≥32` entries, `10` `≥200`) · `18` relative `u32` TOCs · `366` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0bc7f8`, `0x0bc87c`, `0x0bc950` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0bcbf8`, `0x0bcddc`, `0x0bce40`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0xfd57d0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0bffca`, `0x144000`, `0x175984`, `0x1a45ce`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

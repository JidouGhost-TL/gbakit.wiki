# From TV Animation One Piece - Mezase! King of Berry

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AUSJ-r0-a26fb2c5622fb567.html)**

- **Full Release Title:** From TV Animation One Piece - Mezase! King of Berry (Japan)
- **Game Code / Family:** `AUSJ` / `AUS`
- **Release Key:** `AUSJ-r0-a26fb2c5622fb567`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `Flash 512K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Konami-Style Button-Combo Unlock (ROM table 0x080564a8)
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, DOWN, LEFT, RIGHT, LEFT, RIGHT, LEFT, RIGHT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x02021974` · **ROM Table Address:** `0x080564a8`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AUSJ
```

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 4,800,746 B (4.58 MiB) (57.23%) | 3,214 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 15,844 B (15.5 KiB) (0.19%) | 1 |
| **Unknown** | 3,572,018 B (3.41 MiB) (42.58%) | 2,770 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 5,985 |
| **Coverage %** | **57.42%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,605 / 5,985 (60.23%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (2,321 · 4,688,690 B (4.47 MiB)) · `gfx.gba-palette` (891 · 109,632 B (107.1 KiB)) · `audio.m4a-song-table` (1 · 2,232 B (2.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0078D48C` | 260,404 B (254.3 KiB) | `7.015` bits/B | 0 |
| `0x00260760` | 210,200 B (205.3 KiB) | `5.461` bits/B | 0 |
| `0x007CCFC4` | 144,612 B (141.2 KiB) | `0.590` bits/B | 0 |
| `0x0074CCA8` | 116,728 B (114.0 KiB) | `6.176` bits/B | 0 |
| `0x00730B74` | 71,296 B (69.6 KiB) | `6.782` bits/B | 8 |

- **Download Asset Map:** [`AUSJ-r0-a26fb2c5622fb567.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AUSJ-r0-a26fb2c5622fb567.asset-map.json.gz) (331,211 B (323.4 KiB))

```sh
gzip -dk AUSJ-r0-a26fb2c5622fb567.asset-map.json.gz && gbakit map verify rom.gba AUSJ-r0-a26fb2c5622fb567.asset-map.json
gbakit assets export rom.gba --asset-map AUSJ-r0-a26fb2c5622fb567.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`2` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `32` · LZ77 `0x11/12`: `45` · Huffman `0x13`: `12` · RLE `0x14/15`: `24`
- **Scene & Packaging Footprint:** `29` ROM pointer tables (`≥32` entries, `3` `≥200`) · `3` relative `u32` TOCs · `239` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0029d8`, `0x002a58`, `0x002a84` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x002df4`, `0x5fba4c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x4c1dc0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0aea10`, `0x0b07ac`, `0x0ca098`, `0x0d600e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

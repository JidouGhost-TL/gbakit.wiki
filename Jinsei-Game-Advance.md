# Jinsei Game Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AZGJ-r0-8b27ff7d24b71a02.html)**

- **Full Release Title:** Jinsei Game Advance (Japan)
- **Game Code / Family:** `AZGJ` / `AZG`
- **Release Key:** `AZGJ-r0-8b27ff7d24b71a02`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AZGJ-r0-8b27ff7d24b71a02-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x083c7978)
- **Button Sequence:** `DOWN, A, B, SELECT, START, RIGHT, LEFT, UP, R, L`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x030060A0` · **ROM Table Address:** `0x083c7978`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AZGJ
```

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,655,260 B (1.58 MiB) (39.46%) | 3,740 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 81,624 B (79.7 KiB) (1.95%) | 1 |
| **Unknown** | 2,457,420 B (2.34 MiB) (58.59%) | 3,405 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 7,146 |
| **Coverage %** | **41.41%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,867 / 7,146 (54.11%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1,091 · 1,513,673 B (1.44 MiB)) · `gfx.gba-palette` (2,640 · 121,920 B (119.1 KiB)) · `compress.bios-huffman` (1 · 13,188 B (12.9 KiB)) · `compress.bios-rle` (6 · 5,703 B (5.6 KiB)) · `audio.m4a-song-table` (1 · 584 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0038CF5C` | 389,580 B (380.4 KiB) | `4.327` bits/B | 0 |
| `0x0023B104` | 374,996 B (366.2 KiB) | `6.719` bits/B | 0 |
| `0x002969F8` | 130,816 B (127.8 KiB) | `6.790` bits/B | 0 |
| `0x00062140` | 52,908 B (51.7 KiB) | `3.535` bits/B | 0 |
| `0x0017FC98` | 52,192 B (51.0 KiB) | `4.730` bits/B | 0 |

- **Download Asset Map:** [`AZGJ-r0-8b27ff7d24b71a02.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AZGJ-r0-8b27ff7d24b71a02.asset-map.json.gz) (361,340 B (352.9 KiB))

```sh
gzip -dk AZGJ-r0-8b27ff7d24b71a02.asset-map.json.gz && gbakit map verify rom.gba AZGJ-r0-8b27ff7d24b71a02.asset-map.json
gbakit assets export rom.gba --asset-map AZGJ-r0-8b27ff7d24b71a02.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`3` ASCII strings · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `64` · LZ77 `0x11/12`: `60` · Huffman `0x13`: `17` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `60` ROM pointer tables (`≥32` entries, `4` `≥200`) · `6` relative `u32` TOCs · `732` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00f834`, `0x04fcf4`, `0x04fd4c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x04fc14`, `0x0506ac`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0ee43e`, `0x16174a`, `0x210b5c`, `0x22017e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Medarot G - Kuwagata

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AGIJ-r0-d10775b9c3bff7a4.html)**

- **Full Release Title:** Medarot G - Kuwagata (Japan)
- **Game Code / Family:** `AGIJ` / `AGI`
- **Release Key:** `AGIJ-r0-d10775b9c3bff7a4`
- **Engine / SDK Community:** `comm-013`
- **Battery Save Media:** `EEPROM 4K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x080a49e0)
- **Button Sequence:** `A, SELECT, RIGHT, UP, B, SELECT, START, LEFT, B, SELECT, START, LEFT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03007DA2` · **ROM Table Address:** `0x080a49e0`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AGIJ
```

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,116,695 B (1.06 MiB) (13.31%) | 2,694 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 180,744 B (176.5 KiB) (2.15%) | 1 |
| **Unknown** | 7,091,169 B (6.76 MiB) (84.53%) | 2,155 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,850 |
| **Coverage %** | **15.47%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,762 / 4,850 (56.95%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (652 · 615,372 B (600.9 KiB)) · `compress.bios-rle` (1,014 · 299,329 B (292.3 KiB)) · `gfx.gba-palette` (1,026 · 192,672 B (188.2 KiB)) · `compress.bios-huffman` (1 · 9,130 B (8.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0028AA40` | 503,580 B (491.8 KiB) | `7.412` bits/B | 0 |
| `0x0066B278` | 358,368 B (350.0 KiB) | `2.643` bits/B | 0 |
| `0x0056DA78` | 344,544 B (336.5 KiB) | `3.187` bits/B | 0 |
| `0x001C163C` | 282,052 B (275.4 KiB) | `7.109` bits/B | 0 |
| `0x000C1340` | 213,360 B (208.4 KiB) | `6.678` bits/B | 0 |

- **Download Asset Map:** [`AGIJ-r0-d10775b9c3bff7a4.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AGIJ-r0-d10775b9c3bff7a4.asset-map.json.gz) (249,423 B (243.6 KiB))

```sh
gzip -dk AGIJ-r0-d10775b9c3bff7a4.asset-map.json.gz && gbakit map verify rom.gba AGIJ-r0-d10775b9c3bff7a4.asset-map.json
gbakit assets export rom.gba --asset-map AGIJ-r0-d10775b9c3bff7a4.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`14` ASCII strings · `1` Shift-JIS runs · `2` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `27` · Huffman `0x13`: `12` · RLE `0x14/15`: `33`
- **Scene & Packaging Footprint:** `25` ROM pointer tables (`≥32` entries, `4` `≥200`) · `7` relative `u32` TOCs · `179` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000714`, `0x000790`, `0x0007b8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000738`, `0x000ac4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0e1b04`, `0x10c556`, `0x113276`, `0x146e4c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

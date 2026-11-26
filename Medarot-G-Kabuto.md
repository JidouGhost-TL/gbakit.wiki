# Medarot G - Kabuto

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AGHJ-r0-bb44a1b4c6fbd35e.html)**

- **Full Release Title:** Medarot G - Kabuto (Japan)
- **Game Code / Family:** `AGHJ` / `AGH`
- **Release Key:** `AGHJ-r0-bb44a1b4c6fbd35e`
- **Engine / SDK Community:** `comm-013`
- **Battery Save Media:** `EEPROM 4K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x080a4980)
- **Button Sequence:** `A, SELECT, RIGHT, UP, B, SELECT, START, LEFT, B, SELECT, START, LEFT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03007DA2` · **ROM Table Address:** `0x080a4980`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AGHJ
```

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,109,783 B (1.06 MiB) (13.23%) | 2,684 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 179,296 B (175.1 KiB) (2.14%) | 1 |
| **Unknown** | 7,099,529 B (6.77 MiB) (84.63%) | 2,148 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,833 |
| **Coverage %** | **15.37%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,747 / 4,833 (56.84%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (652 · 616,918 B (602.5 KiB)) · `compress.bios-rle` (1,014 · 299,329 B (292.3 KiB)) · `gfx.gba-palette` (1,017 · 193,344 B (188.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001E1034` | 390,092 B (380.9 KiB) | `6.912` bits/B | 0 |
| `0x00288520` | 373,488 B (364.7 KiB) | `7.502` bits/B | 0 |
| `0x0066B820` | 358,368 B (350.0 KiB) | `2.643` bits/B | 0 |
| `0x0056E020` | 344,544 B (336.5 KiB) | `3.187` bits/B | 0 |
| `0x002E3830` | 279,708 B (273.2 KiB) | `6.582` bits/B | 0 |

- **Download Asset Map:** [`AGHJ-r0-bb44a1b4c6fbd35e.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AGHJ-r0-bb44a1b4c6fbd35e.asset-map.json.gz) (227,629 B (222.3 KiB))

```sh
gzip -dk AGHJ-r0-bb44a1b4c6fbd35e.asset-map.json.gz && gbakit map verify rom.gba AGHJ-r0-bb44a1b4c6fbd35e.asset-map.json
gbakit assets export rom.gba --asset-map AGHJ-r0-bb44a1b4c6fbd35e.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`14` ASCII strings · `1` Shift-JIS runs · `2` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `27` · Huffman `0x13`: `12` · RLE `0x14/15`: `32`
- **Scene & Packaging Footprint:** `25` ROM pointer tables (`≥32` entries, `4` `≥200`) · `7` relative `u32` TOCs · `168` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000714`, `0x000790`, `0x0007b8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000738`, `0x000ac4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0e1aa4`, `0x10c4f6`, `0x113216`, `0x146dec`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

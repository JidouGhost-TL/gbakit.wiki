# Grand Theft Auto

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BGTE-r0-215c574d5afbda0a.html)**

- **Full Release Title:** Grand Theft Auto (USA)
- **Game Code / Family:** `BGTE` / `BGT`
- **Release Key:** `BGTE-r0-215c574d5afbda0a`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BGTE-r0-215c574d5afbda0a-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 2), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Weapon / Armor / Cash combos ($15,000 cash, full arsenal)
- **Button Sequence:** `LEFT, RIGHT, UP, DOWN, A, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02000000`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Sound chime and HUD inventory / cash counter incremented

```sh
gbakit cheat verify BGTE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BGTE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BGTE_reaction.png) |

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 197,344 B (192.7 KiB) (1.18%) | 2,577 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 185,460 B (181.1 KiB) (1.11%) | 1 |
| **Unknown** | 16,394,412 B (15.63 MiB) (97.72%) | 2,523 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 5,101 |
| **Coverage %** | **2.28%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,592 / 5,101 (50.81%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (2,576 · 197,152 B (192.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x003A6478` | 12,764,948 B (12.17 MiB) | `6.513` bits/B | 0 |
| `0x001C1D34` | 647,356 B (632.2 KiB) | `6.413` bits/B | 0 |
| `0x002D3BC4` | 256,124 B (250.1 KiB) | `6.414` bits/B | 0 |
| `0x0018D640` | 168,532 B (164.6 KiB) | `6.474` bits/B | 0 |
| `0x001198EC` | 167,424 B (163.5 KiB) | `6.774` bits/B | 0 |

- **Download Asset Map:** [`BGTE-r0-215c574d5afbda0a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BGTE-r0-215c574d5afbda0a.asset-map.json.gz) (304,760 B (297.6 KiB))

```sh
gzip -dk BGTE-r0-215c574d5afbda0a.asset-map.json.gz && gbakit map verify rom.gba BGTE-r0-215c574d5afbda0a.asset-map.json
gbakit assets export rom.gba --asset-map BGTE-r0-215c574d5afbda0a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`24` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `9` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `59` ROM pointer tables (`≥32` entries, `11` `≥200`) · `30` relative `u32` TOCs · `587` OAM metasprite hits · FourCC archives: `PACK`, `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x065620`, `0x066254`, `0x066280` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x06667c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1090fc`, `0x109504`, `0x242cd0`, `0x24660e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Ice Age 2 - The Meltdown

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BIAP-r0-d45e90e663b787b5.html)** · **[Save Format Map](Ice-Age-2-The-Meltdown-Save-map)**

- **Full Release Title:** Ice Age 2 - The Meltdown (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `BIAP` / `BIA`
- **Release Key:** `BIAP-r0-d45e90e663b787b5`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BIAP-r0-d45e90e663b787b5-boot.png) ![Loaded](screenshots/BIAP-r0-d45e90e663b787b5-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Ice Age 2 - The Meltdown Save Map](Ice-Age-2-The-Meltdown-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/ice-age-2-the-meltdown/ice-age-2-the-meltdown.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/ice-age-2-the-meltdown/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `12` · **Caller Chains:** `6` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BIAE` (`BIAE-r0-927acd5859c1fb8c`, header family `BIA`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,090,597 B (2.95 MiB) (18.42%) | 2,375 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,837,439 B (1.75 MiB) (10.95%) | 1 |
| **Unknown** | 11,849,180 B (11.30 MiB) (70.63%) | 2,250 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 4,626 |
| **Coverage %** | **29.37%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,851 / 4,626 (61.63%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (200 · 2,933,600 B (2.80 MiB)) · `gfx.gba-palette` (2,109 · 132,768 B (129.7 KiB)) · `compress.bios-huffman` (1 · 21,486 B (21.0 KiB)) · `compress.bios-lz77` (61 · 1,845 B (1.8 KiB)) · `compress.bios-rle` (3 · 706 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001DF440` | 434,084 B (423.9 KiB) | `7.920` bits/B | 0 |
| `0x000D9074` | 421,240 B (411.4 KiB) | `7.929` bits/B | 0 |
| `0x001631D8` | 380,096 B (371.2 KiB) | `7.866` bits/B | 0 |
| `0x0005E2AC` | 350,460 B (342.2 KiB) | `7.906` bits/B | 1 |
| `0x00274DD4` | 333,540 B (325.7 KiB) | `7.838` bits/B | 1 |

- **Download Asset Map:** [`BIAE-r0-927acd5859c1fb8c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BIAE-r0-927acd5859c1fb8c.asset-map.json.gz) (261,776 B (255.6 KiB))

```sh
gzip -dk BIAE-r0-927acd5859c1fb8c.asset-map.json.gz && gbakit map verify rom.gba BIAE-r0-927acd5859c1fb8c.asset-map.json
gbakit assets export rom.gba --asset-map BIAE-r0-927acd5859c1fb8c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`2` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `21` · Huffman `0x13`: `14` · RLE `0x14/15`: `32`
- **Scene & Packaging Footprint:** `39` ROM pointer tables (`≥32` entries, `1` `≥200`) · `25` relative `u32` TOCs · `173` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07de34`, `0x0864a6`, `0x0b6350`, `0x0e3db4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

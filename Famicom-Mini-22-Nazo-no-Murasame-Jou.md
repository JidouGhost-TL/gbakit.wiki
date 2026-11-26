# Famicom Mini 22 - Nazo no Murasame Jou

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FNMJ-r0-57bc65f88ce383b3.html)** · **[Save Format Map](Famicom-Mini-22-Nazo-no-Murasame-Jou-Save-map)**

- **Full Release Title:** Famicom Mini 22 - Nazo no Murasame Jou (Japan)
- **Game Code / Family:** `FNMJ` / `FNM`
- **Release Key:** `FNMJ-r0-57bc65f88ce383b3`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FNMJ-r0-57bc65f88ce383b3-boot.png) ![Loaded](screenshots/FNMJ-r0-57bc65f88ce383b3-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini 22 - Nazo no Murasame Jou Save Map](Famicom-Mini-22-Nazo-no-Murasame-Jou-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-22-nazo-no-murasame-jou/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,440 B (1.4 KiB) (0.03%) | 25 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 4,192,864 B (4.00 MiB) (99.97%) | 25 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 50 |
| **Coverage %** | **0.03%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 24 / 50 (48.00%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (24 · 1,248 B (1.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00101028` | 1,609,408 B (1.53 MiB) | `7.999` bits/B | 0 |
| `0x0030D7B0` | 993,360 B (970.1 KiB) | `6.371` bits/B | 0 |
| `0x000C0D24` | 262,884 B (256.7 KiB) | `8.000` bits/B | 0 |
| `0x002CF6F0` | 254,112 B (248.2 KiB) | `6.183` bits/B | 0 |
| `0x002A2B1C` | 183,220 B (178.9 KiB) | `5.757` bits/B | 0 |

- **Download Asset Map:** [`FNMJ-r0-57bc65f88ce383b3.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FNMJ-r0-57bc65f88ce383b3.asset-map.json.gz) (4,036 B (3.9 KiB))

```sh
gzip -dk FNMJ-r0-57bc65f88ce383b3.asset-map.json.gz && gbakit map verify rom.gba FNMJ-r0-57bc65f88ce383b3.asset-map.json
gbakit assets export rom.gba --asset-map FNMJ-r0-57bc65f88ce383b3.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `33` · LZ77 `0x11/12`: `35` · Huffman `0x13`: `14` · RLE `0x14/15`: `37`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `115` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x00c6b6`, `0x01dc46`, `0x024178`, `0x08ba08`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

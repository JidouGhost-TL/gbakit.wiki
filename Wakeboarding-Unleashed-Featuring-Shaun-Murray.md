# Wakeboarding Unleashed Featuring Shaun Murray

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AWDE-r0-cbeec0174a6d46b4.html)** · **[Save Format Map](Wakeboarding-Unleashed-Featuring-Shaun-Murray-Save-map)**

- **Full Release Title:** Wakeboarding Unleashed Featuring Shaun Murray (USA)
- **Game Code / Family:** `AWDE` / `AWD`
- **Release Key:** `AWDE-r0-cbeec0174a6d46b4`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AWDE-r0-cbeec0174a6d46b4-boot.png) ![Loaded](screenshots/AWDE-r0-cbeec0174a6d46b4-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Wakeboarding Unleashed Featuring Shaun Murray Save Map](Wakeboarding-Unleashed-Featuring-Shaun-Murray-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/wakeboarding-unleashed-featuring-shaun-murray/wakeboarding-unleashed-featuring-shaun-murray.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/wakeboarding-unleashed-featuring-shaun-murray/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AWDE` (`AWDE-r0-2780e75de70d8ecf`, header family `AWD`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 29,152 B (28.5 KiB) (0.35%) | 216 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 43,188 B (42.2 KiB) (0.51%) | 1 |
| **Unknown** | 8,316,268 B (7.93 MiB) (99.14%) | 181 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 398 |
| **Coverage %** | **0.86%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 224 / 398 (56.28%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (215 · 28,960 B (28.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00577A50` | 2,091,448 B (1.99 MiB) | `4.968` bits/B | 0 |
| `0x003C5358` | 1,619,196 B (1.54 MiB) | `3.482` bits/B | 0 |
| `0x001A2348` | 524,056 B (511.8 KiB) | `6.497` bits/B | 0 |
| `0x00310A30` | 458,248 B (447.5 KiB) | `2.930` bits/B | 0 |
| `0x00794510` | 343,088 B (335.0 KiB) | `5.236` bits/B | 0 |

- **Download Asset Map:** [`AWDE-r0-2780e75de70d8ecf.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AWDE-r0-2780e75de70d8ecf.asset-map.json.gz) (24,628 B (24.1 KiB))

```sh
gzip -dk AWDE-r0-2780e75de70d8ecf.asset-map.json.gz && gbakit map verify rom.gba AWDE-r0-2780e75de70d8ecf.asset-map.json
gbakit assets export rom.gba --asset-map AWDE-r0-2780e75de70d8ecf.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`10` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `1` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `10` ROM pointer tables (`≥32` entries, `0` `≥200`) · `25` relative `u32` TOCs · `146` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x4e07f0`, `0x4e09f8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

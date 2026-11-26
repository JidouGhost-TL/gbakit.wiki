# FILA Decathlon

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AFLP-r0-437cc4baa0819db4.html)** · **[Save Format Map](FILA-Decathlon-Save-map)**

- **Full Release Title:** FILA Decathlon (Europe) (En,Fr,De,Es,It,Sv)
- **Game Code / Family:** `AFLP` / `AFL`
- **Release Key:** `AFLP-r0-437cc4baa0819db4`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AFLP-r0-437cc4baa0819db4-boot.png) ![Loaded](screenshots/AFLP-r0-437cc4baa0819db4-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[FILA Decathlon Save Map](FILA-Decathlon-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/fila-decathlon/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `934` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,417,193 B (1.35 MiB) (33.79%) | 1,884 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 15,480 B (15.1 KiB) (0.37%) | 1 |
| **Unknown** | 2,761,631 B (2.63 MiB) (65.84%) | 1,687 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 3,572 |
| **Coverage %** | **34.16%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,925 / 3,572 (53.89%) | — |

- **Top Identified Formats:** `audio.gax-sample` (118 · 776,908 B (758.7 KiB)) · `compress.bios-lz77` (129 · 560,861 B (547.7 KiB)) · `gfx.gba-palette` (1,636 · 79,232 B (77.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0024D2F0` | 79,168 B (77.3 KiB) | `2.837` bits/B | 0 |
| `0x00152248` | 68,092 B (66.5 KiB) | `3.221` bits/B | 0 |
| `0x0017144C` | 67,520 B (65.9 KiB) | `3.499` bits/B | 0 |
| `0x00022808` | 65,052 B (63.5 KiB) | `6.716` bits/B | 0 |
| `0x00181C2C` | 62,164 B (60.7 KiB) | `3.430` bits/B | 0 |

- **Download Asset Map:** [`AFLP-r0-437cc4baa0819db4.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AFLP-r0-437cc4baa0819db4.asset-map.json.gz) (204,428 B (199.6 KiB))

```sh
gzip -dk AFLP-r0-437cc4baa0819db4.asset-map.json.gz && gbakit map verify rom.gba AFLP-r0-437cc4baa0819db4.asset-map.json
gbakit assets export rom.gba --asset-map AFLP-r0-437cc4baa0819db4.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`90` ASCII strings · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `2` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `21` ROM pointer tables (`≥32` entries, `3` `≥200`) · `30` relative `u32` TOCs · `153` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00ae98`, `0x012468`, `0x012528` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x013630`, `0x01b520`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

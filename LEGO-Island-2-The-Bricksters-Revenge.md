# LEGO Island 2 - The Brickster's Revenge

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AL2P-r0-0adb5cd81f7ea2c0.html)** · **[Save Format Map](LEGO-Island-2-The-Bricksters-Revenge-Save-map)**

- **Full Release Title:** LEGO Island 2 - The Brickster's Revenge (Europe) (En,Fr,De,Es,It,Nl,Sv,Da)
- **Game Code / Family:** `AL2P` / `AL2`
- **Release Key:** `AL2P-r0-0adb5cd81f7ea2c0`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AL2P-r0-0adb5cd81f7ea2c0-boot.png) ![Loaded](screenshots/AL2P-r0-0adb5cd81f7ea2c0-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[LEGO Island 2 - The Brickster's Revenge Save Map](LEGO-Island-2-The-Bricksters-Revenge-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/lego-island-2-the-bricksters-revenge/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AL2E` (`AL2E-r0-784bb0c41e038e1b`, header family `AL2`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,466,433 B (2.35 MiB) (29.40%) | 906 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 169,600 B (165.6 KiB) (2.02%) | 1 |
| **Unknown** | 5,752,575 B (5.49 MiB) (68.58%) | 844 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,751 |
| **Coverage %** | **31.42%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 956 / 1,751 (54.60%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (148 · 1,912,521 B (1.82 MiB)) · `audio.konami-sample` (76 · 476,248 B (465.1 KiB)) · `gfx.gba-palette` (681 · 77,472 B (75.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x003308F8` | 853,000 B (833.0 KiB) | `3.579` bits/B | 0 |
| `0x0020912C` | 497,152 B (485.5 KiB) | `1.510` bits/B | 0 |
| `0x0028274C` | 492,956 B (481.4 KiB) | `0.423` bits/B | 0 |
| `0x00400D20` | 271,552 B (265.2 KiB) | `3.163` bits/B | 0 |
| `0x001C1C38` | 263,656 B (257.5 KiB) | `5.173` bits/B | 0 |

- **Download Asset Map:** [`AL2E-r0-784bb0c41e038e1b.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AL2E-r0-784bb0c41e038e1b.asset-map.json.gz) (102,476 B (100.1 KiB))

```sh
gzip -dk AL2E-r0-784bb0c41e038e1b.asset-map.json.gz && gbakit map verify rom.gba AL2E-r0-784bb0c41e038e1b.asset-map.json
gbakit assets export rom.gba --asset-map AL2E-r0-784bb0c41e038e1b.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`29` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `210` · Huffman `0x13`: `3` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `52` ROM pointer tables (`≥32` entries, `1` `≥200`) · `4` relative `u32` TOCs · `395` OAM metasprite hits · FourCC archives: `RIFF`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002250`, `0x002278`, `0x0024a0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00258c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0985e2`, `0x687f3a`, `0x68c86a`, `0x6a478a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

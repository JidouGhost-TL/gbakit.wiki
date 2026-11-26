# Hatena Satena

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AHSJ-r0-88b5a70aa7357bc8.html)** · **[Save Format Map](Hatena-Satena-Save-map)**

- **Full Release Title:** Hatena Satena (Japan)
- **Game Code / Family:** `AHSJ` / `AHS`
- **Release Key:** `AHSJ-r0-88b5a70aa7357bc8`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AHSJ-r0-88b5a70aa7357bc8-boot.png) ![Loaded](screenshots/AHSJ-r0-88b5a70aa7357bc8-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Hatena Satena Save Map](Hatena-Satena-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/hatena-satena/hatena-satena.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hatena-satena/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `19` · **Caller Chains:** `7` · **Python-Verified Checksums:** `2`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,656,991 B (2.53 MiB) (63.35%) | 1,329 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 67,212 B (65.6 KiB) (1.60%) | 1 |
| **Unknown** | 1,470,101 B (1.40 MiB) (35.05%) | 1,127 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,457 |
| **Coverage %** | **64.95%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,423 / 2,457 (57.92%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (696 · 2,375,463 B (2.27 MiB)) · `rom.multiboot` (2 · 222,368 B (217.2 KiB)) · `gfx.gba-palette` (629 · 57,088 B (55.8 KiB)) · `audio.m4a-song-table` (1 · 1,880 B (1.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000CD790` | 214,492 B (209.5 KiB) | `7.336` bits/B | 0 |
| `0x000A268C` | 176,356 B (172.2 KiB) | `7.128` bits/B | 0 |
| `0x0005D404` | 144,644 B (141.3 KiB) | `7.240` bits/B | 8 |
| `0x00080948` | 66,060 B (64.5 KiB) | `5.947` bits/B | 0 |
| `0x00091820` | 64,248 B (62.7 KiB) | `6.855` bits/B | 0 |

- **Download Asset Map:** [`AHSJ-r0-88b5a70aa7357bc8.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AHSJ-r0-88b5a70aa7357bc8.asset-map.json.gz) (126,687 B (123.7 KiB))

```sh
gzip -dk AHSJ-r0-88b5a70aa7357bc8.asset-map.json.gz && gbakit map verify rom.gba AHSJ-r0-88b5a70aa7357bc8.asset-map.json
gbakit assets export rom.gba --asset-map AHSJ-r0-88b5a70aa7357bc8.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`2` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `25` · LZ77 `0x11/12`: `34` · Huffman `0x13`: `13` · RLE `0x14/15`: `24`
- **Scene & Packaging Footprint:** `26` ROM pointer tables (`≥32` entries, `7` `≥200`) · `88` relative `u32` TOCs · `321` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x039444`, `0x039570`, `0x03c378` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x04eaf8`, `0x04ed10`, `0x04ee70`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05198e`, `0x13a6d2`, `0x13be04`, `0x13f684`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

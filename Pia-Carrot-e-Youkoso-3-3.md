# Pia Carrot e Youkoso!! 3.3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BP3J-r0-493c8a402f4edb92.html)** · **[Save Format Map](Pia-Carrot-e-Youkoso-3-3-Save-map)**

- **Full Release Title:** Pia Carrot e Youkoso!! 3.3 (Japan)
- **Game Code / Family:** `BP3J` / `BP3`
- **Release Key:** `BP3J-r0-493c8a402f4edb92`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BP3J-r0-493c8a402f4edb92-boot.png) ![Loaded](screenshots/BP3J-r0-493c8a402f4edb92-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Pia Carrot e Youkoso!! 3.3 Save Map](Pia-Carrot-e-Youkoso-3-3-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pia-carrot-e-youkoso-3-3/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,923,028 B (3.74 MiB) (46.77%) | 1,214 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 403,752 B (394.3 KiB) (4.81%) | 1 |
| **Unknown** | 4,061,828 B (3.87 MiB) (48.42%) | 1,131 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,346 |
| **Coverage %** | **51.58%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,309 / 2,346 (55.80%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (713 · 3,890,708 B (3.71 MiB)) · `gfx.gba-palette` (499 · 31,328 B (30.6 KiB)) · `audio.m4a-song-table` (1 · 800 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x006198B4` | 493,900 B (482.3 KiB) | `7.163` bits/B | 8 |
| `0x00120D1C` | 313,732 B (306.4 KiB) | `5.191` bits/B | 0 |
| `0x00692220` | 273,600 B (267.2 KiB) | `6.280` bits/B | 0 |
| `0x006F6348` | 257,464 B (251.4 KiB) | `6.245` bits/B | 0 |
| `0x00760060` | 232,256 B (226.8 KiB) | `6.934` bits/B | 0 |

- **Download Asset Map:** [`BP3J-r0-493c8a402f4edb92.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BP3J-r0-493c8a402f4edb92.asset-map.json.gz) (124,430 B (121.5 KiB))

```sh
gzip -dk BP3J-r0-493c8a402f4edb92.asset-map.json.gz && gbakit map verify rom.gba BP3J-r0-493c8a402f4edb92.asset-map.json
gbakit assets export rom.gba --asset-map BP3J-r0-493c8a402f4edb92.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `1` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `661` ROM pointer tables (`≥32` entries, `4` `≥200`) · `14` relative `u32` TOCs · `177` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000744`, `0x00078c`, `0x0009e8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000afc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0279f0`, `0x2cae60`, `0x311c9a`, `0x323210`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

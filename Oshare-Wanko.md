# Oshare Wanko

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A5SJ-r0-eb084aeb2974ee37.html)** · **[Save Format Map](Oshare-Wanko-Save-map)**

- **Full Release Title:** Oshare Wanko (Japan)
- **Game Code / Family:** `A5SJ` / `A5S`
- **Release Key:** `A5SJ-r0-eb084aeb2974ee37`
- **Engine / SDK Community:** `comm-018`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/A5SJ-r0-eb084aeb2974ee37-boot.png) ![Loaded](screenshots/A5SJ-r0-eb084aeb2974ee37-loaded.png) ![Live VRAM Tiles](screenshots/A5SJ-r0-eb084aeb2974ee37-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Oshare Wanko Save Map](Oshare-Wanko-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/oshare-wanko/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `4536` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`
- **Live mGBA VRAM/PRAM Probe (600f):** `903` non-zero tiles · `31` active palettes · VRAM ROM matches: `0/116` · PRAM ROM matches: `2/4`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 21,382 B (20.9 KiB) (0.25%) | 325 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 3,348,008 B (3.19 MiB) (39.91%) | 1 |
| **Unknown** | 5,019,218 B (4.79 MiB) (59.83%) | 318 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 644 |
| **Coverage %** | **40.17%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 334 / 644 (51.86%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (318 · 17,856 B (17.4 KiB)) · `compress.bios-lz77` (5 · 2,830 B (2.8 KiB)) · `audio.m4a-song-table` (1 · 504 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00382820` | 590,848 B (577.0 KiB) | `6.203` bits/B | 0 |
| `0x00260730` | 382,192 B (373.2 KiB) | `7.448` bits/B | 0 |
| `0x00330320` | 337,120 B (329.2 KiB) | `5.987` bits/B | 0 |
| `0x000A1134` | 330,976 B (323.2 KiB) | `6.822` bits/B | 0 |
| `0x004587A4` | 298,208 B (291.2 KiB) | `6.377` bits/B | 0 |

- **Download Asset Map:** [`A5SJ-r0-eb084aeb2974ee37.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A5SJ-r0-eb084aeb2974ee37.asset-map.json.gz) (42,377 B (41.4 KiB))

```sh
gzip -dk A5SJ-r0-eb084aeb2974ee37.asset-map.json.gz && gbakit map verify rom.gba A5SJ-r0-eb084aeb2974ee37.asset-map.json
gbakit assets export rom.gba --asset-map A5SJ-r0-eb084aeb2974ee37.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `15` · LZ77 `0x11/12`: `32` · Huffman `0x13`: `13` · RLE `0x14/15`: `16`
- **Scene & Packaging Footprint:** `15` ROM pointer tables (`≥32` entries, `0` `≥200`) · `103` relative `u32` TOCs · `187` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00e13c`, `0x00e1bc`, `0x00e1e8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00e548`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x1d0e44`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x2041b8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07404c`, `0x117824`, `0x194882`, `0x1a96b0` · ARM SWI 0x25 (`0xEF000025`): `0x1be7c8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Penny Racers

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AQAP-r0-82bac8cd9baff990.html)** · **[Save Format Map](Penny-Racers-Save-map)**

- **Full Release Title:** Penny Racers (Europe)
- **Game Code / Family:** `AQAP` / `AQA`
- **Release Key:** `AQAP-r0-82bac8cd9baff990`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AQAP-r0-82bac8cd9baff990-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Penny Racers Save Map](Penny-Racers-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/penny-racers/penny-racers.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/penny-racers/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `15` · **Caller Chains:** `5` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AQAE` (`AQAE-r0-7501109d0e47dcb6`, header family `AQA`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,881,213 B (2.75 MiB) (68.69%) | 4,053 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 36,340 B (35.5 KiB) (0.87%) | 1 |
| **Unknown** | 1,276,751 B (1.22 MiB) (30.44%) | 2,892 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 6,946 |
| **Coverage %** | **69.56%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 4,797 / 6,946 (69.06%) | — |

- **Top Identified Formats:** `compress.bios-rle` (2,880 · 1,621,486 B (1.55 MiB)) · `compress.bios-huffman` (1,040 · 1,235,336 B (1.18 MiB)) · `compress.bios-lz77` (4 · 14,303 B (14.0 KiB)) · `gfx.gba-palette` (127 · 9,344 B (9.1 KiB)) · `audio.m4a-song-table` (1 · 552 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0035F07C` | 622,992 B (608.4 KiB) | `6.413` bits/B | 1 |
| `0x002FD1FD` | 400,471 B (391.1 KiB) | `7.677` bits/B | 0 |
| `0x00025E80` | 34,876 B (34.1 KiB) | `6.622` bits/B | 0 |
| `0x000038E0` | 17,296 B (16.9 KiB) | `6.509` bits/B | 0 |
| `0x0002E720` | 13,796 B (13.5 KiB) | `6.694` bits/B | 0 |

- **Download Asset Map:** [`AQAE-r0-7501109d0e47dcb6.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AQAE-r0-7501109d0e47dcb6.asset-map.json.gz) (382,384 B (373.4 KiB))

```sh
gzip -dk AQAE-r0-7501109d0e47dcb6.asset-map.json.gz && gbakit map verify rom.gba AQAE-r0-7501109d0e47dcb6.asset-map.json
gbakit assets export rom.gba --asset-map AQAE-r0-7501109d0e47dcb6.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 1-byte charmap (base 'A' = 0x24) (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `21` · Huffman `0x13`: `7` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `22` ROM pointer tables (`≥32` entries, `3` `≥200`) · `0` relative `u32` TOCs · `237` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000e58`, `0x000ea8`, `0x000f08` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x004480`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x049c36`, `0x075922`, `0x0cfb88`, `0x127060`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

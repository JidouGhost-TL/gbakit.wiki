# Street Racing Syndicate

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BCZE-r0-7f04167ed84b6ab5.html)** · **[Save Format Map](Street-Racing-Syndicate-Save-map)**

- **Full Release Title:** Street Racing Syndicate (USA)
- **Game Code / Family:** `BCZE` / `BCZ`
- **Release Key:** `BCZE-r0-7f04167ed84b6ab5`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BCZE-r0-7f04167ed84b6ab5-boot.png) ![Loaded](screenshots/BCZE-r0-7f04167ed84b6ab5-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Street Racing Syndicate Save Map](Street-Racing-Syndicate-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/street-racing-syndicate/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 654,975 B (639.6 KiB) (15.62%) | 1,686 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 101,912 B (99.5 KiB) (2.43%) | 1 |
| **Unknown** | 3,437,417 B (3.28 MiB) (81.95%) | 1,629 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 3,316 |
| **Coverage %** | **18.05%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,183 / 3,316 (65.83%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (76 · 459,507 B (448.7 KiB)) · `gfx.gba-palette` (1,607 · 136,864 B (133.7 KiB)) · `compress.bios-huffman` (2 · 58,412 B (57.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001FE768` | 250,956 B (245.1 KiB) | `7.968` bits/B | 0 |
| `0x00050E08` | 245,184 B (239.4 KiB) | `2.999` bits/B | 0 |
| `0x0027B774` | 150,748 B (147.2 KiB) | `7.807` bits/B | 0 |
| `0x002570B8` | 145,328 B (141.9 KiB) | `7.676` bits/B | 0 |
| `0x00161E24` | 124,148 B (121.2 KiB) | `6.014` bits/B | 0 |

- **Download Asset Map:** [`BCZE-r0-7f04167ed84b6ab5.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BCZE-r0-7f04167ed84b6ab5.asset-map.json.gz) (159,764 B (156.0 KiB))

```sh
gzip -dk BCZE-r0-7f04167ed84b6ab5.asset-map.json.gz && gbakit map verify rom.gba BCZE-r0-7f04167ed84b6ab5.asset-map.json
gbakit assets export rom.gba --asset-map BCZE-r0-7f04167ed84b6ab5.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`406` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `1` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `44` ROM pointer tables (`≥32` entries, `3` `≥200`) · `0` relative `u32` TOCs · `256` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01ce20`, `0x01cf34`, `0x01d014` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x030aa8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1f492c`, `0x23e2f2`, `0x2a25ca`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

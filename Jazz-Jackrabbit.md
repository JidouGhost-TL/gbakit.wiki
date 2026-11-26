# Jazz Jackrabbit

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AJJE-r0-0269dcc38d02e354.html)** · **[Save Format Map](Jazz-Jackrabbit-Save-map)**

- **Full Release Title:** Jazz Jackrabbit (USA, Europe)
- **Game Code / Family:** `AJJE` / `AJJ`
- **Release Key:** `AJJE-r0-0269dcc38d02e354`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AJJE-r0-0269dcc38d02e354-boot.png) ![Loaded](screenshots/AJJE-r0-0269dcc38d02e354-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Jazz Jackrabbit Save Map](Jazz-Jackrabbit-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/jazz-jackrabbit/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `12` · RLE (`0x30`): `1` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V120`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,049,966 B (1.00 MiB) (25.03%) | 482 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 91,784 B (89.6 KiB) (2.19%) | 1 |
| **Unknown** | 3,052,554 B (2.91 MiB) (72.78%) | 369 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 852 |
| **Coverage %** | **27.22%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 497 / 852 (58.33%) | — |

- **Top Identified Formats:** `audio.gax-sample` (73 · 518,091 B (505.9 KiB)) · `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `compress.bios-lz77` (12 · 196,651 B (192.0 KiB)) · `gfx.gba-palette` (394 · 72,608 B (70.9 KiB)) · `compress.bios-huffman` (1 · 280 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002D93B0` | 190,960 B (186.5 KiB) | `6.430` bits/B | 0 |
| `0x0022B300` | 170,688 B (166.7 KiB) | `7.235` bits/B | 0 |
| `0x00133320` | 132,800 B (129.7 KiB) | `3.998` bits/B | 0 |
| `0x003A1A95` | 127,306 B (124.3 KiB) | `6.408` bits/B | 1 |
| `0x00158840` | 122,080 B (119.2 KiB) | `3.502` bits/B | 0 |

- **Download Asset Map:** [`AJJE-r0-0269dcc38d02e354.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AJJE-r0-0269dcc38d02e354.asset-map.json.gz) (49,643 B (48.5 KiB))

```sh
gzip -dk AJJE-r0-0269dcc38d02e354.asset-map.json.gz && gbakit map verify rom.gba AJJE-r0-0269dcc38d02e354.asset-map.json
gbakit assets export rom.gba --asset-map AJJE-r0-0269dcc38d02e354.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`678` ASCII strings · `3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `21` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `7` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `17` ROM pointer tables (`≥32` entries, `0` `≥200`) · `40` relative `u32` TOCs · `447` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0023e0`, `0x00243c`, `0x002800` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0024f8`, `0x002560`, `0x0025d0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x08d1b6`, `0x31a542`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

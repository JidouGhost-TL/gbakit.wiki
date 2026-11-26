# Shrek - Smash n' Crash Racing

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B4IE-r0-60a5d3578ede2721.html)** · **[Save Format Map](Shrek-Smash-n-Crash-Racing-Save-map)**

- **Full Release Title:** Shrek - Smash n' Crash Racing (USA)
- **Game Code / Family:** `B4IE` / `B4I`
- **Release Key:** `B4IE-r0-60a5d3578ede2721`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/B4IE-r0-60a5d3578ede2721-boot.png) ![Loaded](screenshots/B4IE-r0-60a5d3578ede2721-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Shrek - Smash n' Crash Racing Save Map](Shrek-Smash-n-Crash-Racing-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/shrek-smash-n-crash-racing/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 10,624 B (10.4 KiB) (0.13%) | 117 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 3,005,872 B (2.87 MiB) (35.83%) | 1 |
| **Unknown** | 5,372,112 B (5.12 MiB) (64.04%) | 115 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 233 |
| **Coverage %** | **35.96%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 123 / 233 (52.79%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (116 · 10,432 B (10.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x003A2708` | 1,038,584 B (1014.2 KiB) | `6.595` bits/B | 0 |
| `0x00333700` | 454,632 B (444.0 KiB) | `6.442` bits/B | 0 |
| `0x00263650` | 446,940 B (436.5 KiB) | `4.939` bits/B | 0 |
| `0x004B450C` | 426,428 B (416.4 KiB) | `2.904` bits/B | 0 |
| `0x000AF438` | 333,000 B (325.2 KiB) | `7.938` bits/B | 0 |

- **Download Asset Map:** [`B4IE-r0-60a5d3578ede2721.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B4IE-r0-60a5d3578ede2721.asset-map.json.gz) (14,662 B (14.3 KiB))

```sh
gzip -dk B4IE-r0-60a5d3578ede2721.asset-map.json.gz && gbakit map verify rom.gba B4IE-r0-60a5d3578ede2721.asset-map.json
gbakit assets export rom.gba --asset-map B4IE-r0-60a5d3578ede2721.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`130` ASCII strings · `5` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `21` · Huffman `0x13`: `5` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `3` ROM pointer tables (`≥32` entries, `0` `≥200`) · `115` relative `u32` TOCs · `83` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03d890`, `0x03e1b0`, `0x03e1c0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03dffc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x067e38`, `0x09076c`, `0x0a76de`, `0x0ccc4c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Ao-Zora to Nakama-tachi - Yume no Bouken

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AAZJ-r0-9686b20f0aed537c.html)** · **[Save Format Map](Ao-Zora-to-Nakama-tachi-Yume-no-Bouken-Save-map)**

- **Full Release Title:** Ao-Zora to Nakama-tachi - Yume no Bouken (Japan)
- **Game Code / Family:** `AAZJ` / `AAZ`
- **Release Key:** `AAZJ-r0-9686b20f0aed537c`
- **Engine / SDK Community:** `comm-018`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AAZJ-r0-9686b20f0aed537c-boot.png) ![Loaded](screenshots/AAZJ-r0-9686b20f0aed537c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Ao-Zora to Nakama-tachi - Yume no Bouken Save Map](Ao-Zora-to-Nakama-tachi-Yume-no-Bouken-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/ao-zora-to-nakama-tachi-yume-no-bouken/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `3316` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 22,082 B (21.6 KiB) (0.53%) | 309 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 520,496 B (508.3 KiB) (12.41%) | 1 |
| **Unknown** | 3,651,726 B (3.48 MiB) (87.06%) | 289 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 599 |
| **Coverage %** | **12.94%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 332 / 599 (55.43%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (304 · 20,768 B (20.3 KiB)) · `compress.bios-lz77` (3 · 658 B) · `audio.m4a-song-table` (1 · 464 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00208024` | 753,980 B (736.3 KiB) | `5.139` bits/B | 0 |
| `0x0017E514` | 419,580 B (409.7 KiB) | `5.875` bits/B | 0 |
| `0x000A2120` | 209,152 B (204.2 KiB) | `5.625` bits/B | 0 |
| `0x002D052C` | 197,600 B (193.0 KiB) | `5.886` bits/B | 1 |
| `0x00356F24` | 171,948 B (167.9 KiB) | `6.435` bits/B | 0 |

- **Download Asset Map:** [`AAZJ-r0-9686b20f0aed537c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AAZJ-r0-9686b20f0aed537c.asset-map.json.gz) (36,082 B (35.2 KiB))

```sh
gzip -dk AAZJ-r0-9686b20f0aed537c.asset-map.json.gz && gbakit map verify rom.gba AAZJ-r0-9686b20f0aed537c.asset-map.json
gbakit assets export rom.gba --asset-map AAZJ-r0-9686b20f0aed537c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `23` · LZ77 `0x11/12`: `48` · Huffman `0x13`: `10` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `14` ROM pointer tables (`≥32` entries, `2` `≥200`) · `18` relative `u32` TOCs · `151` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x007b44`, `0x007bc4`, `0x007bf0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x007f4c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0f391c`, `0x123d22`, `0x2c1fae`, `0x2f86a0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

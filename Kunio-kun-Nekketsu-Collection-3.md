# Kunio-kun Nekketsu Collection 3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B9CJ-r0-90ac9e05cb65c48d.html)** · **[Save Format Map](Kunio-kun-Nekketsu-Collection-3-Save-map)**

- **Full Release Title:** Kunio-kun Nekketsu Collection 3 (Japan)
- **Game Code / Family:** `B9CJ` / `B9C`
- **Release Key:** `B9CJ-r0-90ac9e05cb65c48d`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/B9CJ-r0-90ac9e05cb65c48d-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kunio-kun Nekketsu Collection 3 Save Map](Kunio-kun-Nekketsu-Collection-3-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kunio-kun-nekketsu-collection-3/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 274,848 B (268.4 KiB) (6.55%) | 62 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,632,396 B (2.51 MiB) (62.76%) | 1 |
| **Unknown** | 1,287,060 B (1.23 MiB) (30.69%) | 59 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 122 |
| **Coverage %** | **69.31%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 63 / 122 (51.64%) | — |

- **Top Identified Formats:** `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `gfx.gba-palette` (54 · 10,368 B (10.1 KiB)) · `audio.m4a-song-table` (1 · 1,784 B (1.7 KiB)) · `studio.is-asc03` (5 · 360 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001079A4` | 232,316 B (226.9 KiB) | `5.632` bits/B | 0 |
| `0x00140540` | 196,148 B (191.6 KiB) | `6.716` bits/B | 0 |
| `0x000926F0` | 148,058 B (144.6 KiB) | `6.930` bits/B | 0 |
| `0x00060C08` | 125,436 B (122.5 KiB) | `6.432` bits/B | 0 |
| `0x00045240` | 111,036 B (108.4 KiB) | `7.099` bits/B | 0 |

- **Download Asset Map:** [`B9CJ-r0-90ac9e05cb65c48d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B9CJ-r0-90ac9e05cb65c48d.asset-map.json.gz) (8,257 B (8.1 KiB))

```sh
gzip -dk B9CJ-r0-90ac9e05cb65c48d.asset-map.json.gz && gbakit map verify rom.gba B9CJ-r0-90ac9e05cb65c48d.asset-map.json
gbakit assets export rom.gba --asset-map B9CJ-r0-90ac9e05cb65c48d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`2` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `2` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `1` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `82` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0008dc`, `0x000910` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x005d70`, `0x005e78`, `0x00621c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x00799e`, `0x0b3f5a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

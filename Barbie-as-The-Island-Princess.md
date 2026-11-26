# Barbie as The Island Princess

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BBNE-r0-7b049b53b0926eef.html)** · **[Save Format Map](Barbie-as-The-Island-Princess-Save-map)**

- **Full Release Title:** Barbie as The Island Princess (USA)
- **Game Code / Family:** `BBNE` / `BBN`
- **Release Key:** `BBNE-r0-7b049b53b0926eef`
- **Engine / SDK Community:** `comm-088`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BBNE-r0-7b049b53b0926eef-boot.png) ![Loaded](screenshots/BBNE-r0-7b049b53b0926eef-loaded.png) ![Live VRAM Tiles](screenshots/BBNE-r0-7b049b53b0926eef-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Barbie as The Island Princess Save Map](Barbie-as-The-Island-Princess-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/barbie-as-the-island-princess/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `158` · RLE (`0x30`): `0` · Compressed Pointer Tables: `12` · SDK Save Tags: `EEPROM_V124`
- **Live mGBA VRAM/PRAM Probe (600f):** `382` non-zero tiles · `18` active palettes · VRAM ROM matches: `0/48` · PRAM ROM matches: `0/2`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,126,797 B (2.03 MiB) (25.35%) | 512 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,787,204 B (1.70 MiB) (21.31%) | 1 |
| **Unknown** | 4,474,607 B (4.27 MiB) (53.34%) | 396 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 909 |
| **Coverage %** | **46.66%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 645 / 909 (70.96%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (167 · 1,432,939 B (1.37 MiB)) · `audio.krawall-sample` (4 · 462,488 B (451.6 KiB)) · `compress.bios-huffman` (1 · 176,170 B (172.0 KiB)) · `gfx.gba-palette` (339 · 55,008 B (53.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00338360` | 600,332 B (586.3 KiB) | `6.255` bits/B | 0 |
| `0x003CAC8C` | 575,720 B (562.2 KiB) | `6.049` bits/B | 0 |
| `0x002BDEFC` | 416,140 B (406.4 KiB) | `6.137` bits/B | 0 |
| `0x0045FCA8` | 381,992 B (373.0 KiB) | `5.561` bits/B | 0 |
| `0x001E8470` | 245,856 B (240.1 KiB) | `1.264` bits/B | 1 |

- **Download Asset Map:** [`BBNE-r0-7b049b53b0926eef.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BBNE-r0-7b049b53b0926eef.asset-map.json.gz) (49,588 B (48.4 KiB))

```sh
gzip -dk BBNE-r0-7b049b53b0926eef.asset-map.json.gz && gbakit map verify rom.gba BBNE-r0-7b049b53b0926eef.asset-map.json
gbakit assets export rom.gba --asset-map BBNE-r0-7b049b53b0926eef.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`180` ASCII strings · `4` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `284` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x006c38`, `0x006c44`, `0x00792c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x007bd4`, `0x007c8c`, `0x007d10`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x50004e`, `0x5245f8`, `0x5536dc`, `0x574942`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

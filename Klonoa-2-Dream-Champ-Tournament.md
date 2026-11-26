# Klonoa 2 - Dream Champ Tournament

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AN6E-r0-2309b8c97aeb7fb6.html)** · **[Save Format Map](Klonoa-2-Dream-Champ-Tournament-Save-map)**

- **Full Release Title:** Klonoa 2 - Dream Champ Tournament (USA)
- **Game Code / Family:** `AN6E` / `AN6`
- **Release Key:** `AN6E-r0-2309b8c97aeb7fb6`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AN6E-r0-2309b8c97aeb7fb6-boot.png) ![Loaded](screenshots/AN6E-r0-2309b8c97aeb7fb6-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Klonoa 2 - Dream Champ Tournament Save Map](Klonoa-2-Dream-Champ-Tournament-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/klonoa-2-dream-champ-tournament/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `42` · RLE (`0x30`): `215` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 63,994 B (62.5 KiB) (1.53%) | 590 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 82,828 B (80.9 KiB) (1.97%) | 1 |
| **Unknown** | 4,047,482 B (3.86 MiB) (96.50%) | 551 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,142 |
| **Coverage %** | **3.50%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 607 / 1,142 (53.15%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (585 · 60,480 B (59.1 KiB)) · `audio.m4a-song-table` (1 · 1,584 B (1.5 KiB)) · `compress.bios-rle` (2 · 958 B) · `compress.bios-huffman` (1 · 780 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0028B1EC` | 582,540 B (568.9 KiB) | `7.927` bits/B | 0 |
| `0x00203830` | 293,492 B (286.6 KiB) | `7.911` bits/B | 1 |
| `0x00389A10` | 264,996 B (258.8 KiB) | `7.918` bits/B | 0 |
| `0x0024C5CC` | 254,996 B (249.0 KiB) | `7.902` bits/B | 0 |
| `0x00198714` | 231,704 B (226.3 KiB) | `6.992` bits/B | 0 |

- **Download Asset Map:** [`AN6E-r0-2309b8c97aeb7fb6.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AN6E-r0-2309b8c97aeb7fb6.asset-map.json.gz) (62,723 B (61.3 KiB))

```sh
gzip -dk AN6E-r0-2309b8c97aeb7fb6.asset-map.json.gz && gbakit map verify rom.gba AN6E-r0-2309b8c97aeb7fb6.asset-map.json
gbakit assets export rom.gba --asset-map AN6E-r0-2309b8c97aeb7fb6.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`2` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `14` · RLE `0x14/15`: `19`
- **Scene & Packaging Footprint:** `48` ROM pointer tables (`≥32` entries, `3` `≥200`) · `0` relative `u32` TOCs · `113` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1c498c`, `0x222ae8`, `0x223e8c`, `0x23c848`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

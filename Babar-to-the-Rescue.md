# Babar to the Rescue

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BBVE-r0-4939b00cfc6476f4.html)** · **[Save Format Map](Babar-to-the-Rescue-Save-map)**

- **Full Release Title:** Babar to the Rescue (USA) (En,Fr,Es)
- **Game Code / Family:** `BBVE` / `BBV`
- **Release Key:** `BBVE-r0-4939b00cfc6476f4`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BBVE-r0-4939b00cfc6476f4-boot.png) ![Loaded](screenshots/BBVE-r0-4939b00cfc6476f4-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Babar to the Rescue Save Map](Babar-to-the-Rescue-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/babar-to-the-rescue/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `15` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`
- **DirectSound WaveData PCM:** `1` samples (`0` looped, `256.0 KB` PCM)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 407,908 B (398.3 KiB) (9.73%) | 564 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 50,268 B (49.1 KiB) (1.20%) | 1 |
| **Unknown** | 3,736,128 B (3.56 MiB) (89.08%) | 495 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,060 |
| **Coverage %** | **10.92%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 594 / 1,060 (56.04%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (65 · 381,220 B (372.3 KiB)) · `gfx.gba-palette` (498 · 26,496 B (25.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0018C0A0` | 1,164,088 B (1.11 MiB) | `5.640` bits/B | 0 |
| `0x00122628` | 432,728 B (422.6 KiB) | `5.505` bits/B | 0 |
| `0x002A83F8` | 427,324 B (417.3 KiB) | `4.660` bits/B | 0 |
| `0x00310954` | 401,992 B (392.6 KiB) | `7.819` bits/B | 0 |
| `0x00010604` | 393,380 B (384.2 KiB) | `6.230` bits/B | 0 |

- **Download Asset Map:** [`BBVE-r0-4939b00cfc6476f4.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BBVE-r0-4939b00cfc6476f4.asset-map.json.gz) (65,878 B (64.3 KiB))

```sh
gzip -dk BBVE-r0-4939b00cfc6476f4.asset-map.json.gz && gbakit map verify rom.gba BBVE-r0-4939b00cfc6476f4.asset-map.json
gbakit assets export rom.gba --asset-map BBVE-r0-4939b00cfc6476f4.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`258` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `2` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `21` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `347` OAM metasprite hits · FourCC archives: `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x182cba`, `0x205a5a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Invincible Iron Man, The

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AIOE-r0-74674f2aeb2027b4.html)** · **[Save Format Map](Invincible-Iron-Man-The-Save-map)**

- **Full Release Title:** Invincible Iron Man, The (USA, Europe)
- **Game Code / Family:** `AIOE` / `AIO`
- **Release Key:** `AIOE-r0-74674f2aeb2027b4`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AIOE-r0-74674f2aeb2027b4-boot.png) ![Loaded](screenshots/AIOE-r0-74674f2aeb2027b4-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Invincible Iron Man, The Save Map](Invincible-Iron-Man-The-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/invincible-iron-man-the/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V120`
- **DirectSound WaveData PCM:** `3` samples (`0` looped, `134.9 KB` PCM)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 18,400 B (18.0 KiB) (0.44%) | 135 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 107,700 B (105.2 KiB) (2.57%) | 1 |
| **Unknown** | 4,068,204 B (3.88 MiB) (96.99%) | 126 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 262 |
| **Coverage %** | **3.01%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 139 / 262 (53.05%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (134 · 18,208 B (17.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0031EC04` | 728,120 B (711.1 KiB) | `6.033` bits/B | 0 |
| `0x00290A28` | 576,100 B (562.6 KiB) | `6.754` bits/B | 0 |
| `0x00083C54` | 384,728 B (375.7 KiB) | `7.924` bits/B | 0 |
| `0x0011ED14` | 377,772 B (368.9 KiB) | `5.024` bits/B | 0 |
| `0x001A284C` | 184,984 B (180.6 KiB) | `5.372` bits/B | 0 |

- **Download Asset Map:** [`AIOE-r0-74674f2aeb2027b4.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AIOE-r0-74674f2aeb2027b4.asset-map.json.gz) (16,539 B (16.2 KiB))

```sh
gzip -dk AIOE-r0-74674f2aeb2027b4.asset-map.json.gz && gbakit map verify rom.gba AIOE-r0-74674f2aeb2027b4.asset-map.json
gbakit assets export rom.gba --asset-map AIOE-r0-74674f2aeb2027b4.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`8` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `23` · Huffman `0x13`: `5` · RLE `0x14/15`: `23`
- **Scene & Packaging Footprint:** `3` ROM pointer tables (`≥32` entries, `0` `≥200`) · `11` relative `u32` TOCs · `173` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x065ea4`, `0x0906f4`, `0x0eb5c4`, `0x0fbf4a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

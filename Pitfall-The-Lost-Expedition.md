# Pitfall - The Lost Expedition

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BPHE-r0-36e5243a4852542b.html)** · **[Save Format Map](Pitfall-The-Lost-Expedition-Save-map)**

- **Full Release Title:** Pitfall - The Lost Expedition (USA)
- **Game Code / Family:** `BPHE` / `BPH`
- **Release Key:** `BPHE-r0-36e5243a4852542b`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BPHE-r0-36e5243a4852542b-boot.png) ![Loaded](screenshots/BPHE-r0-36e5243a4852542b-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Pitfall - The Lost Expedition Save Map](Pitfall-The-Lost-Expedition-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pitfall-the-lost-expedition/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V120`
- **DirectSound WaveData PCM:** `7` samples (`0` looped, `199.9 KB` PCM)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 37,920 B (37.0 KiB) (0.45%) | 250 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 44,160 B (43.1 KiB) (0.53%) | 1 |
| **Unknown** | 8,306,528 B (7.92 MiB) (99.02%) | 235 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 486 |
| **Coverage %** | **0.98%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 270 / 486 (55.56%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (249 · 37,728 B (36.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00610880` | 1,933,252 B (1.84 MiB) | `4.976` bits/B | 0 |
| `0x00580320` | 529,032 B (516.6 KiB) | `5.734` bits/B | 0 |
| `0x00113260` | 475,316 B (464.2 KiB) | `7.914` bits/B | 0 |
| `0x00412590` | 393,416 B (384.2 KiB) | `5.265` bits/B | 0 |
| `0x00273868` | 313,668 B (306.3 KiB) | `4.626` bits/B | 0 |

- **Download Asset Map:** [`BPHE-r0-36e5243a4852542b.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BPHE-r0-36e5243a4852542b.asset-map.json.gz) (30,098 B (29.4 KiB))

```sh
gzip -dk BPHE-r0-36e5243a4852542b.asset-map.json.gz && gbakit map verify rom.gba BPHE-r0-36e5243a4852542b.asset-map.json
gbakit assets export rom.gba --asset-map BPHE-r0-36e5243a4852542b.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`584` ASCII strings · `13` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `22` · Huffman `0x13`: `4` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `10` ROM pointer tables (`≥32` entries, `1` `≥200`) · `176` relative `u32` TOCs · `227` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0f5c00`, `0x10e036`, `0x168d34`, `0x16c11c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

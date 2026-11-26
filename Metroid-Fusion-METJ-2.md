# Metroid Fusion

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/METJ-r0-5277658adc0f5f68.html)** · **[Save Format Map](Metroid-Fusion-METJ-2-Save-map)**

- **Full Release Title:** Metroid Fusion (Europe) (En,Fr,De,Es,It) (Beta) (2002-09-11)
- **Game Code / Family:** `METJ` / `MET`
- **Release Key:** `METJ-r0-5277658adc0f5f68`
- **Engine / SDK Community:** `comm-047`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/METJ-r0-5277658adc0f5f68-boot.png) ![Loaded](screenshots/METJ-r0-5277658adc0f5f68-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Metroid Fusion Save Map](Metroid-Fusion-METJ-2-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/metroid-fusion-metj-2/metroid-fusion-metj-2.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/metroid-fusion-metj-2/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `14` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **DirectSound WaveData PCM:** `111` samples (`51` looped, `333.9 KB` PCM)

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `METJ` (`METJ-r0-0404cd42585d2e27`, header family `MET`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,049,374 B (1.95 MiB) (24.43%) | 2,355 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 131,072 B (128.0 KiB) (1.56%) | 1 |
| **Unknown** | 6,208,162 B (5.92 MiB) (74.01%) | 2,108 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,464 |
| **Coverage %** | **25.99%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,468 / 4,464 (55.29%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (312 · 1,712,280 B (1.63 MiB)) · `gfx.gba-palette` (2,038 · 244,256 B (238.5 KiB)) · `compress.bios-huffman` (3 · 86,686 B (84.7 KiB)) · `audio.m4a-song-table` (1 · 5,960 B (5.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0071D874` | 796,556 B (777.9 KiB) | `5.198` bits/B | 0 |
| `0x0020E0C0` | 466,960 B (456.0 KiB) | `6.909` bits/B | 0 |
| `0x001AF168` | 338,296 B (330.4 KiB) | `6.439` bits/B | 0 |
| `0x00103420` | 276,480 B (270.0 KiB) | `4.350` bits/B | 0 |
| `0x000AA80C` | 148,044 B (144.6 KiB) | `6.768` bits/B | 8 |

- **Download Asset Map:** [`METJ-r0-0404cd42585d2e27.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/METJ-r0-0404cd42585d2e27.asset-map.json.gz) (242,814 B (237.1 KiB))

```sh
gzip -dk METJ-r0-0404cd42585d2e27.asset-map.json.gz && gbakit map verify rom.gba METJ-r0-0404cd42585d2e27.asset-map.json
gbakit assets export rom.gba --asset-map METJ-r0-0404cd42585d2e27.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`14` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `18` · LZ77 `0x11/12`: `23` · Huffman `0x13`: `11` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `150` ROM pointer tables (`≥32` entries, `10` `≥200`) · `2` relative `u32` TOCs · `225` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x07ca6c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x15cdaa`, `0x15d3f6`, `0x166860`, `0x1847e2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

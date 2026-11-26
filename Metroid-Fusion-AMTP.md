# Metroid Fusion

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMTP-r0-a024ef6fa8ff1944.html)** · **[Save Format Map](Metroid-Fusion-AMTP-Save-map)**

- **Full Release Title:** Metroid Fusion (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `AMTP` / `AMT`
- **Release Key:** `AMTP-r0-a024ef6fa8ff1944`
- **Engine / SDK Community:** `comm-047`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AMTP-r0-a024ef6fa8ff1944-boot.png) ![Loaded](screenshots/AMTP-r0-a024ef6fa8ff1944-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Metroid Fusion Save Map](Metroid-Fusion-AMTP-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/metroid-fusion-amtp/metroid-fusion-amtp.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/metroid-fusion-amtp/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `8` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AMTE` (`AMTE-r0-a56ce3d7f8f3f4f4`, header family `AMT`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,985,017 B (1.89 MiB) (23.66%) | 2,393 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 398,136 B (388.8 KiB) (4.75%) | 1 |
| **Unknown** | 6,005,455 B (5.73 MiB) (71.59%) | 2,138 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,532 |
| **Coverage %** | **28.41%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,510 / 4,532 (55.38%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (311 · 1,706,261 B (1.63 MiB)) · `gfx.gba-palette` (2,078 · 248,896 B (243.1 KiB)) · `compress.bios-huffman` (2 · 23,708 B (23.2 KiB)) · `audio.m4a-song-table` (1 · 5,960 B (5.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x007151F4` | 563,924 B (550.7 KiB) | `6.799` bits/B | 0 |
| `0x0020A178` | 483,456 B (472.1 KiB) | `6.937` bits/B | 0 |
| `0x001A5454` | 362,308 B (353.8 KiB) | `6.433` bits/B | 0 |
| `0x000EE534` | 179,792 B (175.6 KiB) | `5.729` bits/B | 0 |
| `0x000B143C` | 122,116 B (119.3 KiB) | `6.735` bits/B | 0 |

- **Download Asset Map:** [`AMTE-r0-a56ce3d7f8f3f4f4.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AMTE-r0-a56ce3d7f8f3f4f4.asset-map.json.gz) (245,711 B (240.0 KiB))

```sh
gzip -dk AMTE-r0-a56ce3d7f8f3f4f4.asset-map.json.gz && gbakit map verify rom.gba AMTE-r0-a56ce3d7f8f3f4f4.asset-map.json
gbakit assets export rom.gba --asset-map AMTE-r0-a56ce3d7f8f3f4f4.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`11` ASCII strings · `4` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `27` · Huffman `0x13`: `11` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `149` ROM pointer tables (`≥32` entries, `10` `≥200`) · `0` relative `u32` TOCs · `472` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x07ee68`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x130b6a`, `0x1311b6`, `0x147990`, `0x15c330`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

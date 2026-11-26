# Dragon Ball Z - Bukuu Tougeki

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AZJJ-r0-1aa47934a937cdf1.html)** · **[Save Format Map](Dragon-Ball-Z-Bukuu-Tougeki-Save-map)**

- **Full Release Title:** Dragon Ball Z - Bukuu Tougeki (Japan)
- **Game Code / Family:** `AZJJ` / `AZJ`
- **Release Key:** `AZJJ-r0-1aa47934a937cdf1`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AZJJ-r0-1aa47934a937cdf1-boot.png) ![Loaded](screenshots/AZJJ-r0-1aa47934a937cdf1-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Dragon Ball Z - Bukuu Tougeki Save Map](Dragon-Ball-Z-Bukuu-Tougeki-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/dragon-ball-z-bukuu-tougeki/dragon-ball-z-bukuu-tougeki.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/dragon-ball-z-bukuu-tougeki/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `16` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AZJE` (`AZJE-r0-588fd0bb53541a0c`, header family `AZJ`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 16,259,265 B (15.51 MiB) (96.91%) | 519 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 517,951 B (505.8 KiB) (3.09%) | 455 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 974 |
| **Coverage %** | **96.91%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 546 / 974 (56.06%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 15,766,124 B (15.04 MiB)) · `compress.bios-lz77` (80 · 426,037 B (416.1 KiB)) · `gfx.gba-palette` (436 · 60,512 B (59.1 KiB)) · `audio.m4a-song-table` (1 · 6,400 B (6.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00052814` | 44,208 B (43.2 KiB) | `3.838` bits/B | 0 |
| `0x00017130` | 35,792 B (35.0 KiB) | `6.541` bits/B | 0 |
| `0x00036228` | 30,936 B (30.2 KiB) | `6.620` bits/B | 0 |
| `0x00043D3C` | 25,744 B (25.1 KiB) | `6.663` bits/B | 0 |
| `0x00008020` | 20,504 B (20.0 KiB) | `6.566` bits/B | 0 |

- **Download Asset Map:** [`AZJE-r0-588fd0bb53541a0c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AZJE-r0-588fd0bb53541a0c.asset-map.json.gz) (49,048 B (47.9 KiB))

```sh
gzip -dk AZJE-r0-588fd0bb53541a0c.asset-map.json.gz && gbakit map verify rom.gba AZJE-r0-588fd0bb53541a0c.asset-map.json
gbakit assets export rom.gba --asset-map AZJE-r0-588fd0bb53541a0c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`48` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `17` · LZ77 `0x11/12`: `33` · Huffman `0x13`: `14` · RLE `0x14/15`: `19`
- **Scene & Packaging Footprint:** `85` ROM pointer tables (`≥32` entries, `22` `≥200`) · `80` relative `u32` TOCs · `170` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00196c`, `0x0019ec`, `0x001a18` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001d68`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b2b52`, `0x0bae8e`, `0x0bead0`, `0x0cdd86`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

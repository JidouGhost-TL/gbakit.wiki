# Digimon - Battle Spirit 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BDSP-r0-6362b9ea3f4c9955.html)** · **[Save Format Map](Digimon-Battle-Spirit-2-Save-map)**

- **Full Release Title:** Digimon - Battle Spirit 2 (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BDSP` / `BDS`
- **Release Key:** `BDSP-r0-6362b9ea3f4c9955`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BDSP-r0-6362b9ea3f4c9955-boot.png) ![Loaded](screenshots/BDSP-r0-6362b9ea3f4c9955-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Digimon - Battle Spirit 2 Save Map](Digimon-Battle-Spirit-2-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/digimon-battle-spirit-2/digimon-battle-spirit-2.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/digimon-battle-spirit-2/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `10` · **Caller Chains:** `6` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BDSE` (`BDSE-r0-6c8e8c45b4ba2d11`, header family `BDS`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 976,050 B (953.2 KiB) (23.27%) | 1,075 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 3,218,254 B (3.07 MiB) (76.73%) | 915 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,990 |
| **Coverage %** | **23.27%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,139 / 1,990 (57.24%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 603,776 B (589.6 KiB)) · `compress.bios-lz77` (291 · 248,834 B (243.0 KiB)) · `gfx.gba-palette` (781 · 122,432 B (119.6 KiB)) · `audio.m4a-song-table` (1 · 816 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000D0E2C` | 177,360 B (173.2 KiB) | `4.304` bits/B | 0 |
| `0x0027B834` | 170,936 B (166.9 KiB) | `5.310` bits/B | 0 |
| `0x001FC5EC` | 162,008 B (158.2 KiB) | `4.437` bits/B | 0 |
| `0x00161EB8` | 138,064 B (134.8 KiB) | `4.310` bits/B | 0 |
| `0x00223EE4` | 126,336 B (123.4 KiB) | `4.288` bits/B | 0 |

- **Download Asset Map:** [`BDSE-r0-6c8e8c45b4ba2d11.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BDSE-r0-6c8e8c45b4ba2d11.asset-map.json.gz) (110,381 B (107.8 KiB))

```sh
gzip -dk BDSE-r0-6c8e8c45b4ba2d11.asset-map.json.gz && gbakit map verify rom.gba BDSE-r0-6c8e8c45b4ba2d11.asset-map.json
gbakit assets export rom.gba --asset-map BDSE-r0-6c8e8c45b4ba2d11.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `2` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `19` ROM pointer tables (`≥32` entries, `0` `≥200`) · `15` relative `u32` TOCs · `169` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x367b34`, `0x367b68` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x15b760`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x019158`, `0x06117a`, `0x20a806`, `0x375a54`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Mother 1+2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2UJ-r0-fd444702f465698e.html)** · **[Save Format Map](Mother-1-2-Save-map)**

- **Full Release Title:** Mother 1+2 (Japan)
- **Game Code / Family:** `A2UJ` / `A2U`
- **Release Key:** `A2UJ-r0-fd444702f465698e`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A2UJ-r0-fd444702f465698e-boot.png) ![Loaded](screenshots/A2UJ-r0-fd444702f465698e-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Mother 1+2 Save Map](Mother-1-2-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/mother-1-2/mother-1-2.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mother-1-2/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `9` · **Caller Chains:** `3` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,410,144 B (1.34 MiB) (8.41%) | 2,238 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 257 B (0.00%) | 1 |
| **Unknown** | 15,366,815 B (14.65 MiB) (91.59%) | 1,808 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 4,047 |
| **Coverage %** | **8.41%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,358 / 4,047 (58.27%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1,010 · 1,175,936 B (1.12 MiB)) · `compress.bios-huffman` (2 · 127,400 B (124.4 KiB)) · `gfx.gba-palette` (1,224 · 103,008 B (100.6 KiB)) · `audio.m4a-song-table` (1 · 3,608 B (3.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0073DEDC` | 9,183,267 B (8.76 MiB) | `2.823` bits/B | 1 |
| `0x0027AEA4` | 237,540 B (232.0 KiB) | `6.843` bits/B | 0 |
| `0x003C5EC0` | 177,872 B (173.7 KiB) | `0.785` bits/B | 0 |
| `0x00332DB5` | 164,727 B (160.9 KiB) | `0.863` bits/B | 0 |
| `0x00133904` | 164,208 B (160.4 KiB) | `7.092` bits/B | 0 |

- **Download Asset Map:** [`A2UJ-r0-fd444702f465698e.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A2UJ-r0-fd444702f465698e.asset-map.json.gz) (239,856 B (234.2 KiB))

```sh
gzip -dk A2UJ-r0-fd444702f465698e.asset-map.json.gz && gbakit map verify rom.gba A2UJ-r0-fd444702f465698e.asset-map.json
gbakit assets export rom.gba --asset-map A2UJ-r0-fd444702f465698e.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`3` ASCII strings · `1` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `4` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `53` ROM pointer tables (`≥32` entries, `6` `≥200`) · `139` relative `u32` TOCs · `454` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x45a760`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x465eb8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x38241c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x154eca`, `0x326222`, `0x3acd38`, `0x3ae306`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

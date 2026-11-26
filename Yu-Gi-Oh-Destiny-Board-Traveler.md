# Yu-Gi-Oh! - Destiny Board Traveler

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BYDP-r0-c21b68917037ee1d.html)** · **[Save Format Map](Yu-Gi-Oh-Destiny-Board-Traveler-Save-map)**

- **Full Release Title:** Yu-Gi-Oh! - Destiny Board Traveler (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BYDP` / `BYD`
- **Release Key:** `BYDP-r0-c21b68917037ee1d`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BYDP-r0-c21b68917037ee1d-boot.png) ![Loaded](screenshots/BYDP-r0-c21b68917037ee1d-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Yu-Gi-Oh! - Destiny Board Traveler Save Map](Yu-Gi-Oh-Destiny-Board-Traveler-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/yu-gi-oh-destiny-board-traveler/yu-gi-oh-destiny-board-traveler.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/yu-gi-oh-destiny-board-traveler/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `13` · **Caller Chains:** `4` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BYDE` (`BYDE-r0-ca818f32cba69d4a`, header family `BYD`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 760,282 B (742.5 KiB) (9.06%) | 851 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 78,496 B (76.7 KiB) (0.94%) | 1 |
| **Unknown** | 7,549,830 B (7.20 MiB) (90.00%) | 723 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,575 |
| **Coverage %** | **10.00%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 865 / 1,575 (54.92%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (214 · 481,306 B (470.0 KiB)) · `gfx.gba-palette` (635 · 275,200 B (268.8 KiB)) · `audio.m4a-song-table` (1 · 3,584 B (3.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00252620` | 5,875,520 B (5.60 MiB) | `6.141` bits/B | 8 |
| `0x00197076` | 763,818 B (745.9 KiB) | `5.793` bits/B | 0 |
| `0x00053A6C` | 194,336 B (189.8 KiB) | `5.641` bits/B | 0 |
| `0x00021720` | 61,408 B (60.0 KiB) | `6.634` bits/B | 0 |
| `0x0014204C` | 52,856 B (51.6 KiB) | `3.682` bits/B | 0 |

- **Download Asset Map:** [`BYDE-r0-ca818f32cba69d4a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BYDE-r0-ca818f32cba69d4a.asset-map.json.gz) (86,050 B (84.0 KiB))

```sh
gzip -dk BYDE-r0-ca818f32cba69d4a.asset-map.json.gz && gbakit map verify rom.gba BYDE-r0-ca818f32cba69d4a.asset-map.json
gbakit assets export rom.gba --asset-map BYDE-r0-ca818f32cba69d4a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`3,280` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `26` · LZ77 `0x11/12`: `26` · Huffman `0x13`: `9` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `47` ROM pointer tables (`≥32` entries, `6` `≥200`) · `3` relative `u32` TOCs · `249` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x033368`, `0x03ff28`, `0x03ff6c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0402cc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x12360a`, `0x128f0e`, `0x12a5b0`, `0x12f54e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

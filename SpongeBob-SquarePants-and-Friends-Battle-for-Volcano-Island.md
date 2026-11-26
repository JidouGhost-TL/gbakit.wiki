# SpongeBob SquarePants and Friends - Battle for Volcano Island

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BNVP-r0-6e37f1cb4eaf5067.html)** · **[Save Format Map](SpongeBob-SquarePants-and-Friends-Battle-for-Volcano-Island-Save-map)**

- **Full Release Title:** SpongeBob SquarePants and Friends - Battle for Volcano Island (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `BNVP` / `BNV`
- **Release Key:** `BNVP-r0-6e37f1cb4eaf5067`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BNVP-r0-6e37f1cb4eaf5067-boot.png) ![Loaded](screenshots/BNVP-r0-6e37f1cb4eaf5067-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[SpongeBob SquarePants and Friends - Battle for Volcano Island Save Map](SpongeBob-SquarePants-and-Friends-Battle-for-Volcano-Island-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/spongebob-squarepants-and-friends-battle-for-volcano-island/spongebob-squarepants-and-friends-battle-for-volcano-island.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/spongebob-squarepants-and-friends-battle-for-volcano-island/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `14` · **Caller Chains:** `6` · **Python-Verified Checksums:** `2`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BNVE` (`BNVE-r0-6b11d696559fc265`, header family `BNV`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 283,420 B (276.8 KiB) (6.76%) | 207 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 20,488 B (20.0 KiB) (0.49%) | 1 |
| **Unknown** | 3,890,396 B (3.71 MiB) (92.75%) | 187 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 395 |
| **Coverage %** | **7.25%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 179 / 395 (45.32%) | — |

- **Top Identified Formats:** `audio.engine-sw-sample` (40 · 262,556 B (256.4 KiB)) · `gfx.gba-palette` (166 · 20,672 B (20.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00142450` | 440,460 B (430.1 KiB) | `5.980` bits/B | 0 |
| `0x002A0020` | 398,032 B (388.7 KiB) | `6.760` bits/B | 0 |
| `0x000F00AC` | 336,772 B (328.9 KiB) | `5.848` bits/B | 0 |
| `0x003A2B14` | 319,744 B (312.2 KiB) | `4.712` bits/B | 0 |
| `0x00310A30` | 301,896 B (294.8 KiB) | `5.468` bits/B | 0 |

- **Download Asset Map:** [`BNVE-r0-6b11d696559fc265.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BNVE-r0-6b11d696559fc265.asset-map.json.gz) (24,546 B (24.0 KiB))

```sh
gzip -dk BNVE-r0-6b11d696559fc265.asset-map.json.gz && gbakit map verify rom.gba BNVE-r0-6b11d696559fc265.asset-map.json
gbakit assets export rom.gba --asset-map BNVE-r0-6b11d696559fc265.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`872` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `2` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `29` ROM pointer tables (`≥32` entries, `1` `≥200`) · `82` relative `u32` TOCs · `410` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07e1ea`, `0x0bd260`, `0x19089e`, `0x2bd7c0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

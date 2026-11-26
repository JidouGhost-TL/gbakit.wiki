# Tactics Ogre - The Knight of Lodis

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ATOE-r0-c5b439c2530331f3.html)** · **[Save Format Map](Tactics-Ogre-The-Knight-of-Lodis-Save-map)**

- **Full Release Title:** Tactics Ogre - The Knight of Lodis (USA)
- **Game Code / Family:** `ATOE` / `ATO`
- **Release Key:** `ATOE-r0-c5b439c2530331f3`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ATOE-r0-c5b439c2530331f3-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0860dcf2)
- **Button Sequence:** `A, B, SELECT, START, LEFT, RIGHT, UP, DOWN, R, L`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000008` · **ROM Table Address:** `0x0860dcf2`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ATOE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ATOE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ATOE_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tactics Ogre - The Knight of Lodis Save Map](Tactics-Ogre-The-Knight-of-Lodis-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/tactics-ogre-the-knight-of-lodis/tactics-ogre-the-knight-of-lodis.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tactics-ogre-the-knight-of-lodis/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `1` · **Caller Chains:** `0` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `69` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH_V126`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 333,460 B (325.6 KiB) (3.98%) | 1,432 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 169,426 B (165.5 KiB) (2.02%) | 1 |
| **Unknown** | 7,885,722 B (7.52 MiB) (94.01%) | 1,349 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,782 |
| **Coverage %** | **5.99%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,499 / 2,782 (53.88%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,413 · 302,016 B (294.9 KiB)) · `compress.bios-huffman` (6 · 24,976 B (24.4 KiB)) · `audio.m4a-song-table` (1 · 3,512 B (3.4 KiB)) · `studio.is-asc03` (11 · 2,764 B (2.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x004D69FC` | 763,600 B (745.7 KiB) | `7.985` bits/B | 0 |
| `0x00318954` | 380,172 B (371.3 KiB) | `5.364` bits/B | 0 |
| `0x000DA13C` | 285,808 B (279.1 KiB) | `6.791` bits/B | 0 |
| `0x003C0848` | 266,204 B (260.0 KiB) | `5.500` bits/B | 0 |
| `0x00780888` | 263,252 B (257.1 KiB) | `5.358` bits/B | 0 |

- **Download Asset Map:** [`ATOE-r0-c5b439c2530331f3.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ATOE-r0-c5b439c2530331f3.asset-map.json.gz) (181,342 B (177.1 KiB))

```sh
gzip -dk ATOE-r0-c5b439c2530331f3.asset-map.json.gz && gbakit map verify rom.gba ATOE-r0-c5b439c2530331f3.asset-map.json
gbakit assets export rom.gba --asset-map ATOE-r0-c5b439c2530331f3.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x1a) (`10` ASCII strings · `6` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `13` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `48` ROM pointer tables (`≥32` entries, `11` `≥200`) · `107` relative `u32` TOCs · `299` OAM metasprite hits

### Verified ROM Offsets & Notes (Quest / Atlus · Tactical RPG)

- **Verified Text Encoding:** Custom 1-byte charmap (0x00='A', 0x1A='a', 0x89=' ', 0x88=NL, 0xFF=END)
- **Sample Text Offset:** `0x74AEB0`
- **Sample Decoded Text:** `enough members to attack\n<36> strongholds<40><8D><8A><FF>hA<81><BF>Team formation complete<3F>\n\n`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0054ec`, `0x0060d0`, `0x0062a8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x1655a4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x177fce`, `0x18118a`, `0x19414c`, `0x2090f2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

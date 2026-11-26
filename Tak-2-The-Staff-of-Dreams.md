# Tak 2 - The Staff of Dreams

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BT9X-r0-e19b85875b4a07bb.html)** · **[Save Format Map](Tak-2-The-Staff-of-Dreams-Save-map)**

- **Full Release Title:** Tak 2 - The Staff of Dreams (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BT9X` / `BT9`
- **Release Key:** `BT9X-r0-e19b85875b4a07bb`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BT9X-r0-e19b85875b4a07bb-boot.png) ![Loaded](screenshots/BT9X-r0-e19b85875b4a07bb-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tak 2 - The Staff of Dreams Save Map](Tak-2-The-Staff-of-Dreams-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/tak-2-the-staff-of-dreams/tak-2-the-staff-of-dreams.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tak-2-the-staff-of-dreams/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BT9E` (`BT9E-r0-573bc027e97fe95b`, header family `BT9`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,304,974 B (3.15 MiB) (39.40%) | 1,885 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 420,616 B (410.8 KiB) (5.01%) | 1 |
| **Unknown** | 4,663,018 B (4.45 MiB) (55.59%) | 1,806 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,692 |
| **Coverage %** | **44.41%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,757 / 3,692 (47.59%) | — |

- **Top Identified Formats:** `audio.konami-sample` (189 · 2,994,756 B (2.86 MiB)) · `gfx.gba-palette` (1,692 · 255,744 B (249.8 KiB)) · `compress.bios-huffman` (3 · 54,282 B (53.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0021287C` | 233,920 B (228.4 KiB) | `5.749` bits/B | 7 |
| `0x00487A14` | 218,852 B (213.7 KiB) | `5.141` bits/B | 0 |
| `0x00185DB8` | 188,912 B (184.5 KiB) | `6.026` bits/B | 0 |
| `0x00090934` | 160,476 B (156.7 KiB) | `6.189` bits/B | 0 |
| `0x002DE218` | 138,804 B (135.6 KiB) | `6.699` bits/B | 0 |

- **Download Asset Map:** [`BT9E-r0-573bc027e97fe95b.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BT9E-r0-573bc027e97fe95b.asset-map.json.gz) (205,468 B (200.7 KiB))

```sh
gzip -dk BT9E-r0-573bc027e97fe95b.asset-map.json.gz && gbakit map verify rom.gba BT9E-r0-573bc027e97fe95b.asset-map.json
gbakit assets export rom.gba --asset-map BT9E-r0-573bc027e97fe95b.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`140` ASCII strings · `16` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `49` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `0` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `6` ROM pointer tables (`≥32` entries, `0` `≥200`) · `250` relative `u32` TOCs · `283` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x226838`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x2a7890`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x04ab78`, `0x200114`, `0x34eab8`, `0x5073c6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

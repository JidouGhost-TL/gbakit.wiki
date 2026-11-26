# Final Fantasy I & II - Dawn of Souls

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BFFE-r0-bbafb77d2be577ca.html)** · **[Save Format Map](Final-Fantasy-I-and-II-Dawn-of-Souls-BFFE-Save-map)**

- **Full Release Title:** Final Fantasy I & II - Dawn of Souls (USA)
- **Game Code / Family:** `BFFE` / `BFF`
- **Release Key:** `BFFE-r0-bbafb77d2be577ca`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0825a2c4)
- **Button Sequence:** `A, SELECT, RIGHT, UP, B, SELECT, START, LEFT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03001F60` · **ROM Table Address:** `0x0825a2c4`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BFFE
```

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Final Fantasy I & II - Dawn of Souls Save Map](Final-Fantasy-I-and-II-Dawn-of-Souls-BFFE-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/final-fantasy-i-and-ii-dawn-of-souls-bffe/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `5` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,038,231 B (1013.9 KiB) (6.19%) | 2,098 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,177,760 B (1.12 MiB) (7.02%) | 1 |
| **Unknown** | 14,561,225 B (13.89 MiB) (86.79%) | 1,830 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 3,929 |
| **Coverage %** | **13.21%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,170 / 3,929 (55.23%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (401 · 836,763 B (817.2 KiB)) · `gfx.gba-palette` (1,694 · 195,328 B (190.8 KiB)) · `audio.m4a-song-table` (1 · 5,736 B (5.6 KiB)) · `compress.bios-huffman` (1 · 212 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x008D46C0` | 6,340,768 B (6.05 MiB) | `7.125` bits/B | 8 |
| `0x00426410` | 4,901,960 B (4.67 MiB) | `7.289` bits/B | 0 |
| `0x002F440C` | 166,148 B (162.3 KiB) | `1.857` bits/B | 0 |
| `0x002C4874` | 119,296 B (116.5 KiB) | `1.713` bits/B | 0 |
| `0x0018438C` | 88,400 B (86.3 KiB) | `6.753` bits/B | 0 |

- **Download Asset Map:** [`BFFE-r0-bbafb77d2be577ca.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BFFE-r0-bbafb77d2be577ca.asset-map.json.gz) (237,845 B (232.3 KiB))

```sh
gzip -dk BFFE-r0-bbafb77d2be577ca.asset-map.json.gz && gbakit map verify rom.gba BFFE-r0-bbafb77d2be577ca.asset-map.json
gbakit assets export rom.gba --asset-map BFFE-r0-bbafb77d2be577ca.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`118` ASCII strings · `33` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `1` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `74` ROM pointer tables (`≥32` entries, `14` `≥200`) · `315` relative `u32` TOCs · `414` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x72b4a4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x34ba9a`, `0x43b996`, `0x43cade`, `0x495712`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Sims, The - Bustin' Out

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ASIE-r1-c1fc9976b968336f.html)** · **[Save Format Map](Sims-The-Bustin-Out-Save-map)**

- **Full Release Title:** Sims, The - Bustin' Out (USA) (En,Fr,De,Es,It,Nl) (Rev 1)
- **Game Code / Family:** `ASIE` / `ASI`
- **Release Key:** `ASIE-r1-c1fc9976b968336f`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/ASIE-r1-c1fc9976b968336f-boot.png) ![Loaded](screenshots/ASIE-r1-c1fc9976b968336f-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Sims, The - Bustin' Out Save Map](Sims-The-Bustin-Out-Save-map)**.

- **Sample Save File:** [Download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/sims-the-bustin-out/sims-the-bustin-out.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sims-the-bustin-out/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `13` · **Caller Chains:** `5` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,249,010 B (2.14 MiB) (13.41%) | 4,180 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 143,347 B (140.0 KiB) (0.85%) | 1 |
| **Unknown** | 14,384,859 B (13.72 MiB) (85.74%) | 4,080 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 8,261 |
| **Coverage %** | **14.26%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 4,506 / 8,261 (54.55%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (467 · 2,104,576 B (2.01 MiB)) · `gfx.gba-palette` (3,706 · 143,552 B (140.2 KiB)) · `compress.bios-rle` (6 · 690 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00D54616` | 2,656,759 B (2.53 MiB) | `7.713` bits/B | 1 |
| `0x009339DC` | 2,182,710 B (2.08 MiB) | `7.440` bits/B | 0 |
| `0x0008FE34` | 262,720 B (256.6 KiB) | `6.061` bits/B | 0 |
| `0x001520E0` | 84,152 B (82.2 KiB) | `7.739` bits/B | 0 |
| `0x00142A18` | 63,144 B (61.7 KiB) | `7.659` bits/B | 0 |

- **Download Asset Map:** [`ASIE-r1-c1fc9976b968336f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ASIE-r1-c1fc9976b968336f.asset-map.json.gz) (419,863 B (410.0 KiB))

```sh
gzip -dk ASIE-r1-c1fc9976b968336f.asset-map.json.gz && gbakit map verify rom.gba ASIE-r1-c1fc9976b968336f.asset-map.json
gbakit assets export rom.gba --asset-map ASIE-r1-c1fc9976b968336f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`13` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `14` · Huffman `0x13`: `2` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `54` ROM pointer tables (`≥32` entries, `2` `≥200`) · `633` relative `u32` TOCs · `260` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03d690`, `0x03d74c`, `0x03d81c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03db5c`, `0x03dc40`, `0x03dcbc`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x01c528`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x01c52c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x01c9f0`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x01c5e8`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x01c638`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x01c530`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x01c57c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0eefc4`, `0x138528`, `0xa4ba12`, `0xd9a158`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

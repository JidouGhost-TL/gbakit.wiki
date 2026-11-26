# Happy Feet

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BH3P-r0-486e6f7427252adc.html)** · **[Save Format Map](Happy-Feet-Save-map)**

- **Full Release Title:** Happy Feet (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BH3P` / `BH3`
- **Release Key:** `BH3P-r0-486e6f7427252adc`
- **Engine / SDK Community:** `comm-015`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BH3P-r0-486e6f7427252adc-boot.png) ![Loaded](screenshots/BH3P-r0-486e6f7427252adc-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Happy Feet Save Map](Happy-Feet-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/happy-feet/happy-feet.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/happy-feet/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `16` · **Caller Chains:** `4` · **Python-Verified Checksums:** `4`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BH3E` (`BH3E-r0-4185b6791dc36ae7`, header family `BH3`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,254,710 B (3.10 MiB) (9.70%) | 784 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 253 B (0.00%) | 1 |
| **Unknown** | 30,299,469 B (28.90 MiB) (90.30%) | 673 |
| **Total ROM Size** | 33,554,432 B (32.00 MiB) | 1,458 |
| **Coverage %** | **9.70%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 809 / 1,458 (55.49%) | — |

- **Top Identified Formats:** `audio.gax-sample` (105 · 3,203,294 B (3.05 MiB)) · `gfx.gba-palette` (677 · 50,944 B (49.8 KiB)) · `compress.bios-huffman` (1 · 280 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x019D09BC` | 1,835,004 B (1.75 MiB) | `5.790` bits/B | 0 |
| `0x01EF18DC` | 1,107,495 B (1.06 MiB) | `0.343` bits/B | 0 |
| `0x0169CDB8` | 998,336 B (974.9 KiB) | `7.086` bits/B | 0 |
| `0x01E01724` | 968,104 B (945.4 KiB) | `5.351` bits/B | 0 |
| `0x0149759C` | 965,220 B (942.6 KiB) | `7.165` bits/B | 0 |

- **Download Asset Map:** [`BH3E-r0-4185b6791dc36ae7.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BH3E-r0-4185b6791dc36ae7.asset-map.json.gz) (79,321 B (77.5 KiB))

```sh
gzip -dk BH3E-r0-4185b6791dc36ae7.asset-map.json.gz && gbakit map verify rom.gba BH3E-r0-4185b6791dc36ae7.asset-map.json
gbakit assets export rom.gba --asset-map BH3E-r0-4185b6791dc36ae7.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`42` ASCII strings · `3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `1` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `0` `≥200`) · `562` relative `u32` TOCs · `229` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x020880`, `0x0209b0`, `0x025068` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x025184`, `0x0251e8`, `0x025254`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x01fe6c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x01fe34`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x03720e`, `0x1aaaede`, `0x1b171d0`, `0x1bb2c80`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

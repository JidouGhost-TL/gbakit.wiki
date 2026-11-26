# Fire Emblem - Rekka no Ken

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AFEJ-r0-f08ba500343d0663.html)** · **[Save Format Map](Fire-Emblem-Rekka-no-Ken-Save-map)**

- **Full Release Title:** Fire Emblem - Rekka no Ken (Japan) (Beta) (2003-02-19)
- **Game Code / Family:** `AFEJ` / `AFE`
- **Release Key:** `AFEJ-r0-f08ba500343d0663`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AFEJ-r0-f08ba500343d0663-boot.png) ![Loaded](screenshots/AFEJ-r0-f08ba500343d0663-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x081c9ef4)
- **Button Sequence:** `START, RIGHT, LEFT, UP, RIGHT, LEFT, LEFT, UP, START, START, RIGHT, LEFT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03001C09` · **ROM Table Address:** `0x081c9ef4`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AFEJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AFEJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AFEJ_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Fire Emblem - Rekka no Ken Save Map](Fire-Emblem-Rekka-no-Ken-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/fire-emblem-rekka-no-ken/fire-emblem-rekka-no-ken.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/fire-emblem-rekka-no-ken/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `26` · **Caller Chains:** `6` · **Python-Verified Checksums:** `4`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AFEJ` (`AFEJ-r0-e62288883544705b`, header family `AFE`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,674,642 B (2.55 MiB) (31.88%) | 2,961 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 3,932 B (3.8 KiB) (0.05%) | 1 |
| **Unknown** | 5,710,034 B (5.45 MiB) (68.07%) | 2,240 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 5,202 |
| **Coverage %** | **31.93%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,034 / 5,202 (58.32%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1,545 · 2,563,274 B (2.44 MiB)) · `gfx.gba-palette` (1,414 · 106,208 B (103.7 KiB)) · `audio.m4a-song-table` (1 · 4,968 B (4.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00678340` | 1,600,868 B (1.53 MiB) | `6.833` bits/B | 0 |
| `0x0046EE44` | 627,352 B (612.6 KiB) | `7.005` bits/B | 0 |
| `0x00092C20` | 332,436 B (324.6 KiB) | `7.912` bits/B | 0 |
| `0x003C1E20` | 262,804 B (256.6 KiB) | `6.607` bits/B | 0 |
| `0x0043A7B0` | 214,644 B (209.6 KiB) | `6.597` bits/B | 0 |

- **Download Asset Map:** [`AFEJ-r0-e62288883544705b.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AFEJ-r0-e62288883544705b.asset-map.json.gz) (281,845 B (275.2 KiB))

```sh
gzip -dk AFEJ-r0-e62288883544705b.asset-map.json.gz && gbakit map verify rom.gba AFEJ-r0-e62288883544705b.asset-map.json
gbakit assets export rom.gba --asset-map AFEJ-r0-e62288883544705b.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`1` ASCII strings · `17` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `41` · LZ77 `0x11/12`: `54` · Huffman `0x13`: `16` · RLE `0x14/15`: `32`
- **Scene & Packaging Footprint:** `72` ROM pointer tables (`≥32` entries, `2` `≥200`) · `9` relative `u32` TOCs · `160` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03dd34`, `0x03dd80`, `0x03ddb4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03e194`, `0x04c70c`, `0x04c770`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x1cbb24`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x22fdb4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0c0f7a`, `0x1cd410`, `0x21ca14`, `0x22150c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

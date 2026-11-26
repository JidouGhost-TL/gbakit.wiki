# Street Fighter Alpha 3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AZUE-r0-9b2170fc6b440a7c.html)**

- **Full Release Title:** Street Fighter Alpha 3 (USA)
- **Game Code / Family:** `AZUE` / `AZU`
- **Release Key:** `AZUE-r0-9b2170fc6b440a7c`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 2), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Character Unlock (Guile) / Survival Mode
- **Button Sequence:** `UP, L, DOWN, DOWN, A, RIGHT, RIGHT, B`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02000100`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Voice announcement chime and secret fighter slot unlocked on character select

```sh
gbakit cheat verify AZIE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AZIE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AZIE_reaction.png) |

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 92,415 B (90.2 KiB) (1.10%) | 850 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 5,164 B (5.0 KiB) (0.06%) | 1 |
| **Unknown** | 8,291,029 B (7.91 MiB) (98.84%) | 742 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,593 |
| **Coverage %** | **1.16%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 919 / 1,593 (57.69%) | — |

- **Top Identified Formats:** `compress.bios-huffman` (1 · 45,616 B (44.5 KiB)) · `gfx.gba-palette` (846 · 40,992 B (40.0 KiB)) · `compress.bios-rle` (1 · 4,423 B (4.3 KiB)) · `audio.m4a-song-table` (1 · 1,192 B (1.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001DFDFC` | 1,581,976 B (1.51 MiB) | `7.913` bits/B | 0 |
| `0x0046554C` | 899,648 B (878.6 KiB) | `7.914` bits/B | 0 |
| `0x00540FAC` | 638,952 B (624.0 KiB) | `7.872` bits/B | 0 |
| `0x005DDB00` | 599,296 B (585.2 KiB) | `7.818` bits/B | 0 |
| `0x003E02A8` | 538,016 B (525.4 KiB) | `7.920` bits/B | 0 |

- **Download Asset Map:** [`AZUE-r0-9b2170fc6b440a7c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AZUE-r0-9b2170fc6b440a7c.asset-map.json.gz) (101,431 B (99.1 KiB))

```sh
gzip -dk AZUE-r0-9b2170fc6b440a7c.asset-map.json.gz && gbakit map verify rom.gba AZUE-r0-9b2170fc6b440a7c.asset-map.json
gbakit assets export rom.gba --asset-map AZUE-r0-9b2170fc6b440a7c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`22` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `28` · LZ77 `0x11/12`: `32` · Huffman `0x13`: `6` · RLE `0x14/15`: `18`
- **Scene & Packaging Footprint:** `88` ROM pointer tables (`≥32` entries, `2` `≥200`) · `6` relative `u32` TOCs · `82` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0d7ce8`, `0x0d7e0c`, `0x0d7ef4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0d81d8`, `0x1433c4`, `0x15b7d8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x142d14`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x1503b0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x194448`, `0x1bb808`, `0x1d366e`, `0x1d973c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

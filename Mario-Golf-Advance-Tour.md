# Mario Golf - Advance Tour

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BMGE-r0-f58b827e5b1d2ccb.html)** · **[Save Format Map](Mario-Golf-Advance-Tour-Save-map)**

- **Full Release Title:** Mario Golf - Advance Tour (USA)
- **Game Code / Family:** `BMGE` / `BMG`
- **Release Key:** `BMGE-r0-f58b827e5b1d2ccb`
- **Engine / SDK Community:** `comm-046`
- **Battery Save Media:** `SRAM 256K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x08169a4e)
- **Button Sequence:** `SELECT, L, UP, DOWN, START, R, RIGHT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03000EE4` · **ROM Table Address:** `0x08169a4e`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BMGE
```

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Mario Golf - Advance Tour Save Map](Mario-Golf-Advance-Tour-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/mario-golf-advance-tour/mario-golf-advance-tour.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mario-golf-advance-tour/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 145,965 B (142.5 KiB) (0.87%) | 1,434 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 680,492 B (664.5 KiB) (4.06%) | 1 |
| **Unknown** | 15,950,759 B (15.21 MiB) (95.07%) | 1,380 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 2,815 |
| **Coverage %** | **4.93%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,465 / 2,815 (52.04%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,431 · 120,672 B (117.8 KiB)) · `compress.bios-rle` (1 · 18,701 B (18.3 KiB)) · `audio.m4a-song-table` (1 · 6,400 B (6.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00932E24` | 727,700 B (710.6 KiB) | `7.571` bits/B | 0 |
| `0x00A2A0D0` | 616,556 B (602.1 KiB) | `7.828` bits/B | 0 |
| `0x00C4E644` | 504,376 B (492.6 KiB) | `7.714` bits/B | 1 |
| `0x0035DE8C` | 397,756 B (388.4 KiB) | `5.321` bits/B | 0 |
| `0x0058666C` | 377,136 B (368.3 KiB) | `6.640` bits/B | 0 |

- **Download Asset Map:** [`BMGE-r0-f58b827e5b1d2ccb.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BMGE-r0-f58b827e5b1d2ccb.asset-map.json.gz) (175,230 B (171.1 KiB))

```sh
gzip -dk BMGE-r0-f58b827e5b1d2ccb.asset-map.json.gz && gbakit map verify rom.gba BMGE-r0-f58b827e5b1d2ccb.asset-map.json
gbakit assets export rom.gba --asset-map BMGE-r0-f58b827e5b1d2ccb.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`18` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `14` · Huffman `0x13`: `4` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `45` ROM pointer tables (`≥32` entries, `5` `≥200`) · `160` relative `u32` TOCs · `94` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Enhanced (Logo)**, **Wireless Adapter (RFU_V1021)**
- **Game Boy Player Enhanced (Logo):** Official 18 KB GBP boot logo (`rgb555_indigo_palette_32b`) @ `0x0234d8`
- **Wireless Adapter (RFU_V1021):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1021` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x018384`, `0x01847c`, `0x01856c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x018f9c`, `0x019608`, `0x01edec`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0179c0`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x017910`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0179c8`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x017768`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0177c8`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x01776c`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x0179c4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x027fe8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x027ff4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07d428`, `0x1494c0`, `0x14a58c`, `0x164190` · SDK signatures: `MBOOT` at `0x027fec`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

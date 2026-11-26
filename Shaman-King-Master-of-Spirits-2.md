# Shaman King - Master of Spirits 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B2MP-r0-71a634ec37b85bcc.html)** · **[Save Format Map](Shaman-King-Master-of-Spirits-2-Save-map)**

- **Full Release Title:** Shaman King - Master of Spirits 2 (Europe) (En,Fr,De)
- **Game Code / Family:** `B2MP` / `B2M`
- **Release Key:** `B2MP-r0-71a634ec37b85bcc`
- **Engine / SDK Community:** `comm-014`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/B2MP-r0-71a634ec37b85bcc-boot.png) ![Loaded](screenshots/B2MP-r0-71a634ec37b85bcc-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Shaman King - Master of Spirits 2 Save Map](Shaman-King-Master-of-Spirits-2-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/shaman-king-master-of-spirits-2/shaman-king-master-of-spirits-2.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/shaman-king-master-of-spirits-2/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `32` · **Caller Chains:** `6` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `B2ME` (`B2ME-r0-4c19fffd355d3a71`, header family `B2M`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 380,535 B (371.6 KiB) (2.27%) | 1,773 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 16,396,681 B (15.64 MiB) (97.73%) | 1,696 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 3,469 |
| **Coverage %** | **2.27%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,934 / 3,469 (55.75%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,756 · 276,032 B (269.6 KiB)) · `audio.krawall-sample` (15 · 91,954 B (89.8 KiB)) · `compress.bios-rle` (1 · 12,357 B (12.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0034627C` | 1,023,364 B (999.4 KiB) | `5.751` bits/B | 0 |
| `0x00271C20` | 869,948 B (849.6 KiB) | `6.544` bits/B | 0 |
| `0x00210020` | 400,352 B (391.0 KiB) | `7.092` bits/B | 0 |
| `0x00130604` | 391,896 B (382.7 KiB) | `6.213` bits/B | 0 |
| `0x00AB9420` | 318,188 B (310.7 KiB) | `3.635` bits/B | 0 |

- **Download Asset Map:** [`B2ME-r0-4c19fffd355d3a71.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B2ME-r0-4c19fffd355d3a71.asset-map.json.gz) (193,487 B (189.0 KiB))

```sh
gzip -dk B2ME-r0-4c19fffd355d3a71.asset-map.json.gz && gbakit map verify rom.gba B2ME-r0-4c19fffd355d3a71.asset-map.json
gbakit assets export rom.gba --asset-map B2ME-r0-4c19fffd355d3a71.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`611` ASCII strings · `5` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `4` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `119` ROM pointer tables (`≥32` entries, `7` `≥200`) · `60` relative `u32` TOCs · `541` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x9f2b18`, `0x9f2b78`, `0xa8ca5c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x6deff4`, `0x6fd76c`, `0x8821bc`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x638f04`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x6df004`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x16ed3a`, `0x18adbe`, `0x2bf5b0`, `0x421ff4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

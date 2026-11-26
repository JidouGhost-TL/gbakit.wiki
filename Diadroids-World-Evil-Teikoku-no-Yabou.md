# Diadroids World - Evil Teikoku no Yabou

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ADDJ-r0-6f11248fe4946628.html)** · **[Save Format Map](Diadroids-World-Evil-Teikoku-no-Yabou-Save-map)**

- **Full Release Title:** Diadroids World - Evil Teikoku no Yabou (Japan)
- **Game Code / Family:** `ADDJ` / `ADD`
- **Release Key:** `ADDJ-r0-6f11248fe4946628`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/ADDJ-r0-6f11248fe4946628-boot.png) ![Loaded](screenshots/ADDJ-r0-6f11248fe4946628-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Diadroids World - Evil Teikoku no Yabou Save Map](Diadroids-World-Evil-Teikoku-no-Yabou-Save-map)**.

- **Sample Save File:** [Download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/diadroids-world-evil-teikoku-no-yabou/diadroids-world-evil-teikoku-no-yabou.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/diadroids-world-evil-teikoku-no-yabou/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `10` · **Caller Chains:** `4` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 155,544 B (151.9 KiB) (1.85%) | 1,421 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 617,364 B (602.9 KiB) (7.36%) | 1 |
| **Unknown** | 7,615,700 B (7.26 MiB) (90.79%) | 1,232 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,654 |
| **Coverage %** | **9.21%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,583 / 2,654 (59.65%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,417 · 154,784 B (151.2 KiB)) · `audio.m4a-song-table` (1 · 512 B) · `gba.rom-header` (1 · 192 B) · `compress.bios-rle` (2 · 56 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00632280` | 364,540 B (356.0 KiB) | `5.288` bits/B | 0 |
| `0x001F303C` | 328,624 B (320.9 KiB) | `6.655` bits/B | 0 |
| `0x0024340C` | 258,072 B (252.0 KiB) | `4.435` bits/B | 0 |
| `0x0072892C` | 227,832 B (222.5 KiB) | `0.948` bits/B | 2 |
| `0x004C3E00` | 154,960 B (151.3 KiB) | `3.862` bits/B | 0 |

- **Download Asset Map:** [`ADDJ-r0-6f11248fe4946628.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ADDJ-r0-6f11248fe4946628.asset-map.json.gz) (152,586 B (149.0 KiB))

```sh
gzip -dk ADDJ-r0-6f11248fe4946628.asset-map.json.gz && gbakit map verify rom.gba ADDJ-r0-6f11248fe4946628.asset-map.json
gbakit assets export rom.gba --asset-map ADDJ-r0-6f11248fe4946628.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`132` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `1` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `37` ROM pointer tables (`≥32` entries, `7` `≥200`) · `0` relative `u32` TOCs · `352` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x5dd252`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x005138`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x005ce4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

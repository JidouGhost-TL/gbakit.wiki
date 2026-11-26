# All-Star Baseball 2004

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AA3E-r0-8f637c204f2aec1f.html)** · **[Save Format Map](All-Star-Baseball-2004-Save-map)**

- **Full Release Title:** All-Star Baseball 2004 (USA) (Beta 2)
- **Game Code / Family:** `AA3E` / `AA3`
- **Release Key:** `AA3E-r0-8f637c204f2aec1f`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AA3E-r0-8f637c204f2aec1f-boot.png) ![Loaded](screenshots/AA3E-r0-8f637c204f2aec1f-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[All-Star Baseball 2004 Save Map](All-Star-Baseball-2004-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/all-star-baseball-2004/all-star-baseball-2004.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/all-star-baseball-2004/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `27` · **Caller Chains:** `3` · **Python-Verified Checksums:** `11`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AA3E` (`AA3E-r0-02cf8855f20deefb`, header family `AA3`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 88,736 B (86.7 KiB) (2.12%) | 308 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 113,591 B (110.9 KiB) (2.71%) | 1 |
| **Unknown** | 3,991,977 B (3.81 MiB) (95.18%) | 274 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 583 |
| **Coverage %** | **4.82%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 317 / 583 (54.37%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (307 · 88,544 B (86.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00306024` | 769,816 B (751.8 KiB) | `7.021` bits/B | 0 |
| `0x00138720` | 324,956 B (317.3 KiB) | `5.475` bits/B | 0 |
| `0x0029622C` | 267,852 B (261.6 KiB) | `6.339` bits/B | 0 |
| `0x0020D404` | 240,572 B (234.9 KiB) | `6.589` bits/B | 0 |
| `0x00050724` | 130,268 B (127.2 KiB) | `5.901` bits/B | 0 |

- **Download Asset Map:** [`AA3E-r0-02cf8855f20deefb.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AA3E-r0-02cf8855f20deefb.asset-map.json.gz) (38,860 B (37.9 KiB))

```sh
gzip -dk AA3E-r0-02cf8855f20deefb.asset-map.json.gz && gbakit map verify rom.gba AA3E-r0-02cf8855f20deefb.asset-map.json
gbakit assets export rom.gba --asset-map AA3E-r0-02cf8855f20deefb.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`219` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `4` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `10` ROM pointer tables (`≥32` entries, `3` `≥200`) · `39` relative `u32` TOCs · `208` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0xcaf60`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0319d4`, `0x031cc0`, `0x031d44` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x031e84`, `0x031fd8`, `0x033378`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0900ee`, `0x147e2e`, `0x1cecd2`, `0x22c7be`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

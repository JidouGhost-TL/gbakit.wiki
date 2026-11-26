# All-Star Baseball 2004

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ASNB-r0-a4a8ab7e5d7f0bd9.html)** · **[Save Format Map](All-Star-Baseball-2004-ASNB-Save-map)**

- **Full Release Title:** All-Star Baseball 2004 (USA) (Beta 1)
- **Game Code / Family:** `ASNB` / `ASN`
- **Release Key:** `ASNB-r0-a4a8ab7e5d7f0bd9`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/ASNB-r0-a4a8ab7e5d7f0bd9-boot.png) ![Loaded](screenshots/ASNB-r0-a4a8ab7e5d7f0bd9-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[All-Star Baseball 2004 Save Map](All-Star-Baseball-2004-ASNB-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/all-star-baseball-2004-asnb/all-star-baseball-2004-asnb.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/all-star-baseball-2004-asnb/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `71` · **Caller Chains:** `3` · **Python-Verified Checksums:** `11`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 67,680 B (66.1 KiB) (0.81%) | 250 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,084,024 B (1.03 MiB) (12.92%) | 1 |
| **Unknown** | 7,236,904 B (6.90 MiB) (86.27%) | 161 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 412 |
| **Coverage %** | **13.73%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 255 / 412 (61.89%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (249 · 67,488 B (65.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000657C8` | 6,888,896 B (6.57 MiB) | `6.542` bits/B | 0 |
| `0x00030728` | 63,772 B (62.3 KiB) | `6.573` bits/B | 0 |
| `0x000171F8` | 54,744 B (53.5 KiB) | `6.648` bits/B | 0 |
| `0x0000AA54` | 50,956 B (49.8 KiB) | `6.663` bits/B | 0 |
| `0x000265B4` | 41,300 B (40.3 KiB) | `6.656` bits/B | 0 |

- **Download Asset Map:** [`ASNB-r0-a4a8ab7e5d7f0bd9.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ASNB-r0-a4a8ab7e5d7f0bd9.asset-map.json.gz) (27,057 B (26.4 KiB))

```sh
gzip -dk ASNB-r0-a4a8ab7e5d7f0bd9.asset-map.json.gz && gbakit map verify rom.gba ASNB-r0-a4a8ab7e5d7f0bd9.asset-map.json
gbakit assets export rom.gba --asset-map ASNB-r0-a4a8ab7e5d7f0bd9.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`158` ASCII strings · `99` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `13` · Huffman `0x13`: `4` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `9` ROM pointer tables (`≥32` entries, `1` `≥200`) · `26` relative `u32` TOCs · `150` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03ac64`, `0x03acb4`, `0x03ad44` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03ae6c`, `0x03afc0`, `0x03c57c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x043720`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0437a0`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x043724`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x043798`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x04379c`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x043994`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x0436bc`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x043790`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a2e44`, `0x0bdfc8`, `0x0f9766`, `0x115796`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

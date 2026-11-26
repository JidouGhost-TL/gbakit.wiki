# Crash Nitro Kart

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BCNE-r0-a280a04d6796030c.html)** · **[Save Format Map](Crash-Nitro-Kart-Save-map)**

- **Full Release Title:** Crash Nitro Kart (USA)
- **Game Code / Family:** `BCNE` / `BCN`
- **Release Key:** `BCNE-r0-a280a04d6796030c`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Crash Nitro Kart Save Map](Crash-Nitro-Kart-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/crash-nitro-kart/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `113` · RLE (`0x30`): `5` · Compressed Pointer Tables: `25` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,769,661 B (2.64 MiB) (33.02%) | 1,113 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 5,618,947 B (5.36 MiB) (66.98%) | 914 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,027 |
| **Coverage %** | **33.02%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,178 / 2,027 (58.12%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (119 · 1,334,483 B (1.27 MiB)) · `audio.gax-sample` (122 · 1,268,088 B (1.21 MiB)) · `gfx.gba-palette` (869 · 102,688 B (100.3 KiB)) · `compress.bios-huffman` (2 · 64,210 B (62.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00230C44` | 393,524 B (384.3 KiB) | `3.491` bits/B | 0 |
| `0x005AEAEC` | 316,252 B (308.8 KiB) | `6.747` bits/B | 0 |
| `0x00628368` | 267,296 B (261.0 KiB) | `6.750` bits/B | 0 |
| `0x002C1A1C` | 163,292 B (159.5 KiB) | `4.454` bits/B | 0 |
| `0x000A1C5C` | 127,228 B (124.2 KiB) | `3.251` bits/B | 0 |

- **Download Asset Map:** [`BCNE-r0-a280a04d6796030c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BCNE-r0-a280a04d6796030c.asset-map.json.gz) (108,103 B (105.6 KiB))

```sh
gzip -dk BCNE-r0-a280a04d6796030c.asset-map.json.gz && gbakit map verify rom.gba BCNE-r0-a280a04d6796030c.asset-map.json
gbakit assets export rom.gba --asset-map BCNE-r0-a280a04d6796030c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`24` ASCII strings · `3` Shift-JIS runs · `2` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `5` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `46` ROM pointer tables (`≥32` entries, `0` `≥200`) · `61` relative `u32` TOCs · `550` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Vowel-Free Alphabet Encoded (`vowelfree_alphabet_encoded`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXYZ0123456789-` @ `0x32855`
- **Password UI Strings:** `enter code`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x02aeb4`, `0x02b2ec`, `0x02b3f8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x02b40c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x007800`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0078e8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0078e4`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x007970`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x007858`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x00789c`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x007854`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x007974`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x02ac08`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x4dc72a`, `0x4e3e54`, `0x568b00`, `0x574cf2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# 007 - Everything or Nothing

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BJBJ-r0-1c3ee2537a19fc88.html)** · **[Save Format Map](007-Everything-or-Nothing-Save-map)**

- **Full Release Title:** 007 - Everything or Nothing (Japan)
- **Game Code / Family:** `BJBJ` / `BJB`
- **Release Key:** `BJBJ-r0-1c3ee2537a19fc88`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BJBJ-r0-1c3ee2537a19fc88-boot.png) ![Loaded](screenshots/BJBJ-r0-1c3ee2537a19fc88-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[007 - Everything or Nothing Save Map](007-Everything-or-Nothing-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/007-everything-or-nothing/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BJBE` (`BJBE-r0-45d0003d5612d4f0`, header family `BJB`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,937,767 B (1.85 MiB) (23.10%) | 1,600 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 325,151 B (317.5 KiB) (3.88%) | 1 |
| **Unknown** | 6,125,690 B (5.84 MiB) (73.02%) | 1,563 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,164 |
| **Coverage %** | **26.98%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,706 / 3,164 (53.92%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (287 · 1,846,632 B (1.76 MiB)) · `gfx.gba-palette` (1,299 · 90,528 B (88.4 KiB)) · `compress.bios-lz77` (13 · 415 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002C3838` | 373,048 B (364.3 KiB) | `7.386` bits/B | 0 |
| `0x003CA84C` | 125,812 B (122.9 KiB) | `2.287` bits/B | 0 |
| `0x003F660C` | 117,680 B (114.9 KiB) | `2.888` bits/B | 0 |
| `0x004C0A3C` | 116,836 B (114.1 KiB) | `3.326` bits/B | 0 |
| `0x00518BCC` | 101,884 B (99.5 KiB) | `3.188` bits/B | 0 |

- **Download Asset Map:** [`BJBE-r0-45d0003d5612d4f0.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BJBE-r0-45d0003d5612d4f0.asset-map.json.gz) (193,480 B (188.9 KiB))

```sh
gzip -dk BJBE-r0-45d0003d5612d4f0.asset-map.json.gz && gbakit map verify rom.gba BJBE-r0-45d0003d5612d4f0.asset-map.json
gbakit assets export rom.gba --asset-map BJBE-r0-45d0003d5612d4f0.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`2` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `1` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `20` ROM pointer tables (`≥32` entries, `2` `≥200`) · `58` relative `u32` TOCs · `260` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0210fc`, `0x02123c`, `0x021338` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x02181c`, `0x0218d8`, `0x021908`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x018e68`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x019154`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0190f0`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x019158`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x018fe8`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x01904c`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x018e64`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x018eb4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x28e496`, `0x2ddebc`, `0x2e799e`, `0x476622`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

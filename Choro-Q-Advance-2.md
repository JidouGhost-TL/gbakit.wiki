# Choro Q Advance 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AQ2J-r0-5dab9589288849dc.html)** · **[Save Format Map](Choro-Q-Advance-2-Save-map)**

- **Full Release Title:** Choro Q Advance 2 (Japan)
- **Game Code / Family:** `AQ2J` / `AQ2`
- **Release Key:** `AQ2J-r0-5dab9589288849dc`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AQ2J-r0-5dab9589288849dc-boot.png) ![Loaded](screenshots/AQ2J-r0-5dab9589288849dc-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Choro Q Advance 2 Save Map](Choro-Q-Advance-2-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/choro-q-advance-2/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AQ2P` (`AQ2P-r0-45fa72224d23d64f`, header family `AQ2`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,872,367 B (2.74 MiB) (34.24%) | 4,020 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 4,026,104 B (3.84 MiB) (47.99%) | 1 |
| **Unknown** | 1,490,137 B (1.42 MiB) (17.76%) | 2,802 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 6,823 |
| **Coverage %** | **82.24%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 4,068 / 6,823 (59.62%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1,628 · 1,699,253 B (1.62 MiB)) · `compress.bios-rle` (1,983 · 823,298 B (804.0 KiB)) · `compress.bios-huffman` (264 · 336,904 B (329.0 KiB)) · `gfx.gba-palette` (143 · 11,776 B (11.5 KiB)) · `audio.m4a-song-table` (1 · 944 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x003618E4` | 817,188 B (798.0 KiB) | `6.748` bits/B | 8 |
| `0x00308BD5` | 362,847 B (354.3 KiB) | `6.586` bits/B | 0 |
| `0x00017838` | 37,856 B (37.0 KiB) | `6.545` bits/B | 1 |
| `0x0002A0A4` | 36,620 B (35.8 KiB) | `6.528` bits/B | 0 |
| `0x00035A2C` | 35,600 B (34.8 KiB) | `6.658` bits/B | 1 |

- **Download Asset Map:** [`AQ2P-r0-45fa72224d23d64f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AQ2P-r0-45fa72224d23d64f.asset-map.json.gz) (275,035 B (268.6 KiB))

```sh
gzip -dk AQ2P-r0-45fa72224d23d64f.asset-map.json.gz && gbakit map verify rom.gba AQ2P-r0-45fa72224d23d64f.asset-map.json
gbakit assets export rom.gba --asset-map AQ2P-r0-45fa72224d23d64f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`14` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `34` · LZ77 `0x11/12`: `27` · Huffman `0x13`: `7` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `21` ROM pointer tables (`≥32` entries, `2` `≥200`) · `1` relative `u32` TOCs · `105` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0365fc`, `0x0366ac`, `0x036720` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x036620`, `0x0371dc`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x037788`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0377c0`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x03772c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x03778c`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x037474`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x037490`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x03744c`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x037790`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x049b04`, `0x0587e2`, `0x06b9d8`, `0x08a1fe`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

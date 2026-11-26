# Lord of the Rings, The - Ou no Kikan

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BLRJ-r0-f250158fe77e6a26.html)** · **[Save Format Map](Lord-of-the-Rings-The-Ou-no-Kikan-Save-map)**

- **Full Release Title:** Lord of the Rings, The - Ou no Kikan (Japan)
- **Game Code / Family:** `BLRJ` / `BLR`
- **Release Key:** `BLRJ-r0-f250158fe77e6a26`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BLRJ-r0-f250158fe77e6a26-boot.png) ![Loaded](screenshots/BLRJ-r0-f250158fe77e6a26-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Lord of the Rings, The - Ou no Kikan Save Map](Lord-of-the-Rings-The-Ou-no-Kikan-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/lord-of-the-rings-the-ou-no-kikan/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BLRE` (`BLRE-r0-b5f556593c5fbe35`, header family `BLR`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,848,405 B (1.76 MiB) (11.02%) | 3,935 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 13,431 B (13.1 KiB) (0.08%) | 1 |
| **Unknown** | 14,915,380 B (14.22 MiB) (88.90%) | 3,675 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 7,611 |
| **Coverage %** | **11.10%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 4,259 / 7,611 (55.96%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (271 · 1,676,494 B (1.60 MiB)) · `gfx.gba-palette` (3,644 · 170,848 B (166.8 KiB)) · `compress.bios-lz77` (14 · 448 B) · `compress.bios-rle` (5 · 423 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00BDB6DC` | 4,330,669 B (4.13 MiB) | `7.113` bits/B | 0 |
| `0x00A775BC` | 198,924 B (194.3 KiB) | `7.970` bits/B | 1 |
| `0x00AA80C8` | 163,748 B (159.9 KiB) | `7.965` bits/B | 1 |
| `0x009CB47C` | 155,624 B (152.0 KiB) | `7.963` bits/B | 1 |
| `0x002DDCDC` | 153,828 B (150.2 KiB) | `7.387` bits/B | 0 |

- **Download Asset Map:** [`BLRE-r0-b5f556593c5fbe35.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BLRE-r0-b5f556593c5fbe35.asset-map.json.gz) (444,713 B (434.3 KiB))

```sh
gzip -dk BLRE-r0-b5f556593c5fbe35.asset-map.json.gz && gbakit map verify rom.gba BLRE-r0-b5f556593c5fbe35.asset-map.json
gbakit assets export rom.gba --asset-map BLRE-r0-b5f556593c5fbe35.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`31` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `2` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `59` ROM pointer tables (`≥32` entries, `3` `≥200`) · `132` relative `u32` TOCs · `214` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x046488`, `0x046544`, `0x04661c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x046998`, `0x046a74`, `0x046af0`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x021210`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x070f3c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x021214`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0216f0`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0212d4`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x021304`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x021218`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x021264`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2eab2e`, `0x39ee3e`, `0x44733a`, `0x49590e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

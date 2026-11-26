# Pokemon - Sapphire Version

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AXPE-r0-c36c1b899503e882.html)** · **[Save Format Map](Pokemon-Sapphire-Version-Save-map)**

- **Full Release Title:** Pokemon - Sapphire Version (USA, Europe)
- **Game Code / Family:** `AXPE` / `AXP`
- **Release Key:** `AXPE-r0-c36c1b899503e882`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AXPE-r0-c36c1b899503e882-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Pokemon - Sapphire Version Save Map](Pokemon-Sapphire-Version-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pokemon-sapphire-version/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `2` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AXPE` (`AXPE-r2-02ca41513580a8b7`, header family `AXP`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 522,644 B (510.4 KiB) (3.12%) | 2,081 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,383,440 B (1.32 MiB) (8.25%) | 1 |
| **Unknown** | 14,871,132 B (14.18 MiB) (88.64%) | 1,873 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 3,955 |
| **Coverage %** | **11.36%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,259 / 3,955 (57.12%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (259 · 288,798 B (282.0 KiB)) · `gfx.gba-palette` (1,803 · 198,816 B (194.2 KiB)) · `compress.bios-rle` (13 · 28,230 B (27.6 KiB)) · `audio.m4a-song-table` (1 · 3,744 B (3.7 KiB)) · `compress.bios-huffman` (4 · 2,864 B (2.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x006B083C` | 6,617,028 B (6.31 MiB) | `0.002` bits/B | 0 |
| `0x00D06CBB` | 1,734,453 B (1.65 MiB) | `5.652` bits/B | 0 |
| `0x00654204` | 378,392 B (369.5 KiB) | `6.712` bits/B | 0 |
| `0x0057DAB8` | 330,084 B (322.3 KiB) | `7.552` bits/B | 0 |
| `0x00163A34` | 245,424 B (239.7 KiB) | `5.165` bits/B | 0 |

- **Download Asset Map:** [`AXPE-r2-02ca41513580a8b7.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AXPE-r2-02ca41513580a8b7.asset-map.json.gz) (244,412 B (238.7 KiB))

```sh
gzip -dk AXPE-r2-02ca41513580a8b7.asset-map.json.gz && gbakit map verify rom.gba AXPE-r2-02ca41513580a8b7.asset-map.json
gbakit assets export rom.gba --asset-map AXPE-r2-02ca41513580a8b7.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Game Freak Gen 3 custom 1-byte charmap (base 'A' = 0xBB) (`23` ASCII strings · `2` Shift-JIS runs · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `0` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `104` ROM pointer tables (`≥32` entries, `17` `≥200`) · `22` relative `u32` TOCs · `96` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** ⏰ Real-Time Clock (RTC)
- **RTC SDK Signature:** `SIIRTC_V001` at offset `0x6b091c`
- **Cartridge GPIO Register:** `0x080000C4` (`GPIO_PORT_DIRECTION`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C6` (`GPIO_PORT_DATA`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C8` (`GPIO_PORT_CONTROL`) · `2` load references in code
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Niche & Rare Accessories

- **Detected Accessories:** **e-Reader Link**
- **e-Reader Link:** Game-side e-Reader Link / Card-e compatible title
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x007660`, `0x007e68`, `0x0086c8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x008d94`, `0x008e58`, `0x1dcd94`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x1560e4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x15f52c`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0xd24bdc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x22842c`, `0x2370bc`, `0x46e4c2`, `0x4b584c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

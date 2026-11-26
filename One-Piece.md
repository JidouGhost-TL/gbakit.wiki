# One Piece

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BONE-r0-d62a5f4099ca5b2f.html)**

- **Full Release Title:** One Piece (USA)
- **Game Code / Family:** `BONE` / `BON`
- **Release Key:** `BONE-r0-d62a5f4099ca5b2f`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BONE-r0-d62a5f4099ca5b2f-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `471` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,283,801 B (1.22 MiB) (15.30%) | 1,189 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,675,536 B (2.55 MiB) (31.89%) | 1 |
| **Unknown** | 4,429,271 B (4.22 MiB) (52.80%) | 1,057 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,247 |
| **Coverage %** | **47.20%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,201 / 2,247 (53.45%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (497 · 1,200,992 B (1.15 MiB)) · `gfx.gba-palette` (689 · 63,328 B (61.8 KiB)) · `compress.bios-rle` (1 · 14,321 B (14.0 KiB)) · `audio.m4a-song-table` (1 · 4,968 B (4.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00151128` | 720,628 B (703.7 KiB) | `3.225` bits/B | 0 |
| `0x0020323C` | 642,236 B (627.2 KiB) | `3.335` bits/B | 0 |
| `0x0029FF18` | 402,192 B (392.8 KiB) | `3.351` bits/B | 0 |
| `0x000BD224` | 390,152 B (381.0 KiB) | `3.020` bits/B | 0 |
| `0x00302248` | 290,204 B (283.4 KiB) | `4.227` bits/B | 0 |

- **Download Asset Map:** [`BONE-r0-d62a5f4099ca5b2f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BONE-r0-d62a5f4099ca5b2f.asset-map.json.gz) (125,475 B (122.5 KiB))

```sh
gzip -dk BONE-r0-d62a5f4099ca5b2f.asset-map.json.gz && gbakit map verify rom.gba BONE-r0-d62a5f4099ca5b2f.asset-map.json
gbakit assets export rom.gba --asset-map BONE-r0-d62a5f4099ca5b2f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`192` ASCII strings · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `29` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `4` `≥200`) · `4` relative `u32` TOCs · `83` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Rumble (libgbp)**
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x079f70` · official 18 KB GBP logo @ `0x5689c0`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x078f00`, `0x079290`, `0x079340` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x079344`, `0x079460`, `0x0794a8`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x45cb9c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x45cbb0`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x458108`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x458a0c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x29cf42`, `0x36cbb8`, `0x39614c`, `0x3d95b2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

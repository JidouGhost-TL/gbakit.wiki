# Legendz - Buhwarhaneun Siryeonyi Seom

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BLJK-r0-2f3fa0d68c38d5a3.html)**

- **Full Release Title:** Legendz - Buhwarhaneun Siryeonyi Seom (Korea)
- **Game Code / Family:** `BLJK` / `BLJ`
- **Release Key:** `BLJK-r0-2f3fa0d68c38d5a3`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BLJK-r0-2f3fa0d68c38d5a3-boot.png)

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BLJJ` (`BLJJ-r0-553f3849b096a05d`, header family `BLJ`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,491,639 B (1.42 MiB) (17.78%) | 1,917 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 6,896,969 B (6.58 MiB) (82.22%) | 1,894 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,811 |
| **Coverage %** | **17.78%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,000 / 3,811 (52.48%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (209 · 730,700 B (713.6 KiB)) · `audio.m4a-wavedata` (1 · 586,288 B (572.5 KiB)) · `gfx.gba-palette` (1,701 · 93,792 B (91.6 KiB)) · `compress.bios-huffman` (2 · 77,056 B (75.2 KiB)) · `audio.m4a-song-table` (1 · 1,984 B (1.9 KiB)) · `compress.bios-rle` (2 · 1,627 B (1.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00533684` | 1,009,796 B (986.1 KiB) | `7.328` bits/B | 0 |
| `0x006D7F28` | 526,900 B (514.6 KiB) | `5.949` bits/B | 0 |
| `0x004C0024` | 472,640 B (461.6 KiB) | `7.242` bits/B | 1 |
| `0x00486BC0` | 234,564 B (229.1 KiB) | `7.065` bits/B | 0 |
| `0x0068B898` | 202,964 B (198.2 KiB) | `7.489` bits/B | 0 |

- **Download Asset Map:** [`BLJJ-r0-553f3849b096a05d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BLJJ-r0-553f3849b096a05d.asset-map.json.gz) (235,455 B (229.9 KiB))

```sh
gzip -dk BLJJ-r0-553f3849b096a05d.asset-map.json.gz && gbakit map verify rom.gba BLJJ-r0-553f3849b096a05d.asset-map.json
gbakit assets export rom.gba --asset-map BLJJ-r0-553f3849b096a05d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`26` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `97` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `4` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `68` ROM pointer tables (`≥32` entries, `20` `≥200`) · `33` relative `u32` TOCs · `529` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** ⏰ Real-Time Clock (RTC)
- **RTC SDK Signature:** `SIIRTC_V001` at offset `0x7d95e4`
- **Cartridge GPIO Register:** `0x080000C4` (`GPIO_PORT_DIRECTION`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C6` (`GPIO_PORT_DATA`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C8` (`GPIO_PORT_CONTROL`) · `2` load references in code
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Niche & Rare Accessories

- **Detected Accessories:** **Soul Doll Adapter**
- **Soul Doll Adapter:** Bandai Legendz Soul Doll Adapter link-port figurine reader
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0bb6d0`, `0x0bb738`, `0x0bb764` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0bbad4`, `0x0d2898`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x682dbc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x236894`, `0x3b6ba6`, `0x427c94`, `0x464586`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

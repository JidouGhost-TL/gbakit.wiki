# Legendz - Sign of Nekuromu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BLVJ-r0-aff1d97032fa2a92.html)**

- **Full Release Title:** Legendz - Sign of Nekuromu (Japan)
- **Game Code / Family:** `BLVJ` / `BLV`
- **Release Key:** `BLVJ-r0-aff1d97032fa2a92`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BLVJ-r0-aff1d97032fa2a92-boot.png)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,549,043 B (2.43 MiB) (15.19%) | 3,357 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 103 B (0.00%) | 1 |
| **Unknown** | 14,228,070 B (13.57 MiB) (84.81%) | 3,319 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 6,677 |
| **Coverage %** | **15.19%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,560 / 6,677 (53.32%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (707 · 2,361,094 B (2.25 MiB)) · `gfx.gba-palette` (2,643 · 135,936 B (132.8 KiB)) · `compress.bios-rle` (5 · 49,789 B (48.6 KiB)) · `audio.m4a-song-table` (1 · 2,032 B (2.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0064F234` | 8,296,776 B (7.91 MiB) | `6.987` bits/B | 1 |
| `0x00E3936C` | 1,862,701 B (1.78 MiB) | `7.129` bits/B | 8 |
| `0x002B291C` | 120,592 B (117.8 KiB) | `3.992` bits/B | 0 |
| `0x0009F3C4` | 86,524 B (84.5 KiB) | `6.531` bits/B | 0 |
| `0x00290C98` | 76,676 B (74.9 KiB) | `4.275` bits/B | 0 |

- **Download Asset Map:** [`BLVJ-r0-aff1d97032fa2a92.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BLVJ-r0-aff1d97032fa2a92.asset-map.json.gz) (413,473 B (403.8 KiB))

```sh
gzip -dk BLVJ-r0-aff1d97032fa2a92.asset-map.json.gz && gbakit map verify rom.gba BLVJ-r0-aff1d97032fa2a92.asset-map.json
gbakit assets export rom.gba --asset-map BLVJ-r0-aff1d97032fa2a92.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`26` ASCII strings · `3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `17` · LZ77 `0x11/12`: `16` · Huffman `0x13`: `1` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `82` ROM pointer tables (`≥32` entries, `27` `≥200`) · `57` relative `u32` TOCs · `490` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** ⏰ Real-Time Clock (RTC)
- **RTC SDK Signature:** `SIIRTC_V001` at offset `0xfc66d8`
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
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0d7590`, `0x0d75bc`, `0x0d7814` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0d792c`, `0x1011ac`, `0xb361cc`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0xb326d4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2610fc`, `0x2774a2`, `0x34f28c`, `0x404ebe`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

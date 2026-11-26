# Pokemon Pinball - Ruby & Sapphire

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BPPE-r0-1a2bbb845456873d.html)** · **[Save Format Map](Pokemon-Pinball-Ruby-and-Sapphire-Save-map)**

- **Full Release Title:** Pokemon Pinball - Ruby & Sapphire (USA)
- **Game Code / Family:** `BPPE` / `BPP`
- **Release Key:** `BPPE-r0-1a2bbb845456873d`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BPPE-r0-1a2bbb845456873d-boot.png) ![Loaded](screenshots/BPPE-r0-1a2bbb845456873d-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Pokemon Pinball - Ruby & Sapphire Save Map](Pokemon-Pinball-Ruby-and-Sapphire-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pokemon-pinball-ruby-and-sapphire/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `7` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `13` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_F_V102`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 242,460 B (236.8 KiB) (2.89%) | 528 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,327,152 B (1.27 MiB) (15.82%) | 1 |
| **Unknown** | 6,818,996 B (6.50 MiB) (81.29%) | 424 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 953 |
| **Coverage %** | **18.71%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 553 / 953 (58.03%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (13 · 132,468 B (129.4 KiB)) · `gfx.gba-palette` (513 · 107,136 B (104.6 KiB)) · `audio.m4a-song-table` (1 · 2,664 B (2.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x005D004C` | 318,144 B (310.7 KiB) | `7.614` bits/B | 0 |
| `0x001C3648` | 307,996 B (300.8 KiB) | `1.774` bits/B | 0 |
| `0x00410820` | 282,732 B (276.1 KiB) | `3.318` bits/B | 0 |
| `0x00293210` | 262,848 B (256.7 KiB) | `1.811` bits/B | 0 |
| `0x004C0C8C` | 257,152 B (251.1 KiB) | `5.319` bits/B | 0 |

- **Download Asset Map:** [`BPPE-r0-1a2bbb845456873d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BPPE-r0-1a2bbb845456873d.asset-map.json.gz) (61,981 B (60.5 KiB))

```sh
gzip -dk BPPE-r0-1a2bbb845456873d.asset-map.json.gz && gbakit map verify rom.gba BPPE-r0-1a2bbb845456873d.asset-map.json
gbakit assets export rom.gba --asset-map BPPE-r0-1a2bbb845456873d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Minimal / tile-graphic UI text (`11` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `4` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `17` ROM pointer tables (`≥32` entries, `1` `≥200`) · `8` relative `u32` TOCs · `228` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** 📳 Rumble Motor
- **Game Boy Player Joybus Rumble:** `gamecube_controller_rumble_via_joybus` via `0x04000134 (RCNT 0xC000 Joybus mode)`
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Rumble (libgbp)**
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x0014d8` · official 18 KB GBP logo @ `0x058048`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0013e0`, `0x001660`, `0x001958` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001438`, `0x0014b0`, `0x00151c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x548ec2`, `0x62e434`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

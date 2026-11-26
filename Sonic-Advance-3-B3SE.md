# Sonic Advance 3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B3SE-r0-f937fa93b97b14b9.html)**

- **Full Release Title:** Sonic Advance 3 (USA) (En,Ja,Fr,De,Es,It)
- **Game Code / Family:** `B3SE` / `B3S`
- **Release Key:** `B3SE-r0-f937fa93b97b14b9`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/B3SE-r0-f937fa93b97b14b9-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080d6340)
- **Button Sequence:** `UP, R, DOWN, L, RIGHT, LEFT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03003422` · **ROM Table Address:** `0x080d6340`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B3SE
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `27` · RLE (`0x30`): `101` · Compressed Pointer Tables: `5` · SDK Save Tags: `FLASH512_V131`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 616,942 B (602.5 KiB) (3.68%) | 1,491 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,577,372 B (1.50 MiB) (9.40%) | 1 |
| **Unknown** | 14,582,902 B (13.91 MiB) (86.92%) | 1,365 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 2,857 |
| **Coverage %** | **13.08%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,606 / 2,857 (56.21%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,285 · 286,880 B (280.2 KiB)) · `compress.bios-lz77` (12 · 135,207 B (132.0 KiB)) · `compress.bios-rle` (186 · 132,863 B (129.7 KiB)) · `rom.multiboot` (6 · 55,168 B (53.9 KiB)) · `audio.m4a-song-table` (1 · 6,632 B (6.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00911178` | 2,551,432 B (2.43 MiB) | `2.681` bits/B | 0 |
| `0x00821D20` | 605,128 B (590.9 KiB) | `2.413` bits/B | 0 |
| `0x0076C810` | 604,280 B (590.1 KiB) | `2.664` bits/B | 0 |
| `0x00B80020` | 427,840 B (417.8 KiB) | `4.049` bits/B | 0 |
| `0x00D02308` | 386,296 B (377.2 KiB) | `3.960` bits/B | 0 |

- **Download Asset Map:** [`B3SE-r0-f937fa93b97b14b9.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B3SE-r0-f937fa93b97b14b9.asset-map.json.gz) (171,096 B (167.1 KiB))

```sh
gzip -dk B3SE-r0-f937fa93b97b14b9.asset-map.json.gz && gbakit map verify rom.gba B3SE-r0-f937fa93b97b14b9.asset-map.json
gbakit assets export rom.gba --asset-map B3SE-r0-f937fa93b97b14b9.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`72` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `17` · Huffman `0x13`: `7` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `39` ROM pointer tables (`≥32` entries, `6` `≥200`) · `10` relative `u32` TOCs · `362` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Rumble (libgbp)**
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x0c6070` · official 18 KB GBP logo @ `0x2b4fb8`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x023adc`, `0x023c10`, `0x023cc0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x08d014`, `0x0c3634`, `0x0c3698`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0c71ae`, `0x0eda38`, `0x12b1e6`, `0x140fb8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

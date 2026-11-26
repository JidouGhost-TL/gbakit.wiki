# Genseishin Justirisers - Souchaku! Hoshi no Senshi-tachi

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BGJJ-r0-0396a184b516433a.html)**

- **Full Release Title:** Genseishin Justirisers - Souchaku! Hoshi no Senshi-tachi (Japan)
- **Game Code / Family:** `BGJJ` / `BGJ`
- **Release Key:** `BGJJ-r0-0396a184b516433a`
- **Engine / SDK Community:** `comm-039`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/BGJJ-r0-0396a184b516433a-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Konami-Style Button-Combo Unlock (ROM table 0x088bfabc)
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03000CE8` · **ROM Table Address:** `0x088bfabc`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BGJJ
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH512_V131`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 7,724,038 B (7.37 MiB) (46.04%) | 376 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 9,053,178 B (8.63 MiB) (53.96%) | 366 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 742 |
| **Coverage %** | **46.04%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 382 / 742 (51.48%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 7,586,704 B (7.24 MiB)) · `gfx.gba-palette` (372 · 106,944 B (104.4 KiB)) · `compress.bios-huffman` (1 · 27,574 B (26.9 KiB)) · `audio.m4a-song-table` (1 · 2,624 B (2.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0075B328` | 1,460,116 B (1.39 MiB) | `6.490` bits/B | 0 |
| `0x00441220` | 847,328 B (827.5 KiB) | `3.878` bits/B | 0 |
| `0x003801E8` | 785,944 B (767.5 KiB) | `2.776` bits/B | 0 |
| `0x00218328` | 673,728 B (657.9 KiB) | `7.756` bits/B | 0 |
| `0x0003D9D0` | 529,720 B (517.3 KiB) | `7.614` bits/B | 0 |

- **Download Asset Map:** [`BGJJ-r0-0396a184b516433a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BGJJ-r0-0396a184b516433a.asset-map.json.gz) (49,865 B (48.7 KiB))

```sh
gzip -dk BGJJ-r0-0396a184b516433a.asset-map.json.gz && gbakit map verify rom.gba BGJJ-r0-0396a184b516433a.asset-map.json
gbakit assets export rom.gba --asset-map BGJJ-r0-0396a184b516433a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`271` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `52` · LZ77 `0x11/12`: `12` · Huffman `0x13`: `1` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `33` ROM pointer tables (`≥32` entries, `4` `≥200`) · `67` relative `u32` TOCs · `224` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0cfe08`, `0x0ee430` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x1cd920`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x1cf7d8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2265f8`, `0x22ca72`, `0x238478`, `0x257380`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

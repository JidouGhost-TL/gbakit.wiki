# Kirby - Nightmare in Dream Land

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A7KE-r0-caa4e11b61022579.html)** · **[Save Format Map](Kirby-Nightmare-in-Dream-Land-Save-map)**

- **Full Release Title:** Kirby - Nightmare in Dream Land (USA)
- **Game Code / Family:** `A7KE` / `A7K`
- **Release Key:** `A7KE-r0-caa4e11b61022579`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kirby - Nightmare in Dream Land Save Map](Kirby-Nightmare-in-Dream-Land-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kirby-nightmare-in-dream-land/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `11` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,361,556 B (2.25 MiB) (28.15%) | 2,897 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 118,648 B (115.9 KiB) (1.41%) | 1 |
| **Unknown** | 5,908,404 B (5.63 MiB) (70.43%) | 2,427 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 5,325 |
| **Coverage %** | **29.57%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,085 / 5,325 (57.93%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (835 · 1,761,024 B (1.68 MiB)) · `rom.multiboot` (4 · 486,236 B (474.8 KiB)) · `gfx.gba-palette` (2,056 · 109,472 B (106.9 KiB)) · `audio.m4a-song-table` (1 · 4,632 B (4.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0060C678` | 1,436,548 B (1.37 MiB) | `6.980` bits/B | 8 |
| `0x0053E720` | 838,976 B (819.3 KiB) | `6.925` bits/B | 0 |
| `0x003B5536` | 114,250 B (111.6 KiB) | `5.861` bits/B | 0 |
| `0x0000F618` | 68,328 B (66.7 KiB) | `6.557` bits/B | 0 |
| `0x000A0210` | 65,512 B (64.0 KiB) | `6.530` bits/B | 0 |

- **Download Asset Map:** [`A7KE-r0-caa4e11b61022579.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A7KE-r0-caa4e11b61022579.asset-map.json.gz) (285,799 B (279.1 KiB))

```sh
gzip -dk A7KE-r0-caa4e11b61022579.asset-map.json.gz && gbakit map verify rom.gba A7KE-r0-caa4e11b61022579.asset-map.json
gbakit assets export rom.gba --asset-map A7KE-r0-caa4e11b61022579.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `1` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `151` ROM pointer tables (`≥32` entries, `27` `≥200`) · `0` relative `u32` TOCs · `338` OAM metasprite hits

### Verified ROM Offsets & Notes (HAL Laboratory / Nintendo · Platformer)

- **Verified Text Encoding:** Tile-graphic / sprite font UI (minimal uncompressed text)
- **Archive Structure:** BIOS LZ77 + HAL custom compressed level/metatile/entity banks
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x003948`, `0x0039d8`, `0x003b18` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000820`, `0x004158`, `0x004608`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x5bd61c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0cfa76`, `0x13a742`, `0x253c40`, `0x25bf9c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

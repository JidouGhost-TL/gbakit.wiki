# Hoshi no Kirby - Yume no Izumi Deluxe

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A7KJ-r0-4d306911d2d7bad5.html)** · **[Save Format Map](Hoshi-no-Kirby-Yume-no-Izumi-Deluxe-Save-map)**

- **Full Release Title:** Hoshi no Kirby - Yume no Izumi Deluxe (Japan)
- **Game Code / Family:** `A7KJ` / `A7K`
- **Release Key:** `A7KJ-r0-4d306911d2d7bad5`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Hoshi no Kirby - Yume no Izumi Deluxe Save Map](Hoshi-no-Kirby-Yume-no-Izumi-Deluxe-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/hoshi-no-kirby-yume-no-izumi-deluxe/hoshi-no-kirby-yume-no-izumi-deluxe.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hoshi-no-kirby-yume-no-izumi-deluxe/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `6` · **Caller Chains:** `0` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `A7KE` (`A7KE-r0-caa4e11b61022579`, header family `A7K`).*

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
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x003668`, `0x0036f8`, `0x003838` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00080c`, `0x003e78`, `0x004328`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x3396c4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0cf22e`, `0x139efa`, `0x2533f8`, `0x25b754`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

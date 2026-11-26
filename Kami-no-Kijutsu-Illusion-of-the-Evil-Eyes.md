# Kami no Kijutsu - Illusion of the Evil Eyes

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AG2J-r0-c86a3caf38fdf871.html)** · **[Save Format Map](Kami-no-Kijutsu-Illusion-of-the-Evil-Eyes-Save-map)**

- **Full Release Title:** Kami no Kijutsu - Illusion of the Evil Eyes (Japan)
- **Game Code / Family:** `AG2J` / `AG2`
- **Release Key:** `AG2J-r0-c86a3caf38fdf871`
- **Engine / SDK Community:** `comm-045`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AG2J-r0-c86a3caf38fdf871-boot.png) ![Loaded](screenshots/AG2J-r0-c86a3caf38fdf871-loaded.png) ![Live VRAM Tiles](screenshots/AG2J-r0-c86a3caf38fdf871-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kami no Kijutsu - Illusion of the Evil Eyes Save Map](Kami-no-Kijutsu-Illusion-of-the-Evil-Eyes-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kami-no-kijutsu-illusion-of-the-evil-eyes/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `681` · RLE (`0x30`): `0` · Compressed Pointer Tables: `9` · SDK Save Tags: `SRAM_V112`
- **Live mGBA VRAM/PRAM Probe (600f):** `333` non-zero tiles · `18` active palettes · VRAM ROM matches: `0/40` · PRAM ROM matches: `0/3`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,823,048 B (2.69 MiB) (33.65%) | 1,237 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,251,872 B (2.15 MiB) (26.84%) | 1 |
| **Unknown** | 3,313,688 B (3.16 MiB) (39.50%) | 1,077 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,315 |
| **Coverage %** | **60.50%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,159 / 2,315 (50.06%) | — |

- **Top Identified Formats:** `audio.konami-sample` (146 · 1,978,847 B (1.89 MiB)) · `compress.bios-lz77` (337 · 807,025 B (788.1 KiB)) · `gfx.gba-palette` (752 · 35,104 B (34.3 KiB)) · `compress.bios-huffman` (1 · 1,880 B (1.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000A07B0` | 133,740 B (130.6 KiB) | `5.909` bits/B | 0 |
| `0x00293648` | 120,276 B (117.5 KiB) | `6.652` bits/B | 0 |
| `0x0019274C` | 73,396 B (71.7 KiB) | `7.425` bits/B | 0 |
| `0x0005F640` | 72,792 B (71.1 KiB) | `5.553` bits/B | 0 |
| `0x001D6868` | 70,428 B (68.8 KiB) | `7.450` bits/B | 0 |

- **Download Asset Map:** [`AG2J-r0-c86a3caf38fdf871.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AG2J-r0-c86a3caf38fdf871.asset-map.json.gz) (129,469 B (126.4 KiB))

```sh
gzip -dk AG2J-r0-c86a3caf38fdf871.asset-map.json.gz && gbakit map verify rom.gba AG2J-r0-c86a3caf38fdf871.asset-map.json
gbakit assets export rom.gba --asset-map AG2J-r0-c86a3caf38fdf871.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`2` ASCII strings · `200` Shift-JIS runs · `4` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `14` · Huffman `0x13`: `6` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `56` ROM pointer tables (`≥32` entries, `5` `≥200`) · `0` relative `u32` TOCs · `93` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0028e8`, `0x04edb0`, `0x04ee2c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x04f1b4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0f8e5a`, `0x1cc278`, `0x23b70c`, `0x35f27e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

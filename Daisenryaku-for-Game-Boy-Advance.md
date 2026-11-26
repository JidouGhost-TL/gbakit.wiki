# Daisenryaku for Game Boy Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ADSJ-r0-41fbc76313475068.html)** · **[Save Format Map](Daisenryaku-for-Game-Boy-Advance-Save-map)**

- **Full Release Title:** Daisenryaku for Game Boy Advance (Japan)
- **Game Code / Family:** `ADSJ` / `ADS`
- **Release Key:** `ADSJ-r0-41fbc76313475068`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/ADSJ-r0-41fbc76313475068-boot.png) ![Loaded](screenshots/ADSJ-r0-41fbc76313475068-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Daisenryaku for Game Boy Advance Save Map](Daisenryaku-for-Game-Boy-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/daisenryaku-for-game-boy-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `51` · RLE (`0x30`): `3` · Compressed Pointer Tables: `3` · SDK Save Tags: `FLASH_V126`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 4,621,540 B (4.41 MiB) (55.09%) | 214 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 3,767,068 B (3.59 MiB) (44.91%) | 189 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 403 |
| **Coverage %** | **55.09%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 242 / 403 (60.05%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 3,787,840 B (3.61 MiB)) · `compress.bios-lz77` (51 · 798,705 B (780.0 KiB)) · `compress.bios-rle` (3 · 17,795 B (17.4 KiB)) · `gfx.gba-palette` (157 · 16,544 B (16.2 KiB)) · `audio.m4a-song-table` (1 · 464 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0035DF50` | 702,496 B (686.0 KiB) | `3.187` bits/B | 0 |
| `0x00185720` | 389,336 B (380.2 KiB) | `5.714` bits/B | 0 |
| `0x0030E020` | 317,328 B (309.9 KiB) | `3.686` bits/B | 0 |
| `0x002D4C20` | 223,492 B (218.3 KiB) | `2.312` bits/B | 0 |
| `0x0040E360` | 221,412 B (216.2 KiB) | `3.803` bits/B | 0 |

- **Download Asset Map:** [`ADSJ-r0-41fbc76313475068.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ADSJ-r0-41fbc76313475068.asset-map.json.gz) (26,859 B (26.2 KiB))

```sh
gzip -dk ADSJ-r0-41fbc76313475068.asset-map.json.gz && gbakit map verify rom.gba ADSJ-r0-41fbc76313475068.asset-map.json
gbakit assets export rom.gba --asset-map ADSJ-r0-41fbc76313475068.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`4` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `46` · LZ77 `0x11/12`: `279` · Huffman `0x13`: `4` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `3` `≥200`) · `0` relative `u32` TOCs · `228` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`FLASH_512K`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x02aa98`, `0x02ab78`, `0x02abc0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x02ad44`, `0x0352bc`, `0x0373e8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

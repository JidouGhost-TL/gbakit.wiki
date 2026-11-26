# Fantastic 4 - Flame On

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BH4P-r0-8dcfe88e7b737c17.html)**

- **Full Release Title:** Fantastic 4 - Flame On (Europe) (En,Fr,Es,It)
- **Game Code / Family:** `BH4P` / `BH4`
- **Release Key:** `BH4P-r0-8dcfe88e7b737c17`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `EEPROM 4K`

## Assets, Graphics & Audio

- **DirectSound WaveData PCM:** `5` samples (`0` looped, `198.5 KB` PCM)

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BH4E` (`BH4E-r0-76617921c67e554e`, header family `BH4`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 59,328 B (57.9 KiB) (0.71%) | 289 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 38,280 B (37.4 KiB) (0.46%) | 1 |
| **Unknown** | 8,291,000 B (7.91 MiB) (98.84%) | 286 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 576 |
| **Coverage %** | **1.16%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 296 / 576 (51.39%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (288 · 59,136 B (57.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x006D2E90` | 1,069,532 B (1.02 MiB) | `5.931` bits/B | 0 |
| `0x00665C78` | 446,968 B (436.5 KiB) | `5.829` bits/B | 0 |
| `0x00460A04` | 403,716 B (394.3 KiB) | `6.495` bits/B | 0 |
| `0x00620760` | 283,896 B (277.2 KiB) | `3.855` bits/B | 0 |
| `0x0057068C` | 238,796 B (233.2 KiB) | `6.156` bits/B | 0 |

- **Download Asset Map:** [`BH4E-r0-76617921c67e554e.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BH4E-r0-76617921c67e554e.asset-map.json.gz) (38,815 B (37.9 KiB))

```sh
gzip -dk BH4E-r0-76617921c67e554e.asset-map.json.gz && gbakit map verify rom.gba BH4E-r0-76617921c67e554e.asset-map.json
gbakit assets export rom.gba --asset-map BH4E-r0-76617921c67e554e.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,141` ASCII strings · `3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `13` · Huffman `0x13`: `8` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `18` ROM pointer tables (`≥32` entries, `3` `≥200`) · `131` relative `u32` TOCs · `219` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x07219c`, `0x072ac0`, `0x072ad0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x07290c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0c005a`, `0x0d91d6`, `0x0df3a4`, `0x0f9d46`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

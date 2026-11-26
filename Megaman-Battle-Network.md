# Megaman - Battle Network

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AREE-r0-87bc7257f2f9ed0a.html)**

- **Full Release Title:** Megaman - Battle Network (USA)
- **Game Code / Family:** `AREE` / `ARE`
- **Release Key:** `AREE-r0-87bc7257f2f9ed0a`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 368,879 B (360.2 KiB) (4.40%) | 1,763 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 273,960 B (267.5 KiB) (3.27%) | 1 |
| **Unknown** | 7,745,769 B (7.39 MiB) (92.34%) | 1,413 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,177 |
| **Coverage %** | **7.66%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,859 / 3,177 (58.51%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (20 · 183,780 B (179.5 KiB)) · `gfx.gba-palette` (1,739 · 136,288 B (133.1 KiB)) · `compress.bios-rle` (2 · 46,715 B (45.6 KiB)) · `audio.m4a-song-table` (1 · 1,904 B (1.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00180720` | 391,424 B (382.2 KiB) | `0.129` bits/B | 0 |
| `0x0051A388` | 290,988 B (284.2 KiB) | `3.919` bits/B | 0 |
| `0x004D171C` | 177,288 B (173.1 KiB) | `3.954` bits/B | 0 |
| `0x00156A38` | 171,208 B (167.2 KiB) | `2.349` bits/B | 0 |
| `0x000B1388` | 135,356 B (132.2 KiB) | `7.449` bits/B | 0 |

- **Download Asset Map:** [`AREE-r0-87bc7257f2f9ed0a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AREE-r0-87bc7257f2f9ed0a.asset-map.json.gz) (188,214 B (183.8 KiB))

```sh
gzip -dk AREE-r0-87bc7257f2f9ed0a.asset-map.json.gz && gbakit map verify rom.gba AREE-r0-87bc7257f2f9ed0a.asset-map.json
gbakit assets export rom.gba --asset-map AREE-r0-87bc7257f2f9ed0a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x79) (`1` ASCII strings · `7` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `10` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `38` ROM pointer tables (`≥32` entries, `2` `≥200`) · `5` relative `u32` TOCs · `220` OAM metasprite hits

### Verified ROM Offsets & Notes (Capcom · Action-RPG)

- **Verified Text Encoding:** Custom 1-byte charmap (0x00=' ', 0x5F='A', 0x79='a') + inline script VM opcodes (0xE5..0xFF: 0xE8=NL, 0xEB=wait, 0xEE=portrait)
- **Sample Text Offset:** `0x6D0FC0`
- **Sample Decoded Text:** `The virus that<E5><0A>s<E8>causing all this<E8>should be close<E5> <EE><01><EB><E9>  <EE><02>Mega`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002c5c`, `0x01da8c`, `0x09bdd4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x180c4c`, `0x181224`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x003878`, `0x09e4a0`, `0x10b2d8`, `0x11766c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

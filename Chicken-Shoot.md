# Chicken Shoot

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B6FE-r0-04f2430571194a94.html)**

- **Full Release Title:** Chicken Shoot (USA)
- **Game Code / Family:** `B6FE` / `B6F`
- **Release Key:** `B6FE-r0-04f2430571194a94`
- **Engine / SDK Community:** `comm-087`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B6FE-r0-04f2430571194a94-boot.png) ![Live VRAM Tiles](screenshots/B6FE-r0-04f2430571194a94-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none
- **Live mGBA VRAM/PRAM Probe (600f):** `1242` non-zero tiles · `16` active palettes · VRAM ROM matches: `0/95` · PRAM ROM matches: `2/2`
- **DirectSound WaveData PCM:** `2` samples (`0` looped, `95.6 KB` PCM)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 99,948 B (97.6 KiB) (2.38%) | 332 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 135,433 B (132.3 KiB) (3.23%) | 1 |
| **Unknown** | 3,958,923 B (3.78 MiB) (94.39%) | 327 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 660 |
| **Coverage %** | **5.61%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 340 / 660 (51.52%) | — |

- **Top Identified Formats:** `compress.bios-huffman` (7 · 60,108 B (58.7 KiB)) · `gfx.gba-palette` (324 · 39,648 B (38.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000E676C` | 1,248,980 B (1.19 MiB) | `1.912` bits/B | 0 |
| `0x002B1598` | 503,456 B (491.7 KiB) | `5.478` bits/B | 2 |
| `0x003659E0` | 297,792 B (290.8 KiB) | `2.946` bits/B | 2 |
| `0x000B0104` | 197,640 B (193.0 KiB) | `5.312` bits/B | 0 |
| `0x000694A0` | 148,716 B (145.2 KiB) | `6.842` bits/B | 0 |

- **Download Asset Map:** [`B6FE-r0-04f2430571194a94.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B6FE-r0-04f2430571194a94.asset-map.json.gz) (37,329 B (36.5 KiB))

```sh
gzip -dk B6FE-r0-04f2430571194a94.asset-map.json.gz && gbakit map verify rom.gba B6FE-r0-04f2430571194a94.asset-map.json
gbakit assets export rom.gba --asset-map B6FE-r0-04f2430571194a94.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`24` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `4` · Huffman `0x13`: `4` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `15` ROM pointer tables (`≥32` entries, `0` `≥200`) · `140` relative `u32` TOCs · `146` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0013f0`, `0x001534`, `0x0017b0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x01505c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x08929e`, `0x08b65c`, `0x0d4f36`, `0x0dc92e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Wer Wird Millionaer

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A55D-r0-27ef82982b323664.html)**

- **Full Release Title:** Wer Wird Millionaer (Germany)
- **Game Code / Family:** `A55D` / `A55`
- **Release Key:** `A55D-r0-27ef82982b323664`
- **Engine / SDK Community:** `comm-051`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Live VRAM Tiles](screenshots/A55D-r0-27ef82982b323664-vram.png)

## Assets, Graphics & Audio

- **Live mGBA VRAM/PRAM Probe (600f):** `711` non-zero tiles · `16` active palettes · VRAM ROM matches: `0/150` · PRAM ROM matches: `1/2`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `A55P` (`A55P-r0-3707684287e33755`, header family `A55`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 32,330 B (31.6 KiB) (0.77%) | 115 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 527,583 B (515.2 KiB) (12.58%) | 1 |
| **Unknown** | 3,634,391 B (3.47 MiB) (86.65%) | 107 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 223 |
| **Coverage %** | **13.35%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 118 / 223 (52.91%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1 · 20,842 B (20.4 KiB)) · `gfx.gba-palette` (113 · 11,296 B (11.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00077730` | 736,112 B (718.9 KiB) | `7.038` bits/B | 0 |
| `0x00169F00` | 406,112 B (396.6 KiB) | `7.298` bits/B | 0 |
| `0x0012B2C0` | 257,056 B (251.0 KiB) | `7.252` bits/B | 0 |
| `0x00242880` | 241,456 B (235.8 KiB) | `7.306` bits/B | 0 |
| `0x002E424C` | 196,616 B (192.0 KiB) | `7.265` bits/B | 0 |

- **Download Asset Map:** [`A55P-r0-3707684287e33755.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A55P-r0-3707684287e33755.asset-map.json.gz) (13,907 B (13.6 KiB))

```sh
gzip -dk A55P-r0-3707684287e33755.asset-map.json.gz && gbakit map verify rom.gba A55P-r0-3707684287e33755.asset-map.json
gbakit assets export rom.gba --asset-map A55P-r0-3707684287e33755.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`28` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `28` · LZ77 `0x11/12`: `144` · Huffman `0x13`: `5` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `2` ROM pointer tables (`≥32` entries, `1` `≥200`) · `12` relative `u32` TOCs · `117` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x250dbc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1e1b8a`, `0x27b252`, `0x2ca90e`, `0x31e2dc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

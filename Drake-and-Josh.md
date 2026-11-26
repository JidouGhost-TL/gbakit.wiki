# Drake & Josh

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AJYE-r0-c19e54dace0b4619.html)**

- **Full Release Title:** Drake & Josh (USA) (En,Fr)
- **Game Code / Family:** `AJYE` / `AJY`
- **Release Key:** `AJYE-r0-c19e54dace0b4619`
- **Engine / SDK Community:** `comm-015`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AJYE-r0-c19e54dace0b4619-boot.png) ![Live VRAM Tiles](screenshots/AJYE-r0-c19e54dace0b4619-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none
- **Live mGBA VRAM/PRAM Probe (600f):** `218` non-zero tiles · `31` active palettes · VRAM ROM matches: `2/28` · PRAM ROM matches: `2/3`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 711,403 B (694.7 KiB) (16.96%) | 499 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 18,552 B (18.1 KiB) (0.44%) | 1 |
| **Unknown** | 3,464,349 B (3.30 MiB) (82.60%) | 406 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 906 |
| **Coverage %** | **17.40%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 507 / 906 (55.96%) | — |

- **Top Identified Formats:** `audio.gax-sample` (81 · 681,163 B (665.2 KiB)) · `gfx.gba-palette` (415 · 22,400 B (21.9 KiB)) · `compress.bios-huffman` (2 · 7,648 B (7.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001F0A20` | 1,703,448 B (1.62 MiB) | `5.325` bits/B | 0 |
| `0x00390858` | 402,516 B (393.1 KiB) | `5.439` bits/B | 0 |
| `0x00165AC8` | 238,904 B (233.3 KiB) | `5.812` bits/B | 0 |
| `0x001C0A1C` | 128,484 B (125.5 KiB) | `6.132` bits/B | 0 |
| `0x001A2600` | 121,868 B (119.0 KiB) | `5.997` bits/B | 0 |

- **Download Asset Map:** [`AJYE-r0-c19e54dace0b4619.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AJYE-r0-c19e54dace0b4619.asset-map.json.gz) (47,940 B (46.8 KiB))

```sh
gzip -dk AJYE-r0-c19e54dace0b4619.asset-map.json.gz && gbakit map verify rom.gba AJYE-r0-c19e54dace0b4619.asset-map.json
gbakit assets export rom.gba --asset-map AJYE-r0-c19e54dace0b4619.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`14` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `1` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `19` ROM pointer tables (`≥32` entries, `0` `≥200`) · `101` relative `u32` TOCs · `356` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x028668`, `0x028798`, `0x02cc98` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x02cdb4`, `0x02ce18`, `0x02ce84`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x027c30`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x3f790c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x027bf8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x3f7914`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x3f7918`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x3f7908`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x03ef1e`, `0x3561a8`, `0x3b8428` · ARM SWI 0x25 (`0xEF000025`): `0x25a038`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

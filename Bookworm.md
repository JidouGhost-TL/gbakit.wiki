# Bookworm

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BKWE-r0-3a0ab3e7ff4d9e2c.html)**

- **Full Release Title:** Bookworm (USA)
- **Game Code / Family:** `BKWE` / `BKW`
- **Release Key:** `BKWE-r0-3a0ab3e7ff4d9e2c`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BKWE-r0-3a0ab3e7ff4d9e2c-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **DirectSound WaveData PCM:** `6` samples (`0` looped, `164.2 KB` PCM)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 424,487 B (414.5 KiB) (10.12%) | 347 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 147,788 B (144.3 KiB) (3.52%) | 1 |
| **Unknown** | 3,622,029 B (3.45 MiB) (86.36%) | 330 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 678 |
| **Coverage %** | **13.64%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 404 / 678 (59.59%) | — |

- **Top Identified Formats:** `audio.engine-sw-sample` (29 · 324,391 B (316.8 KiB)) · `gfx.gba-palette` (317 · 99,904 B (97.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00101520` | 322,176 B (314.6 KiB) | `5.871` bits/B | 0 |
| `0x002EE678` | 236,908 B (231.4 KiB) | `6.724` bits/B | 0 |
| `0x00328404` | 202,424 B (197.7 KiB) | `5.741` bits/B | 0 |
| `0x00262628` | 173,980 B (169.9 KiB) | `7.016` bits/B | 0 |
| `0x0023B750` | 159,416 B (155.7 KiB) | `6.846` bits/B | 0 |

- **Download Asset Map:** [`BKWE-r0-3a0ab3e7ff4d9e2c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BKWE-r0-3a0ab3e7ff4d9e2c.asset-map.json.gz) (42,475 B (41.5 KiB))

```sh
gzip -dk BKWE-r0-3a0ab3e7ff4d9e2c.asset-map.json.gz && gbakit map verify rom.gba BKWE-r0-3a0ab3e7ff4d9e2c.asset-map.json
gbakit assets export rom.gba --asset-map BKWE-r0-3a0ab3e7ff4d9e2c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`168` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `8` ROM pointer tables (`≥32` entries, `0` `≥200`) · `73` relative `u32` TOCs · `269` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2d3f06`, `0x2d423a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

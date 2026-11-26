# Metal Max 2 Kai

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A9TJ-r0-faca8d35e51436e0.html)**

- **Full Release Title:** Metal Max 2 Kai (Japan)
- **Game Code / Family:** `A9TJ` / `A9T`
- **Release Key:** `A9TJ-r0-faca8d35e51436e0`
- **Engine / SDK Community:** `comm-022`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/A9TJ-r0-faca8d35e51436e0-boot.png) ![Live VRAM Tiles](screenshots/A9TJ-r0-faca8d35e51436e0-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`, `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `1060` non-zero tiles · `14` active palettes · VRAM ROM matches: `111/121` · PRAM ROM matches: `1/2`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `A9TJ` (`A9TJ-r1-d43da836958d2f0a`, header family `A9T`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 178,667 B (174.5 KiB) (4.26%) | 1,551 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 991,412 B (968.2 KiB) (23.64%) | 1 |
| **Unknown** | 3,024,225 B (2.88 MiB) (72.10%) | 1,423 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,975 |
| **Coverage %** | **27.90%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,616 / 2,975 (54.32%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,548 · 165,216 B (161.3 KiB)) · `compress.bios-rle` (1 · 12,027 B (11.7 KiB)) · `audio.m4a-song-table` (1 · 1,232 B (1.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0012B960` | 159,480 B (155.7 KiB) | `7.107` bits/B | 0 |
| `0x00192C74` | 113,296 B (110.6 KiB) | `6.244` bits/B | 0 |
| `0x001F6EB8` | 110,036 B (107.5 KiB) | `6.445` bits/B | 1 |
| `0x001646CC` | 97,832 B (95.5 KiB) | `6.893` bits/B | 0 |
| `0x0001FF3C` | 84,144 B (82.2 KiB) | `6.266` bits/B | 0 |

- **Download Asset Map:** [`A9TJ-r1-d43da836958d2f0a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A9TJ-r1-d43da836958d2f0a.asset-map.json.gz) (171,113 B (167.1 KiB))

```sh
gzip -dk A9TJ-r1-d43da836958d2f0a.asset-map.json.gz && gbakit map verify rom.gba A9TJ-r1-d43da836958d2f0a.asset-map.json
gbakit assets export rom.gba --asset-map A9TJ-r1-d43da836958d2f0a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`23` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `4` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `45` ROM pointer tables (`≥32` entries, `14` `≥200`) · `0` relative `u32` TOCs · `268` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

# Dragon Ball Z - The Legacy of Goku II

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B2LE-r0-6e6c370c339ec917.html)** · **[Save Format Map](Dragon-Ball-Z-The-Legacy-of-Goku-II-B2LE-Save-map)**

- **Full Release Title:** Dragon Ball Z - The Legacy of Goku II (USA)
- **Game Code / Family:** `B2LE` / `B2L`
- **Release Key:** `B2LE-r0-6e6c370c339ec917`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `None / unknown`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Dragon Ball Z - The Legacy of Goku II Save Map](Dragon-Ball-Z-The-Legacy-of-Goku-II-B2LE-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/dragon-ball-z-the-legacy-of-goku-ii-b2le/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `5` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `B2LE` (`B2LE-r0-61812e7fccf6de37`, header family `B2L`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,486,709 B (1.42 MiB) (17.72%) | 321 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 341,136 B (333.1 KiB) (4.07%) | 1 |
| **Unknown** | 6,560,763 B (6.26 MiB) (78.21%) | 192 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 514 |
| **Coverage %** | **21.79%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 221 / 514 (43.00%) | — |

- **Top Identified Formats:** `audio.logik-sample` (111 · 1,461,873 B (1.39 MiB)) · `gfx.gba-palette` (207 · 23,904 B (23.3 KiB)) · `compress.bios-lz77` (1 · 679 B) · `gba.rom-header` (1 · 192 B) · `compress.bios-rle` (1 · 61 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001D2B58` | 761,260 B (743.4 KiB) | `6.428` bits/B | 0 |
| `0x006FCF48` | 567,076 B (553.8 KiB) | `7.797` bits/B | 0 |
| `0x005695C8` | 520,480 B (508.3 KiB) | `7.739` bits/B | 0 |
| `0x006988E4` | 390,604 B (381.4 KiB) | `7.804` bits/B | 0 |
| `0x002F03F4` | 269,596 B (263.3 KiB) | `5.240` bits/B | 0 |

- **Download Asset Map:** [`B2LE-r0-61812e7fccf6de37.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B2LE-r0-61812e7fccf6de37.asset-map.json.gz) (34,400 B (33.6 KiB))

```sh
gzip -dk B2LE-r0-61812e7fccf6de37.asset-map.json.gz && gbakit map verify rom.gba B2LE-r0-61812e7fccf6de37.asset-map.json
gbakit assets export rom.gba --asset-map B2LE-r0-61812e7fccf6de37.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`3,899` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `8` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `29` ROM pointer tables (`≥32` entries, `17` `≥200`) · `124` relative `u32` TOCs · `163` OAM metasprite hits · FourCC archives: `GBAMOD30`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

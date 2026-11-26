# Klonoa - Empire of Dreams

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BKTE-r0-7fe0b833376b560b.html)** · **[Save Format Map](Klonoa-Empire-of-Dreams-BKTE-Save-map)**

- **Full Release Title:** Klonoa - Empire of Dreams (USA)
- **Game Code / Family:** `BKTE` / `BKT`
- **Release Key:** `BKTE-r0-7fe0b833376b560b`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Klonoa - Empire of Dreams Save Map](Klonoa-Empire-of-Dreams-BKTE-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/klonoa-empire-of-dreams-bkte/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `5` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BKTP` (`BKTP-r0-1613cf4a76a01dba`, header family `BKT`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 460,322 B (449.5 KiB) (10.97%) | 411 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,351,520 B (2.24 MiB) (56.06%) | 1 |
| **Unknown** | 1,382,462 B (1.32 MiB) (32.96%) | 359 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 771 |
| **Coverage %** | **67.04%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 435 / 771 (56.42%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (134 · 414,586 B (404.9 KiB)) · `gfx.gba-palette` (275 · 44,800 B (43.8 KiB)) · `audio.m4a-song-table` (1 · 744 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0014D7A0` | 459,676 B (448.9 KiB) | `7.067` bits/B | 0 |
| `0x001243D4` | 145,604 B (142.2 KiB) | `7.188` bits/B | 8 |
| `0x00036004` | 37,616 B (36.7 KiB) | `3.891` bits/B | 0 |
| `0x000265A0` | 29,892 B (29.2 KiB) | `6.540` bits/B | 0 |
| `0x00047E48` | 28,480 B (27.8 KiB) | `3.855` bits/B | 2 |

- **Download Asset Map:** [`BKTP-r0-1613cf4a76a01dba.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BKTP-r0-1613cf4a76a01dba.asset-map.json.gz) (43,708 B (42.7 KiB))

```sh
gzip -dk BKTP-r0-1613cf4a76a01dba.asset-map.json.gz && gbakit map verify rom.gba BKTP-r0-1613cf4a76a01dba.asset-map.json
gbakit assets export rom.gba --asset-map BKTP-r0-1613cf4a76a01dba.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`8` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `24` · LZ77 `0x11/12`: `33` · Huffman `0x13`: `5` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `10` ROM pointer tables (`≥32` entries, `3` `≥200`) · `11` relative `u32` TOCs · `121` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

# I Spy Challenger!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A4CE-r0-24c222bb1813f24e.html)** · **[Save Format Map](I-Spy-Challenger-Save-map)**

- **Full Release Title:** I Spy Challenger! (USA)
- **Game Code / Family:** `A4CE` / `A4C`
- **Release Key:** `A4CE-r0-24c222bb1813f24e`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A4CE-r0-24c222bb1813f24e-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[I Spy Challenger! Save Map](I-Spy-Challenger-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/i-spy-challenger/i-spy-challenger.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/i-spy-challenger/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `16` · **Caller Chains:** `8` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **DirectSound WaveData PCM:** `31` samples (`0` looped, `944.9 KB` PCM)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 406,765 B (397.2 KiB) (4.85%) | 795 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,027,128 B (1003.1 KiB) (12.24%) | 1 |
| **Unknown** | 6,954,715 B (6.63 MiB) (82.91%) | 744 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,540 |
| **Coverage %** | **17.09%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 798 / 1,540 (51.82%) | — |

- **Top Identified Formats:** `audio.konami-sample` (41 · 239,917 B (234.3 KiB)) · `gfx.gba-palette` (753 · 166,656 B (162.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00476574` | 483,272 B (471.9 KiB) | `4.948` bits/B | 0 |
| `0x000000C0` | 272,900 B (266.5 KiB) | `5.898` bits/B | 0 |
| `0x00278F9C` | 139,912 B (136.6 KiB) | `7.438` bits/B | 0 |
| `0x00213D8C` | 117,372 B (114.6 KiB) | `7.679` bits/B | 1 |
| `0x001E0F28` | 111,072 B (108.5 KiB) | `7.575` bits/B | 0 |

- **Download Asset Map:** [`A4CE-r0-24c222bb1813f24e.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A4CE-r0-24c222bb1813f24e.asset-map.json.gz) (100,321 B (98.0 KiB))

```sh
gzip -dk A4CE-r0-24c222bb1813f24e.asset-map.json.gz && gbakit map verify rom.gba A4CE-r0-24c222bb1813f24e.asset-map.json
gbakit assets export rom.gba --asset-map A4CE-r0-24c222bb1813f24e.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`44` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `257` ROM pointer tables (`≥32` entries, `4` `≥200`) · `2` relative `u32` TOCs · `232` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

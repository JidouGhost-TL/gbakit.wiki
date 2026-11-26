# Famicom Mini 05 - Zelda no Densetsu 1 - The Hyrule Fantasy

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FZLJ-r0-998968a26587100d.html)** · **[Save Format Map](Famicom-Mini-05-Zelda-no-Densetsu-1-The-Hyrule-Fantasy-Save-map)**

- **Full Release Title:** Famicom Mini 05 - Zelda no Densetsu 1 - The Hyrule Fantasy (Japan)
- **Game Code / Family:** `FZLJ` / `FZL`
- **Release Key:** `FZLJ-r0-998968a26587100d`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FZLJ-r0-998968a26587100d-boot.png) ![Loaded](screenshots/FZLJ-r0-998968a26587100d-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini 05 - Zelda no Densetsu 1 - The Hyrule Fantasy Save Map](Famicom-Mini-05-Zelda-no-Densetsu-1-The-Hyrule-Fantasy-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-05-zelda-no-densetsu-1-the-hyrule-fantasy/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `FZLE` (`FZLE-r0-a03c97b16ba1ba62`, header family `FZL`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,216 B (1.2 KiB) (0.12%) | 18 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 1,047,360 B (1022.8 KiB) (99.88%) | 18 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 36 |
| **Coverage %** | **0.12%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 17 / 36 (47.22%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (17 · 1,024 B (1.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00002688` | 514,432 B (502.4 KiB) | `7.973` bits/B | 0 |
| `0x00080028` | 263,720 B (257.5 KiB) | `8.000` bits/B | 0 |
| `0x000C0670` | 260,496 B (254.4 KiB) | `8.000` bits/B | 0 |
| `0x000000C0` | 3,556 B (3.5 KiB) | `6.417` bits/B | 0 |
| `0x00000F40` | 2,468 B (2.4 KiB) | `5.925` bits/B | 0 |

- **Download Asset Map:** [`FZLE-r0-a03c97b16ba1ba62.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FZLE-r0-a03c97b16ba1ba62.asset-map.json.gz) (2,482 B (2.4 KiB))

```sh
gzip -dk FZLE-r0-a03c97b16ba1ba62.asset-map.json.gz && gbakit map verify rom.gba FZLE-r0-a03c97b16ba1ba62.asset-map.json
gbakit assets export rom.gba --asset-map FZLE-r0-a03c97b16ba1ba62.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `21` · Huffman `0x13`: `4` · RLE `0x14/15`: `24`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `46` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

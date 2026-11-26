# GBA AV Adapter

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AGBJ-r0-56c250b236edd6f7.html)**

- **Full Release Title:** GBA AV Adapter (China) (Unl)
- **Game Code / Family:** `AGBJ` / `AGB`
- **Release Key:** `AGBJ-r0-56c250b236edd6f7`
- **Engine / SDK Community:** `comm-017`
- **Battery Save Media:** `None / unknown`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AGBJ` (`AGBJ-r0-0d2c9a684faf3055`, header family `AGB`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 476,893 B (465.7 KiB) (5.69%) | 831 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 275,999 B (269.5 KiB) (3.29%) | 1 |
| **Unknown** | 7,635,716 B (7.28 MiB) (91.02%) | 614 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,446 |
| **Coverage %** | **8.98%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 941 / 1,446 (65.08%) | — |

- **Top Identified Formats:** `audio.engine-sw-sample` (53 · 338,557 B (330.6 KiB)) · `gfx.gba-palette` (777 · 138,144 B (134.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0039605D` | 4,352,388 B (4.15 MiB) | `5.792` bits/B | 0 |
| `0x000B2F00` | 2,519,788 B (2.40 MiB) | `7.450` bits/B | 0 |
| `0x003585B0` | 141,492 B (138.2 KiB) | `7.028` bits/B | 0 |
| `0x00010690` | 40,768 B (39.8 KiB) | `6.524` bits/B | 0 |
| `0x00066BE0` | 39,152 B (38.2 KiB) | `6.629` bits/B | 0 |

- **Download Asset Map:** [`AGBJ-r0-0d2c9a684faf3055.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AGBJ-r0-0d2c9a684faf3055.asset-map.json.gz) (92,005 B (89.8 KiB))

```sh
gzip -dk AGBJ-r0-0d2c9a684faf3055.asset-map.json.gz && gbakit map verify rom.gba AGBJ-r0-0d2c9a684faf3055.asset-map.json
gbakit assets export rom.gba --asset-map AGBJ-r0-0d2c9a684faf3055.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`2,563` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `3` · RLE `0x14/15`: `28`
- **Scene & Packaging Footprint:** `16` ROM pointer tables (`≥32` entries, `3` `≥200`) · `402` relative `u32` TOCs · `566` OAM metasprite hits · FourCC archives: `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **TV Tuner / AV Adapter**
- **TV Tuner / AV Adapter:** External TV tuner or AV adapter cartridge
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

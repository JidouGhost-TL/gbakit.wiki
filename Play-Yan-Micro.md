# Play-Yan Micro

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ZMBJ-r0-4a46655eda7ba75e.html)**

- **Full Release Title:** Play-Yan Micro (Japan)
- **Game Code / Family:** `ZMBJ` / `ZMB`
- **Release Key:** `ZMBJ-r0-4a46655eda7ba75e`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ZMBJ-r0-4a46655eda7ba75e-boot.png)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 864 B (0.08%) | 7 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 54,096 B (52.8 KiB) (5.16%) | 1 |
| **Unknown** | 993,616 B (970.3 KiB) (94.76%) | 7 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 15 |
| **Coverage %** | **5.24%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 8 / 15 (53.33%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (6 · 672 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00009C20` | 489,744 B (478.3 KiB) | `6.975` bits/B | 0 |
| `0x000A4B10` | 200,688 B (196.0 KiB) | `4.678` bits/B | 0 |
| `0x000D5B20` | 119,184 B (116.4 KiB) | `5.587` bits/B | 0 |
| `0x00089F28` | 109,032 B (106.5 KiB) | `6.785` bits/B | 0 |
| `0x000000C0` | 39,744 B (38.8 KiB) | `6.587` bits/B | 1 |

- **Download Asset Map:** [`ZMBJ-r0-4a46655eda7ba75e.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ZMBJ-r0-4a46655eda7ba75e.asset-map.json.gz) (1,687 B (1.6 KiB))

```sh
gzip -dk ZMBJ-r0-4a46655eda7ba75e.asset-map.json.gz && gbakit map verify rom.gba ZMBJ-r0-4a46655eda7ba75e.asset-map.json
gbakit assets export rom.gba --asset-map ZMBJ-r0-4a46655eda7ba75e.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`5` Shift-JIS runs · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `20` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `1` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `320` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Play-Yan Micro (OXY-006)**
- **Play-Yan Micro (OXY-006):** Official Nintendo Play-Yan Micro cartridge firmware (`PLAYYANMICRO`)
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

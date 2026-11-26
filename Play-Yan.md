# Play-Yan

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ZMAJ-r0-dafc062def38af51.html)**

- **Full Release Title:** Play-Yan (Japan)
- **Game Code / Family:** `ZMAJ` / `ZMA`
- **Release Key:** `ZMAJ-r0-dafc062def38af51`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ZMAJ-r0-dafc062def38af51-boot.png)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 288 B (0.03%) | 4 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 22,616 B (22.1 KiB) (2.16%) | 1 |
| **Unknown** | 1,025,672 B (1001.6 KiB) (97.82%) | 4 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 9 |
| **Coverage %** | **2.18%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 4 / 9 (44.44%) | — |

- **Top Identified Formats:** `gba.rom-header` (1 · 192 B) · `gfx.gba-palette` (3 · 96 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000000C0` | 458,560 B (447.8 KiB) | `6.283` bits/B | 0 |
| `0x00090828` | 434,048 B (423.9 KiB) | `5.478` bits/B | 0 |
| `0x00070020` | 69,616 B (68.0 KiB) | `6.926` bits/B | 0 |
| `0x00081030` | 63,448 B (62.0 KiB) | `7.427` bits/B | 0 |

- **Download Asset Map:** [`ZMAJ-r0-dafc062def38af51.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ZMAJ-r0-dafc062def38af51.asset-map.json.gz) (1,301 B (1.3 KiB))

```sh
gzip -dk ZMAJ-r0-dafc062def38af51.asset-map.json.gz && gbakit map verify rom.gba ZMAJ-r0-dafc062def38af51.asset-map.json
gbakit assets export rom.gba --asset-map ZMAJ-r0-dafc062def38af51.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`244` ASCII strings · `13` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `2` relative `u32` TOCs · `296` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Play-Yan (AGB-006)**
- **Play-Yan (AGB-006):** Official Nintendo SD-card MP3/MPEG-4 player cartridge firmware (Nucleus RTOS)
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

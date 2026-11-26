# Hikaru no Go 3 - Senyou Joy Carry Cartridge

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/GHTJ-r0-f7e8e9811cec8d58.html)**

- **Full Release Title:** Hikaru no Go 3 - Senyou Joy Carry Cartridge (Japan) (Rewritable Cartridge)
- **Game Code / Family:** `GHTJ` / `GHT`
- **Release Key:** `GHTJ-r0-f7e8e9811cec8d58`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/GHTJ-r0-f7e8e9811cec8d58-boot.png)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 288 B (0.00%) | 4 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 33,554,144 B (32.00 MiB) (100.00%) | 4 |
| **Total ROM Size** | 33,554,432 B (32.00 MiB) | 8 |
| **Coverage %** | **0.00%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3 / 8 (37.50%) | — |

- **Top Identified Formats:** `gba.rom-header` (1 · 192 B) · `gfx.gba-palette` (3 · 96 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00000CF4` | 32,517,748 B (31.01 MiB) | `0.009` bits/B | 0 |
| `0x01F03B88` | 1,033,336 B (1009.1 KiB) | `0.184` bits/B | 0 |
| `0x000000C0` | 1,660 B (1.6 KiB) | `6.034` bits/B | 0 |
| `0x0000075C` | 1,400 B (1.4 KiB) | `5.488` bits/B | 0 |

- **Download Asset Map:** [`GHTJ-r0-f7e8e9811cec8d58.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/GHTJ-r0-f7e8e9811cec8d58.asset-map.json.gz) (952 B)

```sh
gzip -dk GHTJ-r0-f7e8e9811cec8d58.asset-map.json.gz && gbakit map verify rom.gba GHTJ-r0-f7e8e9811cec8d58.asset-map.json
gbakit assets export rom.gba --asset-map GHTJ-r0-f7e8e9811cec8d58.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Minimal / tile-graphic UI text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `0` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Joy Carry Rewritable Cart**
- **Joy Carry Rewritable Cart:** Nintendo kiosk-rewritable Joy Carry flash cartridge
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

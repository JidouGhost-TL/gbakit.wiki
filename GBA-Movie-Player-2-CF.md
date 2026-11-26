# GBA Movie Player 2 CF

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/PASS-r0-4635731e1725a1e6.html)**

- **Full Release Title:** GBA Movie Player 2 CF (Spain) (Unl)
- **Game Code / Family:** `PASS` / `PAS`
- **Release Key:** `PASS-r0-4635731e1725a1e6`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/PASS-r0-4635731e1725a1e6-boot.png)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 192 B (0.02%) | 1 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 1,048,384 B (1023.8 KiB) (99.98%) | 1 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 2 |
| **Coverage %** | **0.02%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 0 / 2 (0.00%) | — |

- **Top Identified Formats:** `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000000C0` | 1,048,384 B (1023.8 KiB) | `5.477` bits/B | 0 |

- **Download Asset Map:** [`PASS-r0-4635731e1725a1e6.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/PASS-r0-4635731e1725a1e6.asset-map.json.gz) (429 B)

```sh
gzip -dk PASS-r0-4635731e1725a1e6.asset-map.json.gz && gbakit map verify rom.gba PASS-r0-4635731e1725a1e6.asset-map.json
gbakit assets export rom.gba --asset-map PASS-r0-4635731e1725a1e6.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`216` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `184` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Media / PDA Cartridge**
- **Media / PDA Cartridge:** Unlicensed CF media player or PDA cartridge
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

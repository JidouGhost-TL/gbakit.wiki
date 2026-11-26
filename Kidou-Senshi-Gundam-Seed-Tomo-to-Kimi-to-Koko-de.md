# Kidou Senshi Gundam Seed - Tomo to Kimi to Koko de.

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BGNJ-r0-ae8226e3f7578022.html)**

- **Full Release Title:** Kidou Senshi Gundam Seed - Tomo to Kimi to Koko de. (Japan)
- **Game Code / Family:** `BGNJ` / `BGN`
- **Release Key:** `BGNJ-r0-ae8226e3f7578022`
- **Engine / SDK Community:** `comm-013`
- **Battery Save Media:** `None / unknown`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BGNE` (`BGNE-r0-d7952790a4b82b6d`, header family `BGN`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 28,800 B (28.1 KiB) (0.69%) | 445 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 14,620 B (14.3 KiB) (0.35%) | 1 |
| **Unknown** | 4,150,884 B (3.96 MiB) (98.96%) | 397 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 843 |
| **Coverage %** | **1.04%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 472 / 843 (55.99%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (444 · 28,608 B (27.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00107E80` | 288,112 B (281.4 KiB) | `6.957` bits/B | 0 |
| `0x002209C0` | 252,124 B (246.2 KiB) | `6.891` bits/B | 0 |
| `0x00333AB8` | 200,024 B (195.3 KiB) | `6.924` bits/B | 0 |
| `0x0025E39C` | 190,740 B (186.3 KiB) | `6.916` bits/B | 0 |
| `0x002B8ADC` | 185,624 B (181.3 KiB) | `6.818` bits/B | 0 |

- **Download Asset Map:** [`BGNE-r0-d7952790a4b82b6d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BGNE-r0-d7952790a4b82b6d.asset-map.json.gz) (52,142 B (50.9 KiB))

```sh
gzip -dk BGNE-r0-d7952790a4b82b6d.asset-map.json.gz && gbakit map verify rom.gba BGNE-r0-d7952790a4b82b6d.asset-map.json
gbakit assets export rom.gba --asset-map BGNE-r0-d7952790a4b82b6d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `22` · LZ77 `0x11/12`: `59` · Huffman `0x13`: `17` · RLE `0x14/15`: `23`
- **Scene & Packaging Footprint:** `33` ROM pointer tables (`≥32` entries, `1` `≥200`) · `0` relative `u32` TOCs · `176` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Enhanced (Logo)**
- **Game Boy Player Enhanced (Logo):** Official 18 KB GBP boot logo (`rgb555_indigo_palette_32b`) @ `0x068b18`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x2f0698`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0bd812`, `0x0e02a8`, `0x0e541a`, `0x0e6754`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Ashita no Joe - Makka ni Moeagare!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BAMJ-r0-bf9a622dfbaef8cc.html)**

- **Full Release Title:** Ashita no Joe - Makka ni Moeagare! (Japan)
- **Game Code / Family:** `BAMJ` / `BAM`
- **Release Key:** `BAMJ-r0-bf9a622dfbaef8cc`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BAMJ-r0-bf9a622dfbaef8cc-boot.png)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,175,549 B (3.03 MiB) (18.93%) | 2,546 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,888,347 B (1.80 MiB) (11.26%) | 1 |
| **Unknown** | 11,713,320 B (11.17 MiB) (69.82%) | 2,158 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 4,705 |
| **Coverage %** | **30.18%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,644 / 4,705 (56.20%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (664 · 2,972,869 B (2.84 MiB)) · `gfx.gba-palette` (1,880 · 199,840 B (195.2 KiB)) · `audio.m4a-song-table` (1 · 2,648 B (2.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00CDCCEC` | 832,036 B (812.5 KiB) | `6.819` bits/B | 0 |
| `0x00C21138` | 768,916 B (750.9 KiB) | `6.689` bits/B | 0 |
| `0x00DCD90C` | 415,385 B (405.6 KiB) | `0.900` bits/B | 0 |
| `0x00B52218` | 304,144 B (297.0 KiB) | `1.180` bits/B | 0 |
| `0x003C0020` | 266,544 B (260.3 KiB) | `5.009` bits/B | 0 |

- **Download Asset Map:** [`BAMJ-r0-bf9a622dfbaef8cc.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BAMJ-r0-bf9a622dfbaef8cc.asset-map.json.gz) (268,596 B (262.3 KiB))

```sh
gzip -dk BAMJ-r0-bf9a622dfbaef8cc.asset-map.json.gz && gbakit map verify rom.gba BAMJ-r0-bf9a622dfbaef8cc.asset-map.json
gbakit assets export rom.gba --asset-map BAMJ-r0-bf9a622dfbaef8cc.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`43` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `22` · Huffman `0x13`: `11` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `50` ROM pointer tables (`≥32` entries, `4` `≥200`) · `73` relative `u32` TOCs · `269` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Enhanced (Logo)**
- **Game Boy Player Enhanced (Logo):** Official 18 KB GBP boot logo (`rgb555_indigo_palette_32b`) @ `0x053e94`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x050ac0`, `0x050d54`, `0x050f04` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x8f81ac`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b7768`, `0x0c2620`, `0x0d149c`, `0x0f2c30`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

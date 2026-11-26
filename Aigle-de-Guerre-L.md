# Aigle de Guerre, L'

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ANPF-r0-388ecbc1e93d0bdf.html)**

- **Full Release Title:** Aigle de Guerre, L' (France)
- **Game Code / Family:** `ANPF` / `ANP`
- **Release Key:** `ANPF-r0-388ecbc1e93d0bdf`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `SRAM 256K`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `ANPJ` (`ANPJ-r0-fd230c3d7f85b3b1`, header family `ANP`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 7,380,964 B (7.04 MiB) (87.99%) | 346 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 1,007,644 B (984.0 KiB) (12.01%) | 330 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 676 |
| **Coverage %** | **87.99%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 359 / 676 (53.11%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 7,317,868 B (6.98 MiB)) · `gfx.gba-palette` (343 · 61,856 B (60.4 KiB)) · `audio.m4a-song-table` (1 · 1,048 B (1.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0009328C` | 88,896 B (86.8 KiB) | `4.885` bits/B | 0 |
| `0x0007431C` | 48,356 B (47.2 KiB) | `6.673` bits/B | 0 |
| `0x00045578` | 42,372 B (41.4 KiB) | `6.392` bits/B | 0 |
| `0x00056154` | 41,384 B (40.4 KiB) | `6.529` bits/B | 0 |
| `0x00036068` | 41,372 B (40.4 KiB) | `6.448` bits/B | 0 |

- **Download Asset Map:** [`ANPJ-r0-fd230c3d7f85b3b1.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ANPJ-r0-fd230c3d7f85b3b1.asset-map.json.gz) (44,526 B (43.5 KiB))

```sh
gzip -dk ANPJ-r0-fd230c3d7f85b3b1.asset-map.json.gz && gbakit map verify rom.gba ANPJ-r0-fd230c3d7f85b3b1.asset-map.json
gbakit assets export rom.gba --asset-map ANPJ-r0-fd230c3d7f85b3b1.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`22` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `8` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `42` ROM pointer tables (`≥32` entries, `2` `≥200`) · `3` relative `u32` TOCs · `209` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002c10`, `0x002c7c`, `0x002e2c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0035f8`, `0x072420`, `0x07454c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1e9cec`, `0x25814c`, `0x341b8c`, `0x6b42d4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

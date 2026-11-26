# Exciting Bass

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMGJ-r0-4c62c30efcc6219d.html)**

- **Full Release Title:** Exciting Bass (Japan)
- **Game Code / Family:** `AMGJ` / `AMG`
- **Release Key:** `AMGJ-r0-4c62c30efcc6219d`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AMGJ-r0-4c62c30efcc6219d-boot.png) ![Loaded](screenshots/AMGJ-r0-4c62c30efcc6219d-loaded.png)

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AMGE` (`AMGE-r0-a4eba4cb9d757029`, header family `AMG`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 40,320 B (39.4 KiB) (0.48%) | 415 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,878,120 B (1.79 MiB) (22.39%) | 1 |
| **Unknown** | 6,470,168 B (6.17 MiB) (77.13%) | 406 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 822 |
| **Coverage %** | **22.87%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 426 / 822 (51.82%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (414 · 40,128 B (39.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001F4138` | 346,020 B (337.9 KiB) | `7.153` bits/B | 0 |
| `0x00071228` | 258,004 B (252.0 KiB) | `6.115` bits/B | 0 |
| `0x00487BC4` | 228,480 B (223.1 KiB) | `4.309` bits/B | 0 |
| `0x00141B34` | 195,812 B (191.2 KiB) | `7.452` bits/B | 0 |
| `0x0002AEA8` | 151,900 B (148.3 KiB) | `6.006` bits/B | 0 |

- **Download Asset Map:** [`AMGE-r0-a4eba4cb9d757029.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AMGE-r0-a4eba4cb9d757029.asset-map.json.gz) (52,807 B (51.6 KiB))

```sh
gzip -dk AMGE-r0-a4eba4cb9d757029.asset-map.json.gz && gbakit map verify rom.gba AMGE-r0-a4eba4cb9d757029.asset-map.json
gbakit assets export rom.gba --asset-map AMGE-r0-a4eba4cb9d757029.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`19` ASCII strings · `13` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `13` · Huffman `0x13`: `7` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `11` ROM pointer tables (`≥32` entries, `1` `≥200`) · `3` relative `u32` TOCs · `202` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x004814`, `0x00488c`, `0x0048b8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x004b28`, `0x023900`, `0x025a2c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x04414e`, `0x1b578a`, `0x22184a`, `0x23299e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

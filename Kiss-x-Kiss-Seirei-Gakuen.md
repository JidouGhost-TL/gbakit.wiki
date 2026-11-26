# Kiss x Kiss - Seirei Gakuen

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B2KJ-r0-5d0a400d61e61c3d.html)**

- **Full Release Title:** Kiss x Kiss - Seirei Gakuen (Japan)
- **Game Code / Family:** `B2KJ` / `B2K`
- **Release Key:** `B2KJ-r0-5d0a400d61e61c3d`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B2KJ-r0-5d0a400d61e61c3d-boot.png)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,294,542 B (1.23 MiB) (30.86%) | 812 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 646,020 B (630.9 KiB) (15.40%) | 1 |
| **Unknown** | 2,253,742 B (2.15 MiB) (53.73%) | 795 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,608 |
| **Coverage %** | **46.27%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 892 / 1,608 (55.47%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (482 · 1,264,230 B (1.21 MiB)) · `gfx.gba-palette` (328 · 29,216 B (28.5 KiB)) · `audio.m4a-song-table` (1 · 904 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002BC778` | 433,832 B (423.7 KiB) | `6.986` bits/B | 8 |
| `0x00056C98` | 158,460 B (154.7 KiB) | `4.820` bits/B | 0 |
| `0x00040B10` | 61,660 B (60.2 KiB) | `2.637` bits/B | 0 |
| `0x00326640` | 59,688 B (58.3 KiB) | `7.012` bits/B | 0 |
| `0x001E3E56` | 57,786 B (56.4 KiB) | `2.622` bits/B | 0 |

- **Download Asset Map:** [`B2KJ-r0-5d0a400d61e61c3d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B2KJ-r0-5d0a400d61e61c3d.asset-map.json.gz) (94,782 B (92.6 KiB))

```sh
gzip -dk B2KJ-r0-5d0a400d61e61c3d.asset-map.json.gz && gbakit map verify rom.gba B2KJ-r0-5d0a400d61e61c3d.asset-map.json
gbakit assets export rom.gba --asset-map B2KJ-r0-5d0a400d61e61c3d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `30` · LZ77 `0x11/12`: `36` · Huffman `0x13`: `12` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `19` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `197` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1026)**
- **Wireless Adapter (RFU_V1026):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1026` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x006c88`, `0x027d90`, `0x028c64` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x027d84`, `0x027e48`, `0x02b8cc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x334f94`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x334fa0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x087764`, `0x113a00`, `0x1352d2`, `0x147568` · SDK signatures: `MBOOT` at `0x334f98`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

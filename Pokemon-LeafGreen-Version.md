# Pokemon - LeafGreen Version

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BPGE-r0-78d310d557ceebc5.html)** · **[Save Format Map](Pokemon-LeafGreen-Version-Save-map)**

- **Full Release Title:** Pokemon - LeafGreen Version (USA, Europe)
- **Game Code / Family:** `BPGE` / `BPG`
- **Release Key:** `BPGE-r0-78d310d557ceebc5`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BPGE-r0-78d310d557ceebc5-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Pokemon - LeafGreen Version Save Map](Pokemon-LeafGreen-Version-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pokemon-leafgreen-version/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `2` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2160` · RLE (`0x30`): `0` · Compressed Pointer Tables: `14` · SDK Save Tags: `FLASH1M_V103`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BPGE` (`BPGE-r1-2f978f635b9593f6`, header family `BPG`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 469,927 B (458.9 KiB) (2.80%) | 2,000 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,372,652 B (1.31 MiB) (8.18%) | 1 |
| **Unknown** | 14,934,637 B (14.24 MiB) (89.02%) | 1,805 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 3,806 |
| **Coverage %** | **10.98%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,148 / 3,806 (56.44%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,813 · 229,856 B (224.5 KiB)) · `compress.bios-lz77` (183 · 216,931 B (211.8 KiB)) · `compress.bios-huffman` (2 · 20,172 B (19.7 KiB)) · `audio.m4a-song-table` (1 · 2,776 B (2.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x004A36F0` | 10,540,836 B (10.05 MiB) | `3.855` bits/B | 0 |
| `0x003E7630` | 767,464 B (749.5 KiB) | `6.297` bits/B | 1 |
| `0x001721EC` | 218,276 B (213.2 KiB) | `5.285` bits/B | 0 |
| `0x001FC0A0` | 213,216 B (208.2 KiB) | `1.908` bits/B | 0 |
| `0x001A93F0` | 121,568 B (118.7 KiB) | `6.054` bits/B | 0 |

- **Download Asset Map:** [`BPGE-r1-2f978f635b9593f6.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BPGE-r1-2f978f635b9593f6.asset-map.json.gz) (229,923 B (224.5 KiB))

```sh
gzip -dk BPGE-r1-2f978f635b9593f6.asset-map.json.gz && gbakit map verify rom.gba BPGE-r1-2f978f635b9593f6.asset-map.json
gbakit assets export rom.gba --asset-map BPGE-r1-2f978f635b9593f6.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Game Freak Gen 3 custom 1-byte charmap (base 'A' = 0xBB) (`14` ASCII strings · `41` Shift-JIS runs · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `114` ROM pointer tables (`≥32` entries, `19` `≥200`) · `21` relative `u32` TOCs · `109` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1024)**
- **Wireless Adapter (RFU_V1024):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1024` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x009b20`, `0x00a41c`, `0x00b060` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00b2e8`, `0x00b8c0`, `0x00b984`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0xd24a04`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x70d388`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x6fb938`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x6fb944`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x6fb950`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU WAIT` at offset `0x43eace`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU BOOT` at offset `0x43eadd`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU ERROR` at offset `0x43eaec`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU RESET` at offset `0x43eafb`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU CONFIG` at offset `0x43eb0a`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU START` at offset `0x43eb19`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU START` at offset `0x43eb46`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU SC POLL` at offset `0x43eb28`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU SP POLL` at offset `0x43eb37`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU SEND ERR` at offset `0x43eb55`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU CP POLL` at offset `0x43eb64`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1e3b52`, `0x409f94`, `0x43e150`, `0x44005a` · SDK signatures: `MBOOT` at `0x6fb948`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

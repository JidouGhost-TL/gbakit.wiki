# Pokemon - Versione Smeraldo

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BPEI-r0-63cbff3500b657cb.html)**

- **Full Release Title:** Pokemon - Versione Smeraldo (Italy)
- **Game Code / Family:** `BPEI` / `BPE`
- **Release Key:** `BPEI-r0-63cbff3500b657cb`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BPEI-r0-63cbff3500b657cb-boot.png)

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BPEE` (`BPEE-r0-a9dec84dfe7f62ab`, header family `BPE`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 531,807 B (519.3 KiB) (3.17%) | 1,999 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,847,452 B (1.76 MiB) (11.01%) | 1 |
| **Unknown** | 14,397,957 B (13.73 MiB) (85.82%) | 1,794 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 3,794 |
| **Coverage %** | **14.18%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,124 / 3,794 (55.98%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (137 · 309,131 B (301.9 KiB)) · `gfx.gba-palette` (1,859 · 216,928 B (211.8 KiB)) · `audio.m4a-song-table` (1 · 4,880 B (4.8 KiB)) · `compress.bios-huffman` (1 · 676 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x006B5D00` | 7,893,604 B (7.53 MiB) | `5.766` bits/B | 8 |
| `0x0055165C` | 1,454,996 B (1.39 MiB) | `4.709` bits/B | 0 |
| `0x00277394` | 335,720 B (327.9 KiB) | `5.418` bits/B | 0 |
| `0x004B0F58` | 177,120 B (173.0 KiB) | `3.788` bits/B | 0 |
| `0x00087B20` | 93,720 B (91.5 KiB) | `6.302` bits/B | 0 |

- **Download Asset Map:** [`BPEE-r0-a9dec84dfe7f62ab.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BPEE-r0-a9dec84dfe7f62ab.asset-map.json.gz) (233,497 B (228.0 KiB))

```sh
gzip -dk BPEE-r0-a9dec84dfe7f62ab.asset-map.json.gz && gbakit map verify rom.gba BPEE-r0-a9dec84dfe7f62ab.asset-map.json
gbakit assets export rom.gba --asset-map BPEE-r0-a9dec84dfe7f62ab.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Game Freak Gen 3 custom 1-byte charmap (base 'A' = 0xBB) (`30` ASCII strings · `21` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `150` ROM pointer tables (`≥32` entries, `27` `≥200`) · `28` relative `u32` TOCs · `147` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** ⏰ Real-Time Clock (RTC)
- **RTC SDK Signature:** `SIIRTC_V001` at offset `0x99f7fc`
- **Cartridge GPIO Register:** `0x080000C4` (`GPIO_PORT_DIRECTION`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C6` (`GPIO_PORT_DATA`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C8` (`GPIO_PORT_CONTROL`) · `2` load references in code
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Niche & Rare Accessories

- **Detected Accessories:** **e-Reader Link**, **Wireless Adapter (RFU_V1026)**
- **e-Reader Link:** Game-side e-Reader Link / Card-e compatible title
- **Wireless Adapter (RFU_V1026):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1026` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x009a50`, `0x00a480`, `0x00b2f4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00b588`, `0x00bb60`, `0x00bc24`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x2206e8`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x26a80c`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0xc24870`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x9b0dfc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x99f860`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x99f86c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU WAIT` at offset `0x2ee674`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU BOOT` at offset `0x2ee683`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU ERROR` at offset `0x2ee692`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU RESET` at offset `0x2ee6a1`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU CONFIG` at offset `0x2ee6b0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU START` at offset `0x2ee6bf`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU START` at offset `0x2ee6ec`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU SC POLL` at offset `0x2ee6ce`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU SP POLL` at offset `0x2ee6dd`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU SEND ERR` at offset `0x2ee6fb`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU CP POLL` at offset `0x2ee70a`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x21e84a`, `0x2cdf1c`, `0x2e8022`, `0x35fee4` · SDK signatures: `MBOOT` at `0x99f864`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

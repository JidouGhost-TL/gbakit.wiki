# Pokemon - Doel Deoxys Distribution

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BUUJ-r0-121e0938a374d57c.html)**

- **Full Release Title:** Pokemon - Doel Deoxys Distribution (Netherlands) (En) (Kiosk)
- **Game Code / Family:** `BUUJ` / `BUU`
- **Release Key:** `BUUJ-r0-121e0938a374d57c`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/BUUJ-r0-121e0938a374d57c-boot.png)

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BUUJ` (`BUUJ-r0-bef4d1eb555db502`, header family `BUU`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 34,468 B (33.7 KiB) (0.82%) | 23 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 4,127,680 B (3.94 MiB) (98.41%) | 1 |
| **Unknown** | 32,156 B (31.4 KiB) (0.77%) | 20 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 44 |
| **Coverage %** | **99.23%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 23 / 44 (52.27%) | — |

- **Top Identified Formats:** `rom.multiboot` (1 · 31,684 B (30.9 KiB)) · `gfx.gba-palette` (21 · 2,592 B (2.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00005E74` | 10,500 B (10.3 KiB) | `3.134` bits/B | 0 |
| `0x000000C0` | 10,384 B (10.1 KiB) | `6.467` bits/B | 0 |
| `0x0000379C` | 8,928 B (8.7 KiB) | `1.919` bits/B | 0 |
| `0x00002B48` | 1,280 B (1.2 KiB) | `3.881` bits/B | 0 |
| `0x00002970` | 440 B | `3.086` bits/B | 0 |

- **Download Asset Map:** [`BUUJ-r0-bef4d1eb555db502.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BUUJ-r0-bef4d1eb555db502.asset-map.json.gz) (3,064 B (3.0 KiB))

```sh
gzip -dk BUUJ-r0-bef4d1eb555db502.asset-map.json.gz && gbakit map verify rom.gba BUUJ-r0-bef4d1eb555db502.asset-map.json
gbakit assets export rom.gba --asset-map BUUJ-r0-bef4d1eb555db502.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `21` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `1` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `19` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** ⏰ Real-Time Clock (RTC)
- **RTC SDK Signature:** `SIIRTC_V001` at offset `0x006208`
- **Cartridge GPIO Register:** `0x080000C4` (`GPIO_PORT_DIRECTION`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C6` (`GPIO_PORT_DATA`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C8` (`GPIO_PORT_CONTROL`) · `2` load references in code
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00169c`, `0x0016f8`, `0x001ac4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0017b8`, `0x00181c`, `0x001888`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x002106`, `0x00fb08`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Screw Breaker - Goushin DoriRureRo

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/V49J-r0-411cc8ffdacd5698.html)**

- **Full Release Title:** Screw Breaker - Goushin DoriRureRo (Japan)
- **Game Code / Family:** `V49J` / `V49`
- **Release Key:** `V49J-r0-411cc8ffdacd5698`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/V49J-r0-411cc8ffdacd5698-boot.png)

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `V49E` (`V49E-r0-95b8a2b69103dcbc`, header family `V49`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 931,326 B (909.5 KiB) (11.10%) | 1,671 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,788,092 B (1.71 MiB) (21.32%) | 1 |
| **Unknown** | 5,669,190 B (5.41 MiB) (67.58%) | 1,468 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,140 |
| **Coverage %** | **32.42%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,882 / 3,140 (59.94%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (620 · 744,000 B (726.6 KiB)) · `gfx.gba-palette` (1,045 · 110,720 B (108.1 KiB)) · `compress.bios-huffman` (4 · 73,318 B (71.6 KiB)) · `audio.m4a-song-table` (1 · 3,096 B (3.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x005085D0` | 1,323,380 B (1.26 MiB) | `7.499` bits/B | 0 |
| `0x003F3ED0` | 1,129,192 B (1.08 MiB) | `4.571` bits/B | 0 |
| `0x0024CED4` | 185,440 B (181.1 KiB) | `3.024` bits/B | 0 |
| `0x002D7A44` | 83,292 B (81.3 KiB) | `2.460` bits/B | 0 |
| `0x00288020` | 66,616 B (65.1 KiB) | `2.382` bits/B | 0 |

- **Download Asset Map:** [`V49E-r0-95b8a2b69103dcbc.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/V49E-r0-95b8a2b69103dcbc.asset-map.json.gz) (188,074 B (183.7 KiB))

```sh
gzip -dk V49E-r0-95b8a2b69103dcbc.asset-map.json.gz && gbakit map verify rom.gba V49E-r0-95b8a2b69103dcbc.asset-map.json
gbakit assets export rom.gba --asset-map V49E-r0-95b8a2b69103dcbc.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Game Freak Gen 3 custom 1-byte charmap (base 'A' = 0xBB) (`26` ASCII strings · `3` Shift-JIS runs · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `16` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `52` ROM pointer tables (`≥32` entries, `7` `≥200`) · `0` relative `u32` TOCs · `275` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** 📳 Rumble Motor
- **Cartridge Rumble Motor:** `built_in_vibration_motor` actuated by `bit_3 (0x08 on GPIO_PORT_DATA)`
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Rumble (libgbp)**
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x0c3108` · official 18 KB GBP logo @ `0x4470f4`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0c2fd8`, `0x0c328c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0c305c`, `0x0c30e0`, `0x0c314c`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x02be00`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x11036a`, `0x200316`, `0x5097b8`, `0x539766`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Mario vs. Donkey Kong

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/MRDK-r0-db4fff90b9f4f87c.html)**

- **Full Release Title:** Mario vs. Donkey Kong (USA) (Demo) (Kiosk, GameCube)
- **Game Code / Family:** `MRDK` / `MRD`
- **Release Key:** `MRDK-r0-db4fff90b9f4f87c`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 490,692 B (479.2 KiB) (2.92%) | 2,082 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 802,532 B (783.7 KiB) (4.78%) | 1 |
| **Unknown** | 15,483,992 B (14.77 MiB) (92.29%) | 2,029 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 4,112 |
| **Coverage %** | **7.71%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,142 / 4,112 (52.09%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (2,080 · 475,040 B (463.9 KiB)) · `compress.bios-rle` (1 · 15,460 B (15.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00753134` | 8,294,376 B (7.91 MiB) | `6.982` bits/B | 0 |
| `0x001C8504` | 231,988 B (226.6 KiB) | `4.560` bits/B | 0 |
| `0x004A3648` | 186,444 B (182.1 KiB) | `1.622` bits/B | 0 |
| `0x00547D08` | 164,608 B (160.8 KiB) | `1.749` bits/B | 0 |
| `0x003A6758` | 144,236 B (140.9 KiB) | `1.008` bits/B | 0 |

- **Download Asset Map:** [`MRDK-r0-db4fff90b9f4f87c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/MRDK-r0-db4fff90b9f4f87c.asset-map.json.gz) (240,934 B (235.3 KiB))

```sh
gzip -dk MRDK-r0-db4fff90b9f4f87c.asset-map.json.gz && gbakit map verify rom.gba MRDK-r0-db4fff90b9f4f87c.asset-map.json
gbakit assets export rom.gba --asset-map MRDK-r0-db4fff90b9f4f87c.asset-map.json -o out/
```

## Niche & Rare Accessories

- **Detected Accessories:** **e-Reader Link**
- **e-Reader Link:** Explicit `e-Reader` string @ `0x07280e`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x035880`, `0x035b24`, `0x035bf0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x035b1c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x014634`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x014704`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x014520`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x01465c`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0145fc`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0146cc`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x014524`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x014660`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x7b6bec`, `0x7d95b8`, `0x80ea26`, `0x83fee2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

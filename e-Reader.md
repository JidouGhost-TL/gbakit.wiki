# e-Reader

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/PSAE-r0-72bf37f887e896ad.html)**

- **Full Release Title:** e-Reader (USA)
- **Game Code / Family:** `PSAE` / `PSA`
- **Release Key:** `PSAE-r0-72bf37f887e896ad`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 88,072 B (86.0 KiB) (1.05%) | 195 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 966,108 B (943.5 KiB) (11.52%) | 1 |
| **Unknown** | 7,334,428 B (6.99 MiB) (87.43%) | 190 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 386 |
| **Coverage %** | **12.57%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 205 / 386 (53.11%) | — |

- **Top Identified Formats:** `compress.bios-huffman` (1 · 50,602 B (49.4 KiB)) · `gfx.gba-palette` (177 · 18,144 B (17.7 KiB)) · `compress.bios-lz77` (15 · 12,054 B (11.8 KiB)) · `audio.m4a-song-table` (1 · 7,080 B (6.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00329098` | 574,568 B (561.1 KiB) | `6.668` bits/B | 0 |
| `0x0022BC7C` | 538,392 B (525.8 KiB) | `6.741` bits/B | 0 |
| `0x0011B820` | 422,100 B (412.2 KiB) | `6.448` bits/B | 0 |
| `0x00619B5C` | 418,980 B (409.2 KiB) | `3.835` bits/B | 0 |
| `0x00421C5C` | 404,420 B (394.9 KiB) | `3.894` bits/B | 0 |

- **Download Asset Map:** [`PSAE-r0-72bf37f887e896ad.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/PSAE-r0-72bf37f887e896ad.asset-map.json.gz) (26,098 B (25.5 KiB))

```sh
gzip -dk PSAE-r0-72bf37f887e896ad.asset-map.json.gz && gbakit map verify rom.gba PSAE-r0-72bf37f887e896ad.asset-map.json
gbakit assets export rom.gba --asset-map PSAE-r0-72bf37f887e896ad.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`420` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `34` · Huffman `0x13`: `12` · RLE `0x14/15`: `38`
- **Scene & Packaging Footprint:** `11` ROM pointer tables (`≥32` entries, `1` `≥200`) · `1` relative `u32` TOCs · `238` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **e-Reader Firmware**
- **e-Reader Firmware:** Official Nintendo e-Reader / Card e-Reader+ optical scanner firmware (`vpk0`)
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03b610`, `0x03b6bc`, `0x03ba5c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03bb08`, `0x03bbcc`, `0x03bc5c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0394f4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0397d0`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0397d4`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x039830`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x039764`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x039834`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x0394fc`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x03973c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0560ba`, `0x0acccc`, `0x13a07e`, `0x141a1e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

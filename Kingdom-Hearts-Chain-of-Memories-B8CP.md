# Kingdom Hearts - Chain of Memories

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B8CP-r0-a28761aff292e7f7.html)**

- **Full Release Title:** Kingdom Hearts - Chain of Memories (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `B8CP` / `B8C`
- **Release Key:** `B8CP-r0-a28761aff292e7f7`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `B8CE` (`B8CE-r0-6f6e7b61bb7b6ef7`, header family `B8C`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 7,518,076 B (7.17 MiB) (22.41%) | 957 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,064,996 B (1.02 MiB) (3.17%) | 1 |
| **Unknown** | 24,971,360 B (23.81 MiB) (74.42%) | 750 |
| **Total ROM Size** | 33,554,432 B (32.00 MiB) | 1,708 |
| **Coverage %** | **25.58%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 987 / 1,708 (57.79%) | — |

- **Top Identified Formats:** `video.mobiclip-v1` (5 · 7,393,388 B (7.05 MiB)) · `gfx.gba-palette` (950 · 116,800 B (114.1 KiB)) · `audio.m4a-song-table` (1 · 7,696 B (7.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0086A344` | 22,041,600 B (21.02 MiB) | `5.266` bits/B | 0 |
| `0x01D71554` | 1,616,520 B (1.54 MiB) | `7.174` bits/B | 8 |
| `0x000E6678` | 76,308 B (74.5 KiB) | `6.619` bits/B | 0 |
| `0x0000F400` | 61,948 B (60.5 KiB) | `6.719` bits/B | 0 |
| `0x00066178` | 41,604 B (40.6 KiB) | `6.038` bits/B | 0 |

- **Download Asset Map:** [`B8CE-r0-6f6e7b61bb7b6ef7.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B8CE-r0-6f6e7b61bb7b6ef7.asset-map.json.gz) (102,476 B (100.1 KiB))

```sh
gzip -dk B8CE-r0-6f6e7b61bb7b6ef7.asset-map.json.gz && gbakit map verify rom.gba B8CE-r0-6f6e7b61bb7b6ef7.asset-map.json
gbakit assets export rom.gba --asset-map B8CE-r0-6f6e7b61bb7b6ef7.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`198` ASCII strings · `34` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `119` ROM pointer tables (`≥32` entries, `17` `≥200`) · `18` relative `u32` TOCs · `348` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Enhanced (Logo)**
- **Game Boy Player Enhanced (Logo):** Official 18 KB GBP boot logo (`rgb555_indigo_palette_32b`) @ `0x120244`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0070f0`, `0x0071c4`, `0x0073cc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x007108`, `0x0077e0`, `0x0078ac`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x61b12c`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x275bb0`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x411038`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1a998a`, `0x23b8d6`, `0x23b8da`, `0x24b7d0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

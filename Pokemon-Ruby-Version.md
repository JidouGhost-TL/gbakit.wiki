# Pokemon - Ruby Version

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AXVE-r0-53d591215de2cab8.html)** · **[Save Format Map](Pokemon-Ruby-Version-Save-map)**

- **Full Release Title:** Pokemon - Ruby Version (USA, Europe)
- **Game Code / Family:** `AXVE` / `AXV`
- **Release Key:** `AXVE-r0-53d591215de2cab8`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Pokemon - Ruby Version Save Map](Pokemon-Ruby-Version-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pokemon-ruby-version/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `2` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AXVE` (`AXVE-r2-0fdd36e92b75bed6`, header family `AXV`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 516,396 B (504.3 KiB) (3.08%) | 2,078 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,383,868 B (1.32 MiB) (8.25%) | 1 |
| **Unknown** | 14,876,952 B (14.19 MiB) (88.67%) | 1,872 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 3,951 |
| **Coverage %** | **11.33%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,249 / 3,951 (56.92%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (248 · 281,154 B (274.6 KiB)) · `gfx.gba-palette` (1,812 · 200,544 B (195.8 KiB)) · `compress.bios-rle` (12 · 27,898 B (27.2 KiB)) · `audio.m4a-song-table` (1 · 3,744 B (3.7 KiB)) · `compress.bios-huffman` (4 · 2,864 B (2.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x006B07DC` | 6,617,124 B (6.31 MiB) | `0.002` bits/B | 0 |
| `0x00D04C6D` | 1,742,295 B (1.66 MiB) | `5.657` bits/B | 0 |
| `0x006541A4` | 378,392 B (369.5 KiB) | `6.714` bits/B | 0 |
| `0x0057DA58` | 330,084 B (322.3 KiB) | `7.552` bits/B | 0 |
| `0x00163AA4` | 245,424 B (239.7 KiB) | `5.166` bits/B | 0 |

- **Download Asset Map:** [`AXVE-r2-0fdd36e92b75bed6.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AXVE-r2-0fdd36e92b75bed6.asset-map.json.gz) (244,212 B (238.5 KiB))

```sh
gzip -dk AXVE-r2-0fdd36e92b75bed6.asset-map.json.gz && gbakit map verify rom.gba AXVE-r2-0fdd36e92b75bed6.asset-map.json
gbakit assets export rom.gba --asset-map AXVE-r2-0fdd36e92b75bed6.asset-map.json -o out/
```

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** ⏰ Real-Time Clock (RTC)
- **RTC SDK Signature:** `SIIRTC_V001` at offset `0x6b08c0`
- **Cartridge GPIO Register:** `0x080000C4` (`GPIO_PORT_DIRECTION`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C6` (`GPIO_PORT_DATA`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C8` (`GPIO_PORT_CONTROL`) · `2` load references in code
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Niche & Rare Accessories

- **Detected Accessories:** **e-Reader Link**
- **e-Reader Link:** Game-side e-Reader Link / Card-e compatible title
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x007660`, `0x007e68`, `0x0086c8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x008d94`, `0x008e58`, `0x1dce04`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x156154`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x15f59c`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0xd24bdc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x22849c`, `0x23712c`, `0x46e466`, `0x4b57f0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

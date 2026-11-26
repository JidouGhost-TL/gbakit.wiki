# Mario vs. Donkey Kong

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BM5J-r0-d9c5181e54685cee.html)**

- **Full Release Title:** Mario vs. Donkey Kong (Japan) (Demo) (Kiosk, GameCube)
- **Game Code / Family:** `BM5J` / `BM5`
- **Release Key:** `BM5J-r0-d9c5181e54685cee`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BM5E` (`BM5E-r0-688fa9c01be4cbfe`, header family `BM5`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 303,140 B (296.0 KiB) (1.81%) | 2,296 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 756,526 B (738.8 KiB) (4.51%) | 1 |
| **Unknown** | 15,717,550 B (14.99 MiB) (93.68%) | 2,240 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 4,537 |
| **Coverage %** | **6.32%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,360 / 4,537 (52.02%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (2,294 · 287,488 B (280.8 KiB)) · `compress.bios-rle` (1 · 15,460 B (15.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x007A9908` | 7,986,122 B (7.62 MiB) | `7.076` bits/B | 0 |
| `0x002C4914` | 145,532 B (142.1 KiB) | `3.801` bits/B | 0 |
| `0x003B1B44` | 144,668 B (141.3 KiB) | `1.253` bits/B | 0 |
| `0x00690730` | 136,716 B (133.5 KiB) | `2.042` bits/B | 0 |
| `0x001E3954` | 133,292 B (130.2 KiB) | `4.297` bits/B | 0 |

- **Download Asset Map:** [`BM5E-r0-688fa9c01be4cbfe.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BM5E-r0-688fa9c01be4cbfe.asset-map.json.gz) (263,583 B (257.4 KiB))

```sh
gzip -dk BM5E-r0-688fa9c01be4cbfe.asset-map.json.gz && gbakit map verify rom.gba BM5E-r0-688fa9c01be4cbfe.asset-map.json
gbakit assets export rom.gba --asset-map BM5E-r0-688fa9c01be4cbfe.asset-map.json -o out/
```

## Niche & Rare Accessories

- **Detected Accessories:** **e-Reader Link**
- **e-Reader Link:** Explicit `Card-e` string @ `0x0774e5`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x038bc4`, `0x038e68`, `0x038f34` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x038e60`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0159ec`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x015abc`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0158d8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x015a14`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0159b4`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x015a84`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x0158dc`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x015a18`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x786a76`, `0x7c8dde`, `0x7fa0b2`, `0x80b0cc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

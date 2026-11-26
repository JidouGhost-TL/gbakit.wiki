# Legend of Zelda, The - The Minish Cap

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BZME-r0-bedc74df62755f70.html)** · **[Save Format Map](Legend-of-Zelda-The-The-Minish-Cap-Save-map)**

- **Full Release Title:** Legend of Zelda, The - The Minish Cap (USA)
- **Game Code / Family:** `BZME` / `BZM`
- **Release Key:** `BZME-r0-bedc74df62755f70`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 64K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x080e44ee)
- **Button Sequence:** `RIGHT, UP, DOWN, START, DOWN, DOWN`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03000003` · **ROM Table Address:** `0x080e44ee`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BZME
```

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Legend of Zelda, The - The Minish Cap Save Map](Legend-of-Zelda-The-The-Minish-Cap-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/legend-of-zelda-the-the-minish-cap/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1394` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 167,354 B (163.4 KiB) (1.00%) | 2,075 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,196,060 B (2.09 MiB) (13.09%) | 1 |
| **Unknown** | 14,413,802 B (13.75 MiB) (85.91%) | 1,895 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 3,971 |
| **Coverage %** | **14.09%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,252 / 3,971 (56.71%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (2,070 · 117,120 B (114.4 KiB)) · `compress.bios-rle` (2 · 31,094 B (30.4 KiB)) · `compress.bios-huffman` (1 · 14,580 B (14.2 KiB)) · `audio.m4a-song-table` (1 · 4,368 B (4.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0012DFCC` | 9,321,968 B (8.89 MiB) | `5.981` bits/B | 0 |
| `0x00A12ECC` | 4,017,880 B (3.83 MiB) | `7.159` bits/B | 8 |
| `0x000A0210` | 69,740 B (68.1 KiB) | `6.620` bits/B | 0 |
| `0x00081A2C` | 62,436 B (61.0 KiB) | `6.524` bits/B | 0 |
| `0x000614C4` | 60,480 B (59.1 KiB) | `6.409` bits/B | 1 |

- **Download Asset Map:** [`BZME-r0-bedc74df62755f70.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BZME-r0-bedc74df62755f70.asset-map.json.gz) (239,526 B (233.9 KiB))

```sh
gzip -dk BZME-r0-bedc74df62755f70.asset-map.json.gz && gbakit map verify rom.gba BZME-r0-bedc74df62755f70.asset-map.json
gbakit assets export rom.gba --asset-map BZME-r0-bedc74df62755f70.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`7,123` ASCII strings · `21` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `39` · Huffman `0x13`: `1` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `101` ROM pointer tables (`≥32` entries, `6` `≥200`) · `122` relative `u32` TOCs · `168` OAM metasprite hits

### Verified ROM Offsets & Notes (Flagship / Capcom / Nintendo · Action-Adventure)

- **Verified Text Encoding:** Plain ASCII with binary control codes (0x06 0x00=player name, 0x07 <c>=color, 0x0A=NL, 0x00=END)
- **Relative u32 String Table:** `0x9B1DEC`
- **Sample String Offset:** `0x9b2789`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x139c0c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x138a00`, `0x138a14`, `0x138fac`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x307128`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x307224`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1a7bd0`, `0x34d656`, `0x45f3c8`, `0x484b4e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

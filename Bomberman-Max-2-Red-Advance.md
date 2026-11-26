# Bomberman Max 2 - Red Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMYP-r0-3fff7d76166a9cc8.html)** · **[Save Format Map](Bomberman-Max-2-Red-Advance-Save-map)**

- **Full Release Title:** Bomberman Max 2 - Red Advance (Europe) (En,Fr,De)
- **Game Code / Family:** `AMYP` / `AMY`
- **Release Key:** `AMYP-r0-3fff7d76166a9cc8`
- **Engine / SDK Community:** `comm-079`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AMYP-r0-3fff7d76166a9cc8-boot.png) ![Loaded](screenshots/AMYP-r0-3fff7d76166a9cc8-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Bomberman Max 2 - Red Advance Save Map](Bomberman-Max-2-Red-Advance-Save-map)**.

- **Sample Save File:** [Download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/bomberman-max-2-red-advance/bomberman-max-2-red-advance.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/bomberman-max-2-red-advance/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `10` · **Caller Chains:** `4` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AMYE` (`AMYE-r0-268eda4c9bfed2cd`, header family `AMY`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 4,005,922 B (3.82 MiB) (47.75%) | 1,449 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 658,622 B (643.2 KiB) (7.85%) | 1 |
| **Unknown** | 3,724,064 B (3.55 MiB) (44.39%) | 1,193 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,643 |
| **Coverage %** | **55.61%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,504 / 2,643 (56.91%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (376 · 3,720,232 B (3.55 MiB)) · `gfx.gba-palette` (1,069 · 263,168 B (257.0 KiB)) · `rom.multiboot` (1 · 18,560 B (18.1 KiB)) · `compress.bios-huffman` (1 · 2,882 B (2.8 KiB)) · `audio.m4a-song-table` (1 · 888 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00355E7C` | 540,640 B (528.0 KiB) | `4.192` bits/B | 0 |
| `0x001900E8` | 198,128 B (193.5 KiB) | `6.996` bits/B | 0 |
| `0x001C4940` | 172,144 B (168.1 KiB) | `2.736` bits/B | 0 |
| `0x00322E7C` | 131,040 B (128.0 KiB) | `3.416` bits/B | 0 |
| `0x00030884` | 129,660 B (126.6 KiB) | `6.603` bits/B | 0 |

- **Download Asset Map:** [`AMYE-r0-268eda4c9bfed2cd.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AMYE-r0-268eda4c9bfed2cd.asset-map.json.gz) (142,583 B (139.2 KiB))

```sh
gzip -dk AMYE-r0-268eda4c9bfed2cd.asset-map.json.gz && gbakit map verify rom.gba AMYE-r0-268eda4c9bfed2cd.asset-map.json
gbakit assets export rom.gba --asset-map AMYE-r0-268eda4c9bfed2cd.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x25) (`1` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `42` ROM pointer tables (`≥32` entries, `2` `≥200`) · `25` relative `u32` TOCs · `391` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000c1c`, `0x000e70`, `0x000ecc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000f8c`, `0x000ff0`, `0x00105c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x078fb0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x06ba26`, `0x07c5a0`, `0x1b4d78`, `0x2a56b2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

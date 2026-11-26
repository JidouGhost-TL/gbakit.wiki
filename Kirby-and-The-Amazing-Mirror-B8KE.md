# Kirby & The Amazing Mirror

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B8KE-r0-cfb194cd0cb37378.html)** · **[Save Format Map](Kirby-and-The-Amazing-Mirror-B8KE-Save-map)**

- **Full Release Title:** Kirby & The Amazing Mirror (USA)
- **Game Code / Family:** `B8KE` / `B8K`
- **Release Key:** `B8KE-r0-cfb194cd0cb37378`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kirby & The Amazing Mirror Save Map](Kirby-and-The-Amazing-Mirror-B8KE-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kirby-and-the-amazing-mirror-b8ke/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `6` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,665,719 B (1.59 MiB) (9.93%) | 2,880 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 839,512 B (819.8 KiB) (5.00%) | 1 |
| **Unknown** | 14,271,985 B (13.61 MiB) (85.07%) | 2,625 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 5,506 |
| **Coverage %** | **14.93%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,197 / 5,506 (58.06%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (323 · 662,161 B (646.6 KiB)) · `rom.multiboot` (5 · 379,872 B (371.0 KiB)) · `gfx.gba-palette` (2,141 · 326,272 B (318.6 KiB)) · `compress.bios-rle` (409 · 292,262 B (285.4 KiB)) · `audio.m4a-song-table` (1 · 4,960 B (4.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x008FDD1E` | 2,474,418 B (2.36 MiB) | `6.602` bits/B | 0 |
| `0x00B5B230` | 2,173,652 B (2.07 MiB) | `6.682` bits/B | 8 |
| `0x00E8490C` | 714,652 B (697.9 KiB) | `1.843` bits/B | 8 |
| `0x00D94B9C` | 552,636 B (539.7 KiB) | `2.060` bits/B | 8 |
| `0x00696300` | 434,176 B (424.0 KiB) | `4.218` bits/B | 0 |

- **Download Asset Map:** [`B8KE-r0-cfb194cd0cb37378.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B8KE-r0-cfb194cd0cb37378.asset-map.json.gz) (312,613 B (305.3 KiB))

```sh
gzip -dk B8KE-r0-cfb194cd0cb37378.asset-map.json.gz && gbakit map verify rom.gba B8KE-r0-cfb194cd0cb37378.asset-map.json
gbakit assets export rom.gba --asset-map B8KE-r0-cfb194cd0cb37378.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`9` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `5` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `46` ROM pointer tables (`≥32` entries, `16` `≥200`) · `6` relative `u32` TOCs · `291` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Rumble (libgbp)**
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x158bc4`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01fa80`, `0x0302cc`, `0x03034c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x030988`, `0x031698`, `0x157830`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x125c78`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x125e70`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x15930e`, `0x16bb9a`, `0x23455a`, `0x25d96a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

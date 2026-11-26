# Incredibles, The

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BICE-r0-008e1d141cb76498.html)**

- **Full Release Title:** Incredibles, The (USA, Europe)
- **Game Code / Family:** `BICE` / `BIC`
- **Release Key:** `BICE-r0-008e1d141cb76498`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BICE-r0-008e1d141cb76498-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `3` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,930,198 B (1.84 MiB) (23.01%) | 2,221 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 130,012 B (127.0 KiB) (1.55%) | 1 |
| **Unknown** | 6,328,398 B (6.04 MiB) (75.44%) | 2,184 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,406 |
| **Coverage %** | **24.56%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,071 / 4,406 (47.00%) | — |

- **Top Identified Formats:** `audio.konami-sample` (179 · 1,611,734 B (1.54 MiB)) · `gfx.gba-palette` (2,041 · 318,272 B (310.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002634A4` | 766,876 B (748.9 KiB) | `7.962` bits/B | 0 |
| `0x005A99D4` | 704,432 B (687.9 KiB) | `5.572` bits/B | 0 |
| `0x004839FC` | 244,964 B (239.2 KiB) | `6.518` bits/B | 0 |
| `0x0035AE38` | 169,472 B (165.5 KiB) | `6.718` bits/B | 0 |
| `0x0023C6F0` | 159,124 B (155.4 KiB) | `7.617` bits/B | 1 |

- **Download Asset Map:** [`BICE-r0-008e1d141cb76498.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BICE-r0-008e1d141cb76498.asset-map.json.gz) (248,304 B (242.5 KiB))

```sh
gzip -dk BICE-r0-008e1d141cb76498.asset-map.json.gz && gbakit map verify rom.gba BICE-r0-008e1d141cb76498.asset-map.json
gbakit assets export rom.gba --asset-map BICE-r0-008e1d141cb76498.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,239` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `46` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `29` ROM pointer tables (`≥32` entries, `8` `≥200`) · `294` relative `u32` TOCs · `250` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Vowel-Free Alphabet Encoded (`vowelfree_alphabet_encoded`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXYZ123456789?!` @ `0x663b0`
- **Password UI Strings:** `password`, `passwort`
- **Verified Deep Dive (Helixe / THQ):** `studio_shared_vowelfree_base32`
- **Verified Format:** 5 bits/char
- **Verified ROM Offsets:** Alphabet @ `0x0663b0` (`BCDFGHJKLMNPQRSTVWXYZ123456789?!`)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x4b0680`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x51b900`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x26bcc2`, `0x295922`, `0x2b37cc`, `0x37db2c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

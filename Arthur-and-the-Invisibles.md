# Arthur and the Invisibles

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B2NE-r0-c17e876e6caf7300.html)** · **[Save Format Map](Arthur-and-the-Invisibles-Save-map)**

- **Full Release Title:** Arthur and the Invisibles (USA) (En,Fr,Es)
- **Game Code / Family:** `B2NE` / `B2N`
- **Release Key:** `B2NE-r0-c17e876e6caf7300`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/B2NE-r0-c17e876e6caf7300-boot.png) ![Loaded](screenshots/B2NE-r0-c17e876e6caf7300-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Arthur and the Invisibles Save Map](Arthur-and-the-Invisibles-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/arthur-and-the-invisibles/arthur-and-the-invisibles.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/arthur-and-the-invisibles/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `16` · **Caller Chains:** `4` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 538,686 B (526.1 KiB) (3.21%) | 300 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,419,668 B (2.31 MiB) (14.42%) | 1 |
| **Unknown** | 13,818,862 B (13.18 MiB) (82.37%) | 258 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 559 |
| **Coverage %** | **17.63%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 273 / 559 (48.84%) | — |

- **Top Identified Formats:** `audio.logik-sample` (34 · 475,607 B (464.5 KiB)) · `gfx.gba-palette` (264 · 62,208 B (60.8 KiB)) · `compress.bios-lz77` (1 · 679 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00B508D4` | 1,243,980 B (1.19 MiB) | `7.622` bits/B | 0 |
| `0x0029CA58` | 932,300 B (910.4 KiB) | `2.695` bits/B | 0 |
| `0x00172B60` | 862,728 B (842.5 KiB) | `6.542` bits/B | 0 |
| `0x00CF2848` | 712,640 B (695.9 KiB) | `5.606` bits/B | 0 |
| `0x00AC0A9C` | 589,336 B (575.5 KiB) | `7.382` bits/B | 0 |

- **Download Asset Map:** [`B2NE-r0-c17e876e6caf7300.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B2NE-r0-c17e876e6caf7300.asset-map.json.gz) (35,622 B (34.8 KiB))

```sh
gzip -dk B2NE-r0-c17e876e6caf7300.asset-map.json.gz && gbakit map verify rom.gba B2NE-r0-c17e876e6caf7300.asset-map.json
gbakit assets export rom.gba --asset-map B2NE-r0-c17e876e6caf7300.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,811` ASCII strings · `3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `25` · Huffman `0x13`: `9` · RLE `0x14/15`: `25`
- **Scene & Packaging Footprint:** `15` ROM pointer tables (`≥32` entries, `0` `≥200`) · `119` relative `u32` TOCs · `578` OAM metasprite hits · FourCC archives: `GBAMOD30`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `cheat code`, `password`, `secret code`, `codice segreto`, `contraseña`, `mot de passe`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x2999d4`, `0x299b10`, `0x299ed0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x29a17c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0c1656`, `0x100d62`, `0x102ae8`, `0x106b48`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

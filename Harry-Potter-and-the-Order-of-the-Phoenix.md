# Harry Potter and the Order of the Phoenix

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BJXE-r0-34391a3e3c7e2956.html)** · **[Save Format Map](Harry-Potter-and-the-Order-of-the-Phoenix-Save-map)**

- **Full Release Title:** Harry Potter and the Order of the Phoenix (USA, Europe) (En,Fr,De,Es,It,Nl,Da)
- **Game Code / Family:** `BJXE` / `BJX`
- **Release Key:** `BJXE-r0-34391a3e3c7e2956`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BJXE-r0-34391a3e3c7e2956-boot.png) ![Loaded](screenshots/BJXE-r0-34391a3e3c7e2956-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Harry Potter and the Order of the Phoenix Save Map](Harry-Potter-and-the-Order-of-the-Phoenix-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/harry-potter-and-the-order-of-the-phoenix/harry-potter-and-the-order-of-the-phoenix.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/harry-potter-and-the-order-of-the-phoenix/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `6` · **Caller Chains:** `3` · **Python-Verified Checksums:** `2`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,034,153 B (1009.9 KiB) (6.16%) | 1,715 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 379,260 B (370.4 KiB) (2.26%) | 1 |
| **Unknown** | 15,363,803 B (14.65 MiB) (91.58%) | 1,681 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 3,397 |
| **Coverage %** | **8.42%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,729 / 3,397 (50.90%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (94 · 555,841 B (542.8 KiB)) · `gfx.gba-palette` (1,619 · 437,728 B (427.5 KiB)) · `compress.bios-huffman` (1 · 40,392 B (39.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00B938C0` | 3,678,422 B (3.51 MiB) | `7.147` bits/B | 0 |
| `0x000F3B74` | 2,610,032 B (2.49 MiB) | `6.024` bits/B | 0 |
| `0x0054E860` | 1,718,720 B (1.64 MiB) | `7.892` bits/B | 0 |
| `0x0079E4CC` | 486,708 B (475.3 KiB) | `7.871` bits/B | 0 |
| `0x004610A8` | 427,984 B (418.0 KiB) | `7.905` bits/B | 0 |

- **Download Asset Map:** [`BJXE-r0-34391a3e3c7e2956.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BJXE-r0-34391a3e3c7e2956.asset-map.json.gz) (195,831 B (191.2 KiB))

```sh
gzip -dk BJXE-r0-34391a3e3c7e2956.asset-map.json.gz && gbakit map verify rom.gba BJXE-r0-34391a3e3c7e2956.asset-map.json
gbakit assets export rom.gba --asset-map BJXE-r0-34391a3e3c7e2956.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`9,018` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `1` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `92` ROM pointer tables (`≥32` entries, `27` `≥200`) · `150` relative `u32` TOCs · `220` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Static Password Lookup Table (`static_password_table`)
- **Static Password Table(s):** `0xec21fc`
- **Password UI Strings:** `password`, `mot de passe`, `passwort`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05f524`, `0x354900`, `0x358634`, `0x3586e8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

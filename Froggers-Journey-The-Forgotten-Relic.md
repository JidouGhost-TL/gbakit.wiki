# Frogger's Journey - The Forgotten Relic

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BFJE-r0-3ab7f261854c3506.html)** · **[Save Format Map](Froggers-Journey-The-Forgotten-Relic-Save-map)**

- **Full Release Title:** Frogger's Journey - The Forgotten Relic (USA)
- **Game Code / Family:** `BFJE` / `BFJ`
- **Release Key:** `BFJE-r0-3ab7f261854c3506`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BFJE-r0-3ab7f261854c3506-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Frogger's Journey - The Forgotten Relic Save Map](Froggers-Journey-The-Forgotten-Relic-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/froggers-journey-the-forgotten-relic/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,886,760 B (1.80 MiB) (22.49%) | 1,854 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 178,288 B (174.1 KiB) (2.13%) | 1 |
| **Unknown** | 6,323,560 B (6.03 MiB) (75.38%) | 1,783 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,638 |
| **Coverage %** | **24.62%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,677 / 3,638 (46.10%) | — |

- **Top Identified Formats:** `audio.konami-sample` (198 · 1,355,048 B (1.29 MiB)) · `gfx.gba-palette` (1,655 · 531,520 B (519.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0065838C` | 1,557,508 B (1.49 MiB) | `5.549` bits/B | 0 |
| `0x002C3A94` | 118,192 B (115.4 KiB) | `3.337` bits/B | 0 |
| `0x0032BB48` | 82,960 B (81.0 KiB) | `6.690` bits/B | 0 |
| `0x0030CE48` | 64,840 B (63.3 KiB) | `6.917` bits/B | 0 |
| `0x00226430` | 62,060 B (60.6 KiB) | `5.255` bits/B | 0 |

- **Download Asset Map:** [`BFJE-r0-3ab7f261854c3506.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BFJE-r0-3ab7f261854c3506.asset-map.json.gz) (211,681 B (206.7 KiB))

```sh
gzip -dk BFJE-r0-3ab7f261854c3506.asset-map.json.gz && gbakit map verify rom.gba BFJE-r0-3ab7f261854c3506.asset-map.json
gbakit assets export rom.gba --asset-map BFJE-r0-3ab7f261854c3506.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`2,774` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `3` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `74` ROM pointer tables (`≥32` entries, `17` `≥200`) · `17` relative `u32` TOCs · `870` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x250ec8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x2602a4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1d4568`, `0x1db404`, `0x1dbdc4`, `0x1f73ce`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

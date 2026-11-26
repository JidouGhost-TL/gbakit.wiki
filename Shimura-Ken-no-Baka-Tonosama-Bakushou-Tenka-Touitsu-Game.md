# Shimura Ken no Baka Tonosama - Bakushou Tenka Touitsu Game

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A64J-r0-fa0f36f5b4418aff.html)** · **[Save Format Map](Shimura-Ken-no-Baka-Tonosama-Bakushou-Tenka-Touitsu-Game-Save-map)**

- **Full Release Title:** Shimura Ken no Baka Tonosama - Bakushou Tenka Touitsu Game (Japan)
- **Game Code / Family:** `A64J` / `A64`
- **Release Key:** `A64J-r0-fa0f36f5b4418aff`
- **Engine / SDK Community:** `comm-034`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Live VRAM Tiles](screenshots/A64J-r0-fa0f36f5b4418aff-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Shimura Ken no Baka Tonosama - Bakushou Tenka Touitsu Game Save Map](Shimura-Ken-no-Baka-Tonosama-Bakushou-Tenka-Touitsu-Game-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/shimura-ken-no-baka-tonosama-bakushou-tenka-touitsu-game/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`, `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `1240` non-zero tiles · `32` active palettes · VRAM ROM matches: `5/159` · PRAM ROM matches: `4/4`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `A64J` (`A64J-r1-a7f2f2af808a00cb`, header family `A64`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 44,920 B (43.9 KiB) (1.07%) | 359 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 81 B (0.00%) | 1 |
| **Unknown** | 4,149,303 B (3.96 MiB) (98.93%) | 344 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 704 |
| **Coverage %** | **1.07%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 391 / 704 (55.54%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (357 · 44,064 B (43.0 KiB)) · `audio.m4a-song-table` (1 · 664 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0036DA70` | 599,359 B (585.3 KiB) | `1.390` bits/B | 0 |
| `0x00080A28` | 329,448 B (321.7 KiB) | `6.607` bits/B | 0 |
| `0x00035B98` | 305,520 B (298.4 KiB) | `6.546` bits/B | 7 |
| `0x0026FFB4` | 125,924 B (123.0 KiB) | `4.601` bits/B | 0 |
| `0x0029D718` | 121,408 B (118.6 KiB) | `4.703` bits/B | 0 |

- **Download Asset Map:** [`A64J-r1-a7f2f2af808a00cb.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A64J-r1-a7f2f2af808a00cb.asset-map.json.gz) (47,314 B (46.2 KiB))

```sh
gzip -dk A64J-r1-a7f2f2af808a00cb.asset-map.json.gz && gbakit map verify rom.gba A64J-r1-a7f2f2af808a00cb.asset-map.json
gbakit assets export rom.gba --asset-map A64J-r1-a7f2f2af808a00cb.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`9` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `1` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `0` `≥200`) · `2` relative `u32` TOCs · `313` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002698`, `0x0026d0`, `0x0027f0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00268c`, `0x003af8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Cabbage Patch Kids - The Patch Puppy Rescue

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BCGP-r0-385ddadbdbc96673.html)** · **[Save Format Map](Cabbage-Patch-Kids-The-Patch-Puppy-Rescue-Save-map)**

- **Full Release Title:** Cabbage Patch Kids - The Patch Puppy Rescue (Europe)
- **Game Code / Family:** `BCGP` / `BCG`
- **Release Key:** `BCGP-r0-385ddadbdbc96673`
- **Engine / SDK Community:** `comm-015`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BCGP-r0-385ddadbdbc96673-boot.png) ![Loaded](screenshots/BCGP-r0-385ddadbdbc96673-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Cabbage Patch Kids - The Patch Puppy Rescue Save Map](Cabbage-Patch-Kids-The-Patch-Puppy-Rescue-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/cabbage-patch-kids-the-patch-puppy-rescue/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BCGE` (`BCGE-r0-0505ec240e2ee907`, header family `BCG`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 872,453 B (852.0 KiB) (20.80%) | 595 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 31,412 B (30.7 KiB) (0.75%) | 1 |
| **Unknown** | 3,290,439 B (3.14 MiB) (78.45%) | 399 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 995 |
| **Coverage %** | **21.55%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 661 / 995 (66.43%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (90 · 632,365 B (617.5 KiB)) · `audio.gax-sample` (29 · 163,736 B (159.9 KiB)) · `gfx.gba-palette` (475 · 76,160 B (74.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001A1818` | 177,204 B (173.1 KiB) | `6.876` bits/B | 0 |
| `0x000C0C2C` | 168,604 B (164.7 KiB) | `6.548` bits/B | 0 |
| `0x0012E998` | 138,876 B (135.6 KiB) | `6.635` bits/B | 1 |
| `0x000A428C` | 117,120 B (114.4 KiB) | `6.867` bits/B | 0 |
| `0x00020D24` | 90,048 B (87.9 KiB) | `6.204` bits/B | 0 |

- **Download Asset Map:** [`BCGE-r0-0505ec240e2ee907.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BCGE-r0-0505ec240e2ee907.asset-map.json.gz) (58,251 B (56.9 KiB))

```sh
gzip -dk BCGE-r0-0505ec240e2ee907.asset-map.json.gz && gbakit map verify rom.gba BCGE-r0-0505ec240e2ee907.asset-map.json
gbakit assets export rom.gba --asset-map BCGE-r0-0505ec240e2ee907.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`63` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `19` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `345` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x24f12a`, `0x3aeda2`, `0x3d09fa`, `0x3d549a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

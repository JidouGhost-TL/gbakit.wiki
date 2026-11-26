# Super Bubble Pop

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AVZP-r0-112e947f0f677167.html)** · **[Save Format Map](Super-Bubble-Pop-Save-map)**

- **Full Release Title:** Super Bubble Pop (Europe) (En,Fr,De,Es,It,Nl,Pt,Sv)
- **Game Code / Family:** `AVZP` / `AVZ`
- **Release Key:** `AVZP-r0-112e947f0f677167`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AVZP-r0-112e947f0f677167-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Super Bubble Pop Save Map](Super-Bubble-Pop-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/super-bubble-pop/super-bubble-pop.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/super-bubble-pop/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `8` · **Caller Chains:** `3` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AVZE` (`AVZE-r0-2e2a755ec1567b4d`, header family `AVZ`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,509,811 B (1.44 MiB) (36.00%) | 740 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 269,964 B (263.6 KiB) (6.44%) | 1 |
| **Unknown** | 2,414,529 B (2.30 MiB) (57.57%) | 693 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,434 |
| **Coverage %** | **42.43%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 841 / 1,434 (58.65%) | — |

- **Top Identified Formats:** `audio.engine-sw-sample` (96 · 1,345,043 B (1.28 MiB)) · `gfx.gba-palette` (643 · 164,576 B (160.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001E1834` | 330,700 B (322.9 KiB) | `6.567` bits/B | 0 |
| `0x000000C0` | 87,328 B (85.3 KiB) | `6.206` bits/B | 0 |
| `0x00232420` | 80,728 B (78.8 KiB) | `6.720` bits/B | 0 |
| `0x0039E568` | 73,668 B (71.9 KiB) | `5.361` bits/B | 0 |
| `0x00071CB0` | 54,052 B (52.8 KiB) | `3.344` bits/B | 0 |

- **Download Asset Map:** [`AVZE-r0-2e2a755ec1567b4d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AVZE-r0-2e2a755ec1567b4d.asset-map.json.gz) (88,901 B (86.8 KiB))

```sh
gzip -dk AVZE-r0-2e2a755ec1567b4d.asset-map.json.gz && gbakit map verify rom.gba AVZE-r0-2e2a755ec1567b4d.asset-map.json
gbakit assets export rom.gba --asset-map AVZE-r0-2e2a755ec1567b4d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`231` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `4` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `10` ROM pointer tables (`≥32` entries, `1` `≥200`) · `70` relative `u32` TOCs · `108` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x143b46`, `0x1e310a`, `0x20449c`, `0x23c2d2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

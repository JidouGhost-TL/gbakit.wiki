# Winter Sports

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BWYP-r0-690214e05e7e5b77.html)** · **[Save Format Map](Winter-Sports-Save-map)**

- **Full Release Title:** Winter Sports (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BWYP` / `BWY`
- **Release Key:** `BWYP-r0-690214e05e7e5b77`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BWYP-r0-690214e05e7e5b77-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Winter Sports Save Map](Winter-Sports-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/winter-sports/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 48,384 B (47.2 KiB) (1.15%) | 262 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 99,628 B (97.3 KiB) (2.38%) | 1 |
| **Unknown** | 4,046,292 B (3.86 MiB) (96.47%) | 242 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 505 |
| **Coverage %** | **3.53%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 295 / 505 (58.42%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (261 · 48,192 B (47.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0029C9F0` | 581,352 B (567.7 KiB) | `6.694` bits/B | 0 |
| `0x0033B548` | 420,128 B (410.3 KiB) | `6.929` bits/B | 0 |
| `0x00167F90` | 311,520 B (304.2 KiB) | `5.542` bits/B | 2 |
| `0x003A77F8` | 262,876 B (256.7 KiB) | `2.643` bits/B | 0 |
| `0x001CCAF0` | 211,224 B (206.3 KiB) | `6.895` bits/B | 0 |

- **Download Asset Map:** [`BWYP-r0-690214e05e7e5b77.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BWYP-r0-690214e05e7e5b77.asset-map.json.gz) (31,313 B (30.6 KiB))

```sh
gzip -dk BWYP-r0-690214e05e7e5b77.asset-map.json.gz && gbakit map verify rom.gba BWYP-r0-690214e05e7e5b77.asset-map.json
gbakit assets export rom.gba --asset-map BWYP-r0-690214e05e7e5b77.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`6` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `3` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `20` ROM pointer tables (`≥32` entries, `1` `≥200`) · `12` relative `u32` TOCs · `260` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0b0dd4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

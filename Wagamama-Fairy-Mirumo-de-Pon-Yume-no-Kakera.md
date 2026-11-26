# Wagamama Fairy Mirumo de Pon! - Yume no Kakera

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BWFJ-r0-d28a15e12b4a6676.html)**

- **Full Release Title:** Wagamama Fairy Mirumo de Pon! - Yume no Kakera (Japan)
- **Game Code / Family:** `BWFJ` / `BWF`
- **Release Key:** `BWFJ-r0-d28a15e12b4a6676`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BWFJ-r0-d28a15e12b4a6676-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0804d498)
- **Button Sequence:** `UP, DOWN, LEFT, RIGHT, A, B, L, R, START, SELECT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03002844` · **ROM Table Address:** `0x0804d498`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BWFJ
```

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 120,398 B (117.6 KiB) (1.44%) | 341 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 205,420 B (200.6 KiB) (2.45%) | 1 |
| **Unknown** | 8,062,790 B (7.69 MiB) (96.12%) | 300 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 642 |
| **Coverage %** | **3.88%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 367 / 642 (57.17%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (25 · 73,302 B (71.6 KiB)) · `gfx.gba-palette` (312 · 45,984 B (44.9 KiB)) · `audio.m4a-song-table` (1 · 776 B) · `gba.rom-header` (1 · 192 B) · `studio.is-asc03` (2 · 144 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x003E0020` | 824,564 B (805.2 KiB) | `4.780` bits/B | 0 |
| `0x00610458` | 476,716 B (465.5 KiB) | `7.308` bits/B | 8 |
| `0x002E3A24` | 378,404 B (369.5 KiB) | `5.337` bits/B | 0 |
| `0x0072C664` | 331,776 B (324.0 KiB) | `1.511` bits/B | 1 |
| `0x0019EA08` | 272,064 B (265.7 KiB) | `4.226` bits/B | 0 |

- **Download Asset Map:** [`BWFJ-r0-d28a15e12b4a6676.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BWFJ-r0-d28a15e12b4a6676.asset-map.json.gz) (43,185 B (42.2 KiB))

```sh
gzip -dk BWFJ-r0-d28a15e12b4a6676.asset-map.json.gz && gbakit map verify rom.gba BWFJ-r0-d28a15e12b4a6676.asset-map.json
gbakit assets export rom.gba --asset-map BWFJ-r0-d28a15e12b4a6676.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`44` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `1` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `22` ROM pointer tables (`≥32` entries, `2` `≥200`) · `97` relative `u32` TOCs · `572` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x7b0740`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

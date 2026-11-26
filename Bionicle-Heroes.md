# Bionicle Heroes

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BIHP-r0-a199b7d391f34608.html)** · **[Save Format Map](Bionicle-Heroes-Save-map)**

- **Full Release Title:** Bionicle Heroes (Europe) (En,Fr,De,Es,It,Da)
- **Game Code / Family:** `BIHP` / `BIH`
- **Release Key:** `BIHP-r0-a199b7d391f34608`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BIHP-r0-a199b7d391f34608-boot.png) ![Loaded](screenshots/BIHP-r0-a199b7d391f34608-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Bionicle Heroes Save Map](Bionicle-Heroes-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/bionicle-heroes/bionicle-heroes.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/bionicle-heroes/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `20` · **Caller Chains:** `5` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BIHE` (`BIHE-r0-8bd413f0ef3b49d2`, header family `BIH`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,670,226 B (2.55 MiB) (15.92%) | 3,318 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 322,423 B (314.9 KiB) (1.92%) | 1 |
| **Unknown** | 13,784,567 B (13.15 MiB) (82.16%) | 3,232 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 6,551 |
| **Coverage %** | **17.84%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,482 / 6,551 (53.15%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (199 · 2,407,334 B (2.30 MiB)) · `gfx.gba-palette` (2,852 · 215,584 B (210.5 KiB)) · `compress.bios-huffman` (1 · 35,630 B (34.8 KiB)) · `compress.bios-lz77` (223 · 9,972 B (9.7 KiB)) · `compress.bios-rle` (42 · 1,514 B (1.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00746F40` | 310,156 B (302.9 KiB) | `7.893` bits/B | 0 |
| `0x0081606C` | 308,404 B (301.2 KiB) | `7.940` bits/B | 0 |
| `0x004B838C` | 259,988 B (253.9 KiB) | `7.884` bits/B | 0 |
| `0x00607DC4` | 217,148 B (212.1 KiB) | `7.930` bits/B | 1 |
| `0x00A385D4` | 211,836 B (206.9 KiB) | `7.960` bits/B | 1 |

- **Download Asset Map:** [`BIHE-r0-8bd413f0ef3b49d2.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BIHE-r0-8bd413f0ef3b49d2.asset-map.json.gz) (356,869 B (348.5 KiB))

```sh
gzip -dk BIHE-r0-8bd413f0ef3b49d2.asset-map.json.gz && gbakit map verify rom.gba BIHE-r0-8bd413f0ef3b49d2.asset-map.json
gbakit assets export rom.gba --asset-map BIHE-r0-8bd413f0ef3b49d2.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`290` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `13` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `6` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `11` ROM pointer tables (`≥32` entries, `2` `≥200`) · `74` relative `u32` TOCs · `166` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x097cb2`, `0x0b7f94`, `0x110310`, `0x1397e6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

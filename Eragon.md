# Eragon

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BENP-r0-bc9657122bd0e6b6.html)** · **[Save Format Map](Eragon-Save-map)**

- **Full Release Title:** Eragon (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BENP` / `BEN`
- **Release Key:** `BENP-r0-bc9657122bd0e6b6`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BENP-r0-bc9657122bd0e6b6-boot.png) ![Loaded](screenshots/BENP-r0-bc9657122bd0e6b6-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Eragon Save Map](Eragon-Save-map)**.

- **Sample Save File:** [Download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/eragon/eragon.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/eragon/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `13` · **Caller Chains:** `3` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BENE` (`BENE-r0-b7239ad1afe8a059`, header family `BEN`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,591,653 B (2.47 MiB) (15.45%) | 2,393 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 853,219 B (833.2 KiB) (5.09%) | 1 |
| **Unknown** | 13,332,344 B (12.71 MiB) (79.47%) | 2,252 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 4,646 |
| **Coverage %** | **20.53%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,502 / 4,646 (53.85%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (135 · 2,408,792 B (2.30 MiB)) · `gfx.gba-palette` (2,174 · 163,648 B (159.8 KiB)) · `compress.bios-huffman` (1 · 15,854 B (15.5 KiB)) · `compress.bios-lz77` (72 · 2,663 B (2.6 KiB)) · `compress.bios-rle` (10 · 504 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00C0B2A8` | 377,880 B (369.0 KiB) | `7.871` bits/B | 0 |
| `0x009CF030` | 370,408 B (361.7 KiB) | `7.952` bits/B | 0 |
| `0x00B53374` | 370,364 B (361.7 KiB) | `7.940` bits/B | 0 |
| `0x00AFAAB0` | 360,524 B (352.1 KiB) | `7.882` bits/B | 0 |
| `0x008A82AC` | 348,116 B (340.0 KiB) | `7.901` bits/B | 0 |

- **Download Asset Map:** [`BENE-r0-b7239ad1afe8a059.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BENE-r0-b7239ad1afe8a059.asset-map.json.gz) (280,703 B (274.1 KiB))

```sh
gzip -dk BENE-r0-b7239ad1afe8a059.asset-map.json.gz && gbakit map verify rom.gba BENE-r0-b7239ad1afe8a059.asset-map.json
gbakit assets export rom.gba --asset-map BENE-r0-b7239ad1afe8a059.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`745` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `22` · Huffman `0x13`: `3` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `44` ROM pointer tables (`≥32` entries, `2` `≥200`) · `93` relative `u32` TOCs · `201` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0c5e56`, `0x0e6f46`, `0x163b56`, `0x16455e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

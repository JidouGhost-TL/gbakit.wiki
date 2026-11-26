# Jurassic Park III - Dino Attack

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AJQP-r0-25c31819213f690b.html)** · **[Save Format Map](Jurassic-Park-III-Dino-Attack-Save-map)**

- **Full Release Title:** Jurassic Park III - Dino Attack (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `AJQP` / `AJQ`
- **Release Key:** `AJQP-r0-25c31819213f690b`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AJQP-r0-25c31819213f690b-boot.png) ![Loaded](screenshots/AJQP-r0-25c31819213f690b-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Jurassic Park III - Dino Attack Save Map](Jurassic-Park-III-Dino-Attack-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/jurassic-park-iii-dino-attack/jurassic-park-iii-dino-attack.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/jurassic-park-iii-dino-attack/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `16` · **Caller Chains:** `3` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AJQE` (`AJQE-r0-5fff6d260e429b1a`, header family `AJQ`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,759,816 B (2.63 MiB) (32.90%) | 3,140 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 44,076 B (43.0 KiB) (0.53%) | 1 |
| **Unknown** | 5,584,716 B (5.33 MiB) (66.58%) | 2,886 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 6,027 |
| **Coverage %** | **33.42%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,175 / 6,027 (52.68%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (891 · 2,519,670 B (2.40 MiB)) · `gfx.gba-palette` (2,243 · 236,416 B (230.9 KiB)) · `compress.bios-rle` (4 · 1,810 B (1.8 KiB)) · `audio.m4a-song-table` (1 · 1,728 B (1.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00552A64` | 2,763,120 B (2.64 MiB) | `3.934` bits/B | 0 |
| `0x000E204C` | 319,412 B (311.9 KiB) | `6.957` bits/B | 0 |
| `0x001D4450` | 191,408 B (186.9 KiB) | `6.709` bits/B | 0 |
| `0x0019CC9C` | 159,948 B (156.2 KiB) | `7.100` bits/B | 0 |
| `0x000A58DC` | 109,616 B (107.0 KiB) | `7.352` bits/B | 8 |

- **Download Asset Map:** [`AJQE-r0-5fff6d260e429b1a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AJQE-r0-5fff6d260e429b1a.asset-map.json.gz) (303,225 B (296.1 KiB))

```sh
gzip -dk AJQE-r0-5fff6d260e429b1a.asset-map.json.gz && gbakit map verify rom.gba AJQE-r0-5fff6d260e429b1a.asset-map.json
gbakit assets export rom.gba --asset-map AJQE-r0-5fff6d260e429b1a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`4` ASCII strings · `21` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `25` · Huffman `0x13`: `5` · RLE `0x14/15`: `25`
- **Scene & Packaging Footprint:** `24` ROM pointer tables (`≥32` entries, `6` `≥200`) · `1` relative `u32` TOCs · `314` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0babcc`, `0x0f6ae4`, `0x10ce16`, `0x16c328`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

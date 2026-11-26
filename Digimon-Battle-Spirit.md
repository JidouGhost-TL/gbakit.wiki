# Digimon - Battle Spirit

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A8SP-r0-2bd62ed8e9a35a42.html)** · **[Save Format Map](Digimon-Battle-Spirit-Save-map)**

- **Full Release Title:** Digimon - Battle Spirit (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `A8SP` / `A8S`
- **Release Key:** `A8SP-r0-2bd62ed8e9a35a42`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A8SP-r0-2bd62ed8e9a35a42-boot.png) ![Loaded](screenshots/A8SP-r0-2bd62ed8e9a35a42-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Digimon - Battle Spirit Save Map](Digimon-Battle-Spirit-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/digimon-battle-spirit/digimon-battle-spirit.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/digimon-battle-spirit/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `21` · **Caller Chains:** `3` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `A8SE` (`A8SE-r0-996de33330ac729d`, header family `A8S`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 83,517 B (81.6 KiB) (1.99%) | 494 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 493,496 B (481.9 KiB) (11.77%) | 1 |
| **Unknown** | 3,617,291 B (3.45 MiB) (86.24%) | 457 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 952 |
| **Coverage %** | **13.76%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 536 / 952 (56.30%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (491 · 70,432 B (68.8 KiB)) · `compress.bios-rle` (1 · 12,165 B (11.9 KiB)) · `audio.m4a-song-table` (1 · 728 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00106248` | 152,496 B (148.9 KiB) | `4.012` bits/B | 0 |
| `0x0022AED4` | 150,160 B (146.6 KiB) | `3.755` bits/B | 0 |
| `0x002F9430` | 140,292 B (137.0 KiB) | `4.661` bits/B | 0 |
| `0x000D7A50` | 138,528 B (135.3 KiB) | `4.379` bits/B | 1 |
| `0x0020248C` | 136,920 B (133.7 KiB) | `4.318` bits/B | 0 |

- **Download Asset Map:** [`A8SE-r0-996de33330ac729d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A8SE-r0-996de33330ac729d.asset-map.json.gz) (57,108 B (55.8 KiB))

```sh
gzip -dk A8SE-r0-996de33330ac729d.asset-map.json.gz && gbakit map verify rom.gba A8SE-r0-996de33330ac729d.asset-map.json
gbakit assets export rom.gba --asset-map A8SE-r0-996de33330ac729d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `1` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `157` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

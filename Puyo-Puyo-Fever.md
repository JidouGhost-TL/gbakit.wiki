# Puyo Puyo Fever

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BPFJ-r0-a2cc87ed1142be8a.html)** · **[Save Format Map](Puyo-Puyo-Fever-Save-map)**

- **Full Release Title:** Puyo Puyo Fever (Japan) (En,Ja,Fr,De,Es,It)
- **Game Code / Family:** `BPFJ` / `BPF`
- **Release Key:** `BPFJ-r0-a2cc87ed1142be8a`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BPFJ-r0-a2cc87ed1142be8a-boot.png) ![Loaded](screenshots/BPFJ-r0-a2cc87ed1142be8a-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Puyo Puyo Fever Save Map](Puyo-Puyo-Fever-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/puyo-puyo-fever/puyo-puyo-fever.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/puyo-puyo-fever/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `7` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BPFP` (`BPFP-r0-55b59083c9d4e858`, header family `BPF`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,220,437 B (1.16 MiB) (14.55%) | 1,048 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 169,724 B (165.7 KiB) (2.02%) | 1 |
| **Unknown** | 6,998,447 B (6.67 MiB) (83.43%) | 810 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,859 |
| **Coverage %** | **16.57%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,097 / 1,859 (59.01%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (466 · 852,017 B (832.0 KiB)) · `rom.multiboot` (10 · 244,172 B (238.4 KiB)) · `compress.bios-rle` (57 · 65,432 B (63.9 KiB)) · `gfx.gba-palette` (513 · 47,136 B (46.0 KiB)) · `audio.m4a-song-table` (1 · 11,488 B (11.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00425E98` | 1,505,816 B (1.44 MiB) | `6.910` bits/B | 0 |
| `0x0021D410` | 1,131,768 B (1.08 MiB) | `6.554` bits/B | 0 |
| `0x00331928` | 1,000,784 B (977.3 KiB) | `6.674` bits/B | 0 |
| `0x00111A40` | 588,460 B (574.7 KiB) | `6.327` bits/B | 0 |
| `0x001A150C` | 422,036 B (412.1 KiB) | `6.607` bits/B | 0 |

- **Download Asset Map:** [`BPFP-r0-55b59083c9d4e858.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BPFP-r0-55b59083c9d4e858.asset-map.json.gz) (106,673 B (104.2 KiB))

```sh
gzip -dk BPFP-r0-55b59083c9d4e858.asset-map.json.gz && gbakit map verify rom.gba BPFP-r0-55b59083c9d4e858.asset-map.json
gbakit assets export rom.gba --asset-map BPFP-r0-55b59083c9d4e858.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`13` ASCII strings · `15` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `35` · Huffman `0x13`: `19` · RLE `0x14/15`: `33`
- **Scene & Packaging Footprint:** `24` ROM pointer tables (`≥32` entries, `1` `≥200`) · `4` relative `u32` TOCs · `130` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x001fec`, `0x002048`, `0x002414` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x002108`, `0x00216c`, `0x0021d8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0675be`, `0x15276c`, `0x15eb0e`, `0x161952`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

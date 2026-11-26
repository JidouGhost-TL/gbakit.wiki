# Urbz, The - Sims in the City

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BOCE-r0-60ee5a1720b5a61f.html)** · **[Save Format Map](Urbz-The-Sims-in-the-City-Save-map)**

- **Full Release Title:** Urbz, The - Sims in the City (USA, Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `BOCE` / `BOC`
- **Release Key:** `BOCE-r0-60ee5a1720b5a61f`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/BOCE-r0-60ee5a1720b5a61f-boot.png) ![Loaded](screenshots/BOCE-r0-60ee5a1720b5a61f-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Urbz, The - Sims in the City Save Map](Urbz-The-Sims-in-the-City-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/urbz-the-sims-in-the-city/urbz-the-sims-in-the-city.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/urbz-the-sims-in-the-city/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `25` · **Caller Chains:** `7` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `824` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH512_V131`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,638,230 B (3.47 MiB) (10.84%) | 3,531 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 32,195 B (31.4 KiB) (0.10%) | 1 |
| **Unknown** | 29,884,007 B (28.50 MiB) (89.06%) | 3,419 |
| **Total ROM Size** | 33,554,432 B (32.00 MiB) | 6,951 |
| **Coverage %** | **10.94%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 4,033 / 6,951 (58.02%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (510 · 3,392,523 B (3.24 MiB)) · `gfx.gba-palette` (2,996 · 140,992 B (137.7 KiB)) · `compress.bios-lz77` (23 · 59,207 B (57.8 KiB)) · `compress.bios-huffman` (1 · 45,316 B (44.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0144EC09` | 12,228,148 B (11.66 MiB) | `7.039` bits/B | 1 |
| `0x00923C1C` | 8,272,914 B (7.89 MiB) | `7.442` bits/B | 0 |
| `0x0073B0F4` | 112,764 B (110.1 KiB) | `7.789` bits/B | 0 |
| `0x001EB900` | 84,480 B (82.5 KiB) | `7.841` bits/B | 0 |
| `0x006E10F4` | 76,884 B (75.1 KiB) | `7.610` bits/B | 0 |

- **Download Asset Map:** [`BOCE-r0-60ee5a1720b5a61f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BOCE-r0-60ee5a1720b5a61f.asset-map.json.gz) (383,728 B (374.7 KiB))

```sh
gzip -dk BOCE-r0-60ee5a1720b5a61f.asset-map.json.gz && gbakit map verify rom.gba BOCE-r0-60ee5a1720b5a61f.asset-map.json
gbakit assets export rom.gba --asset-map BOCE-r0-60ee5a1720b5a61f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`14` ASCII strings · `3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `13` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `6` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `61` ROM pointer tables (`≥32` entries, `3` `≥200`) · `696` relative `u32` TOCs · `216` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x05599c`, `0x055a58`, `0x055dc4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x055f30`, `0x056014`, `0x056090`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x15b2d4`, `0x1a4f60`, `0x20237a`, `0x2290ec`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

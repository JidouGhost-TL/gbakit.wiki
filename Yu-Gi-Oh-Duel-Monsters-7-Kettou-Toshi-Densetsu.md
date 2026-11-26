# Yu-Gi-Oh! Duel Monsters 7 - Kettou Toshi Densetsu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AY7J-r0-a60ea170e5daaee6.html)** · **[Save Format Map](Yu-Gi-Oh-Duel-Monsters-7-Kettou-Toshi-Densetsu-Save-map)**

- **Full Release Title:** Yu-Gi-Oh! Duel Monsters 7 - Kettou Toshi Densetsu (Japan)
- **Game Code / Family:** `AY7J` / `AY7`
- **Release Key:** `AY7J-r0-a60ea170e5daaee6`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AY7J-r0-a60ea170e5daaee6-boot.png) ![Loaded](screenshots/AY7J-r0-a60ea170e5daaee6-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Yu-Gi-Oh! Duel Monsters 7 - Kettou Toshi Densetsu Save Map](Yu-Gi-Oh-Duel-Monsters-7-Kettou-Toshi-Densetsu-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/yu-gi-oh-duel-monsters-7-kettou-toshi-densetsu/yu-gi-oh-duel-monsters-7-kettou-toshi-densetsu.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/yu-gi-oh-duel-monsters-7-kettou-toshi-densetsu/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `16` · **Caller Chains:** `4` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AY7E` (`AY7E-r0-093f986a92d73c48`, header family `AY7`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 6,484,361 B (6.18 MiB) (38.65%) | 2,755 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 256 B (0.00%) | 1 |
| **Unknown** | 10,292,599 B (9.82 MiB) (61.35%) | 1,522 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 4,278 |
| **Coverage %** | **38.65%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,813 / 4,278 (65.76%) | — |

- **Top Identified Formats:** `compress.bios-huffman` (948 · 4,248,548 B (4.05 MiB)) · `compress.bios-lz77` (78 · 1,931,837 B (1.84 MiB)) · `gfx.gba-palette` (1,727 · 301,984 B (294.9 KiB)) · `audio.m4a-song-table` (1 · 1,800 B (1.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x009F49C8` | 6,337,848 B (6.04 MiB) | `6.271` bits/B | 8 |
| `0x009464D4` | 712,172 B (695.5 KiB) | `5.819` bits/B | 1 |
| `0x00525DA0` | 528,024 B (515.6 KiB) | `1.050` bits/B | 0 |
| `0x004B4D74` | 382,868 B (373.9 KiB) | `1.448` bits/B | 0 |
| `0x0018D920` | 282,096 B (275.5 KiB) | `1.690` bits/B | 0 |

- **Download Asset Map:** [`AY7E-r0-093f986a92d73c48.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AY7E-r0-093f986a92d73c48.asset-map.json.gz) (238,101 B (232.5 KiB))

```sh
gzip -dk AY7E-r0-093f986a92d73c48.asset-map.json.gz && gbakit map verify rom.gba AY7E-r0-093f986a92d73c48.asset-map.json
gbakit assets export rom.gba --asset-map AY7E-r0-093f986a92d73c48.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`25,503` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `8` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `62` ROM pointer tables (`≥32` entries, `12` `≥200`) · `14` relative `u32` TOCs · `348` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01d230`, `0x01d27c`, `0x01d294` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x01d228`, `0x01d244`, `0x01da1c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x066f02`, `0x076052`, `0x0a5628`, `0x0c37f4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

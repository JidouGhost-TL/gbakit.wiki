# Sims 2, The - Pets

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B4OX-r0-ff7ba5c9a372373c.html)** · **[Save Format Map](Sims-2-The-Pets-Save-map)**

- **Full Release Title:** Sims 2, The - Pets (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `B4OX` / `B4O`
- **Release Key:** `B4OX-r0-ff7ba5c9a372373c`
- **Engine / SDK Community:** `comm-015`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/B4OX-r0-ff7ba5c9a372373c-boot.png) ![Loaded](screenshots/B4OX-r0-ff7ba5c9a372373c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Sims 2, The - Pets Save Map](Sims-2-The-Pets-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/sims-2-the-pets/sims-2-the-pets.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sims-2-the-pets/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `20` · **Caller Chains:** `6` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `B4OE` (`B4OE-r0-d906e0765118135c`, header family `B4O`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,513,266 B (3.35 MiB) (10.47%) | 1,376 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 113,008 B (110.4 KiB) (0.34%) | 1 |
| **Unknown** | 29,928,158 B (28.54 MiB) (89.19%) | 1,073 |
| **Total ROM Size** | 33,554,432 B (32.00 MiB) | 2,450 |
| **Coverage %** | **10.81%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,400 / 2,450 (57.14%) | — |

- **Top Identified Formats:** `audio.gax-sample` (294 · 3,448,954 B (3.29 MiB)) · `gfx.gba-palette` (1,080 · 63,840 B (62.3 KiB)) · `compress.bios-huffman` (1 · 280 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x003EFA84` | 29,314,060 B (27.96 MiB) | `6.030` bits/B | 0 |
| `0x000603E4` | 59,896 B (58.5 KiB) | `6.726` bits/B | 0 |
| `0x00099776` | 48,696 B (47.6 KiB) | `7.119` bits/B | 1 |
| `0x00046F80` | 45,208 B (44.1 KiB) | `6.582` bits/B | 0 |
| `0x00007D20` | 44,296 B (43.3 KiB) | `6.617` bits/B | 0 |

- **Download Asset Map:** [`B4OE-r0-d906e0765118135c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B4OE-r0-d906e0765118135c.asset-map.json.gz) (117,416 B (114.7 KiB))

```sh
gzip -dk B4OE-r0-d906e0765118135c.asset-map.json.gz && gbakit map verify rom.gba B4OE-r0-d906e0765118135c.asset-map.json
gbakit assets export rom.gba --asset-map B4OE-r0-d906e0765118135c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`16` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `1` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `108` ROM pointer tables (`≥32` entries, `4` `≥200`) · `537` relative `u32` TOCs · `237` OAM metasprite hits · FourCC archives: `GAX2`, `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x056ba4`, `0x056cd4`, `0x05bb08` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x05bc24`, `0x05bc88`, `0x05bcf4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x056190`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x056158`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x842cf0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x06dc6e`, `0x6f2f7a`, `0x857b84`, `0xa4d2e0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

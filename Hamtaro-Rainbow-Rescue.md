# Hamtaro - Rainbow Rescue

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A84E-r0-2e3a8e3962c9d5fb.html)** · **[Save Format Map](Hamtaro-Rainbow-Rescue-Save-map)**

- **Full Release Title:** Hamtaro - Rainbow Rescue (USA) (Proto) (2003-07-29)
- **Game Code / Family:** `A84E` / `A84`
- **Release Key:** `A84E-r0-2e3a8e3962c9d5fb`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A84E-r0-2e3a8e3962c9d5fb-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Hamtaro - Rainbow Rescue Save Map](Hamtaro-Rainbow-Rescue-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/hamtaro-rainbow-rescue/hamtaro-rainbow-rescue.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hamtaro-rainbow-rescue/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `21` · **Caller Chains:** `3` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 212,755 B (207.8 KiB) (1.27%) | 2,854 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 16,564,461 B (15.80 MiB) (98.73%) | 2,687 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 5,541 |
| **Coverage %** | **1.27%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,932 / 5,541 (52.91%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (2,852 · 177,664 B (173.5 KiB)) · `compress.bios-rle` (1 · 34,899 B (34.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00423EB8` | 12,435,784 B (11.86 MiB) | `4.063` bits/B | 0 |
| `0x001D33F4` | 869,048 B (848.7 KiB) | `6.916` bits/B | 0 |
| `0x00121900` | 127,064 B (124.1 KiB) | `6.750` bits/B | 0 |
| `0x001475D8` | 118,504 B (115.7 KiB) | `6.295` bits/B | 0 |
| `0x000B5DD4` | 113,796 B (111.1 KiB) | `6.691` bits/B | 0 |

- **Download Asset Map:** [`A84E-r0-2e3a8e3962c9d5fb.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A84E-r0-2e3a8e3962c9d5fb.asset-map.json.gz) (336,515 B (328.6 KiB))

```sh
gzip -dk A84E-r0-2e3a8e3962c9d5fb.asset-map.json.gz && gbakit map verify rom.gba A84E-r0-2e3a8e3962c9d5fb.asset-map.json
gbakit assets export rom.gba --asset-map A84E-r0-2e3a8e3962c9d5fb.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`50` ASCII strings · `23` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `61` · Huffman `0x13`: `2` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `38` ROM pointer tables (`≥32` entries, `13` `≥200`) · `35` relative `u32` TOCs · `164` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Enhanced (Logo)**
- **Game Boy Player Enhanced (Logo):** Official 18 KB GBP boot logo (`rgb555_indigo_palette_32b`) @ `0x1cdb5c`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x05fa1c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2127e2`, `0x3ba662`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

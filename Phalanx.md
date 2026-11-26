# Phalanx

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/APXP-r0-3e36612f1eaca467.html)** · **[Save Format Map](Phalanx-Save-map)**

- **Full Release Title:** Phalanx (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `APXP` / `APX`
- **Release Key:** `APXP-r0-3e36612f1eaca467`
- **Engine / SDK Community:** `comm-035`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/APXP-r0-3e36612f1eaca467-boot.png) ![Loaded](screenshots/APXP-r0-3e36612f1eaca467-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Phalanx Save Map](Phalanx-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/phalanx/phalanx.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/phalanx/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `9` · **Caller Chains:** `4` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `APXE` (`APXE-r0-a7d3026c79431f8d`, header family `APX`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,634,583 B (1.56 MiB) (38.97%) | 1,377 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 303,438 B (296.3 KiB) (7.23%) | 1 |
| **Unknown** | 2,256,283 B (2.15 MiB) (53.79%) | 1,316 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,694 |
| **Coverage %** | **46.21%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,460 / 2,694 (54.19%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (213 · 1,480,431 B (1.41 MiB)) · `gfx.gba-palette` (1,162 · 152,384 B (148.8 KiB)) · `audio.m4a-song-table` (1 · 1,576 B (1.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002E8E34` | 243,388 B (237.7 KiB) | `7.273` bits/B | 0 |
| `0x002BC04C` | 133,616 B (130.5 KiB) | `7.122` bits/B | 0 |
| `0x0000AA44` | 62,604 B (61.1 KiB) | `6.482` bits/B | 0 |
| `0x00050634` | 42,860 B (41.9 KiB) | `5.393` bits/B | 0 |
| `0x002DCA5C` | 41,032 B (40.1 KiB) | `7.337` bits/B | 0 |

- **Download Asset Map:** [`APXE-r0-a7d3026c79431f8d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/APXE-r0-a7d3026c79431f8d.asset-map.json.gz) (156,002 B (152.3 KiB))

```sh
gzip -dk APXE-r0-a7d3026c79431f8d.asset-map.json.gz && gbakit map verify rom.gba APXE-r0-a7d3026c79431f8d.asset-map.json
gbakit assets export rom.gba --asset-map APXE-r0-a7d3026c79431f8d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x40) (`27` ASCII strings · `13` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `38` · LZ77 `0x11/12`: `47` · Huffman `0x13`: `18` · RLE `0x14/15`: `80`
- **Scene & Packaging Footprint:** `11` ROM pointer tables (`≥32` entries, `5` `≥200`) · `0` relative `u32` TOCs · `390` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07ee3e`, `0x09996c`, `0x09ec96`, `0x0b9abc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

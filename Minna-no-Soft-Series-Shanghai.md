# Minna no Soft Series - Shanghai

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BSHJ-r0-847856193b87d520.html)** · **[Save Format Map](Minna-no-Soft-Series-Shanghai-Save-map)**

- **Full Release Title:** Minna no Soft Series - Shanghai (Japan)
- **Game Code / Family:** `BSHJ` / `BSH`
- **Release Key:** `BSHJ-r0-847856193b87d520`
- **Engine / SDK Community:** `comm-027`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BSHJ-r0-847856193b87d520-boot.png) ![Loaded](screenshots/BSHJ-r0-847856193b87d520-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Minna no Soft Series - Shanghai Save Map](Minna-no-Soft-Series-Shanghai-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/minna-no-soft-series-shanghai/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `96` · RLE (`0x30`): `0` · Compressed Pointer Tables: `5` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BSHJ` (`BSHJ-r1-2358f8833424a1ee`, header family `BSH`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 4,030,644 B (3.84 MiB) (96.10%) | 129 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 163,660 B (159.8 KiB) (3.90%) | 110 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 239 |
| **Coverage %** | **96.10%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 134 / 239 (56.07%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 3,033,912 B (2.89 MiB)) · `compress.bios-lz77` (97 · 993,012 B (969.7 KiB)) · `gfx.gba-palette` (29 · 3,328 B (3.2 KiB)) · `audio.m4a-song-table` (1 · 200 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000C3645` | 40,407 B (39.5 KiB) | `7.388` bits/B | 0 |
| `0x0000C138` | 22,928 B (22.4 KiB) | `6.715` bits/B | 0 |
| `0x00007B2C` | 17,900 B (17.5 KiB) | `6.574` bits/B | 0 |
| `0x00011AE8` | 16,572 B (16.2 KiB) | `6.217` bits/B | 0 |
| `0x00001570` | 14,124 B (13.8 KiB) | `6.469` bits/B | 0 |

- **Download Asset Map:** [`BSHJ-r1-2358f8833424a1ee.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BSHJ-r1-2358f8833424a1ee.asset-map.json.gz) (13,577 B (13.3 KiB))

```sh
gzip -dk BSHJ-r1-2358f8833424a1ee.asset-map.json.gz && gbakit map verify rom.gba BSHJ-r1-2358f8833424a1ee.asset-map.json
gbakit assets export rom.gba --asset-map BSHJ-r1-2358f8833424a1ee.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `20` · LZ77 `0x11/12`: `180` · Huffman `0x13`: `3` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `5` ROM pointer tables (`≥32` entries, `1` `≥200`) · `3` relative `u32` TOCs · `103` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x17c358`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x17c398`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0f0086`, `0x1789d8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

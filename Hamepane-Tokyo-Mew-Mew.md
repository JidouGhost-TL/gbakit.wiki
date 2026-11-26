# Hamepane - Tokyo Mew Mew

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AM7J-r0-25155045c1a065ca.html)** · **[Save Format Map](Hamepane-Tokyo-Mew-Mew-Save-map)**

- **Full Release Title:** Hamepane - Tokyo Mew Mew (Japan)
- **Game Code / Family:** `AM7J` / `AM7`
- **Release Key:** `AM7J-r0-25155045c1a065ca`
- **Engine / SDK Community:** `comm-039`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AM7J-r0-25155045c1a065ca-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Hamepane - Tokyo Mew Mew Save Map](Hamepane-Tokyo-Mew-Mew-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hamepane-tokyo-mew-mew/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `83` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_F_V102`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 55,032 B (53.7 KiB) (1.31%) | 218 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,343,000 B (1.28 MiB) (32.02%) | 1 |
| **Unknown** | 2,796,272 B (2.67 MiB) (66.67%) | 201 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 420 |
| **Coverage %** | **33.33%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 221 / 420 (52.62%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (215 · 50,080 B (48.9 KiB)) · `compress.bios-rle` (1 · 4,240 B (4.1 KiB)) · `audio.m4a-song-table` (1 · 520 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001DC5E4` | 487,936 B (476.5 KiB) | `6.583` bits/B | 8 |
| `0x0027CBEC` | 198,060 B (193.4 KiB) | `6.470` bits/B | 0 |
| `0x00097720` | 165,604 B (161.7 KiB) | `4.814` bits/B | 0 |
| `0x002631CC` | 104,960 B (102.5 KiB) | `7.451` bits/B | 0 |
| `0x0014D8EC` | 75,540 B (73.8 KiB) | `5.708` bits/B | 0 |

- **Download Asset Map:** [`AM7J-r0-25155045c1a065ca.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AM7J-r0-25155045c1a065ca.asset-map.json.gz) (28,617 B (27.9 KiB))

```sh
gzip -dk AM7J-r0-25155045c1a065ca.asset-map.json.gz && gbakit map verify rom.gba AM7J-r0-25155045c1a065ca.asset-map.json
gbakit assets export rom.gba --asset-map AM7J-r0-25155045c1a065ca.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `41` · Huffman `0x13`: `4` · RLE `0x14/15`: `19`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `1` `≥200`) · `10` relative `u32` TOCs · `146` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x012978`, `0x020ea8`, `0x020fb4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x021280`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x12aecc`, `0x1e7be4`, `0x1f811c`, `0x203462`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

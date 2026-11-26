# Power Poke Dash

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BBQJ-r0-9d21385eaf656594.html)** · **[Save Format Map](Power-Poke-Dash-Save-map)**

- **Full Release Title:** Power Poke Dash (Japan)
- **Game Code / Family:** `BBQJ` / `BBQ`
- **Release Key:** `BBQJ-r0-9d21385eaf656594`
- **Engine / SDK Community:** `comm-030`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BBQJ-r0-9d21385eaf656594-boot.png) ![Loaded](screenshots/BBQJ-r0-9d21385eaf656594-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Power Poke Dash Save Map](Power-Poke-Dash-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/power-poke-dash/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 111,104 B (108.5 KiB) (1.32%) | 1,787 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,313,444 B (1.25 MiB) (15.66%) | 1 |
| **Unknown** | 6,964,060 B (6.64 MiB) (83.02%) | 1,611 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,399 |
| **Coverage %** | **16.98%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,893 / 3,399 (55.69%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,786 · 110,912 B (108.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00524420` | 1,683,772 B (1.61 MiB) | `7.106` bits/B | 0 |
| `0x0023D158` | 747,364 B (729.8 KiB) | `6.740` bits/B | 0 |
| `0x0035AC54` | 639,552 B (624.6 KiB) | `6.326` bits/B | 0 |
| `0x003F72EC` | 186,976 B (182.6 KiB) | `6.421` bits/B | 0 |
| `0x001B1B28` | 162,456 B (158.6 KiB) | `6.130` bits/B | 0 |

- **Download Asset Map:** [`BBQJ-r0-9d21385eaf656594.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BBQJ-r0-9d21385eaf656594.asset-map.json.gz) (172,488 B (168.4 KiB))

```sh
gzip -dk BBQJ-r0-9d21385eaf656594.asset-map.json.gz && gbakit map verify rom.gba BBQJ-r0-9d21385eaf656594.asset-map.json
gbakit assets export rom.gba --asset-map BBQJ-r0-9d21385eaf656594.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`23` ASCII strings · `146` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `30` · Huffman `0x13`: `2` · RLE `0x14/15`: `16`
- **Scene & Packaging Footprint:** `161` ROM pointer tables (`≥32` entries, `16` `≥200`) · `8` relative `u32` TOCs · `317` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0119b8`, `0x0119e0`, `0x011a40` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x011eb8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1bc4ea`, `0x1fd632`, `0x654c20`, `0x65af5a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

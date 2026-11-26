# Napoleon

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ANPJ-r0-fd230c3d7f85b3b1.html)** · **[Save Format Map](Napoleon-Save-map)**

- **Full Release Title:** Napoleon (Japan)
- **Game Code / Family:** `ANPJ` / `ANP`
- **Release Key:** `ANPJ-r0-fd230c3d7f85b3b1`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `SRAM 256K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x080853bc)
- **Button Sequence:** `START, RIGHT, LEFT, UP, START, START, RIGHT, LEFT, RIGHT, LEFT, LEFT, UP`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03001CC7` · **ROM Table Address:** `0x080853bc`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ANPJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ANPJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ANPJ_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Napoleon Save Map](Napoleon-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/napoleon/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 7,380,964 B (7.04 MiB) (87.99%) | 346 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 1,007,644 B (984.0 KiB) (12.01%) | 330 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 676 |
| **Coverage %** | **87.99%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 359 / 676 (53.11%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 7,317,868 B (6.98 MiB)) · `gfx.gba-palette` (343 · 61,856 B (60.4 KiB)) · `audio.m4a-song-table` (1 · 1,048 B (1.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0009328C` | 88,896 B (86.8 KiB) | `4.885` bits/B | 0 |
| `0x0007431C` | 48,356 B (47.2 KiB) | `6.673` bits/B | 0 |
| `0x00045578` | 42,372 B (41.4 KiB) | `6.392` bits/B | 0 |
| `0x00056154` | 41,384 B (40.4 KiB) | `6.529` bits/B | 0 |
| `0x00036068` | 41,372 B (40.4 KiB) | `6.448` bits/B | 0 |

- **Download Asset Map:** [`ANPJ-r0-fd230c3d7f85b3b1.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ANPJ-r0-fd230c3d7f85b3b1.asset-map.json.gz) (44,526 B (43.5 KiB))

```sh
gzip -dk ANPJ-r0-fd230c3d7f85b3b1.asset-map.json.gz && gbakit map verify rom.gba ANPJ-r0-fd230c3d7f85b3b1.asset-map.json
gbakit assets export rom.gba --asset-map ANPJ-r0-fd230c3d7f85b3b1.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`22` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `8` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `42` ROM pointer tables (`≥32` entries, `2` `≥200`) · `3` relative `u32` TOCs · `209` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002c04`, `0x002c70`, `0x002e20` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0035e8`, `0x071cdc`, `0x073b74`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1cfa74`, `0x331adc`, `0x69780c`, `0x69cd60`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

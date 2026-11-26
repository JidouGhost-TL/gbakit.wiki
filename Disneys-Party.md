# Disney's Party

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BD8E-r0-b1a08ee29d5d493d.html)**

- **Full Release Title:** Disney's Party (USA, Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BD8E` / `BD8`
- **Release Key:** `BD8E-r0-b1a08ee29d5d493d`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BD8E-r0-b1a08ee29d5d493d-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080373c0)
- **Button Sequence:** `UP, DOWN, LEFT, RIGHT, A, B, L, R, START, SELECT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03000018` · **ROM Table Address:** `0x080373c0`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BD8E
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `129` · RLE (`0x30`): `0` · Compressed Pointer Tables: `17` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,354,793 B (1.29 MiB) (16.15%) | 1,070 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 963,412 B (940.8 KiB) (11.48%) | 1 |
| **Unknown** | 6,070,403 B (5.79 MiB) (72.36%) | 970 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,041 |
| **Coverage %** | **27.64%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,132 / 2,041 (55.46%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (142 · 899,217 B (878.1 KiB)) · `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `gfx.gba-palette` (924 · 192,288 B (187.8 KiB)) · `audio.m4a-song-table` (1 · 880 B) · `gba.rom-header` (1 · 192 B) · `studio.is-asc03` (1 · 72 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x005CD884` | 213,056 B (208.1 KiB) | `4.906` bits/B | 1 |
| `0x00396710` | 201,444 B (196.7 KiB) | `1.196` bits/B | 0 |
| `0x003C7A14` | 198,656 B (194.0 KiB) | `1.126` bits/B | 2 |
| `0x00172D8C` | 195,188 B (190.6 KiB) | `7.458` bits/B | 0 |
| `0x0014ADD4` | 163,736 B (159.9 KiB) | `6.625` bits/B | 8 |

- **Download Asset Map:** [`BD8E-r0-b1a08ee29d5d493d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BD8E-r0-b1a08ee29d5d493d.asset-map.json.gz) (119,493 B (116.7 KiB))

```sh
gzip -dk BD8E-r0-b1a08ee29d5d493d.asset-map.json.gz && gbakit map verify rom.gba BD8E-r0-b1a08ee29d5d493d.asset-map.json
gbakit assets export rom.gba --asset-map BD8E-r0-b1a08ee29d5d493d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`15` ASCII strings · `10` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `26` · LZ77 `0x11/12`: `49` · Huffman `0x13`: `22` · RLE `0x14/15`: `16`
- **Scene & Packaging Footprint:** `47` ROM pointer tables (`≥32` entries, `2` `≥200`) · `1` relative `u32` TOCs · `444` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x003b90`, `0x003bc8`, `0x003d28` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000814`, `0x003fbc`, `0x02dbc4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x030c8e`, `0x094896`, `0x117a5e`, `0x12ffc6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

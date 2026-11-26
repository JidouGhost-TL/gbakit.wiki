# Nintendo MP3 Player

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ZMDE-r0-bdbfbca33f33b181.html)** · **[Save Format Map](Nintendo-MP3-Player-Save-map)**

- **Full Release Title:** Nintendo MP3 Player (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `ZMDE` / `ZMD`
- **Release Key:** `ZMDE-r0-bdbfbca33f33b181`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/ZMDE-r0-bdbfbca33f33b181-boot.png) ![Loaded](screenshots/ZMDE-r0-bdbfbca33f33b181-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Nintendo MP3 Player Save Map](Nintendo-MP3-Player-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/nintendo-mp3-player/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 21,248 B (20.8 KiB) (2.03%) | 179 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 158,668 B (154.9 KiB) (15.13%) | 1 |
| **Unknown** | 868,660 B (848.3 KiB) (82.84%) | 144 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 324 |
| **Coverage %** | **17.16%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 188 / 324 (58.02%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (178 · 21,056 B (20.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00047B04` | 395,172 B (385.9 KiB) | `3.954` bits/B | 0 |
| `0x00010FA8` | 128,352 B (125.3 KiB) | `6.553` bits/B | 0 |
| `0x000A8B08` | 127,628 B (124.6 KiB) | `6.530` bits/B | 0 |
| `0x000000C0` | 67,120 B (65.5 KiB) | `0.228` bits/B | 0 |
| `0x000CB398` | 57,500 B (56.2 KiB) | `6.516` bits/B | 0 |

- **Download Asset Map:** [`ZMDE-r0-bdbfbca33f33b181.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ZMDE-r0-bdbfbca33f33b181.asset-map.json.gz) (21,021 B (20.5 KiB))

```sh
gzip -dk ZMDE-r0-bdbfbca33f33b181.asset-map.json.gz && gbakit map verify rom.gba ZMDE-r0-bdbfbca33f33b181.asset-map.json
gbakit assets export rom.gba --asset-map ZMDE-r0-bdbfbca33f33b181.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`37` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `2` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `228` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Play-Yan / MP3 Player**
- **Play-Yan / MP3 Player:** Official Nintendo / Kemco SD-card MP3 audio player cartridge
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x02d8ae`, `0x02d8c0`, `0x02d900`, `0x02d93c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

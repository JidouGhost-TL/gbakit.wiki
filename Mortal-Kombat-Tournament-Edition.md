# Mortal Kombat - Tournament Edition

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AW4E-r0-3a30e249c70c540d.html)**

- **Full Release Title:** Mortal Kombat - Tournament Edition (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `AW4E` / `AW4`
- **Release Key:** `AW4E-r0-3a30e249c70c540d`
- **Engine / SDK Community:** `comm-084`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AW4E-r0-3a30e249c70c540d-boot.png) ![Live VRAM Tiles](screenshots/AW4E-r0-3a30e249c70c540d-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `15187` · RLE (`0x30`): `388` · Compressed Pointer Tables: `48` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `562` non-zero tiles · `26` active palettes · VRAM ROM matches: `42/76` · PRAM ROM matches: `4/4`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,281,824 B (1.22 MiB) (7.64%) | 1,254 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 76,652 B (74.9 KiB) (0.46%) | 1 |
| **Unknown** | 15,418,740 B (14.70 MiB) (91.90%) | 1,179 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 2,434 |
| **Coverage %** | **8.10%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,398 / 2,434 (57.44%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (483 · 1,162,776 B (1.11 MiB)) · `gfx.gba-palette` (769 · 117,728 B (115.0 KiB)) · `audio.m4a-song-table` (1 · 1,128 B (1.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002DACD4` | 11,096,896 B (10.58 MiB) | `6.686` bits/B | 0 |
| `0x00D7047C` | 2,609,176 B (2.49 MiB) | `6.759` bits/B | 8 |
| `0x000CD904` | 57,440 B (56.1 KiB) | `6.680` bits/B | 0 |
| `0x001844E8` | 52,512 B (51.3 KiB) | `3.724` bits/B | 0 |
| `0x000B320C` | 47,192 B (46.1 KiB) | `6.081` bits/B | 0 |

- **Download Asset Map:** [`AW4E-r0-3a30e249c70c540d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AW4E-r0-3a30e249c70c540d.asset-map.json.gz) (140,974 B (137.7 KiB))

```sh
gzip -dk AW4E-r0-3a30e249c70c540d.asset-map.json.gz && gbakit map verify rom.gba AW4E-r0-3a30e249c70c540d.asset-map.json
gbakit assets export rom.gba --asset-map AW4E-r0-3a30e249c70c540d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`4` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `4` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `140` ROM pointer tables (`≥32` entries, `3` `≥200`) · `37` relative `u32` TOCs · `201` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x06646c`, `0x066528`, `0x066594` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x017cfc`, `0x0667a8`, `0x066894`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0xb90d8c`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x323a08`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x20cb82`, `0x37772c`, `0x46141a`, `0x461a12` · ARM SWI 0x25 (`0xEF000025`): `0x7949a4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

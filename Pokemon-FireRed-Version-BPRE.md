# Pokemon - FireRed Version

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BPRE-r1-729041b940afe031.html)** · **[Save Format Map](Pokemon-FireRed-Version-BPRE-Save-map)**

- **Full Release Title:** Pokemon - FireRed Version (USA, Europe) (Rev 1)
- **Game Code / Family:** `BPRE` / `BPR`
- **Release Key:** `BPRE-r1-729041b940afe031`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `Flash 1M`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Pokemon - FireRed Version Save Map](Pokemon-FireRed-Version-BPRE-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pokemon-firered-version-bpre/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `8` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Late-Game / Unlocked Battery Save

Verified clean-room battery save (`.sav`) synthesized with **zero ROM patching** and booted live in headless `libmgba.so.0.10` — see **[Late-Game Saves & Unlocks Showcase](Late-Game-Saves)**.

- **Deep In-Game Late-Stage Warp Save:** [bpre_deep.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/bpre_deep.sav) (`Flash 1M (128 KiB)`, `gen3_14sector_folded_sum32 (magic 0x08012025, +0xFF6 u16_le)`, `persisted_clean=True`, `1.82%` visual diff)
  - **Reached State:** CONTINUE shows RED / 99:59 / 8 BADGES -> LIVE in-game Trainer Card displaying all 8 Kanto Gym Badges, 999,999 Pokedollars, 100:00 play time

| Baseline (Fresh Save) | Deep In-Game Warp |
| :---: | :---: |
| ![BPRE Baseline (Fresh Save)](images/late-game-saves/bpre_baseline.png) | ![BPRE Deep In-Game Warp](images/late-game-saves/bpre_ingame.png) |

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 476,066 B (464.9 KiB) (2.84%) | 2,010 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,373,408 B (1.31 MiB) (8.19%) | 1 |
| **Unknown** | 14,927,742 B (14.24 MiB) (88.98%) | 1,814 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 3,825 |
| **Coverage %** | **11.02%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,156 / 3,825 (56.37%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,821 · 228,192 B (222.8 KiB)) · `compress.bios-lz77` (183 · 217,342 B (212.2 KiB)) · `compress.bios-huffman` (2 · 20,172 B (19.7 KiB)) · `compress.bios-rle` (2 · 7,392 B (7.2 KiB)) · `audio.m4a-song-table` (1 · 2,776 B (2.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x004A3E04` | 10,538,268 B (10.05 MiB) | `3.856` bits/B | 0 |
| `0x003ED1A8` | 745,860 B (728.4 KiB) | `6.307` bits/B | 0 |
| `0x001FC0A0` | 220,272 B (215.1 KiB) | `1.994` bits/B | 0 |
| `0x001716A4` | 210,984 B (206.0 KiB) | `5.268` bits/B | 0 |
| `0x000577C8` | 101,948 B (99.6 KiB) | `6.293` bits/B | 0 |

- **Download Asset Map:** [`BPRE-r1-729041b940afe031.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BPRE-r1-729041b940afe031.asset-map.json.gz) (231,123 B (225.7 KiB))

```sh
gzip -dk BPRE-r1-729041b940afe031.asset-map.json.gz && gbakit map verify rom.gba BPRE-r1-729041b940afe031.asset-map.json
gbakit assets export rom.gba --asset-map BPRE-r1-729041b940afe031.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Game Freak Gen 3 custom 1-byte charmap (base 'A' = 0xBB) (`14` ASCII strings · `41` Shift-JIS runs · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `114` ROM pointer tables (`≥32` entries, `19` `≥200`) · `21` relative `u32` TOCs · `94` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1024)**
- **Wireless Adapter (RFU_V1024):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1024` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x009b34`, `0x00a430`, `0x00b074` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00b2fc`, `0x00b8d4`, `0x00b998`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0xd24a04`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x70db0c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x6fc0bc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x6fc0c8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x6fc0d4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU WAIT` at offset `0x43ed02`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU BOOT` at offset `0x43ed11`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU ERROR` at offset `0x43ed20`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU RESET` at offset `0x43ed2f`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU CONFIG` at offset `0x43ed3e`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU START` at offset `0x43ed4d`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU START` at offset `0x43ed7a`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU SC POLL` at offset `0x43ed5c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU SP POLL` at offset `0x43ed6b`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU SEND ERR` at offset `0x43ed89`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU CP POLL` at offset `0x43ed98`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1e3be6`, `0x40a1c8`, `0x43e384`, `0x44028e` · SDK signatures: `MBOOT` at `0x6fc0cc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Super Mario Advance 3 - Yoshi's Island

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A3AE-r0-a8bb331a6f0ff7af.html)** · **[Save Format Map](Super-Mario-Advance-3-Yoshis-Island-Save-map)**

- **Full Release Title:** Super Mario Advance 3 - Yoshi's Island (USA)
- **Game Code / Family:** `A3AE` / `A3A`
- **Release Key:** `A3AE-r0-a8bb331a6f0ff7af`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 64K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Super Mario Advance 3 - Yoshi's Island Save Map](Super-Mario-Advance-3-Yoshis-Island-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/super-mario-advance-3-yoshis-island/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `6` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Late-Game / Unlocked Battery Save

Verified clean-room battery save (`.sav`) synthesized with **zero ROM patching** and booted live in headless `libmgba.so.0.10` — see **[Late-Game Saves & Unlocks Showcase](Late-Game-Saves)**.

- **Deep In-Game Late-Stage Warp Save:** [a3ae_deep.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/a3ae_deep.sav) (`EEPROM 64K (8 KiB)`, `sum16_le_over_rev8_logical_slot (0x0104 + 0x0284)`, `persisted_clean=True`, `31.53%` visual diff)
  - **Reached State:** Secret starry nighttime title + FILE A: CLEAR + 99 lives -> LIVE playable World 3-EXTRA (More Monkey Madness) gameplay
- **Hidden / Post-Game Unlock Save:** [a3ae_unlocked.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/a3ae_unlocked.sav) (`EEPROM 64K (8 KiB)` · `eeprom_rev8`, `sum16_le_over_rev8_logical_slot`, `persisted_clean=True`)
  - **Unlocked Modes:** Secret Star-Crowned Nighttime World 6 Title Screen, All 6 Worlds + Secret & Extra Stages Cleared (100 pts), FILE A: CLEAR Golden Badge

| Baseline (Fresh Save) | Deep In-Game Warp |
| :---: | :---: |
| ![A3AE Baseline (Fresh Save)](images/late-game-saves/a3ae_baseline.png) | ![A3AE Deep In-Game Warp](images/late-game-saves/a3ae_ingame.png) |

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,645,721 B (1.57 MiB) (39.24%) | 1,467 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 10,195 B (10.0 KiB) (0.24%) | 1 |
| **Unknown** | 2,538,388 B (2.42 MiB) (60.52%) | 1,210 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,678 |
| **Coverage %** | **39.48%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,472 / 2,678 (54.97%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (457 · 736,599 B (719.3 KiB)) · `audio.ead-sma-sample` (79 · 721,238 B (704.3 KiB)) · `gfx.gba-palette` (922 · 99,104 B (96.8 KiB)) · `compress.bios-huffman` (7 · 52,616 B (51.4 KiB)) · `rom.multiboot` (1 · 35,972 B (35.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000C0014` | 397,056 B (387.8 KiB) | `6.453` bits/B | 0 |
| `0x0006031C` | 392,408 B (383.2 KiB) | `6.350` bits/B | 0 |
| `0x0003F61C` | 132,320 B (129.2 KiB) | `6.411` bits/B | 0 |
| `0x00010170` | 130,668 B (127.6 KiB) | `6.281` bits/B | 0 |
| `0x00309C70` | 107,636 B (105.1 KiB) | `6.354` bits/B | 0 |

- **Download Asset Map:** [`A3AE-r0-a8bb331a6f0ff7af.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A3AE-r0-a8bb331a6f0ff7af.asset-map.json.gz) (161,290 B (157.5 KiB))

```sh
gzip -dk A3AE-r0-a8bb331a6f0ff7af.asset-map.json.gz && gbakit map verify rom.gba A3AE-r0-a8bb331a6f0ff7af.asset-map.json
gbakit assets export rom.gba --asset-map A3AE-r0-a8bb331a6f0ff7af.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0xd8) (`4` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `4` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `52` ROM pointer tables (`≥32` entries, `7` `≥200`) · `6` relative `u32` TOCs · `222` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x10f518`, `0x10f718`, `0x10f734` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x10f654`, `0x10f8cc`, `0x10fb78`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x12f6d6`, `0x21260c`, `0x247366`, `0x2684ec`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

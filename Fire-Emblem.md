# Fire Emblem

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AE7E-r0-f1200d19771b366b.html)** · **[Save Format Map](Fire-Emblem-Save-map)**

- **Full Release Title:** Fire Emblem (USA, Australia)
- **Game Code / Family:** `AE7E` / `AE7`
- **Release Key:** `AE7E-r0-f1200d19771b366b`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Fire Emblem Save Map](Fire-Emblem-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/fire-emblem/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `9` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Late-Game / Unlocked Battery Save

Verified clean-room battery save (`.sav`) synthesized with **zero ROM patching** and booted live in headless `libmgba.so.0.10` — see **[Late-Game Saves & Unlocks Showcase](Late-Game-Saves)**.

- **Deep In-Game Late-Stage Warp Save:** [ae7e_deep.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/ae7e_deep.sav) (`SRAM (32 KiB)`, `sum16_plus_xor16_le (0x0060 over [0x0000..0x0050))`, `persisted_clean=True`, `17.66%` visual diff)
  - **Reached State:** Campaign completed + Hector/Hard clear flags -> hidden Extras menu revealed and post-game Sound Room entered live
- **Hidden / Post-Game Unlock Save:** [ae7e_unlocked.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/ae7e_unlocked.sav) (`SRAM (32 KiB)`, `sum16_plus_xor16_le`, `persisted_clean=True`)
  - **Unlocked Modes:** Extras Menu (hidden on fresh save), Sound Room, Support Conversation Viewer, Hector Mode / Hard Mode flags

| Baseline (Fresh Save) | Deep In-Game Warp |
| :---: | :---: |
| ![AE7E Baseline (Fresh Save)](images/late-game-saves/ae7e_baseline.png) | ![AE7E Deep In-Game Warp](images/late-game-saves/ae7e_ingame.png) |

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 4,489,136 B (4.28 MiB) (26.76%) | 3,144 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 12,288,080 B (11.72 MiB) (73.24%) | 2,409 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 5,553 |
| **Coverage %** | **26.76%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,177 / 5,553 (57.21%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (2,170 · 4,023,060 B (3.84 MiB)) · `rom.multiboot` (2 · 284,284 B (277.6 KiB)) · `gfx.gba-palette` (970 · 173,600 B (169.5 KiB)) · `audio.m4a-song-table` (1 · 8,000 B (7.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0069F620` | 6,624,944 B (6.32 MiB) | `7.209` bits/B | 8 |
| `0x00D3A1F0` | 2,907,664 B (2.77 MiB) | `5.825` bits/B | 0 |
| `0x005749B0` | 262,240 B (256.1 KiB) | `6.276` bits/B | 0 |
| `0x00379B49` | 253,987 B (248.0 KiB) | `6.401` bits/B | 0 |
| `0x005B4A30` | 90,080 B (88.0 KiB) | `5.904` bits/B | 0 |

- **Download Asset Map:** [`AE7E-r0-f1200d19771b366b.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AE7E-r0-f1200d19771b366b.asset-map.json.gz) (255,224 B (249.2 KiB))

```sh
gzip -dk AE7E-r0-f1200d19771b366b.asset-map.json.gz && gbakit map verify rom.gba AE7E-r0-f1200d19771b366b.asset-map.json
gbakit assets export rom.gba --asset-map AE7E-r0-f1200d19771b366b.asset-map.json -o out/
```

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03c1a0`, `0x03c1ec`, `0x03c220` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03c600`, `0x049534`, `0x049598`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x1db710`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x23fe68`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0bfa2e`, `0x1dcffc`, `0x22cac8`, `0x2315c0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

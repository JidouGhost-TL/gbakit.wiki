# Tony Hawk's Pro Skater 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ATHE-r0-2b499d56f17ffe89.html)** · **[Save Format Map](Tony-Hawks-Pro-Skater-2-Save-map)**

- **Full Release Title:** Tony Hawk's Pro Skater 2 (USA, Europe)
- **Game Code / Family:** `ATHE` / `ATH`
- **Release Key:** `ATHE-r0-2b499d56f17ffe89`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 2), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Perfect Balance / Max Stats (10/10)
- **Button Sequence:** `A, B, A, B, UP, DOWN, LEFT, RIGHT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02005A30`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Pause screen shudder and all skater stats maxed out at 10/10

```sh
gbakit cheat verify ATHE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ATHE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ATHE_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tony Hawk's Pro Skater 2 Save Map](Tony-Hawks-Pro-Skater-2-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tony-hawks-pro-skater-2/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `6` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,595,444 B (1.52 MiB) (19.02%) | 1,026 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,304 B (1.3 KiB) (0.02%) | 1 |
| **Unknown** | 6,791,860 B (6.48 MiB) (80.97%) | 777 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,804 |
| **Coverage %** | **19.03%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,086 / 1,804 (60.20%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (339 · 1,023,913 B (999.9 KiB)) · `audio.gax-sample` (160 · 449,867 B (439.3 KiB)) · `gfx.gba-palette` (526 · 121,472 B (118.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002089BC` | 1,920,308 B (1.83 MiB) | `7.320` bits/B | 0 |
| `0x0016F034` | 629,096 B (614.4 KiB) | `7.285` bits/B | 0 |
| `0x00060F38` | 525,280 B (513.0 KiB) | `7.247` bits/B | 0 |
| `0x000E1338` | 392,648 B (383.4 KiB) | `7.275` bits/B | 0 |
| `0x003DD710` | 300,588 B (293.5 KiB) | `7.303` bits/B | 0 |

- **Download Asset Map:** [`ATHE-r0-2b499d56f17ffe89.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ATHE-r0-2b499d56f17ffe89.asset-map.json.gz) (109,306 B (106.7 KiB))

```sh
gzip -dk ATHE-r0-2b499d56f17ffe89.asset-map.json.gz && gbakit map verify rom.gba ATHE-r0-2b499d56f17ffe89.asset-map.json
gbakit assets export rom.gba --asset-map ATHE-r0-2b499d56f17ffe89.asset-map.json -o out/
```

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0553cc`, `0x074b34`, `0x074e94`, `0x07b0ce`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

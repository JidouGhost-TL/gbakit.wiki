# Tony Hawk's Pro Skater 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ATHE-r0-2b499d56f17ffe89.html)** · **[Save Format Map](Tony-Hawks-Pro-Skater-2-ATHE-Save-map)**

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

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tony Hawk's Pro Skater 2 Save Map](Tony-Hawks-Pro-Skater-2-ATHE-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tony-hawks-pro-skater-2-athe/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `6` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0553cc`, `0x074b34`, `0x074e94`, `0x07b0ce`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

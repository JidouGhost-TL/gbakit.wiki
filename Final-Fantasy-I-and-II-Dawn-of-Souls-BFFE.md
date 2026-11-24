# Final Fantasy I & II - Dawn of Souls

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BFFE-r0-6d13e8c0be823b59.html)** · **[Save Format Map](Final-Fantasy-I-and-II-Dawn-of-Souls-BFFE-Save-map)**

- **Full Release Title:** Final Fantasy I & II - Dawn of Souls (USA)
- **Game Code / Family:** `BFFE` / `BFF`
- **Release Key:** `BFFE-r0-6d13e8c0be823b59`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0825a2c4)
- **Button Sequence:** `A, SELECT, RIGHT, UP, B, SELECT, START, LEFT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03001F60` · **ROM Table Address:** `0x0825a2c4`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BFFE
```

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Final Fantasy I & II - Dawn of Souls Save Map](Final-Fantasy-I-and-II-Dawn-of-Souls-BFFE-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/final-fantasy-i-and-ii-dawn-of-souls-bffe/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `5` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

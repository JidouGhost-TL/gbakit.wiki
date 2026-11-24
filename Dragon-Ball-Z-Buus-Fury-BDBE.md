# Dragon Ball Z - Buu's Fury

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BDBE-r0-940ad5f01db4465b.html)** · **[Save Format Map](Dragon-Ball-Z-Buus-Fury-BDBE-Save-map)**

- **Full Release Title:** Dragon Ball Z - Buu's Fury (USA)
- **Game Code / Family:** `BDBE` / `BDB`
- **Release Key:** `BDBE-r0-940ad5f01db4465b`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `None / unknown`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x086fde38)
- **Button Sequence:** `DOWN, DOWN, UP, R, L, R`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x0300148D` · **ROM Table Address:** `0x086fde38`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BDBE
```

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Dragon Ball Z - Buu's Fury Save Map](Dragon-Ball-Z-Buus-Fury-BDBE-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/dragon-ball-z-buus-fury-bdbe/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `5` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

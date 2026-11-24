# Wagamama Fairy Mirumo de Pon! - Yume no Kakera

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BWFJ-r0-d28a15e12b4a6676.html)**

- **Full Release Title:** Wagamama Fairy Mirumo de Pon! - Yume no Kakera (Japan)
- **Game Code / Family:** `BWFJ` / `BWF`
- **Release Key:** `BWFJ-r0-d28a15e12b4a6676`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BWFJ-r0-d28a15e12b4a6676-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0804d498)
- **Button Sequence:** `UP, DOWN, LEFT, RIGHT, A, B, L, R, START, SELECT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03002844` · **ROM Table Address:** `0x0804d498`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BWFJ
```

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x7b0740`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

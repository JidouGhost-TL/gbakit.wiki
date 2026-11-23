# Puyo Puyo Fever

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BPFJ-r0-a2cc87ed1142be8a.html)** · **[Save Format Map](Puyo-Puyo-Fever-Save-map)**

- **Full Release Title:** Puyo Puyo Fever (Japan) (En,Ja,Fr,De,Es,It)
- **Game Code / Family:** `BPFJ` / `BPF`
- **Release Key:** `BPFJ-r0-a2cc87ed1142be8a`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BPFJ-r0-a2cc87ed1142be8a-boot.png) ![Loaded](screenshots/BPFJ-r0-a2cc87ed1142be8a-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Puyo Puyo Fever Save Map](Puyo-Puyo-Fever-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/puyo-puyo-fever/puyo-puyo-fever.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/puyo-puyo-fever/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `7` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

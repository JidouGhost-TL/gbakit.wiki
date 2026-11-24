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

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`13` ASCII strings · `15` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `35` · Huffman `0x13`: `19` · RLE `0x14/15`: `33`
- **Scene & Packaging Footprint:** `24` ROM pointer tables (`≥32` entries, `1` `≥200`) · `4` relative `u32` TOCs · `130` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x001fec`, `0x002048`, `0x002414` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x002108`, `0x00216c`, `0x0021d8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0675be`, `0x15276c`, `0x15eb0e`, `0x161952`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

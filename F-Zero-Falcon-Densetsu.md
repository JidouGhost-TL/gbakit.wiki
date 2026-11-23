# F-Zero - Falcon Densetsu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BFZJ-r0-d07edbe5ef2af76f.html)** · **[Save Format Map](F-Zero-Falcon-Densetsu-Save-map)**

- **Full Release Title:** F-Zero - Falcon Densetsu (Japan)
- **Game Code / Family:** `BFZJ` / `BFZ`
- **Release Key:** `BFZJ-r0-d07edbe5ef2af76f`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[F-Zero - Falcon Densetsu Save Map](F-Zero-Falcon-Densetsu-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/f-zero-falcon-densetsu/f-zero-falcon-densetsu.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/f-zero-falcon-densetsu/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `19` · **Caller Chains:** `7` · **Python-Verified Checksums:** `6`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0357c0`, `0x0358a8`, `0x035904` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0359c4`, `0x035a28`, `0x035a94`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x066b16`, `0x10dd08`, `0x111556`, `0x344f4e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

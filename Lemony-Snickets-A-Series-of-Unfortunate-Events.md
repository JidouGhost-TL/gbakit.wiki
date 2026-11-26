# Lemony Snicket's A Series of Unfortunate Events

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BLYX-r0-135e13f36b883066.html)** · **[Save Format Map](Lemony-Snickets-A-Series-of-Unfortunate-Events-Save-map)**

- **Full Release Title:** Lemony Snicket's A Series of Unfortunate Events (Europe) (Fr,Es)
- **Game Code / Family:** `BLYX` / `BLY`
- **Release Key:** `BLYX-r0-135e13f36b883066`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BLYX-r0-135e13f36b883066-boot.png) ![Loaded](screenshots/BLYX-r0-135e13f36b883066-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Lemony Snicket's A Series of Unfortunate Events Save Map](Lemony-Snickets-A-Series-of-Unfortunate-Events-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/lemony-snickets-a-series-of-unfortunate-events/lemony-snickets-a-series-of-unfortunate-events.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/lemony-snickets-a-series-of-unfortunate-events/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `14` · **Caller Chains:** `4` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BLYE` (`BLYE-r0-eb0e2af0dffe04e1`, header family `BLY`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,356,502 B (2.25 MiB) (14.05%) | 1,358 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,199,147 B (1.14 MiB) (7.15%) | 1 |
| **Unknown** | 13,221,567 B (12.61 MiB) (78.81%) | 1,298 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 2,657 |
| **Coverage %** | **21.19%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,680 / 2,657 (63.23%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (226 · 2,241,748 B (2.14 MiB)) · `gfx.gba-palette` (1,095 · 113,760 B (111.1 KiB)) · `compress.bios-lz77` (35 · 740 B) · `gba.rom-header` (1 · 192 B) · `compress.bios-rle` (1 · 62 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00E65684` | 395,596 B (386.3 KiB) | `7.963` bits/B | 0 |
| `0x0055E764` | 275,396 B (268.9 KiB) | `7.941` bits/B | 1 |
| `0x007A3634` | 261,120 B (255.0 KiB) | `7.938` bits/B | 0 |
| `0x0095E0EC` | 252,220 B (246.3 KiB) | `7.893` bits/B | 1 |
| `0x008E7BE3` | 249,261 B (243.4 KiB) | `7.925` bits/B | 0 |

- **Download Asset Map:** [`BLYE-r0-eb0e2af0dffe04e1.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BLYE-r0-eb0e2af0dffe04e1.asset-map.json.gz) (169,536 B (165.6 KiB))

```sh
gzip -dk BLYE-r0-eb0e2af0dffe04e1.asset-map.json.gz && gbakit map verify rom.gba BLYE-r0-eb0e2af0dffe04e1.asset-map.json
gbakit assets export rom.gba --asset-map BLYE-r0-eb0e2af0dffe04e1.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`7` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `1` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `29` ROM pointer tables (`≥32` entries, `3` `≥200`) · `120` relative `u32` TOCs · `84` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x019000`, `0x0191f4`, `0x019330` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0199b8`, `0x019a74`, `0x019aa4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x009e78`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x06ca98`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x009e7c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x00a198`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x009f34`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x009f64`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x009d88`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x009e80`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x32ffd6`, `0x3302aa`, `0x33cad8`, `0x38b9a8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

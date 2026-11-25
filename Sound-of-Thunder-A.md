# Sound of Thunder, A

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A3QE-r0-bcfcf623a1addb0f.html)**

- **Full Release Title:** Sound of Thunder, A (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `A3QE` / `A3Q`
- **Release Key:** `A3QE-r0-bcfcf623a1addb0f`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/A3QE-r0-bcfcf623a1addb0f-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x080642d0)
- **Button Sequence:** `A, A, R, R, L, L, B, A, UP, DOWN`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03002190` · **ROM Table Address:** `0x080642d0`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify A3QE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/A3QE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/A3QE_reaction.png) |

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,209` ASCII strings · `7` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `3` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `24` ROM pointer tables (`≥32` entries, `13` `≥200`) · `95` relative `u32` TOCs · `384` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Static Password Lookup Table (`static_password_table`)
- **Static Password Table(s):** `0x64970`
- **Password UI Strings:** `invalid password`, `password`, `contrasea`, `contrasea`, `mot de passe`, `passwort`
- **Verified Deep Dive (Mobius Entertainment / BAM!):** `static_lookup_table_with_fn_dispatch`
- **Verified Format:** 6-char · 11 entries (stride 8 B)
- **Verified ROM Offsets:** String Table @ `0x064970` · Dispatch Table @ `0x0649c8`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x004314`, `0x004420`, `0x004530` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0045c8`, `0x00462c`, `0x0071c8`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x6a742c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0296ea`, `0x65a408`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# gbakit

Welcome to the wiki for [gbakit](https://github.com/JidouGhost-TL/gbakit), a clean-room Rust toolkit and research archive for studying Game Boy Advance (AGB) software, built on [formatkit](https://github.com/JidouGhost-TL/formatkit).

## Using gbakit

[gbakit](Getting-Started) (`v0.2.9` / `f394013c`) inspects GBA cartridge headers and SDK tags, safely expands GBA ROMs up to 32 MiB (`gbakit rom expand`), unlocks Classic NES / Famicom Mini (`F***`) anti-piracy checks (`gbakit patch classic-nes-unlock`), decodes/encodes all GBA BIOS compression formats (`LZ77`, `RLE`, `Huffman 4/8-bit`, `BitUnPack`, `Diff8`/`Diff16`), renders PPU graphics (`4bpp`/`8bpp` tiles, OAM sprites, text BGs, Mode 3/4, bitmap fonts), scans & exports audio across **21 GBA sound engines** (**23 standalone crates** on `crates.io` incl. `torus-gba-audio v0.1.0`; **93.54%** synth-capable coverage), parses & repacks **132 registered formats** (including **70 symmetric `studio.*` modules** on **`FormatKit =0.2.3`** + **`formatkit-schema =0.2.3`** with 8 Wave 9–12 containers migrated to declarative `formatkit-layout` specs, `#![forbid(unsafe_code)]` across 6 workspace crates, `FORMATKIT-CHEATSHEET.md`, first-class **`gba.data.schema`** with `MappingKind::Schema` / `schema_ref` / `shared.schemas` resolution and **25** bundled retail-verified flagship packs in `schemas/data/` across `BPEE`, `BPRE`, `BPGE`, `AXVE`, `AXPE`, `AE7E`, `BE8E`, `AGSE`, `AGFE`, and `AFXE`, all 26 `compress.*` IDs wired into export/preview codecs, 4-step verification & `gbakit assets extract|replace`, Level 1/2 repack/rebuild, `rom.multicart`, Wait State 0 pointer-table & `RuntimeFixedRecords` fixed-stride record-table scanning/export via `gbakit table`, static binary PPU-transfer scanning `gfx.gba-vram-bg` / `gfx.gba-vram-obj`, corpus-wide `1,706/1,706` `map verify` PASS + `0 / 0 / 0` `map-sanity-v15`, and honest **`rom-cartography-v16` `58.348%`** accounted / **`43.100%`** `asset_typed` / **`39.454%`** `dark_matter` [`5.283 GiB`, broken below 40%] / `0` `asset_opaque` with `0 / 1,706` SVG firewall violations), verifies/repairs/edits GBA battery saves (`.sav`) across **1,451 embedded save definitions** (**100.0% / 1,292 of 1,292** active battery-backed canonical retail GBA ROMs; **1,316** defs with fields incl. **13** flagship saves enriched with `+133` Ghidra-verified internal fields; **1,016** with machine-verifiable checksums across `54+` algorithms, **1,121** with magic signatures, **593 / 696** live `libmgba` non-blank `.sav` parity with `0` verify errors, **244** `PROVEN_COUNTERFACTUAL` live proofs, adversarial safety suites `repair_safety` / `recognition_precedence` / `review_engine` with blank `0x00`/`0xFF` anti-fabrication, transactional `fix_checksums_safe`, `editable: false` schema guards on magic/checksum-overlapping fields verified by a 1,451-definition CI invariant, and **1,451 / 1,451** `formatkit-schema =0.2.3` bit-for-bit parity with `gbakit save export-schema` & `gbakit schema decode|verify|patch` CSV round-trip editing), and runs 100% client-side in the **[6-Tab Offline GBA Browser Workbench v2.1](https://jidoughost-tl.github.io/gbakit/workbench/)** (`gh-pages` @ `3e8fc0b1`, `2.07 MiB` gzipped WASM, thin-WASM refactor `-48.6%` via shared `gbakit::preview` / `gbakit::schema_csv` / `formatkit-audio`, dynamic `132` format count, `shared.schemas`/`schema_ref` support, Wave-10/11 WASM previews, and **25** bundled flagship `gba.data.schema` packs quick-load in Tab 4, verified by `4/4` adversarial Playwright E2E suites with `0/0/0/0` errors). Start with **[Getting Started](Getting-Started)**, **[ROM Expansion & Classic NES Unlock](ROM-Expansion-and-Classic-NES-Unlock)**, **[Architecture](Architecture)**, or the companion Ghidra 12.1.3 extension **[`ghidra-gba` `v0.3.0`](https://github.com/JidouGhost-TL/ghidra-gba)** (`9f3dbc2`).

## Community & Support

Come discuss the wonders of GBA RE, modding, etc. — also the best way to report issues or bugs, or ask for help on your own project: **https://discord.gg/khwxFSVNrS**

## Full Corpus Browser (3,377 ROMs & 3,485 Screenshots)

Browse the complete searchable corpus of **3,377 GBA ROMs** (**1,708 header families**, **3,485 bounded screenshots**, **91 live VRAM tile sheets**, and **3,036 trace-guided Ghidra analyses**) in the interactive web browser:

- **Launch Full Corpus Browser:** **[https://jidoughost-tl.github.io/gbakit/](https://jidoughost-tl.github.io/gbakit/)**
- **Launch Offline Browser Workbench v2.1 (`gbakit v0.2.9` WASM):** **[https://jidoughost-tl.github.io/gbakit/workbench/](https://jidoughost-tl.github.io/gbakit/workbench/)**

**Browse by topic:** [Getting Started](Getting-Started) · [Browser Workbench v2.1 ↗](https://jidoughost-tl.github.io/gbakit/workbench/) · [Modding Showcase](Modding-Showcase) · [ROM Expansion & Classic NES Unlock](ROM-Expansion-and-Classic-NES-Unlock) · [Late-Game Saves & Unlocks](Late-Game-Saves) · [Audio Engines](Audio-Engines) (21 engines · 23 crates · 93.54%) · [Debug Menus](Debug-Menus) (88 patches + 9 error handlers) · [Button-Combo Cheats](Button-Combo-Cheats) (193) · [Non-Retail Cartridges](Non-Retail-Cartridges) (357 ROMs: 32 GBA Video · Kiosk · Factory Test · Aftermarket) · [Cartridge Hardware](Cartridge-Hardware) (78 titles) · [Link & Multiplayer](Link-Multiplayer) (3,082 titles · 5-mode link bridge incl. [Wireless RFU](Wireless-Adapter-RFU) · [Joybus](GameCube-Joybus) · [MultiBoot Museum](MultiBoot-Museum)) · [Save data](Save-Data) (1,451 embedded · 100.0% battery-backed · 1,316 with fields · 13 enriched flagships · 1,016 checksummed · 244 counterfactual proofs · 531 mapped) · [Common data formats](Common-Data-Formats) (132 formats · 70 studio modules · 25 flagship `gba.data.schema` packs · `formatkit-schema =0.2.3` · `gbakit table` · `rom-cartography-v16` · `58.348%` honest cartography · `39.454%` dark matter · `FormatKit =0.2.3`) · [Text & Fonts](Text-and-Fonts) · [Engine & SDK communities](Engine-SDK-Communities) (91) · [Hardware MMIO](Ghidra-Hardware-MMIO) · [Architecture](Architecture) · [`ghidra-gba` `v0.3.0` ↗](https://github.com/JidouGhost-TL/ghidra-gba)

## Featured Researched Games (1037 Titles)

Each game page includes screenshots, header/community metadata, BIOS asset counts, live VRAM/PRAM or DirectSound audio data, and links to detailed save-format maps where reverse-engineered.

Jump to: [A](#a) [B](#b) [C](#c) [D](#d) [E](#e) [F](#f) [G](#g) [H](#h) [I](#i) [J](#j) [K](#k) [L](#l) [M](#m) [N](#n) [O](#o) [P](#p) [R](#r) [S](#s) [T](#t) [U](#u) [V](#v) [W](#w) [X](#x) [Y](#y) [Z](#z)

### #

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [007 - Everything or Nothing](007-Everything-or-Nothing) | `BJBJ` | `comm-006` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [007 - NightFire](007-NightFire) | `A7OE` | `—` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [2 Disney Games - Disney Sports - Football + Disney Sports - Skateboarding](2-Disney-Games-Disney-Sports-Football-Disney-Sports-Skateboarding) | `BFBP` | `comm-009` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [2 Games in 1 - Rugrats - Go Wild + SpongeBob SquarePants - SuperSponge](2-Games-in-1-Rugrats-Go-Wild-SpongeBob-SquarePants-SuperSponge) | `BRSP` | `comm-005` | BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [2 Games in 1 - Scooby-Doo! - Mystery Mayhem + Scooby-Doo and the Cyber Chase](2-Games-in-1-Scooby-Doo-Mystery-Mayhem-Scooby-Doo-and-the-Cyber-Chase) | `BCVE` | `comm-015` | **Save format** · **📺 Joybus** · **💾 MultiBoot** |
| [2 Games in 1 - Sonic Battle + Sonic Pinball Party](2-Games-in-1-Sonic-Battle-Sonic-Pinball-Party) | `BW6P` | `comm-016` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [2 Games in 1 - Sonic Pinball Party + Columns Crown](2-Games-in-1-Sonic-Pinball-Party-Columns-Crown) | `BW8P` | `comm-016` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [2 Games in 1! - Dragon Ball Z - Buu's Fury + Dragon Ball GT - Transformation](2-Games-in-1-Dragon-Ball-Z-Buus-Fury-Dragon-Ball-GT-Transformation) | `BUFE` | `comm-024` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [2 in 1 - Asterix & Obelix - Bash Them All! + Asterix & Obelix XXL](2-in-1-Asterix-and-Obelix-Bash-Them-All-Asterix-and-Obelix-XXL) | `B2AP` | `comm-003` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [2 Jeux en 1 - Titeuf - Ze Gag Machine + Titeuf - Mega Compet](2-Jeux-en-1-Titeuf-Ze-Gag-Machine-Titeuf-Mega-Compet) | `BT5F` | `comm-003` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 Button Cheat** |
| [3 Game Pack! - Mouse Trap + Simon + Operation](3-Game-Pack-Mouse-Trap-Simon-Operation) | `B3OE` | `—` | **💾 MultiBoot** · **🎮 Button Cheat** |
| [3 Games in One! - Super Breakout + Millipede + Lunar Lander](3-Games-in-One-Super-Breakout-Millipede-Lunar-Lander) | `B62E` | `—` | **🎮 Button Cheat** |

### A

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Ace Lightning](Ace-Lightning) | `ALXP` | `comm-004` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Activision Anthology](Activision-Anthology) | `BAVE` | `comm-003` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Advance GTA](Advance-GTA) | `AG7J` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Advance Guardian Heroes](Advance-Guardian-Heroes) | `BGCE` | `comm-001` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Advance Wars](Advance-Wars) | `AWRE` | `comm-009` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **Text/Scene Deep-Dive** |
| [Advance Wars](Advance-Wars-AWRP) | `AWRP` | `comm-009` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** · **Late-Game Save** |
| [Advance Wars 2 - Black Hole Rising](Advance-Wars-2-Black-Hole-Rising) | `AW2E` | `comm-009` | **Save file + format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Adventure of Tokyo Disney Sea](Adventure-of-Tokyo-Disney-Sea) | `ADEJ` | `—` | **💾 MultiBoot** · **🎮 Button Cheat** |
| [Adventures of Jimmy Neutron Boy Genius, The - Attack of the Twonkies](Adventures-of-Jimmy-Neutron-Boy-Genius-The-Attack-of-the-Twonkies) | `BJYE` | `comm-023` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** |
| [Aero the Acro-Bat](Aero-the-Acro-Bat) | `AAOE` | `comm-002` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** |
| [AGB Aging Cartridge](AGB-Aging-Cartridge) | `TCHK` | `comm-001` | **Save file + format** · **📺 Joybus** · **🎮 4P Link** · **🔌 Factory / Dev Hardware Tool** |
| [AGS Aging Cartridge](AGS-Aging-Cartridge) | `TCHK` | `comm-001` | **📺 Joybus** · **🎮 4P Link** · **🔌 Factory / Dev Hardware Tool** |
| [AGS Aging Cartridge](AGS-Aging-Cartridge-TCHK) | `TCHK` | `comm-001` | **📺 Joybus** · **🎮 4P Link** · **🔌 Factory / Dev Hardware Tool** |
| [AGS Aging Cartridge](AGS-Aging-Cartridge-TCHK-2) | `TCHK` | `comm-001` | **📺 Joybus** · **🎮 4P Link** · **🔌 Factory / Dev Hardware Tool** |
| [AGS Aging Cartridge](AGS-Aging-Cartridge-TCHK-3) | `TCHK` | `comm-001` | **📺 Joybus** · **🎮 4P Link** · **🔌 Factory / Dev Hardware Tool** |
| [Aigle de Guerre, L'](Aigle-de-Guerre-L) | `ANPF` | `comm-011` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Mobile Adapter GB (CGB-005)** |
| [AirForce Delta Storm](AirForce-Delta-Storm) | `AAKE` | `comm-066` | **VRAM/PRAM probe** · **💾 MultiBoot** |
| [Aladdin](Aladdin) | `BADE` | `comm-076` | **Save format** · **Verified checksum** · **🎮 Button Cheat** |
| [Aladdin](Aladdin-BADE) | `BADE` | `comm-076` | **Save format** · **Verified checksum** · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Aladdin](Aladdin-BADP) | `BADP` | `comm-076` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Aladdin](Aladdin-AJ6J) | `AJ6J` | `comm-076` | **Save file + format** · **Verified checksum** · **VRAM/PRAM probe** · **💾 MultiBoot** |
| [All-Star Baseball 2004](All-Star-Baseball-2004) | `AA3E` | `comm-009` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [All-Star Baseball 2004](All-Star-Baseball-2004-ASNB) | `ASNB` | `comm-009` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [All-Star Baseball 2004 Featuring Derek Jeter](All-Star-Baseball-2004-Featuring-Derek-Jeter) | `AA7E` | `comm-009` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Angel Collection - Mezase! Gakuen no Fashion Leader](Angel-Collection-Mezase-Gakuen-no-Fashion-Leader) | `AFNJ` | `comm-018` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Angelique](Angelique) | `AAGJ` | `comm-013` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Animal Mania - Dokidoki Aishou Check](Animal-Mania-Dokidoki-Aishou-Check) | `AANJ` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Animal Yokochou - Doki Doki Shinkyuu Shiken! no Maki](Animal-Yokochou-Doki-Doki-Shinkyuu-Shiken-no-Maki) | `BAXJ` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Enhanced (Logo)** |
| [Ant Bully, The](Ant-Bully-The) | `BUYE` | `comm-015` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Ao-Zora to Nakama-tachi - Yume no Bouken](Ao-Zora-to-Nakama-tachi-Yume-no-Bouken) | `AAZJ` | `comm-018` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Army Men Advance](Army-Men-Advance) | `ASAE` | `comm-002` | BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Arthur and the Invisibles](Arthur-and-the-Invisibles) | `B2NE` | `comm-003` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Ashita no Joe - Makka ni Moeagare!](Ashita-no-Joe-Makka-ni-Moeagare) | `BAMJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Enhanced (Logo)** |
| [ATV - Quad Power Racing](ATV-Quad-Power-Racing) | `AQRE` | `comm-023` | **VRAM/PRAM probe** · **💾 MultiBoot** |

### B

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Babar to the Rescue](Babar-to-the-Rescue) | `BBVE` | `comm-006` | **Save format** · **DirectSound (1 samples)** · BIOS assets · **💾 MultiBoot** |
| [Backyard Baseball](Backyard-Baseball) | `ACKE` | `comm-053` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Backyard Basketball](Backyard-Basketball) | `AYBE` | `comm-003` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Backyard Sports - Basketball 2007](Backyard-Sports-Basketball-2007) | `BB7E` | `comm-003` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Banjo-Pilot](Banjo-Pilot) | `BAJE` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Barbie as The Island Princess](Barbie-as-The-Island-Princess) | `BBNE` | `comm-088` | **Save format** · **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Barbie Diaries, The - High School Mystery](Barbie-Diaries-The-High-School-Mystery) | `BBIE` | `comm-031` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Barnyard](Barnyard) | `BBYX` | `comm-003` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Baseball Advance](Baseball-Advance) | `ABPE` | `comm-068` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [BB Ball](BB-Ball) | `A8LJ` | `comm-001` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Best Friends - Hunde & Katzen](Best-Friends-Hunde-and-Katzen) | `BHBP` | `comm-006` | **Save file + format** · **💾 MultiBoot** |
| [Beyblade G-Revolution](Beyblade-G-Revolution) | `BB2E` | `comm-017` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Bibi und Tina - Ferien auf dem Martinshof](Bibi-und-Tina-Ferien-auf-dem-Martinshof) | `BUXD` | `comm-007` | **Save format** · **📺 Joybus** · **🎮 4P Link** |
| [Biene Maja, Die - Klatschmohnwiese in Gefahr](Biene-Maja-Die-Klatschmohnwiese-in-Gefahr) | `BKFX` | `comm-006` | **Save format** |
| [Big Mutha Truckers](Big-Mutha-Truckers) | `B63P` | `comm-002` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Bionicle - Matoran Adventures](Bionicle-Matoran-Adventures) | `A5AE` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Bionicle - Maze of Shadows](Bionicle-Maze-of-Shadows) | `BILE` | `comm-003` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Bionicle Heroes](Bionicle-Heroes) | `BIHP` | `comm-006` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [bit Generations - Boundish](bit-Generations-Boundish) | `BVDJ` | `comm-091` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [bit Generations - Coloris](bit-Generations-Coloris) | `BVAJ` | `comm-001` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 Game Boy Player Enhanced (Logo)** |
| [bit Generations - Dialhex](bit-Generations-Dialhex) | `BVBJ` | `comm-090` | **VRAM/PRAM probe** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [bit Generations - Digidrive](bit-Generations-Digidrive) | `BVHJ` | `comm-002` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [bit Generations - Orbital](bit-Generations-Orbital) | `BVEJ` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🔌 Game Boy Player Enhanced (Logo)** |
| [Black Belt Challenge](Black-Belt-Challenge) | `AB6P` | `—` | **Save format** · **💾 MultiBoot** |
| [Black Black - Bura Bura](Black-Black-Bura-Bura) | `AWEJ` | `—` | **💾 MultiBoot** · **🎮 Button Cheat** |
| [Blackthorne](Blackthorne) | `AQXE` | `comm-002` | **Save format** |
| [Blender Bros.](Blender-Bros) | `ABRE` | `comm-010` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Boktai - The Sun Is in Your Hand](Boktai-The-Sun-Is-in-Your-Hand) | `A3IJ` | `comm-010` | BIOS assets · **⏰ Real-Time Clock (RTC)** · **☀️ Solar Sensor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Boktai - The Sun Is in Your Hand](Boktai-The-Sun-Is-in-Your-Hand-U3IE) | `U3IE` | `—` | **⏰ Real-Time Clock (RTC)** · **☀️ Solar Sensor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Boktai - The Sun Is in Your Hand](Boktai-The-Sun-Is-in-Your-Hand-U3IP) | `U3IP` | `—` | **⏰ Real-Time Clock (RTC)** · **☀️ Solar Sensor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Boktai 2 - Solar Boy Django](Boktai-2-Solar-Boy-Django) | `U32E` | `—` | **⏰ Real-Time Clock (RTC)** · **☀️ Solar Sensor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Boktai 2 - Solar Boy Django](Boktai-2-Solar-Boy-Django-U32P) | `U32P` | `—` | **⏰ Real-Time Clock (RTC)** · **☀️ Solar Sensor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Bokura no Taiyou - Taiyou Action RPG](Bokura-no-Taiyou-Taiyou-Action-RPG) | `U3IJ` | `—` | **⏰ Real-Time Clock (RTC)** · **☀️ Solar Sensor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Bomberman Jetters - Game Collection](Bomberman-Jetters-Game-Collection) | `BOMJ` | `comm-016` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Bomberman Max 2 - Blue Advance](Bomberman-Max-2-Blue-Advance) | `AMHE` | `comm-079` | **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Bomberman Max 2 - Blue Advance](Bomberman-Max-2-Blue-Advance-AMHP) | `AMHP` | `comm-079` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Bomberman Max 2 - Red Advance](Bomberman-Max-2-Red-Advance) | `AMYP` | `comm-079` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Bookworm](Bookworm) | `BKWE` | `comm-003` | **DirectSound (6 samples)** · **💾 MultiBoot** |
| [Bouken Yuuki Pluster World - Pluston GP](Bouken-Yuuki-Pluster-World-Pluston-GP) | `A2PJ` | `comm-010` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Boukyaku no Senritsu](Boukyaku-no-Senritsu) | `BBSJ` | `—` | **Save format** · **💾 MultiBoot** |
| [Boulder Dash EX](Boulder-Dash-EX) | `ABDE` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Boulder Dash EX](Boulder-Dash-EX-ABDP) | `ABDP` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Bratz](Bratz) | `A2RE` | `comm-020` | **Save file + format** · **Verified checksum** · **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Bratz - Rock Angelz](Bratz-Rock-Angelz) | `BRRE` | `comm-001` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Breath of Fire](Breath-of-Fire) | `ABFE` | `comm-067` | **Save file + format** · BIOS assets · **🎮 4P Link** · **🎮 Button Cheat** |
| [Breath of Fire II](Breath-of-Fire-II) | `AB2E` | `comm-067` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Brother Bear](Brother-Bear) | `BBRE` | `comm-005` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Bubble Bobble - Old & New](Bubble-Bobble-Old-and-New) | `A2BJ` | `comm-002` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |

### C

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Cabbage Patch Kids - The Patch Puppy Rescue](Cabbage-Patch-Kids-The-Patch-Puppy-Rescue) | `BCGP` | `comm-015` | **Save format** · **💾 MultiBoot** |
| [Card e-Reader](Card-e-Reader) | `PEAJ` | `—` | **💾 MultiBoot** · **🔌 e-Reader Firmware** |
| [Card e-Reader+](Card-e-Reader-PSAJ) | `PSAJ` | `—` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Firmware** |
| [Cardcaptor Sakura - Sakura Card de Mini Game](Cardcaptor-Sakura-Sakura-Card-de-Mini-Game) | `BK3J` | `comm-034` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Cardcaptor Sakura - Sakura Card Hen - Sakura to Card to Otomodachi](Cardcaptor-Sakura-Sakura-Card-Hen-Sakura-to-Card-to-Otomodachi) | `BKSJ` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Carrera Power Slide](Carrera-Power-Slide) | `AEDP` | `comm-004` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Cars](Cars) | `BCAE` | `comm-004` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Casper](Casper) | `ACSE` | `comm-020` | BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Castlevania - Aria of Sorrow](Castlevania-Aria-of-Sorrow) | `A2CE` | `comm-048` | **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** · **Text/Scene Deep-Dive** |
| [Castlevania - Aria of Sorrow](Castlevania-Aria-of-Sorrow-A2CE) | `A2CE` | `comm-048` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** · **Text/Scene Deep-Dive** |
| [Castlevania - Aria of Sorrow](Castlevania-Aria-of-Sorrow-A2CP) | `A2CP` | `comm-048` | **Save file + format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Castlevania - Byakuya no Concerto](Castlevania-Byakuya-no-Concerto) | `ACHJ` | `comm-048` | **Save file + format** · **💾 MultiBoot** |
| [Castlevania - Circle of the Moon](Castlevania-Circle-of-the-Moon) | `AAME` | `comm-009` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **Late-Game Save** |
| [Castlevania - Harmony of Dissonance](Castlevania-Harmony-of-Dissonance) | `ACHE` | `comm-048` | BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Castlevania - Harmony of Dissonance](Castlevania-Harmony-of-Dissonance-BCHE) | `BCHE` | `comm-015` | **Save format** · **Verified checksum** |
| [Castlevania Double Pack](Castlevania-Double-Pack) | `BXKE` | `comm-048` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Catz](Catz) | `AN3E` | `comm-002` | **Save format** · BIOS assets · **🎮 4P Link** |
| [Charlie and the Chocolate Factory](Charlie-and-the-Chocolate-Factory) | `BCFE` | `comm-029` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Charlotte's Web](Charlottes-Web) | `BCJE` | `comm-029` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Chicken Shoot](Chicken-Shoot) | `B6FE` | `comm-087` | **VRAM/PRAM probe** · **DirectSound (2 samples)** · **💾 MultiBoot** · **🎮 4P Link** |
| [Chocobo Land - A Game of Dice](Chocobo-Land-A-Game-of-Dice) | `A5BJ` | `—` | **Save format** · **💾 MultiBoot** |
| [Choro Q Advance 2](Choro-Q-Advance-2) | `AQ2J` | `comm-011` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Chronicles of Narnia, The - The Lion, the Witch and the Wardrobe](Chronicles-of-Narnia-The-The-Lion-the-Witch-and-the-Wardrobe) | `B2WE` | `comm-006` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Cinderella - Magical Dreams](Cinderella-Magical-Dreams) | `BCDP` | `comm-020` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Cinnamoroll - Koko ni Iru yo](Cinnamoroll-Koko-ni-Iru-yo) | `BPSJ` | `comm-010` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Classic NES Series - Bomberman](Classic-NES-Series-Bomberman) | `FBME` | `—` | **Save format** · **💾 MultiBoot** |
| [Classic NES Series - Castlevania](Classic-NES-Series-Castlevania) | `FADE` | `—` | **Save format** · **💾 MultiBoot** |
| [Classic NES Series - Donkey Kong](Classic-NES-Series-Donkey-Kong) | `FDKE` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Classic NES Series - Dr. Mario](Classic-NES-Series-Dr-Mario) | `FDME` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Classic NES Series - Excitebike](Classic-NES-Series-Excitebike) | `FEBE` | `—` | **Save format** · **💾 MultiBoot** |
| [Classic NES Series - Ice Climber](Classic-NES-Series-Ice-Climber) | `FICE` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Classic NES Series - Metroid](Classic-NES-Series-Metroid) | `FMRE` | `—` | **Save format** · **💾 MultiBoot** |
| [Classic NES Series - Pac-Man](Classic-NES-Series-Pac-Man) | `FP7E` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Classic NES Series - Super Mario Bros.](Classic-NES-Series-Super-Mario-Bros) | `FSME` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Classic NES Series - Xevious](Classic-NES-Series-Xevious) | `FXVE` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Classic NES Series - Zelda II - The Adventure of Link](Classic-NES-Series-Zelda-II-The-Adventure-of-Link) | `FLBE` | `—` | **Save format** · **💾 MultiBoot** |
| [Colin McRae Rally 2.0](Colin-McRae-Rally-2-0) | `ACME` | `comm-070` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Combo Pack - Sonic Advance + Sonic Pinball Party](Combo-Pack-Sonic-Advance-Sonic-Pinball-Party) | `BW5E` | `comm-016` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Contra Advance - The Alien Wars EX](Contra-Advance-The-Alien-Wars-EX) | `AAWE` | `—` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Crash & Spyro Super Pack Volume 2](Crash-and-Spyro-Super-Pack-Volume-2) | `B52P` | `comm-003` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Crash & Spyro Superpack - Spyro Orange - The Cortex Conspiracy + Crash Bandicoot Purple - Ripto's Rampage](Crash-and-Spyro-Superpack-Spyro-Orange-The-Cortex-Conspiracy-Crash-Bandicoot-Purple-Riptos-Rampage) | `B53E` | `comm-005` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Crash Bandicoot - The Huge Adventure](Crash-Bandicoot-The-Huge-Adventure) | `ACQE` | `comm-008` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Crash Bandicoot Purple - Ripto's Rampage](Crash-Bandicoot-Purple-Riptos-Rampage) | `BD4E` | `comm-005` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **Late-Game Save** |
| [Crash Nitro Kart](Crash-Nitro-Kart) | `BCNE` | `comm-005` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Crash of the Titans](Crash-of-the-Titans) | `BQCE` | `comm-006` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** |
| [Crayon Shin-chan - Arashi o Yobu Cinemaland no Daibouken!](Crayon-Shin-chan-Arashi-o-Yobu-Cinemaland-no-Daibouken) | `BKCJ` | `comm-021` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Crayon Shin-chan - Densetsu o Yobu Omake no Miyako Shockgaan!](Crayon-Shin-chan-Densetsu-o-Yobu-Omake-no-Miyako-Shockgaan) | `BC2J` | `comm-021` | BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Crazy Chase](Crazy-Chase) | `ACCE` | `comm-035` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [Crazy Taxi - Catch a Ride](Crazy-Taxi-Catch-a-Ride) | `A3CE` | `comm-060` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [Croket! - Yume no Banker Survival!](Croket-Yume-no-Banker-Survival) | `A6CJ` | `comm-001` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Croket! 4 - Bank no Mori no Mamorigami](Croket-4-Bank-no-Mori-no-Mamorigami) | `BK4J` | `comm-001` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Crushed Baseball](Crushed-Baseball) | `BCBE` | `comm-006` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Cubix - Robots for Everyone - Clash 'N Bash](Cubix-Robots-for-Everyone-Clash-N-Bash) | `ACXE` | `comm-025` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |

### D

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Dai-mahjong.](Dai-mahjong) | `AHMJ` | `comm-075` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Daisenryaku for Game Boy Advance](Daisenryaku-for-Game-Boy-Advance) | `ADSJ` | `comm-009` | **Save format** · BIOS assets · **🎮 4P Link** · **🔌 Mobile Adapter GB (CGB-005)** |
| [Dancing Sword - Senkou](Dancing-Sword-Senkou) | `A9SJ` | `—` | **Save format** · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Danny Phantom - The Ultimate Enemy](Danny-Phantom-The-Ultimate-Enemy) | `BUEE` | `comm-001` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Dead to Rights](Dead-to-Rights) | `BDEE` | `comm-008` | **DirectSound (1 samples)** · **💾 MultiBoot** |
| [Defender of the Crown](Defender-of-the-Crown) | `ADHE` | `comm-003` | BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [DemiKids - Light Version](DemiKids-Light-Version) | `AL4E` | `comm-002` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Densetsu no Stafy 2](Densetsu-no-Stafy-2) | `AVFJ` | `—` | **Save format** · **💾 MultiBoot** |
| [Densetsu no Stafy 3](Densetsu-no-Stafy-3) | `B3DJ` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Derby Stallion Advance](Derby-Stallion-Advance) | `A8PJ` | `comm-063` | **Save format** · **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Di Gi Charat - DigiCommunication](Di-Gi-Charat-DigiCommunication) | `A3OJ` | `comm-050` | **Save format** · **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Diadroids World - Evil Teikoku no Yabou](Diadroids-World-Evil-Teikoku-no-Yabou) | `ADDJ` | `—` | **Save file + format** · **Verified checksum** · **📺 Joybus** |
| [Diddy Kong Pilot](Diddy-Kong-Pilot) | `RARE` | `comm-002` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Digimon - Battle Spirit](Digimon-Battle-Spirit) | `A8SP` | `comm-011` | **Save file + format** · **Verified checksum** |
| [Digimon - Battle Spirit 2](Digimon-Battle-Spirit-2) | `BDSP` | `comm-011` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Digimon Racing](Digimon-Racing) | `BDGE` | `comm-006` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Digimon Racing](Digimon-Racing-BDGP) | `BDGP` | `comm-006` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Digimon Racing](Digimon-Racing-BDJJ) | `BDJJ` | `comm-006` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Disney Princess - Royal Adventure](Disney-Princess-Royal-Adventure) | `BQNP` | `comm-088` | **Save format** · **💾 MultiBoot** |
| [Disney Sports - Basketball](Disney-Sports-Basketball) | `A2AE` | `comm-009` | **Save file + format** · **Verified checksum** · **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Disney Sports - Motocross](Disney-Sports-Motocross) | `AOME` | `comm-016` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Disney Sports - Snowboarding](Disney-Sports-Snowboarding) | `A5DE` | `comm-009` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Disney Sports - Soccer](Disney-Sports-Soccer) | `A6DE` | `comm-009` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Disney's Party](Disneys-Party) | `BD8E` | `comm-016` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [DK - King of Swing](DK-King-of-Swing) | `BBKP` | `comm-001` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Dogz](Dogz) | `B82E` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Dogz - Fashion](Dogz-Fashion) | `BFEP` | `comm-018` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Dokodemo Taikyoku - Yakuman Advance](Dokodemo-Taikyoku-Yakuman-Advance) | `AYAJ` | `comm-002` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Donkey Kong Country](Donkey-Kong-Country) | `A5NE` | `comm-002` | **Save format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Donkey Kong Country 2](Donkey-Kong-Country-2) | `B2DE` | `comm-002` | **Save format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Donkey Kong Country 3](Donkey-Kong-Country-3) | `BDQE` | `comm-002` | **Save format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** |
| [Doom](Doom) | `ADME` | `—` | **📺 Joybus** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Doom II](Doom-II) | `A9DE` | `comm-008` | **Save format** · **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Doraemon - Dokodemo Walker](Doraemon-Dokodemo-Walker) | `ADPJ` | `comm-054` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Doraemon - Midori no Wakusei Dokidoki Daikyuushutsu!](Doraemon-Midori-no-Wakusei-Dokidoki-Daikyuushutsu) | `ADRJ` | `comm-004` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Mobile Adapter GB (CGB-005)** |
| [Double Dragon Advance](Double-Dragon-Advance) | `BDDE` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Dr. Seuss' The Cat in the Hat](Dr-Seuss-The-Cat-in-the-Hat) | `AQTE` | `comm-003` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Dr. Sudoku](Dr-Sudoku) | `BUOE` | `comm-057` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Dragon Ball - Advance Adventure](Dragon-Ball-Advance-Adventure) | `BDVJ` | `comm-016` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Dragon Ball - Advance Adventure](Dragon-Ball-Advance-Adventure-BDVK) | `BDVK` | `comm-016` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Dragon Ball - Advanced Adventure](Dragon-Ball-Advanced-Adventure) | `BDVE` | `comm-016` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Dragon Ball - Advanced Adventure](Dragon-Ball-Advanced-Adventure-BDVP) | `BDVP` | `comm-016` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Dragon Ball - Advanced Adventure](Dragon-Ball-Advanced-Adventure-BDVP-2) | `BDVP` | `comm-016` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Dragon Ball Z - Bukuu Tougeki](Dragon-Ball-Z-Bukuu-Tougeki) | `AZJJ` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Dragon Ball Z - Buu's Fury](Dragon-Ball-Z-Buus-Fury) | `BDBE` | `comm-003` | **Save format** · **Verified checksum** · **🎮 Button Cheat** |
| [Dragon Ball Z - Buu's Fury](Dragon-Ball-Z-Buus-Fury-BG3E) | `BG3E` | `comm-024` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Dragon Ball Z - Collectible Card Game](Dragon-Ball-Z-Collectible-Card-Game) | `ADZE` | `—` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Dragon Ball Z - Supersonic Warriors](Dragon-Ball-Z-Supersonic-Warriors) | `AZJE` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Dragon Ball Z - Taiketsu](Dragon-Ball-Z-Taiketsu) | `BDBE` | `comm-003` | BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Dragon Ball Z - The Legacy of Goku](Dragon-Ball-Z-The-Legacy-of-Goku) | `ALGE` | `comm-024` | BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Dragon Ball Z - The Legacy of Goku II](Dragon-Ball-Z-The-Legacy-of-Goku-II) | `ALFE` | `comm-024` | **VRAM/PRAM probe** · **📺 Joybus** · **💾 MultiBoot** |
| [Dragon Ball Z - The Legacy of Goku II](Dragon-Ball-Z-The-Legacy-of-Goku-II-B2LE) | `B2LE` | `comm-003` | **Save format** · **Verified checksum** |
| [Dragon Ball Z - The Legacy of Goku II](Dragon-Ball-Z-The-Legacy-of-Goku-II-ALFP) | `ALFP` | `comm-024` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** |
| [Dragon Quest Monsters - Caravan Heart](Dragon-Quest-Monsters-Caravan-Heart) | `A9HJ` | `comm-065` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [Drake & Josh](Drake-and-Josh) | `AJYE` | `comm-015` | **VRAM/PRAM probe** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Drill Dozer](Drill-Dozer) | `V49E` | `—` | **📳 Rumble Motor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Drill Dozer](Drill-Dozer-V49P) | `V49P` | `—` | **📳 Rumble Motor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Driv3r](Driv3r) | `B3RE` | `comm-003` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** |
| [Driven](Driven) | `ADVE` | `comm-071` | **Save format** · **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Driver 2 Advance](Driver-2-Advance) | `ADUE` | `comm-036` | **Save format** · **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [Droopy's Tennis Open](Droopys-Tennis-Open) | `AD7P` | `comm-003` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Duel Masters - Sempai Legends](Duel-Masters-Sempai-Legends) | `AA9E` | `comm-003` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Dynasty Warriors Advance](Dynasty-Warriors-Advance) | `B36E` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |

### E

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [e-Reader](e-Reader) | `PSAE` | `—` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Firmware** |
| [E.T. - The Extra-Terrestrial](E-T-The-Extra-Terrestrial) | `AETE` | `comm-072` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Earthworm Jim](Earthworm-Jim) | `AEJE` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Ed, Edd n Eddy - Jawbreakers!](Ed-Edd-n-Eddy-Jawbreakers) | `AE3E` | `comm-001` | **Save format** · BIOS assets |
| [Ed, Edd n Eddy - The Mis-Edventures](Ed-Edd-n-Eddy-The-Mis-Edventures) | `BEDE` | `comm-015` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Ed, Edd n Eddy - The Mis-Edventures](Ed-Edd-n-Eddy-The-Mis-Edventures-BEDP) | `BEDP` | `comm-015` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Elemix!](Elemix) | `AEKJ` | `—` | **Save format** |
| [Eragon](Eragon) | `BENP` | `comm-006` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Erementar Gerad - Tozasareshi Uta](Erementar-Gerad-Tozasareshi-Uta) | `BEJJ` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🔌 Game Boy Player Enhanced (Logo)** |
| [ESPN Great Outdoor Games - Bass 2002](ESPN-Great-Outdoor-Games-Bass-2002) | `AMGE` | `comm-002` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [ESPN Winter X-Games Snowboarding 2002](ESPN-Winter-X-Games-Snowboarding-2002) | `AWXE` | `comm-002` | **Save format** · **💾 MultiBoot** |
| [ESPN X-Games Skateboarding](ESPN-X-Games-Skateboarding) | `AXSP` | `comm-004` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [EX Monopoly](EX-Monopoly) | `AMOJ` | `comm-002` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Mobile Adapter GB (CGB-005)** |
| [EX Monopoly](EX-Monopoly-AMOJ) | `AMOJ` | `comm-002` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Mobile Adapter GB (CGB-005)** |
| [Exciting Bass](Exciting-Bass) | `AMGJ` | `comm-002` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Mobile Adapter GB (CGB-005)** |
| [Extreme Skate Adventure](Extreme-Skate-Adventure) | `BESE` | `comm-005` | **Save format** · **📺 Joybus** · **💾 MultiBoot** |
| [EZ-Talk - Shokyuu Hen 1](EZ-Talk-Shokyuu-Hen-1) | `A22J` | `comm-011` | **Save file + format** · **Verified checksum** · **VRAM/PRAM probe** · **💾 MultiBoot** |

### F

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [F-Zero - Climax](F-Zero-Climax) | `BFTJ` | `comm-011` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [F-Zero - Climax](F-Zero-Climax-BFTJ) | `BFTJ` | `comm-011` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [F-Zero - Falcon Densetsu](F-Zero-Falcon-Densetsu) | `BFZJ` | `comm-011` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** · **Late-Game Save** |
| [F-Zero - GP Legend](F-Zero-GP-Legend) | `BFZE` | `comm-011` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** · **🎮 Button Cheat** |
| [F-Zero - GP Legend](F-Zero-GP-Legend-BFZE) | `BFZE` | `comm-011` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Nintendo Netcard (e-Reader Proto)** · **🎮 Button Cheat** |
| [F-Zero - GP Legend](F-Zero-GP-Legend-BFZE-2) | `BFZE` | `comm-011` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Nintendo Netcard (e-Reader Proto)** · **🎮 Button Cheat** |
| [F-Zero - GP Legend](F-Zero-GP-Legend-BFZE-3) | `BFZE` | `comm-011` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Nintendo Netcard (e-Reader Proto)** · **🎮 Button Cheat** |
| [F-Zero - GP Legend](F-Zero-GP-Legend-BFZE-4) | `BFZE` | `comm-011` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Nintendo Netcard (e-Reader Proto)** · **🎮 Button Cheat** |
| [F-Zero - GP Legend](F-Zero-GP-Legend-BFZE-5) | `BFZE` | `comm-011` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Nintendo Netcard (e-Reader Proto)** · **🎮 Button Cheat** |
| [F-Zero - GP Legend](F-Zero-GP-Legend-BFZE-6) | `BFZE` | `comm-011` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Nintendo Netcard (e-Reader Proto)** · **🎮 Button Cheat** |
| [F-Zero - GP Legend](F-Zero-GP-Legend-BFZE-7) | `BFZE` | `comm-011` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Nintendo Netcard (e-Reader Proto)** · **🎮 Button Cheat** |
| [F-Zero - GP Legend](F-Zero-GP-Legend-BFZE-8) | `BFZE` | `comm-011` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Nintendo Netcard (e-Reader Proto)** · **🎮 Button Cheat** |
| [F-Zero - GP Legend](F-Zero-GP-Legend-BFZE-9) | `BFZE` | `comm-011` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** · **🎮 Button Cheat** |
| [F-Zero - GP Legend](F-Zero-GP-Legend-BFZE-10) | `BFZE` | `comm-011` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Nintendo Netcard (e-Reader Proto)** · **🎮 Button Cheat** |
| [F-Zero - GP Legend](F-Zero-GP-Legend-BFZE-11) | `BFZE` | `comm-011` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Nintendo Netcard (e-Reader Proto)** · **🎮 Button Cheat** |
| [F-Zero - GP Legend](F-Zero-GP-Legend-BFZE-12) | `BFZE` | `comm-011` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Nintendo Netcard (e-Reader Proto)** · **🎮 Button Cheat** |
| [F-Zero - GP Legend](F-Zero-GP-Legend-BFZE-13) | `BFZE` | `comm-011` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Nintendo Netcard (e-Reader Proto)** · **🎮 Button Cheat** |
| [F-Zero - GP Legend](F-Zero-GP-Legend-BFZE-14) | `BFZE` | `comm-011` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Nintendo Netcard (e-Reader Proto)** · **🎮 Button Cheat** |
| [F-Zero - GP Legend](F-Zero-GP-Legend-BFZP) | `BFZP` | `comm-011` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [F-Zero - GP Legend](F-Zero-GP-Legend-BFZP-2) | `BFZP` | `comm-011` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [F-Zero - Maximum Velocity](F-Zero-Maximum-Velocity) | `AFZE` | `comm-011` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Famicom Mini - Dai-2-ji Super Robot Taisen](Famicom-Mini-Dai-2-ji-Super-Robot-Taisen) | `FSRJ` | `—` | **Save format** |
| [Famicom Mini 01 - Super Mario Bros.](Famicom-Mini-01-Super-Mario-Bros) | `FSMJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 02 - Donkey Kong](Famicom-Mini-02-Donkey-Kong) | `FDKJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 03 - Ice Climber](Famicom-Mini-03-Ice-Climber) | `FICJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 05 - Zelda no Densetsu 1 - The Hyrule Fantasy](Famicom-Mini-05-Zelda-no-Densetsu-1-The-Hyrule-Fantasy) | `FZLJ` | `—` | **Save format** |
| [Famicom Mini 06 - Pac-Man](Famicom-Mini-06-Pac-Man) | `FPMJ` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 07 - Xevious](Famicom-Mini-07-Xevious) | `FXVJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 08 - Mappy](Famicom-Mini-08-Mappy) | `FMPJ` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 10 - Star Soldier](Famicom-Mini-10-Star-Soldier) | `FSOJ` | `—` | **Save format** |
| [Famicom Mini 11 - Mario Bros.](Famicom-Mini-11-Mario-Bros) | `FMBJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 12 - Clu Clu Land](Famicom-Mini-12-Clu-Clu-Land) | `FCLJ` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 13 - Balloon Fight](Famicom-Mini-13-Balloon-Fight) | `FBFJ` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 14 - Wrecking Crew](Famicom-Mini-14-Wrecking-Crew) | `FWCJ` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 15 - Dr. Mario](Famicom-Mini-15-Dr-Mario) | `FDMJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 16 - Dig Dug](Famicom-Mini-16-Dig-Dug) | `FDDJ` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 17 - Takahashi Meijin no Bouken-jima](Famicom-Mini-17-Takahashi-Meijin-no-Bouken-jima) | `FTBJ` | `—` | **Save format** · **💾 MultiBoot** |
| [Famicom Mini 18 - Makaimura](Famicom-Mini-18-Makaimura) | `FMKJ` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 19 - Twin Bee](Famicom-Mini-19-Twin-Bee) | `FTWJ` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 20 - Ganbare Goemon! - Karakuri Douchuu](Famicom-Mini-20-Ganbare-Goemon-Karakuri-Douchuu) | `FGGJ` | `—` | **Save format** · **💾 MultiBoot** |
| [Famicom Mini 22 - Nazo no Murasame Jou](Famicom-Mini-22-Nazo-no-Murasame-Jou) | `FNMJ` | `—` | **Save format** · **💾 MultiBoot** |
| [Famicom Mini 24 - Hikari Shinwa - Palthena no Kagami](Famicom-Mini-24-Hikari-Shinwa-Palthena-no-Kagami) | `FPTJ` | `—` | **Save format** · **💾 MultiBoot** |
| [Famicom Mini 26 - Famicom Mukashibanashi - Shin Onigashima - Zen, Kouhen](Famicom-Mini-26-Famicom-Mukashibanashi-Shin-Onigashima-Zen-Kouhen) | `FFMJ` | `—` | **Save format** · **💾 MultiBoot** |
| [Famicom Mini 27 - Famicom Tantei Club - Kieta Koukeisha - Zen, Kouhen](Famicom-Mini-27-Famicom-Tantei-Club-Kieta-Koukeisha-Zen-Kouhen) | `FTKJ` | `—` | **Save format** · **💾 MultiBoot** |
| [Famicom Mini 28 - Famicom Tantei Club Part II - Ushiro ni Tatsu Shoujo - Zen, Kouhen](Famicom-Mini-28-Famicom-Tantei-Club-Part-II-Ushiro-ni-Tatsu-Shoujo-Zen-Kouhen) | `FTUJ` | `—` | **Save format** · **💾 MultiBoot** |
| [Famicom Mini 30 - SD Gundam World - Gachapon Senshi Scramble Wars](Famicom-Mini-30-SD-Gundam-World-Gachapon-Senshi-Scramble-Wars) | `FSDJ` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini Collection](Famicom-Mini-Collection) | `FICC` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Family Tennis Advance](Family-Tennis-Advance) | `AATJ` | `comm-013` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Fantastic 4](Fantastic-4) | `BF4E` | `comm-008` | **DirectSound (9 samples)** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Fantastic 4](Fantastic-4-BF4P) | `BF4P` | `comm-008` | **Save format** · **DirectSound (9 samples)** · **💾 MultiBoot** · **🎮 4P Link** |
| [Fantastic 4](Fantastic-4-BF4X) | `BF4X` | `comm-008` | **DirectSound (9 samples)** · **💾 MultiBoot** · **🎮 4P Link** |
| [Fantastic 4 - Flame On](Fantastic-4-Flame-On) | `BH4E` | `comm-008` | **Save format** · **DirectSound (5 samples)** · **💾 MultiBoot** · **🎮 4P Link** |
| [Fantastic 4 - Flame On](Fantastic-4-Flame-On-BH4P) | `BH4P` | `comm-008` | **DirectSound (5 samples)** · **💾 MultiBoot** · **🎮 4P Link** |
| [Fantastici 4, I](Fantastici-4-I) | `BF4I` | `comm-008` | **DirectSound (9 samples)** · **💾 MultiBoot** · **🎮 4P Link** |
| [Field of Nine - Digital Edition 2001](Field-of-Nine-Digital-Edition-2001) | `AF9J` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [FILA Decathlon](FILA-Decathlon) | `AFLP` | `comm-008` | **Save format** · BIOS assets · **🎮 4P Link** |
| [Final Fantasy I & II - Dawn of Souls](Final-Fantasy-I-and-II-Dawn-of-Souls) | `BFFE` | `—` | **Save format** · **Verified checksum** · **🎮 Button Cheat** |
| [Final Fantasy I & II - Dawn of Souls](Final-Fantasy-I-and-II-Dawn-of-Souls-BFFE) | `BFFE` | `—` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Final Fantasy IV Advance](Final-Fantasy-IV-Advance) | `BZ4E` | `—` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** |
| [Final Fantasy Tactics Advance](Final-Fantasy-Tactics-Advance) | `AFXE` | `comm-002` | **Save file + format** · BIOS assets · **💾 MultiBoot** · **Text/Scene Deep-Dive** |
| [Final Fantasy V Advance](Final-Fantasy-V-Advance) | `BZ5E` | `—` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** |
| [Final Fantasy VI Advance](Final-Fantasy-VI-Advance) | `BZ6E` | `—` | **Save format** · **Verified checksum** · **💾 MultiBoot** |
| [Final Fight One](Final-Fight-One) | `AFFE` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** · **Late-Game Save** |
| [Final Fire Pro Wrestling - Yume no Dantai Unei!](Final-Fire-Pro-Wrestling-Yume-no-Dantai-Unei) | `AFWJ` | `comm-009` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Fire Emblem](Fire-Emblem) | `AE7E` | `—` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **Late-Game Save** |
| [Fire Emblem - Fuuin no Tsurugi](Fire-Emblem-Fuuin-no-Tsurugi) | `AFEJ` | `comm-009` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Fire Emblem - Rekka no Ken](Fire-Emblem-Rekka-no-Ken) | `AFEJ` | `comm-009` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Fire Emblem - The Sacred Stones](Fire-Emblem-The-Sacred-Stones) | `BE8E` | `—` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **Text/Scene Deep-Dive** · **Late-Game Save** |
| [Fire Emblem - The Sacred Stones](Fire-Emblem-The-Sacred-Stones-BE8E) | `BE8E` | `—` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **Text/Scene Deep-Dive** · **Late-Game Save** |
| [Fire Pro Wrestling](Fire-Pro-Wrestling) | `AFPE` | `comm-009` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Fire Pro Wrestling 2](Fire-Pro-Wrestling-2) | `AFYE` | `comm-009` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Formation Soccer 2002](Formation-Soccer-2002) | `AFMJ` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Franklin the Turtle](Franklin-the-Turtle) | `BFKP` | `comm-006` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Franklin's Great Adventures](Franklins-Great-Adventures) | `BFLP` | `comm-006` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Frogger - Mahou no Kuni no Daibouken](Frogger-Mahou-no-Kuni-no-Daibouken) | `AFBJ` | `comm-004` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Frogger Advance - The Great Quest](Frogger-Advance-The-Great-Quest) | `AFQE` | `comm-008` | BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Frogger's Adventures - Temple of the Frog](Froggers-Adventures-Temple-of-the-Frog) | `AFRE` | `comm-004` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Frogger's Adventures 2 - The Lost Wand](Froggers-Adventures-2-The-Lost-Wand) | `AFBE` | `comm-004` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Frogger's Journey - The Forgotten Relic](Froggers-Journey-The-Forgotten-Relic) | `BFJE` | `comm-004` | **Save format** · **📺 Joybus** · **💾 MultiBoot** |
| [From TV Animation One Piece - Mezase! King of Berry](From-TV-Animation-One-Piece-Mezase-King-of-Berry) | `AUSJ` | `—` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [From TV Animation One Piece - Nanatsu-jima no Daihihou](From-TV-Animation-One-Piece-Nanatsu-jima-no-Daihihou) | `AO7J` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Fruits Mura no Doubutsu-tachi](Fruits-Mura-no-Doubutsu-tachi) | `BFDJ` | `comm-007` | **🎮 4P Link** · **🎮 Button Cheat** |
| [Futari wa Pretty Cure - Arienaai! Yume no Sono wa Daimeikyuu](Futari-wa-Pretty-Cure-Arienaai-Yume-no-Sono-wa-Daimeikyuu) | `BFPJ` | `comm-001` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Futari wa Pretty Cure Max Heart - Maji Maji! Fight de IN Janai](Futari-wa-Pretty-Cure-Max-Heart-Maji-Maji-Fight-de-IN-Janai) | `BFMJ` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |

### G

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Gachinko Pro Yakyuu](Gachinko-Pro-Yakyuu) | `ANYJ` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Galaxy Angel Game Boy Advance - Moridakusan Tenshi no Full-Course - Okawari Jiyuu](Galaxy-Angel-Game-Boy-Advance-Moridakusan-Tenshi-no-Full-Course-Okawari-Jiyuu) | `AGZJ` | `comm-009` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Galidor - Defenders of the Outer Dimension](Galidor-Defenders-of-the-Outer-Dimension) | `AG8E` | `comm-004` | **Save file + format** · **Verified checksum** · BIOS assets |
| [Game & Watch Gallery 4](Game-and-Watch-Gallery-4) | `AQWE` | `comm-011` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Ganbare! Dodge Fighters](Ganbare-Dodge-Fighters) | `BG8J` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Garfield and His Nine Lives](Garfield-and-His-Nine-Lives) | `BG9E` | `comm-003` | BIOS assets · **🎮 Button Cheat** |
| [Gauntlet - Dark Legacy](Gauntlet-Dark-Legacy) | `AYGE` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [GBA AV Adapter](GBA-AV-Adapter) | `AGBJ` | `comm-017` | **🔌 TV Tuner / AV Adapter** |
| [GBA Jukebox](GBA-Jukebox) | `ZMPE` | `comm-002` | BIOS assets · **🔌 Play-Yan / MP3 Player** |
| [GBA Movie Player 2 CF](GBA-Movie-Player-2-CF) | `PASS` | `—` | **🔌 Media / PDA Cartridge** |
| [GBA Personal Organizer](GBA-Personal-Organizer) | `PDA1` | `—` | **🔌 Media / PDA Cartridge** |
| [Genseishin Justirisers - Souchaku! Hoshi no Senshi-tachi](Genseishin-Justirisers-Souchaku-Hoshi-no-Senshi-tachi) | `BGJJ` | `comm-039` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Get Ride! Amdriver - Shutsugeki! Battle Party](Get-Ride-Amdriver-Shutsugeki-Battle-Party) | `BGPJ` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Get! - Boku no Mushi Tsukamaete](Get-Boku-no-Mushi-Tsukamaete) | `BGBJ` | `comm-007` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [GetBackers Dakkanya - Jagan Fuuin!](GetBackers-Dakkanya-Jagan-Fuuin) | `BGFJ` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Glucoboy](Glucoboy) | `BJGE` | `comm-028` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Goemon - New Age Shutsudou!](Goemon-New-Age-Shutsudou) | `AGNJ` | `—` | **Save format** · **💾 MultiBoot** |
| [Golden Sun](Golden-Sun) | `AGSE` | `comm-046` | **Save file + format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **Text/Scene Deep-Dive** |
| [Golden Sun - Die Vergessene Epoche](Golden-Sun-Die-Vergessene-Epoche) | `AGFD` | `comm-046` | **VRAM/PRAM probe** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Golden Sun - The Lost Age](Golden-Sun-The-Lost-Age) | `AGFE` | `comm-046` | **Save format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Golden Sun - The Lost Age](Golden-Sun-The-Lost-Age-ALVE) | `ALVE` | `comm-002` | **Save format** · **Verified checksum** |
| [Grand Theft Auto](Grand-Theft-Auto) | `BGTE` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Green Eggs and Ham by Dr. Seuss](Green-Eggs-and-Ham-by-Dr-Seuss) | `BUSE` | `comm-004` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Greg Hastings' Tournament Paintball Max'd](Greg-Hastings-Tournament-Paintball-Maxd) | `BGQE` | `comm-001` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Groove Adventure Rave - Hikari to Yami no Daikessen](Groove-Adventure-Rave-Hikari-to-Yami-no-Daikessen) | `ARVJ` | `comm-045` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Guilty Gear X - Advance Edition](Guilty-Gear-X-Advance-Edition) | `AGXE` | `comm-073` | **VRAM/PRAM probe** · **💾 MultiBoot** |
| [Gunstar Super Heroes](Gunstar-Super-Heroes) | `BHGE` | `comm-001` | **Save format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **Text/Scene Deep-Dive** |
| [Gunstar Super Heroes](Gunstar-Super-Heroes-BHGE) | `BHGE` | `comm-001` | **Save format** · **Verified checksum** · **Text/Scene Deep-Dive** |
| [Gyakuten Saiban](Gyakuten-Saiban) | `ASBJ` | `comm-049` | BIOS assets · **💾 MultiBoot** · **Text/Scene Deep-Dive** |
| [Gyakuten Saiban 2](Gyakuten-Saiban-2) | `A3GJ` | `comm-049` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |

### H

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Hachiemon](Hachiemon) | `A8EJ` | `comm-013` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Hajime no Ippo - The Fighting!](Hajime-no-Ippo-The-Fighting) | `A2HJ` | `comm-001` | **Save format** · **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Hamepane - Tokyo Mew Mew](Hamepane-Tokyo-Mew-Mew) | `AM7J` | `comm-039` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Hamster Club 4 - Shigetchi Daidassou](Hamster-Club-4-Shigetchi-Daidassou) | `A4KJ` | `comm-043` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Hamster Monogatari 3 GBA](Hamster-Monogatari-3-GBA) | `A83J` | `comm-012` | **VRAM/PRAM probe** · **🎮 4P Link** |
| [Hamster Paradise - Pure Heart](Hamster-Paradise-Pure-Heart) | `A82J` | `comm-018` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Hamster Paradise Advanchu](Hamster-Paradise-Advanchu) | `AHAJ` | `comm-018` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Hamtaro - Ham-Ham Games](Hamtaro-Ham-Ham-Games) | `B85P` | `comm-001` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 Game Boy Player Enhanced (Logo)** |
| [Hamtaro - Ham-Ham Games](Hamtaro-Ham-Ham-Games-B85A) | `B85A` | `comm-001` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 Game Boy Player Enhanced (Logo)** |
| [Hamtaro - Ham-Ham Heartbreak](Hamtaro-Ham-Ham-Heartbreak) | `AH3E` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Hamtaro - Ham-Ham Heartbreak](Hamtaro-Ham-Ham-Heartbreak-AH3P) | `AH3P` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Hamtaro - Rainbow Rescue](Hamtaro-Rainbow-Rescue) | `A84E` | `comm-001` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🔌 Game Boy Player Enhanced (Logo)** |
| [Hamtaro - Rainbow Rescue](Hamtaro-Rainbow-Rescue-A84P) | `A84P` | `comm-001` | **💾 MultiBoot** · **🔌 Game Boy Player Enhanced (Logo)** |
| [Happy Feet](Happy-Feet) | `BH3P` | `comm-015` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Hardcore Pinball](Hardcore-Pinball) | `AH6E` | `comm-007` | **Save format** |
| [Harobots - Robo Hero Battling!!](Harobots-Robo-Hero-Battling) | `AHQJ` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Harry Potter - Quidditch World Cup](Harry-Potter-Quidditch-World-Cup) | `BHPJ` | `comm-007` | **Save format** · **📺 Joybus** · **💾 MultiBoot** |
| [Harry Potter and the Chamber of Secrets](Harry-Potter-and-the-Chamber-of-Secrets) | `A7HE` | `comm-004` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Harry Potter and the Order of the Phoenix](Harry-Potter-and-the-Order-of-the-Phoenix) | `BJXE` | `comm-006` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** |
| [Harry Potter and the Prisoner of Azkaban](Harry-Potter-and-the-Prisoner-of-Azkaban) | `BHTE` | `comm-006` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **Late-Game Save** |
| [Harry Potter and the Sorcerer's Stone](Harry-Potter-and-the-Sorcerers-Stone) | `AHRE` | `comm-004` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Harvest Moon - Friends of Mineral Town](Harvest-Moon-Friends-of-Mineral-Town) | `A4NE` | `comm-009` | **Save file + format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Harvest Moon - Friends of Mineral Town](Harvest-Moon-Friends-of-Mineral-Town-A4OH) | `A4OH` | `—` | **Save format** · **Verified checksum** |
| [Harvest Moon - More Friends of Mineral Town](Harvest-Moon-More-Friends-of-Mineral-Town) | `BFGE` | `comm-009` | **Save format** · **Verified checksum** · **🎮 Button Cheat** |
| [Harvest Moon - More Friends of Mineral Town](Harvest-Moon-More-Friends-of-Mineral-Town-BFGE) | `BFGE` | `comm-009` | **Save file + format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Hatena Satena](Hatena-Satena) | `AHSJ` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Hello Kitty Collection - Miracle Fashion Maker](Hello-Kitty-Collection-Miracle-Fashion-Maker) | `AKTJ` | `comm-027` | **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [High Heat Major League Baseball 2003](High-Heat-Major-League-Baseball-2003) | `AHHE` | `comm-074` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Hikaru no Go](Hikaru-no-Go) | `AHKJ` | `comm-007` | **Save format** · **💾 MultiBoot** |
| [Hikaru no Go 2](Hikaru-no-Go-2) | `AKEJ` | `comm-001` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Hikaru no Go 3 - Senyou Joy Carry Cartridge](Hikaru-no-Go-3-Senyou-Joy-Carry-Cartridge) | `GHTJ` | `—` | **🔌 Joy Carry Rewritable Cart** |
| [Hitsuji no Kimochi.](Hitsuji-no-Kimochi) | `AHIJ` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Hoshi no Kirby - Kagami no Daimeikyuu](Hoshi-no-Kirby-Kagami-no-Daimeikyuu) | `B8KJ` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Hoshi no Kirby - Kagami no Daimeikyuu](Hoshi-no-Kirby-Kagami-no-Daimeikyuu-B8KJ) | `B8KJ` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Hoshi no Kirby - Kagami no Daimeikyuu](Hoshi-no-Kirby-Kagami-no-Daimeikyuu-MAKO) | `MAKO` | `comm-016` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Hoshi no Kirby - Yume no Izumi Deluxe](Hoshi-no-Kirby-Yume-no-Izumi-Deluxe) | `A7KJ` | `—` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Hugo - The Evil Mirror](Hugo-The-Evil-Mirror) | `AHJE` | `comm-006` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Hunter X Hunter - Minna Tomodachi Daisakusen!!](Hunter-X-Hunter-Minna-Tomodachi-Daisakusen) | `A8NJ` | `comm-014` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |

### I

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [I Spy Challenger!](I-Spy-Challenger) | `A4CE` | `—` | **Save file + format** · **Verified checksum** · **DirectSound (31 samples)** |
| [Ice Age 2 - The Meltdown](Ice-Age-2-The-Meltdown) | `BIAP` | `comm-006` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Ice Nine](Ice-Nine) | `AR3E` | `comm-008` | **DirectSound (2 samples)** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [IK+](IK) | `A3KE` | `comm-033` | **VRAM/PRAM probe** |
| [Incredible Hulk, The](Incredible-Hulk-The) | `AHLE` | `comm-009` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Incredibles, The](Incredibles-The) | `BICE` | `comm-004` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Initial D - Another Stage](Initial-D-Another-Stage) | `AINJ` | `—` | **Save format** |
| [International Superstar Soccer](International-Superstar-Soccer) | `AISP` | `comm-002` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Inuyasha - Naraku no Wana! Mayoi no Mori no Shoutaijou](Inuyasha-Naraku-no-Wana-Mayoi-no-Mori-no-Shoutaijou) | `AIYJ` | `comm-039` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Invincible Iron Man, The](Invincible-Iron-Man-The) | `AIOE` | `comm-008` | **Save format** · **DirectSound (3 samples)** · BIOS assets · **💾 MultiBoot** |
| [Iridion II](Iridion-II) | `AI2E` | `comm-005` | BIOS assets · **💾 MultiBoot** · **Text/Scene Deep-Dive** |
| [Iridion II](Iridion-II-1234) | `1234` | `comm-005` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [Isseki Hatchou - Kore 1ppon de 8shurui!](Isseki-Hatchou-Kore-1ppon-de-8shurui) | `AIEJ` | `comm-002` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |

### J

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [J.League Pocket](J-League-Pocket) | `AJPJ` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [J.League Winning Eleven Advance 2002](J-League-Winning-Eleven-Advance-2002) | `A2JJ` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Jazz Jackrabbit](Jazz-Jackrabbit) | `AJJE` | `comm-005` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [JGTO Kounin Golf Master Mobile - Japan Golf Tour Game](JGTO-Kounin-Golf-Master-Mobile-Japan-Golf-Tour-Game) | `AGMJ` | `comm-002` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Mobile Adapter GB (CGB-005)** |
| [Jikkyou World Soccer Pocket 2](Jikkyou-World-Soccer-Pocket-2) | `AJKJ` | `comm-009` | **Save file + format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Jinsei Game Advance](Jinsei-Game-Advance) | `AZGJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Jonny Moseley Mad Trix](Jonny-Moseley-Mad-Trix) | `AJME` | `comm-004` | **Save format** · **💾 MultiBoot** |
| [Jurassic Park III - Dino Attack](Jurassic-Park-III-Dino-Attack) | `AJQP` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Jurassic Park III - The DNA Factor](Jurassic-Park-III-The-DNA-Factor) | `ADNE` | `comm-004` | **Save format** · **💾 MultiBoot** |
| [Justice League - Injustice for All](Justice-League-Injustice-for-All) | `AJLE` | `comm-035` | **Save format** · BIOS assets · **💾 MultiBoot** |

### K

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [K-1 Pocket Grand Prix 2](K-1-Pocket-Grand-Prix-2) | `A2OJ` | `comm-002` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Kaeru B Back](Kaeru-B-Back) | `AKDJ` | `comm-001` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Kaiketsu Zorori to Mahou no Yuuenchi - Ohimesama o Sukue!](Kaiketsu-Zorori-to-Mahou-no-Yuuenchi-Ohimesama-o-Sukue) | `BKOJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Kami no Kijutsu - Illusion of the Evil Eyes](Kami-no-Kijutsu-Illusion-of-the-Evil-Eyes) | `AG2J` | `comm-045` | **Save format** · **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Karnaaj Rally](Karnaaj-Rally) | `AYKE` | `—` | **Save file + format** · **💾 MultiBoot** |
| [Keroro Gunsou - Taiketsu! Gekisou Keronprix Daisakusen de Arimasu!!](Keroro-Gunsou-Taiketsu-Gekisou-Keronprix-Daisakusen-de-Arimasu) | `BKJJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Kessaku Sen! - Ganbare Goemon 1, 2 - Yuki Hime to Magginesu](Kessaku-Sen-Ganbare-Goemon-1-2-Yuki-Hime-to-Magginesu) | `BG2J` | `comm-001` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Kid Paddle](Kid-Paddle) | `BD6E` | `comm-003` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Kid Paddle](Kid-Paddle-BYLP) | `BYLP` | `comm-003` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Kidou Senshi Gundam Seed - Tomo to Kimi to Koko de.](Kidou-Senshi-Gundam-Seed-Tomo-to-Kimi-to-Koko-de) | `BGNJ` | `comm-013` | **📺 Joybus** · **💾 MultiBoot** · **🔌 Game Boy Player Enhanced (Logo)** |
| [Kidou Tenshi Angelic Layer - Misaki to Yume no Tenshi-tachi](Kidou-Tenshi-Angelic-Layer-Misaki-to-Yume-no-Tenshi-tachi) | `AALJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Kill Switch](Kill-Switch) | `BKHP` | `comm-005` | **Save format** · **💾 MultiBoot** |
| [Killer 3D Pool](Killer-3D-Pool) | `B3LE` | `comm-026` | **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Kim Possible 2 - Drakken's Demise](Kim-Possible-2-Drakkens-Demise) | `BKME` | `comm-015` | **Save format** · **DirectSound (5 samples)** · **💾 MultiBoot** |
| [Kim Possible 2 - Drakken's Demise](Kim-Possible-2-Drakkens-Demise-BKMP) | `BKMP` | `comm-015` | **DirectSound (5 samples)** · **💾 MultiBoot** |
| [King Kong - The Official Game of the Movie](King-Kong-The-Official-Game-of-the-Movie) | `BKQP` | `comm-019` | **Save format** · **💾 MultiBoot** |
| [King of Fighters EX 2, The - Howling Blood](King-of-Fighters-EX-2-The-Howling-Blood) | `AEXE` | `comm-004` | **Save format** · **📺 Joybus** · **💾 MultiBoot** |
| [King of Fighters EX, The - NeoBlood](King-of-Fighters-EX-The-NeoBlood) | `AKOE` | `comm-073` | **Save format** · **💾 MultiBoot** |
| [Kingdom Hearts - Chain of Memories](Kingdom-Hearts-Chain-of-Memories) | `B8CE` | `comm-001` | **Save file + format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Enhanced (Logo)** · **🎮 Button Cheat** |
| [Kingdom Hearts - Chain of Memories](Kingdom-Hearts-Chain-of-Memories-B8CP) | `B8CP` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Enhanced (Logo)** |
| [Kingdom Hearts - Chain of Memories](Kingdom-Hearts-Chain-of-Memories-B8CJ) | `B8CJ` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Enhanced (Logo)** |
| [Kinniku Banzuke - Kongou-kun no Daibouken!](Kinniku-Banzuke-Kongou-kun-no-Daibouken) | `AK4J` | `comm-002` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Mobile Adapter GB (CGB-005)** · **🎮 Button Cheat** |
| [Kirby & The Amazing Mirror](Kirby-and-The-Amazing-Mirror) | `B8KE` | `comm-016` | **Save format** · **Verified checksum** |
| [Kirby & The Amazing Mirror](Kirby-and-The-Amazing-Mirror-B8KE) | `B8KE` | `comm-016` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Kirby & The Amazing Mirror](Kirby-and-The-Amazing-Mirror-B8KE-2) | `B8KE` | `comm-016` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Kirby & The Amazing Mirror](Kirby-and-The-Amazing-Mirror-B8KP) | `B8KP` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Kirby & The Amazing Mirror](Kirby-and-The-Amazing-Mirror-B8KP-2) | `B8KP` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Kirby - Nightmare in Dream Land](Kirby-Nightmare-in-Dream-Land) | `A7KE` | `—` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **Text/Scene Deep-Dive** |
| [Kisekko Gurumii - Chesty to Nuigurumi-tachi no Mahou no Bouken](Kisekko-Gurumii-Chesty-to-Nuigurumi-tachi-no-Mahou-no-Bouken) | `A2VJ` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Kiss x Kiss - Seirei Gakuen](Kiss-x-Kiss-Seirei-Gakuen) | `B2KJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Klonoa - Empire of Dreams](Klonoa-Empire-of-Dreams) | `AKLE` | `comm-009` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Klonoa - Empire of Dreams](Klonoa-Empire-of-Dreams-BKTE) | `BKTE` | `comm-001` | **Save format** · **Verified checksum** |
| [Klonoa 2 - Dream Champ Tournament](Klonoa-2-Dream-Champ-Tournament) | `AN6E` | `comm-009` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Kong - The Animated Series](Kong-The-Animated-Series) | `AKQE` | `comm-020` | BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Konjiki no Gashbell!! - Unare! Yuujou no Zakeru 2](Konjiki-no-Gashbell-Unare-Yuujou-no-Zakeru-2) | `BGYJ` | `comm-003` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Konjiki no Gashbell!! The Card Battle for GBA](Konjiki-no-Gashbell-The-Card-Battle-for-GBA) | `BKEJ` | `—` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Konjiki no Gashbell!! Yuujou no Zakeru - Dream Tag Tournament](Konjiki-no-Gashbell-Yuujou-no-Zakeru-Dream-Tag-Tournament) | `BUDJ` | `comm-016` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Korokoro Puzzle - Happy Panecchu!](Korokoro-Puzzle-Happy-Panecchu) | `KHPJ` | `—` | **🎯 Tilt / Gyro Sensor** · **💾 MultiBoot** · **🎮 4P Link** |
| [Kotoba no Puzzle - Mojipittan Advance](Kotoba-no-Puzzle-Mojipittan-Advance) | `A8MJ` | `—` | **Save format** · **💾 MultiBoot** |
| [Kouchuu Ouja Mushiking - Greatest Champion e no Michi](Kouchuu-Ouja-Mushiking-Greatest-Champion-e-no-Michi) | `BK6J` | `comm-001` | **Save file + format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Koukou Juken Advance Series Eigo Koubun Hen - 26 Units Shuuroku](Koukou-Juken-Advance-Series-Eigo-Koubun-Hen-26-Units-Shuuroku) | `A54J` | `comm-011` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Koukou Juken Advance Series Eijukugo Hen - 650 Phrases Shuuroku](Koukou-Juken-Advance-Series-Eijukugo-Hen-650-Phrases-Shuuroku) | `A53J` | `comm-011` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Koukou Juken Advance Series Eitango Hen - 2000 Words Shuuroku](Koukou-Juken-Advance-Series-Eitango-Hen-2000-Words-Shuuroku) | `A52J` | `comm-011` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Kunio-kun Nekketsu Collection 1](Kunio-kun-Nekketsu-Collection-1) | `B9AJ` | `comm-002` | **Save format** · BIOS assets · **🎮 4P Link** |
| [Kunio-kun Nekketsu Collection 2](Kunio-kun-Nekketsu-Collection-2) | `B9BJ` | `comm-002` | **Save format** · BIOS assets · **🎮 4P Link** |
| [Kunio-kun Nekketsu Collection 3](Kunio-kun-Nekketsu-Collection-3) | `B9CJ` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Kurukuru Kururin](Kurukuru-Kururin) | `AKRP` | `comm-011` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Kururin Paradise](Kururin-Paradise) | `A9QJ` | `comm-011` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |

### L

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Lady Sia](Lady-Sia) | `ALDE` | `comm-004` | **Save format** · **💾 MultiBoot** |
| [Lara Croft Tomb Raider - Legend](Lara-Croft-Tomb-Raider-Legend) | `BL8E` | `comm-025` | **Save format** · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Legend of Spyro, The - A New Beginning](Legend-of-Spyro-The-A-New-Beginning) | `B3YP` | `comm-003` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **Late-Game Save** |
| [Legend of Spyro, The - The Eternal Night](Legend-of-Spyro-The-The-Eternal-Night) | `BU7P` | `comm-006` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Legend of Zelda, The - A Link to the Past & Four Swords](Legend-of-Zelda-The-A-Link-to-the-Past-and-Four-Swords) | `AZLE` | `comm-001` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Legend of Zelda, The - A Link to the Past & Four Swords](Legend-of-Zelda-The-A-Link-to-the-Past-and-Four-Swords-AZLP) | `AZLP` | `comm-001` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Legend of Zelda, The - The Minish Cap](Legend-of-Zelda-The-The-Minish-Cap) | `BZME` | `comm-001` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** · **Text/Scene Deep-Dive** |
| [Legends of Wrestling II](Legends-of-Wrestling-II) | `A2LE` | `comm-004` | **Save format** · **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Legendz - Buhwarhaneun Siryeonyi Seom](Legendz-Buhwarhaneun-Siryeonyi-Seom) | `BLJK` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Soul Doll Adapter** |
| [Legendz - Sign of Nekuromu](Legendz-Sign-of-Nekuromu) | `BLVJ` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Soul Doll Adapter** |
| [Legendz - Yomigaeru Shiren no Shima](Legendz-Yomigaeru-Shiren-no-Shima) | `BLJJ` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Soul Doll Adapter** |
| [LEGO Island 2 - The Brickster's Revenge](LEGO-Island-2-The-Bricksters-Revenge) | `AL2P` | `comm-004` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [LEGO Racers 2](LEGO-Racers-2) | `ALRE` | `comm-004` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [LEGO Star Wars - The Video Game](LEGO-Star-Wars-The-Video-Game) | `BLWE` | `comm-006` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 Button Cheat** |
| [LEGO Star Wars II - The Original Trilogy](LEGO-Star-Wars-II-The-Original-Trilogy) | `BL7E` | `comm-006` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Lemony Snicket's A Series of Unfortunate Events](Lemony-Snickets-A-Series-of-Unfortunate-Events) | `BLYX` | `comm-006` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Lilo & Stitch 2](Lilo-and-Stitch-2) | `BLSP` | `comm-001` | **Save format** · **💾 MultiBoot** |
| [Little Buster Q](Little-Buster-Q) | `ALQJ` | `comm-078` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Little Einsteins](Little-Einsteins) | `BEIE` | `comm-089` | **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Lord of the Rings, The - Nakatsukuni Daisanki](Lord-of-the-Rings-The-Nakatsukuni-Daisanki) | `B3AJ` | `comm-006` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Lord of the Rings, The - Ou no Kikan](Lord-of-the-Rings-The-Ou-no-Kikan) | `BLRJ` | `comm-006` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Lord of the Rings, The - The Fellowship of the Ring](Lord-of-the-Rings-The-The-Fellowship-of-the-Ring) | `ALOE` | `comm-003` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Lord of the Rings, The - The Third Age](Lord-of-the-Rings-The-The-Third-Age) | `B3AE` | `comm-006` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Lord of the Rings, The - The Two Towers](Lord-of-the-Rings-The-The-Two-Towers) | `ALPE` | `comm-004` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Love Hina Advance - Shukufuku no Kane wa Naru Kana](Love-Hina-Advance-Shukufuku-no-Kane-wa-Naru-Kana) | `ALHJ` | `comm-009` | **Save format** · BIOS assets · **💾 MultiBoot** |

### M

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Madden NFL 2002](Madden-NFL-2002) | `A2ME` | `comm-032` | **Save format** · **VRAM/PRAM probe** · **💾 MultiBoot** |
| [Madden NFL 2003](Madden-NFL-2003) | `ANJE` | `comm-032` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Madden NFL 2004](Madden-NFL-2004) | `BMDE` | `comm-032` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Madden NFL 2005](Madden-NFL-2005) | `BMFE` | `comm-003` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Magi Nation](Magi-Nation) | `A2IJ` | `comm-007` | **Save format** · **VRAM/PRAM probe** · **💾 MultiBoot** |
| [Magical Quest 2 Starring Mickey & Minnie](Magical-Quest-2-Starring-Mickey-and-Minnie) | `AQME` | `comm-040` | **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Magical Quest 2 Starring Mickey & Minnie](Magical-Quest-2-Starring-Mickey-and-Minnie-AQMP) | `AQMP` | `comm-040` | **Save file + format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Magical Quest 3 Starring Mickey & Donald](Magical-Quest-3-Starring-Mickey-and-Donald) | `BMQE` | `comm-040` | **Save file + format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Magical Quest Starring Mickey & Minnie](Magical-Quest-Starring-Mickey-and-Minnie) | `A3MP` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Magical Vacation](Magical-Vacation) | `AMVJ` | `comm-009` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Mail de Cute](Mail-de-Cute) | `AMCJ` | `—` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Mobile Adapter GB (CGB-005)** |
| [Maliou Yu Luyiji RPG](Maliou-Yu-Luyiji-RPG) | `A88C` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Marie, Elie & Anis no Atelier - Soyokaze kara no Dengon](Marie-Elie-and-Anis-no-Atelier-Soyokaze-kara-no-Dengon) | `ANSJ` | `—` | **Save format** · **💾 MultiBoot** |
| [Mario & Luigi - Superstar Saga](Mario-and-Luigi-Superstar-Saga) | `A88E` | `comm-001` | **Save file + format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** · **🎮 Button Cheat** · **Text/Scene Deep-Dive** |
| [Mario & Luigi - Superstar Saga](Mario-and-Luigi-Superstar-Saga-A88E) | `A88E` | `comm-001` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** · **🎮 Button Cheat** · **Text/Scene Deep-Dive** |
| [Mario & Luigi - Superstar Saga](Mario-and-Luigi-Superstar-Saga-B88E) | `B88E` | `—` | **📺 Joybus** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Mario & Luigi - Superstar Saga](Mario-and-Luigi-Superstar-Saga-A88P) | `A88P` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Mario & Luigi - Superstar Saga](Mario-and-Luigi-Superstar-Saga-A88P-2) | `A88P` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Mario & Luigi RPG](Mario-and-Luigi-RPG) | `A88J` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Mario & Luigi RPG](Mario-and-Luigi-RPG-A88J) | `A88J` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour) | `BMGE` | `comm-046` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 Game Boy Player Enhanced (Logo)** · **🎮 Button Cheat** |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGE) | `BMGE` | `comm-046` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 Game Boy Player Enhanced (Logo)** · **🎮 Button Cheat** |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGP) | `BMGP` | `comm-046` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 Game Boy Player Enhanced (Logo)** |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGP-2) | `BMGP` | `comm-046` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 Game Boy Player Enhanced (Logo)** |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGD) | `BMGD` | `comm-046` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 Game Boy Player Enhanced (Logo)** |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGF) | `BMGF` | `comm-046` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 Game Boy Player Enhanced (Logo)** |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGI) | `BMGI` | `comm-046` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 Game Boy Player Enhanced (Logo)** |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGS) | `BMGS` | `comm-046` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 Game Boy Player Enhanced (Logo)** |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGU) | `BMGU` | `comm-046` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 Game Boy Player Enhanced (Logo)** |
| [Mario Golf - GBA Tour](Mario-Golf-GBA-Tour) | `BMGJ` | `comm-046` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 Game Boy Player Enhanced (Logo)** |
| [Mario Golf - GBA Tour](Mario-Golf-GBA-Tour-BMGJ) | `BMGJ` | `comm-046` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 Game Boy Player Enhanced (Logo)** |
| [Mario Kart Advance](Mario-Kart-Advance) | `AMKJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Mobile Adapter GB (CGB-005)** |
| [Mario Kart Advance](Mario-Kart-Advance-AMKJ) | `AMKJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Mobile Adapter GB (CGB-005)** |
| [Mario Kart Advance](Mario-Kart-Advance-AMKJ-2) | `AMKJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Mobile Adapter GB (CGB-005)** |
| [Mario Party Advance](Mario-Party-Advance) | `B8ME` | `comm-001` | **Save format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Mario Pinball Land](Mario-Pinball-Land) | `BMVE` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Mario Power Tennis](Mario-Power-Tennis) | `BTMP` | `comm-046` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Power Tennis](Mario-Power-Tennis-BTMP) | `BTMP` | `comm-046` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Tennis - Power Tour](Mario-Tennis-Power-Tour) | `BTME` | `comm-046` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Tennis - Power Tour](Mario-Tennis-Power-Tour-BTME) | `BTME` | `comm-046` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Tennis Advance](Mario-Tennis-Advance) | `BTMJ` | `comm-046` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Tennis Advance](Mario-Tennis-Advance-BTMJ) | `BTMJ` | `comm-046` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario vs. Donkey Kong](Mario-vs-Donkey-Kong) | `BM5E` | `—` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Mario vs. Donkey Kong](Mario-vs-Donkey-Kong-MRDK) | `MRDK` | `—` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Mario vs. Donkey Kong](Mario-vs-Donkey-Kong-BM5P) | `BM5P` | `—` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Mario vs. Donkey Kong](Mario-vs-Donkey-Kong-BM5J) | `BM5J` | `—` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Mario vs. Donkey Kong](Mario-vs-Donkey-Kong-BM5J-2) | `BM5J` | `—` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Marvel - Ultimate Alliance](Marvel-Ultimate-Alliance) | `B4ME` | `comm-006` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Mary-Kate and Ashley - Girls Night Out](Mary-Kate-and-Ashley-Girls-Night-Out) | `AKSE` | `comm-004` | BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Matantei Loki Ragnarok - Gensou no Labyrinth](Matantei-Loki-Ragnarok-Gensou-no-Labyrinth) | `BMRJ` | `comm-002` | **Save file + format** · **Verified checksum** · **🎮 4P Link** |
| [Matchbox Cross Town Heroes](Matchbox-Cross-Town-Heroes) | `ARQE` | `comm-004` | **🎮 Button Cheat** |
| [Mawaru - Made in Wario](Mawaru-Made-in-Wario) | `RZWJ` | `—` | **📳 Rumble Motor** · **🎯 Tilt / Gyro Sensor** · **📺 Joybus** · **💾 MultiBoot** |
| [Medabots AX - Metabee Ver.](Medabots-AX-Metabee-Ver) | `AK8E` | `comm-013` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Medabots AX - Rokusho Ver.](Medabots-AX-Rokusho-Ver) | `AK9E` | `comm-013` | **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Medal of Honor - Infiltrator](Medal-of-Honor-Infiltrator) | `BMHE` | `comm-003` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Medarot G - Kabuto](Medarot-G-Kabuto) | `AGHJ` | `comm-013` | **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Medarot G - Kuwagata](Medarot-G-Kuwagata) | `AGIJ` | `comm-013` | **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Medarot Ni Core - Kabuto](Medarot-Ni-Core-Kabuto) | `A5KJ` | `comm-013` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Meet the Robinsons](Meet-the-Robinsons) | `BRHP` | `comm-001` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Megaman & Bass](Megaman-and-Bass) | `A6ME` | `comm-062` | **Save format** · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Megaman & Bass](Megaman-and-Bass-A6ME) | `A6ME` | `comm-062` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Megaman - Battle Network](Megaman-Battle-Network) | `AREE` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **Text/Scene Deep-Dive** |
| [Megaman - Battle Network 2](Megaman-Battle-Network-2) | `AE2E` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Megaman - Battle Network 3 - Blue Version](Megaman-Battle-Network-3-Blue-Version) | `A3XE` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Megaman - Battle Network 3 - White Version](Megaman-Battle-Network-3-White-Version) | `A6BE` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Megaman - Battle Network 4 - Blue Moon](Megaman-Battle-Network-4-Blue-Moon) | `B4BE` | `comm-001` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** · **🎮 Button Cheat** |
| [Megaman - Battle Network 4 - Blue Moon](Megaman-Battle-Network-4-Blue-Moon-B4BE) | `B4BE` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** · **🎮 Button Cheat** |
| [Megaman - Battle Network 4 - Blue Moon](Megaman-Battle-Network-4-Blue-Moon-B4BP) | `B4BP` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Megaman - Battle Network 4 - Blue Moon](Megaman-Battle-Network-4-Blue-Moon-B4BP-2) | `B4BP` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Megaman - Battle Network 4 - Red Sun](Megaman-Battle-Network-4-Red-Sun) | `B4WE` | `comm-001` | **Save format** · **Verified checksum** · **🎮 Button Cheat** |
| [Megaman - Battle Network 4 - Red Sun](Megaman-Battle-Network-4-Red-Sun-B4WE) | `B4WE` | `comm-001` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** · **🎮 Button Cheat** |
| [Megaman - Battle Network 4 - Red Sun](Megaman-Battle-Network-4-Red-Sun-B4WE-2) | `B4WE` | `comm-001` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** · **🎮 Button Cheat** |
| [Megaman - Battle Network 4 - Red Sun](Megaman-Battle-Network-4-Red-Sun-B4WP) | `B4WP` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Megaman - Battle Network 4 - Red Sun](Megaman-Battle-Network-4-Red-Sun-B4WP-2) | `B4WP` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Megaman - Battle Network 5 - Team Colonel](Megaman-Battle-Network-5-Team-Colonel) | `BRKE` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** · **🎮 Button Cheat** |
| [Megaman - Battle Network 5 - Team Colonel](Megaman-Battle-Network-5-Team-Colonel-BRKE) | `BRKE` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** · **🎮 Button Cheat** |
| [Megaman - Battle Network 5 - Team Colonel](Megaman-Battle-Network-5-Team-Colonel-BRKP) | `BRKP` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Megaman - Battle Network 5 - Team Colonel](Megaman-Battle-Network-5-Team-Colonel-BRKP-2) | `BRKP` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Megaman - Battle Network 5 - Team Protoman](Megaman-Battle-Network-5-Team-Protoman) | `BRBE` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** · **🎮 Button Cheat** |
| [Megaman - Battle Network 5 - Team Protoman](Megaman-Battle-Network-5-Team-Protoman-BRBE) | `BRBE` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** · **🎮 Button Cheat** |
| [Megaman - Battle Network 5 - Team Protoman](Megaman-Battle-Network-5-Team-Protoman-BRBP) | `BRBP` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Megaman - Battle Network 5 - Team Protoman](Megaman-Battle-Network-5-Team-Protoman-BRBP-2) | `BRBP` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Megaman - Battle Network 6 - Cybeast Falzar](Megaman-Battle-Network-6-Cybeast-Falzar) | `BR6E` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** · **🎮 Button Cheat** |
| [Megaman - Battle Network 6 - Cybeast Falzar](Megaman-Battle-Network-6-Cybeast-Falzar-BR6E) | `BR6E` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** · **🎮 Button Cheat** |
| [Megaman - Battle Network 6 - Cybeast Falzar](Megaman-Battle-Network-6-Cybeast-Falzar-BR6P) | `BR6P` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Megaman - Battle Network 6 - Cybeast Falzar](Megaman-Battle-Network-6-Cybeast-Falzar-BR6P-2) | `BR6P` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Megaman - Battle Network 6 - Cybeast Gregar](Megaman-Battle-Network-6-Cybeast-Gregar) | `BR5E` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Megaman - Battle Network 6 - Cybeast Gregar](Megaman-Battle-Network-6-Cybeast-Gregar-BR5E) | `BR5E` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Megaman - Battle Network 6 - Cybeast Gregar](Megaman-Battle-Network-6-Cybeast-Gregar-BR5P) | `BR5P` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Megaman - Battle Network 6 - Cybeast Gregar](Megaman-Battle-Network-6-Cybeast-Gregar-BR5P-2) | `BR5P` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Megaman Zero](Megaman-Zero) | `AZCE` | `comm-021` | **Save format** · **Verified checksum** · **💾 MultiBoot** · **Text/Scene Deep-Dive** |
| [Megaman Zero](Megaman-Zero-AZCE) | `AZCE` | `comm-021` | BIOS assets · **💾 MultiBoot** · **Text/Scene Deep-Dive** |
| [Megaman Zero 2](Megaman-Zero-2) | `A62E` | `comm-021` | **Save format** · **Verified checksum** |
| [Megaman Zero 2](Megaman-Zero-2-A62E) | `A62E` | `comm-021` | **Save format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Megaman Zero 2](Megaman-Zero-2-A62E-2) | `A62E` | `comm-021` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Megaman Zero 3](Megaman-Zero-3) | `BZ3E` | `comm-021` | **Save format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Megaman Zero 3](Megaman-Zero-3-BZ3E) | `BZ3E` | `comm-021` | **Save format** · **Verified checksum** |
| [Megaman Zero 3](Megaman-Zero-3-BZ3E-2) | `BZ3E` | `comm-021` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Megaman Zero 3](Megaman-Zero-3-BZ3P) | `BZ3P` | `comm-021` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Megaman Zero 3](Megaman-Zero-3-BZ3P-2) | `BZ3P` | `comm-021` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Megaman Zero 4](Megaman-Zero-4) | `B4ZE` | `comm-021` | **Save format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** |
| [Metal Max 2 Kai](Metal-Max-2-Kai) | `A9TJ` | `comm-022` | **VRAM/PRAM probe** |
| [Metal Slug Advance](Metal-Slug-Advance) | `BSME` | `comm-001` | **💾 MultiBoot** · **🎮 Button Cheat** |
| [Metalgun Slinger](Metalgun-Slinger) | `AAPJ` | `comm-001` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Metroid - Zero Mission](Metroid-Zero-Mission) | `BMXE` | `comm-047` | **Save format** · **Verified checksum** · **DirectSound (77 samples)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **Late-Game Save** |
| [Metroid - Zero Mission](Metroid-Zero-Mission-BMXE) | `BMXE` | `comm-047` | **DirectSound (77 samples)** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **Late-Game Save** |
| [Metroid - Zero Mission](Metroid-Zero-Mission-BMXE-2) | `BMXE` | `comm-047` | **DirectSound (77 samples)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **Late-Game Save** |
| [Metroid - Zero Mission](Metroid-Zero-Mission-BMXP) | `BMXP` | `comm-047` | **Save file + format** · **Verified checksum** · **DirectSound (77 samples)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Metroid - Zero Mission](Metroid-Zero-Mission-BMXP-2) | `BMXP` | `comm-047` | **Save file + format** · **Verified checksum** · **DirectSound (77 samples)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Metroid - Zero Mission](Metroid-Zero-Mission-BMXP-3) | `BMXP` | `comm-047` | **DirectSound (77 samples)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Metroid - Zero Mission](Metroid-Zero-Mission-BMXJ) | `BMXJ` | `comm-047` | **DirectSound (77 samples)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Metroid - Zero Mission](Metroid-Zero-Mission-BMXJ-2) | `BMXJ` | `comm-047` | **DirectSound (77 samples)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Metroid Fusion](Metroid-Fusion) | `AMTE` | `comm-047` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **Text/Scene Deep-Dive** |
| [Metroid Fusion](Metroid-Fusion-AMTP) | `AMTP` | `comm-047` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** |
| [Metroid Fusion](Metroid-Fusion-METJ) | `METJ` | `comm-047` | **DirectSound (111 samples)** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Metroid Fusion](Metroid-Fusion-METJ-2) | `METJ` | `comm-047` | **Save file + format** · **Verified checksum** · **DirectSound (111 samples)** · **📺 Joybus** · **💾 MultiBoot** |
| [Mickey no Pocket Resort](Mickey-no-Pocket-Resort) | `BM4J` | `comm-016` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Mickey to Donald no Magical Quest 3](Mickey-to-Donald-no-Magical-Quest-3) | `BM3J` | `comm-040` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Mickey to Minnie no Magical Quest 2](Mickey-to-Minnie-no-Magical-Quest-2) | `A29J` | `comm-040` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Mighty Beanz - Pocket Puzzles](Mighty-Beanz-Pocket-Puzzles) | `BMBE` | `comm-007` | **🎮 4P Link** · **🎮 Button Cheat** |
| [Mike Tyson Boxing](Mike-Tyson-Boxing) | `AM6E` | `comm-008` | **Save format** · **📺 Joybus** · **💾 MultiBoot** |
| [Mike Tyson Boxing](Mike-Tyson-Boxing-AM9P) | `AM9P` | `comm-008` | **Save format** · **📺 Joybus** · **💾 MultiBoot** |
| [Mini Moni. - Mika no Happy Morning Chatty](Mini-Moni-Mika-no-Happy-Morning-Chatty) | `AHCJ` | `comm-011` | **Save file + format** · **💾 MultiBoot** |
| [Mini Moni. - Onegai Ohoshi-sama!](Mini-Moni-Onegai-Ohoshi-sama) | `AOHJ` | `comm-080` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Minna de Puyo Puyo](Minna-de-Puyo-Puyo) | `APYJ` | `comm-002` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Minna no Ouji-sama](Minna-no-Ouji-sama) | `BMOJ` | `comm-014` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Minna no Shiiku Series 1 - Boku no Kabutomushi](Minna-no-Shiiku-Series-1-Boku-no-Kabutomushi) | `AB7J` | `comm-009` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Minna no Soft Series - Minna no Shougi](Minna-no-Soft-Series-Minna-no-Shougi) | `BSGJ` | `comm-057` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Minna no Soft Series - Shanghai](Minna-no-Soft-Series-Shanghai) | `BSHJ` | `comm-027` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Minna no Soft Series - Zooo](Minna-no-Soft-Series-Zooo) | `BMZJ` | `comm-057` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Miteluode - Lingdian Renwu](Miteluode-Lingdian-Renwu) | `BMXC` | `comm-047` | **DirectSound (77 samples)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Miteluode Ronghe](Miteluode-Ronghe) | `AMTC` | `comm-047` | **VRAM/PRAM probe** · **📺 Joybus** · **💾 MultiBoot** |
| [Mobile Pro Yakyuu - Kantoku no Saihai](Mobile-Pro-Yakyuu-Kantoku-no-Saihai) | `AMBJ` | `comm-002` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Mobile Adapter GB (CGB-005)** |
| [Momotarou Dentetsu G - Gold Deck o Tsukure!](Momotarou-Dentetsu-G-Gold-Deck-o-Tsukure) | `BM2J` | `—` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Momotarou Matsuri](Momotarou-Matsuri) | `AMMJ` | `—` | **Save format** · **📺 Joybus** · **💾 MultiBoot** |
| [Monster Force](Monster-Force) | `AM8P` | `—` | **Save file + format** |
| [Monster Gate](Monster-Gate) | `ANFJ` | `comm-052` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Monster Gate - Ooinaru Dungeon - Fuuin no Orb](Monster-Gate-Ooinaru-Dungeon-Fuuin-no-Orb) | `A6GJ` | `comm-052` | **Save format** · **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Monster Guardians](Monster-Guardians) | `AMNJ` | `comm-004` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Mobile Adapter GB (CGB-005)** |
| [Monster House](Monster-House) | `BQ7P` | `comm-015` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Monster Jam - Maximum Destruction](Monster-Jam-Maximum-Destruction) | `AJAE` | `comm-004` | **Save format** · **💾 MultiBoot** |
| [Monster Rancher Advance](Monster-Rancher-Advance) | `AMFE` | `comm-058` | **Save format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Monster Rancher Advance 2](Monster-Rancher-Advance-2) | `A2QE` | `comm-058` | **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Monster Truck Madness](Monster-Truck-Madness) | `BMTE` | `comm-023` | **Save format** · **💾 MultiBoot** |
| [Morita Shougi Advance](Morita-Shougi-Advance) | `AMSJ` | `—` | **🎮 4P Link** · **🔌 Mobile Adapter GB (CGB-005)** |
| [Mortal Kombat - Deadly Alliance](Mortal-Kombat-Deadly-Alliance) | `AXDP` | `comm-084` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Mortal Kombat - Tournament Edition](Mortal-Kombat-Tournament-Edition) | `AW4E` | `comm-084` | **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Mother 1+2](Mother-1-2) | `A2UJ` | `—` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** |
| [Mother 3](Mother-3) | `A3UJ` | `comm-009` | **Save format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🔌 Game Boy Player Enhanced (Logo)** · **Text/Scene Deep-Dive** |
| [Mother 3](Mother-3-A3UJ) | `A3UJ` | `comm-009` | **💾 MultiBoot** · **🔌 Game Boy Player Enhanced (Logo)** · **Text/Scene Deep-Dive** |
| [Moto Racer Advance](Moto-Racer-Advance) | `A9ME` | `unclustered` | **💾 MultiBoot** · **🎮 Button Cheat** |
| [Motocross Maniacs Advance](Motocross-Maniacs-Advance) | `AMRE` | `comm-004` | **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [MotoGP](MotoGP) | `AM4J` | `comm-005` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Mr. Driller 2](Mr-Driller-2) | `BR2E` | `comm-002` | **Save format** · **💾 MultiBoot** |
| [Mugenborg](Mugenborg) | `AG6J` | `comm-002` | **Save format** · **📺 Joybus** · **💾 MultiBoot** |
| [Muppet Pinball Mayhem](Muppet-Pinball-Mayhem) | `AMWE` | `comm-004` | **Save format** · **💾 MultiBoot** |
| [Music Recorder MP3](Music-Recorder-MP3) | `ZMPJ` | `comm-002` | **🔌 Play-Yan / MP3 Player** |

### N

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Nakayoshi Pet Advance Series 1 - Kawaii Hamster](Nakayoshi-Pet-Advance-Series-1-Kawaii-Hamster) | `AH7J` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Nakayoshi Pet Advance Series 2 - Kawaii Koinu](Nakayoshi-Pet-Advance-Series-2-Kawaii-Koinu) | `AI7J` | `comm-002` | **Save format** · BIOS assets · **🎮 4P Link** |
| [Napoleon](Napoleon) | `ANPJ` | `comm-011` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Mobile Adapter GB (CGB-005)** · **🎮 Button Cheat** |
| [Napoleon](Napoleon-ANPJ) | `ANPJ` | `comm-011` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Mobile Adapter GB (CGB-005)** · **🎮 Button Cheat** |
| [Naruto - Konoha Senki](Naruto-Konoha-Senki) | `AUEJ` | `comm-056` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Naruto - Ninja Council](Naruto-Ninja-Council) | `A7AE` | `comm-002` | **Save format** · **💾 MultiBoot** |
| [Need for Speed - Underground](Need-for-Speed-Underground) | `BNSE` | `comm-003` | **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Neoromance Game - Harukanaru Toki no Naka de](Neoromance-Game-Harukanaru-Toki-no-Naka-de) | `ARNJ` | `comm-013` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Next Generation Tennis](Next-Generation-Tennis) | `ATXP` | `comm-008` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [NFL Blitz 2002](NFL-Blitz-2002) | `ABZE` | `comm-006` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [NHL 2002](NHL-2002) | `ANLE` | `comm-032` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Nicktoons Racing](Nicktoons-Racing) | `ANQE` | `comm-001` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Ninja Cop](Ninja-Cop) | `ANXP` | `comm-002` | **Save format** · **💾 MultiBoot** |
| [Nintendo MP3 Player](Nintendo-MP3-Player) | `ZMDE` | `—` | **Save format** · **💾 MultiBoot** · **🔌 Play-Yan / MP3 Player** |
| [No No No Puzzle Chailien](No-No-No-Puzzle-Chailien) | `BKRJ` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🎮 Button Cheat** |

### O

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Ohanaya-san Monogatari GBA - Iyashikei Ohanaya-san Ikusei Game](Ohanaya-san-Monogatari-GBA-Iyashikei-Ohanaya-san-Ikusei-Game) | `A87J` | `comm-002` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [One Piece](One-Piece) | `BONE` | `comm-016` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [One Piece - Going Baseball - Kaizoku Yakyuu](One-Piece-Going-Baseball-Kaizoku-Yakyuu) | `B08J` | `comm-085` | **VRAM/PRAM probe** · **🎮 4P Link** |
| [Onmyou Taisenki - Zeroshiki](Onmyou-Taisenki-Zeroshiki) | `BITJ` | `comm-059` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Open Season](Open-Season) | `BOAE` | `comm-019` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Oshaberi Inko Club](Oshaberi-Inko-Club) | `AICJ` | `comm-038` | **VRAM/PRAM probe** · **💾 MultiBoot** |
| [Oshare Wanko](Oshare-Wanko) | `A5SJ` | `comm-018` | **Save format** · **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Over the Hedge - Hammy Goes Nuts!](Over-the-Hedge-Hammy-Goes-Nuts) | `BH7E` | `comm-005` | **Save format** · BIOS assets · **📺 Joybus** |

### P

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Pac-Man Collection](Pac-Man-Collection) | `APCE` | `comm-002` | **💾 MultiBoot** · **🎮 Button Cheat** |
| [Pac-Man World 2](Pac-Man-World-2) | `B2CE` | `comm-017` | BIOS assets · **💾 MultiBoot** |
| [Payback](Payback) | `BPKP` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Penny Racers](Penny-Racers) | `AQAP` | `comm-011` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Phalanx](Phalanx) | `APXP` | `comm-035` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Pia Carrot e Youkoso!! 3.3](Pia-Carrot-e-Youkoso-3-3) | `BP3J` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pinball Advance](Pinball-Advance) | `APZP` | `comm-003` | **💾 MultiBoot** · **🎮 Button Cheat** |
| [Pinball Challenge Deluxe](Pinball-Challenge-Deluxe) | `APLP` | `—` | **Save format** · **💾 MultiBoot** |
| [Pinball of the Dead, The](Pinball-of-the-Dead-The) | `APDP` | `comm-002` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Pinball Tycoon](Pinball-Tycoon) | `A2TE` | `comm-041` | **VRAM/PRAM probe** |
| [Pinky Monkey Town](Pinky-Monkey-Town) | `APNJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Pinobee & Phoebee](Pinobee-and-Phoebee) | `AP6J` | `comm-028` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Pinobee no Daibouken](Pinobee-no-Daibouken) | `APBJ` | `comm-028` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pirates of the Caribbean - Dead Man's Chest](Pirates-of-the-Caribbean-Dead-Mans-Chest) | `B8QE` | `comm-006` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** |
| [Pitfall - L'Expedition Perdue](Pitfall-LExpedition-Perdue) | `BPHF` | `comm-008` | **DirectSound (7 samples)** · **💾 MultiBoot** |
| [Pitfall - The Lost Expedition](Pitfall-The-Lost-Expedition) | `BPHE` | `comm-008` | **Save format** · **DirectSound (7 samples)** · **💾 MultiBoot** |
| [Pitfall - The Lost Expedition](Pitfall-The-Lost-Expedition-BPHP) | `BPHP` | `comm-008` | **DirectSound (7 samples)** · **💾 MultiBoot** |
| [Pixeline i Pixieland](Pixeline-i-Pixieland) | `BQ9Q` | `comm-006` | **Save format** |
| [Planet Monsters](Planet-Monsters) | `APME` | `comm-020` | **🎮 4P Link** · **🎮 Button Cheat** |
| [Play Novel - Silent Hill](Play-Novel-Silent-Hill) | `ASHJ` | `comm-010` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Mobile Adapter GB (CGB-005)** |
| [Play-Yan](Play-Yan) | `ZMAJ` | `—` | **🔌 Play-Yan (AGB-006)** |
| [Play-Yan Micro](Play-Yan-Micro) | `ZMBJ` | `—` | **🔌 Play-Yan Micro (OXY-006)** |
| [Pocket Monsters - Emerald](Pocket-Monsters-Emerald) | `BPEJ` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** |
| [Pocket Monsters - FireRed](Pocket-Monsters-FireRed) | `BPRJ` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pocket Monsters - FireRed](Pocket-Monsters-FireRed-BPRJ) | `BPRJ` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pocket Monsters - LeafGreen](Pocket-Monsters-LeafGreen) | `BPGJ` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pocket Monsters - LeafGreen](Pocket-Monsters-LeafGreen-BPGJ) | `BPGJ` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pocket Monsters - Ruby](Pocket-Monsters-Ruby) | `AXVJ` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pocket Monsters - Ruby](Pocket-Monsters-Ruby-AXVJ) | `AXVJ` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pocket Monsters - Ruby](Pocket-Monsters-Ruby-AXVJ-2) | `AXVJ` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pocket Monsters - Sapphire](Pocket-Monsters-Sapphire) | `AXPJ` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pocket Monsters - Sapphire](Pocket-Monsters-Sapphire-AXPJ) | `AXPJ` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pocket Monsters - Sapphire](Pocket-Monsters-Sapphire-AXPJ-2) | `AXPJ` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Poke Inu](Poke-Inu) | `BTDJ` | `comm-002` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - 10th Anniversary Distribution](Pokemon-10th-Anniversary-Distribution) | `BUUJ` | `—` | **⏰ Real-Time Clock (RTC)** · **🎮 4P Link** |
| [Pokemon - 10th Anniversary Distribution](Pokemon-10th-Anniversary-Distribution-BUUJ) | `BUUJ` | `—` | **⏰ Real-Time Clock (RTC)** · **🎮 4P Link** |
| [Pokemon - 10th Anniversary Distribution](Pokemon-10th-Anniversary-Distribution-BUUJ-2) | `BUUJ` | `—` | **⏰ Real-Time Clock (RTC)** · **🎮 4P Link** |
| [Pokemon - 10th Anniversary Distribution](Pokemon-10th-Anniversary-Distribution-BUUJ-3) | `BUUJ` | `—` | **⏰ Real-Time Clock (RTC)** · **🎮 4P Link** |
| [Pokemon - 10th Anniversary Distribution](Pokemon-10th-Anniversary-Distribution-BUUJ-4) | `BUUJ` | `—` | **⏰ Real-Time Clock (RTC)** · **🎮 4P Link** |
| [Pokemon - Aura Mew Distribution](Pokemon-Aura-Mew-Distribution) | `BUUJ` | `—` | **⏰ Real-Time Clock (RTC)** · **🎮 4P Link** |
| [Pokemon - Aura Mew Distribution](Pokemon-Aura-Mew-Distribution-BUUJ) | `BUUJ` | `—` | **⏰ Real-Time Clock (RTC)** · **🎮 4P Link** |
| [Pokemon - Aura Mew Distribution](Pokemon-Aura-Mew-Distribution-BUUJ-2) | `BUUJ` | `—` | **⏰ Real-Time Clock (RTC)** · **🎮 4P Link** |
| [Pokemon - Aura Mew Distribution](Pokemon-Aura-Mew-Distribution-BUUJ-3) | `BUUJ` | `—` | **⏰ Real-Time Clock (RTC)** · **🎮 4P Link** |
| [Pokemon - Aura Mew Distribution](Pokemon-Aura-Mew-Distribution-BUUJ-4) | `BUUJ` | `—` | **⏰ Real-Time Clock (RTC)** · **🎮 4P Link** |
| [Pokemon - Aurora Ticket Distribution](Pokemon-Aurora-Ticket-Distribution) | `JPAJ` | `—` | **⏰ Real-Time Clock (RTC)** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pokemon - Blattgruene Edition](Pokemon-Blattgruene-Edition) | `BPGD` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pokemon - Doel Deoxys Distribution](Pokemon-Doel-Deoxys-Distribution) | `BUUJ` | `—` | **⏰ Real-Time Clock (RTC)** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Edicion Esmeralda](Pokemon-Edicion-Esmeralda) | `BPES` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** |
| [Pokemon - Edicion Rojo Fuego](Pokemon-Edicion-Rojo-Fuego) | `BPRS` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pokemon - Edicion Rubi](Pokemon-Edicion-Rubi) | `AXVS` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pokemon - Edicion Rubi](Pokemon-Edicion-Rubi-AXVS) | `AXVS` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pokemon - Edicion Verde Hoja](Pokemon-Edicion-Verde-Hoja) | `BPGS` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pokemon - Edicion Zafiro](Pokemon-Edicion-Zafiro) | `AXPS` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pokemon - Edicion Zafiro](Pokemon-Edicion-Zafiro-AXPS) | `AXPS` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pokemon - Emerald Version](Pokemon-Emerald-Version) | `BPEE` | `—` | **Save format** · **Verified checksum** · **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** · **Text/Scene Deep-Dive** |
| [Pokemon - Feuerrote Edition](Pokemon-Feuerrote-Edition) | `BPRD` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pokemon - FireRed Version](Pokemon-FireRed-Version) | `BPRE` | `comm-016` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **Late-Game Save** |
| [Pokemon - FireRed Version](Pokemon-FireRed-Version-BPRE) | `BPRE` | `comm-016` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **Late-Game Save** |
| [Pokemon - LeafGreen Version](Pokemon-LeafGreen-Version) | `BPGE` | `comm-016` | **Save format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pokemon - LeafGreen Version](Pokemon-LeafGreen-Version-BPGE) | `BPGE` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pokemon - Rubin-Edition](Pokemon-Rubin-Edition) | `AXVD` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pokemon - Rubin-Edition](Pokemon-Rubin-Edition-AXVD) | `AXVD` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pokemon - Rubin-Edition](Pokemon-Rubin-Edition-AXVD-2) | `AXVD` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pokemon - Ruby Version](Pokemon-Ruby-Version) | `AXVE` | `—` | **Save format** · **Verified checksum** · **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pokemon - Ruby Version](Pokemon-Ruby-Version-AXVE) | `AXVE` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pokemon - Ruby Version](Pokemon-Ruby-Version-AXVE-2) | `AXVE` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pokemon - Saphir-Edition](Pokemon-Saphir-Edition) | `AXPD` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pokemon - Saphir-Edition](Pokemon-Saphir-Edition-AXPD) | `AXPD` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pokemon - Sapphire Version](Pokemon-Sapphire-Version) | `AXPE` | `—` | **Save format** · **Verified checksum** · **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pokemon - Sapphire Version](Pokemon-Sapphire-Version-AXPE) | `AXPE` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pokemon - Sapphire Version](Pokemon-Sapphire-Version-AXPE-2) | `AXPE` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pokemon - Smaragd-Edition](Pokemon-Smaragd-Edition) | `BPED` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** |
| [Pokemon - Version Emeraude](Pokemon-Version-Emeraude) | `BPEF` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** |
| [Pokemon - Version Rouge Feu](Pokemon-Version-Rouge-Feu) | `BPRF` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pokemon - Version Rubis](Pokemon-Version-Rubis) | `AXVF` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pokemon - Version Rubis](Pokemon-Version-Rubis-AXVF) | `AXVF` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pokemon - Version Saphir](Pokemon-Version-Saphir) | `AXPF` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pokemon - Version Saphir](Pokemon-Version-Saphir-AXPF) | `AXPF` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pokemon - Version Vert Feuille](Pokemon-Version-Vert-Feuille) | `BPGF` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pokemon - Versione Rosso Fuoco](Pokemon-Versione-Rosso-Fuoco) | `BPRI` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pokemon - Versione Rubino](Pokemon-Versione-Rubino) | `AXVI` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pokemon - Versione Rubino](Pokemon-Versione-Rubino-AXVI) | `AXVI` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pokemon - Versione Smeraldo](Pokemon-Versione-Smeraldo) | `BPEI` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** |
| [Pokemon - Versione Verde Foglia](Pokemon-Versione-Verde-Foglia) | `BPGI` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pokemon - Versione Zaffiro](Pokemon-Versione-Zaffiro) | `AXPI` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pokemon - Versione Zaffiro](Pokemon-Versione-Zaffiro-AXPI) | `AXPI` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Pokemon Mystery Dungeon - Red Rescue Team](Pokemon-Mystery-Dungeon-Red-Rescue-Team) | `B24E` | `comm-001` | **Save format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Pokemon Pinball - Ruby & Sapphire](Pokemon-Pinball-Ruby-and-Sapphire) | `BPPE` | `comm-011` | **Save format** · **Verified checksum** · BIOS assets · **📳 Rumble Motor** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Pokemon Pinball - Ruby & Sapphire](Pokemon-Pinball-Ruby-and-Sapphire-BPPP) | `BPPP` | `comm-011` | **📳 Rumble Motor** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Pokemon Pinball - Ruby & Sapphire](Pokemon-Pinball-Ruby-and-Sapphire-BPPJ) | `BPPJ` | `comm-011` | **📳 Rumble Motor** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Pokemon Pinball - Ruby & Sapphire](Pokemon-Pinball-Ruby-and-Sapphire-BPPJ-2) | `BPPJ` | `comm-011` | **📳 Rumble Motor** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Polarium Advance](Polarium-Advance) | `BIIE` | `comm-002` | **Save file + format** |
| [Polly Pocket! - Super Splash Island](Polly-Pocket-Super-Splash-Island) | `AOTE` | `comm-081` | **VRAM/PRAM probe** · BIOS assets |
| [Power Poke Dash](Power-Poke-Dash) | `BBQJ` | `comm-030` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Power Pro Kun Pocket 1, 2](Power-Pro-Kun-Pocket-1-2) | `B8PJ` | `comm-030` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Power Pro Kun Pocket 3](Power-Pro-Kun-Pocket-3) | `AP3J` | `comm-002` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Power Pro Kun Pocket 4](Power-Pro-Kun-Pocket-4) | `AP4J` | `comm-030` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Power Pro Kun Pocket 5](Power-Pro-Kun-Pocket-5) | `A5PJ` | `comm-030` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Power Pro Kun Pocket 5](Power-Pro-Kun-Pocket-5-A5PJ) | `A5PJ` | `comm-030` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Power Pro Kun Pocket 6](Power-Pro-Kun-Pocket-6) | `BP6J` | `comm-030` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Power Pro Kun Pocket 7](Power-Pro-Kun-Pocket-7) | `BP7J` | `comm-030` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Powerpuff Girls, The - Mojo Jojo A-Go-Go](Powerpuff-Girls-The-Mojo-Jojo-A-Go-Go) | `APTP` | `comm-008` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Premier Action Soccer](Premier-Action-Soccer) | `BAQP` | `comm-006` | **Save file + format** · **Verified checksum** |
| [Prince of Persia - The Sands of Time](Prince-of-Persia-The-Sands-of-Time) | `BPYE` | `comm-019` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Prince of Persia - The Sands of Time & Lara Croft Tomb Raider - The Prophecy](Prince-of-Persia-The-Sands-of-Time-and-Lara-Croft-Tomb-Raider-The-Prophecy) | `B2QP` | `comm-019` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Pro Yakyuu Team o Tsukurou! Advance](Pro-Yakyuu-Team-o-Tsukurou-Advance) | `ALMJ` | `comm-077` | **Save format** · **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Puyo Pop](Puyo-Pop) | `APYE` | `comm-002` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Puyo Puyo Fever](Puyo-Puyo-Fever) | `BPFJ` | `comm-001` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pyuu to Fuku! Jaguar - Byoo to Deru! Megane-kun](Pyuu-to-Fuku-Jaguar-Byoo-to-Deru-Megane-kun) | `BPBJ` | `comm-001` | **Save format** · BIOS assets · **💾 MultiBoot** |

### R

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Racing Gears Advance](Racing-Gears-Advance) | `BRAP` | `comm-004` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Rayman - Hoodlums' Revenge](Rayman-Hoodlums-Revenge) | `BRYP` | `comm-004` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Rayman - Raving Rabbids](Rayman-Raving-Rabbids) | `BQ3E` | `comm-005` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Rayman 3](Rayman-3) | `AYZE` | `comm-019` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Reign of Fire](Reign-of-Fire) | `AR9E` | `—` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Relaxuma na Mainichi](Relaxuma-na-Mainichi) | `BR9J` | `comm-001` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Revenge of Shinobi, The](Revenge-of-Shinobi-The) | `A3RE` | `comm-029` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [River City Ransom EX](River-City-Ransom-EX) | `BDTE` | `comm-002` | **Save format** · BIOS assets |
| [Robopon 2 - Cross Version](Robopon-2-Cross-Version) | `ACVE` | `comm-010` | **Save format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Robopon 2 - Ring Version](Robopon-2-Ring-Version) | `ARPE` | `comm-010` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Robot Wars - Extreme Destruction](Robot-Wars-Extreme-Destruction) | `ARSP` | `comm-003` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Robotech - The Macross Saga](Robotech-The-Macross-Saga) | `ARBE` | `—` | **🎮 4P Link** · **🎮 Button Cheat** |
| [Robots](Robots) | `BRTP` | `comm-006` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Rock 'N Roll Racing](Rock-N-Roll-Racing) | `A4RE` | `comm-002` | **Save format** · **🎮 4P Link** |
| [Rockman & Forte](Rockman-and-Forte) | `AFCJ` | `comm-062` | **Save format** · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Rockman EXE 4 - Tournament Blue Moon](Rockman-EXE-4-Tournament-Blue-Moon) | `B4BJ` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Rockman EXE 4 - Tournament Blue Moon](Rockman-EXE-4-Tournament-Blue-Moon-B4BJ) | `B4BJ` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Rockman EXE 4 - Tournament Blue Moon](Rockman-EXE-4-Tournament-Blue-Moon-B4BJ-2) | `B4BJ` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Rockman EXE 4 - Tournament Red Sun](Rockman-EXE-4-Tournament-Red-Sun) | `B4WJ` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Rockman EXE 4 - Tournament Red Sun](Rockman-EXE-4-Tournament-Red-Sun-B4WJ) | `B4WJ` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Rockman EXE 4 - Tournament Red Sun](Rockman-EXE-4-Tournament-Red-Sun-B4WJ-2) | `B4WJ` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Rockman EXE 4.5 - Real Operation](Rockman-EXE-4-5-Real-Operation) | `BR4J` | `—` | **⏰ Real-Time Clock (RTC)** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Battle Chip Gate** |
| [Rockman EXE 4.5 - Real Operation](Rockman-EXE-4-5-Real-Operation-BR4J) | `BR4J` | `—` | **⏰ Real-Time Clock (RTC)** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Battle Chip Gate** |
| [Rockman EXE 5 - Team of Blues](Rockman-EXE-5-Team-of-Blues) | `BRBJ` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Rockman EXE 5 - Team of Blues](Rockman-EXE-5-Team-of-Blues-BRBJ) | `BRBJ` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Rockman EXE 5 - Team of Colonel](Rockman-EXE-5-Team-of-Colonel) | `BRKJ` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Rockman EXE 5 - Team of Colonel](Rockman-EXE-5-Team-of-Colonel-BRKJ) | `BRKJ` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Rockman EXE 6 - Dennoujuu Falzar](Rockman-EXE-6-Dennoujuu-Falzar) | `BR6J` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Rockman EXE 6 - Dennoujuu Falzar](Rockman-EXE-6-Dennoujuu-Falzar-BR6J) | `BR6J` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Rockman EXE 6 - Dennoujuu Gregar](Rockman-EXE-6-Dennoujuu-Gregar) | `BR5J` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Rockman EXE 6 - Dennoujuu Gregar](Rockman-EXE-6-Dennoujuu-Gregar-BR5J) | `BR5J` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 e-Reader Link** · **🔌 Battle Chip Gate** |
| [Rockman Zero 3](Rockman-Zero-3) | `BZ3J` | `comm-021` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Rockman Zero 3](Rockman-Zero-3-BZ3J) | `BZ3J` | `comm-021` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 e-Reader Link** |
| [Rocky](Rocky) | `AR8E` | `comm-082` | **VRAM/PRAM probe** · BIOS assets |
| [RPG Tsukuru Advance](RPG-Tsukuru-Advance) | `A8TJ` | `comm-001` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Rugrats - Go Wild](Rugrats-Go-Wild) | `A5WE` | `comm-004` | **💾 MultiBoot** · **🎮 Button Cheat** |

### S

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Sabrina the Teenage Witch - Potion Commotion](Sabrina-the-Teenage-Witch-Potion-Commotion) | `A3BE` | `comm-019` | **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Salt Lake 2002](Salt-Lake-2002) | `AS5E` | `comm-083` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [Sangokushi](Sangokushi) | `ASXJ` | `comm-002` | **💾 MultiBoot** · **🎮 Button Cheat** |
| [Santa Claus Jr. Advance](Santa-Claus-Jr-Advance) | `AXXP` | `—` | **Save format** |
| [Scooby-Doo](Scooby-Doo) | `AP8P` | `comm-004` | **Save file + format** · **💾 MultiBoot** |
| [Scooby-Doo! - Mystery Mayhem](Scooby-Doo-Mystery-Mayhem) | `BMME` | `comm-015` | **Save format** · **📺 Joybus** · **💾 MultiBoot** |
| [Screw Breaker - Goushin DoriRureRo](Screw-Breaker-Goushin-DoriRureRo) | `V49J` | `—` | **📳 Rumble Motor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [SEGA Rally Championship](SEGA-Rally-Championship) | `AYLE` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Sengoku Kakumei Gaiden](Sengoku-Kakumei-Gaiden) | `A7GJ` | `comm-002` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Sennen Kazoku](Sennen-Kazoku) | `BKAJ` | `—` | **⏰ Real-Time Clock (RTC)** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Sennen Kazoku](Sennen-Kazoku-BKAJ) | `BKAJ` | `—` | **⏰ Real-Time Clock (RTC)** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Sennen Kazoku](Sennen-Kazoku-BKAJ-2) | `BKAJ` | `—` | **⏰ Real-Time Clock (RTC)** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Serious Sam Advance](Serious-Sam-Advance) | `AENE` | `comm-044` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Shaman King - Master of Spirits](Shaman-King-Master-of-Spirits) | `BSOP` | `comm-014` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **🎮 4P Link** |
| [Shaman King - Master of Spirits 2](Shaman-King-Master-of-Spirits-2) | `B2MP` | `comm-014` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Shaman King Card Game - Chou Senjiryakketsu 2](Shaman-King-Card-Game-Chou-Senjiryakketsu-2) | `AKAJ` | `comm-002` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Shamu's Deep Sea Adventures](Shamus-Deep-Sea-Adventures) | `BBAE` | `comm-006` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Sheep](Sheep) | `AEPP` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Shifting Gears - Road Trip](Shifting-Gears-Road-Trip) | `A6RE` | `comm-011` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Shikakui Atama o Maruku Suru. Advance - Kanji, Keisan](Shikakui-Atama-o-Maruku-Suru-Advance-Kanji-Keisan) | `B4KJ` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Shikakui Atama o Maruku Suru. Advance - Kokugo, Sansuu, Shakai, Rika](Shikakui-Atama-o-Maruku-Suru-Advance-Kokugo-Sansuu-Shakai-Rika) | `B4RJ` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Shimura Ken no Baka Tonosama - Bakushou Tenka Touitsu Game](Shimura-Ken-no-Baka-Tonosama-Bakushou-Tenka-Touitsu-Game) | `A64J` | `comm-034` | **Save format** · **VRAM/PRAM probe** · **🎮 4P Link** |
| [Shin Bokura no Taiyou - Gyakushuu no Sabata](Shin-Bokura-no-Taiyou-Gyakushuu-no-Sabata) | `U33J` | `—` | **⏰ Real-Time Clock (RTC)** · **☀️ Solar Sensor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Shin Megami Tensei](Shin-Megami-Tensei) | `AAUJ` | `comm-002` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Shin Megami Tensei - Devil Children - Puzzle de Call!](Shin-Megami-Tensei-Devil-Children-Puzzle-de-Call) | `A8ZJ` | `comm-064` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Shin Megami Tensei II](Shin-Megami-Tensei-II) | `A5TJ` | `comm-002` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Shining Force - Resurrection of the Dark Dragon](Shining-Force-Resurrection-of-the-Dark-Dragon) | `AF5E` | `comm-001` | **Save format** · **💾 MultiBoot** |
| [Shiren Monsters - Netsal](Shiren-Monsters-Netsal) | `ANVJ` | `—` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Shrek - Hassle at the Castle](Shrek-Hassle-at-the-Castle) | `AH4E` | `comm-037` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Shrek - Hassle at the Castle](Shrek-Hassle-at-the-Castle-AH4P) | `AH4P` | `comm-037` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Shrek - Reekin' Havoc](Shrek-Reekin-Havoc) | `AOIE` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Shrek - Smash n' Crash Racing](Shrek-Smash-n-Crash-Racing) | `B4IE` | `comm-008` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Shrek - Super Slam](Shrek-Super-Slam) | `B4UE` | `comm-006` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Shrek - Super Slam](Shrek-Super-Slam-B4UP) | `B4UP` | `comm-006` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Shrek - Swamp Kart Speedway](Shrek-Swamp-Kart-Speedway) | `AS4E` | `comm-004` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Shrek the Third](Shrek-the-Third) | `B3HP` | `comm-005` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** |
| [Sigma Star Saga](Sigma-Star-Saga) | `B3GE` | `comm-007` | BIOS assets · **💾 MultiBoot** · **Text/Scene Deep-Dive** |
| [Silent Scope](Silent-Scope) | `AIPE` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Silk to Cotton](Silk-to-Cotton) | `A7IJ` | `comm-001` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [SimCity 2000](SimCity-2000) | `A5CE` | `comm-017` | **Save format** · **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Simple 2960 Tomodachi Series Vol. 4 - The Trump - Minna de Asoberu 12 Shurui no Trump Game](Simple-2960-Tomodachi-Series-Vol-4-The-Trump-Minna-de-Asoberu-12-Shurui-no-Trump-Game) | `BS4J` | `comm-027` | **Save format** · **🎮 4P Link** |
| [Sims 2, The - Pets](Sims-2-The-Pets) | `B4OX` | `comm-015` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Sims, The - Bustin' Out](Sims-The-Bustin-Out) | `ASIE` | `comm-006` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Sister Princess - RePure](Sister-Princess-RePure) | `A4PJ` | `comm-009` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Sitafei De Chuanshuo](Sitafei-De-Chuanshuo) | `ASTC` | `comm-011` | **Save format** · **💾 MultiBoot** |
| [Sky Dancers - They Magically Fly!](Sky-Dancers-They-Magically-Fly) | `B4DE` | `comm-026` | **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Slime Morimori Dragon Quest - Shougeki no Shippo Dan](Slime-Morimori-Dragon-Quest-Shougeki-no-Shippo-Dan) | `A9KJ` | `comm-065` | BIOS assets · **💾 MultiBoot** · **🔌 Game Boy Player Enhanced (Logo)** |
| [Smuggler's Run](Smugglers-Run) | `ASGE` | `comm-009` | **💾 MultiBoot** · **🎮 Button Cheat** |
| [Snap Kid's](Snap-Kids) | `AEAJ` | `—` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Snood 2 - On Vacation](Snood-2-On-Vacation) | `B2VE` | `comm-026` | **🎮 4P Link** · **🎮 Button Cheat** |
| [Soccer Mania](Soccer-Mania) | `ALSE` | `comm-004` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Sonic Advance](Sonic-Advance) | `ASOE` | `comm-016` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** · **Text/Scene Deep-Dive** · **Late-Game Save** |
| [Sonic Advance](Sonic-Advance-ASOP) | `ASOP` | `comm-016` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** · **Late-Game Save** |
| [Sonic Advance](Sonic-Advance-ASOJ) | `ASOJ` | `comm-016` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Sonic Advance 2](Sonic-Advance-2) | `A2NE` | `comm-016` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Sonic Advance 2](Sonic-Advance-2-AS2E) | `AS2E` | `—` | **Save format** · **Verified checksum** |
| [Sonic Advance 3](Sonic-Advance-3) | `B3SE` | `comm-016` | **Save format** · **Verified checksum** · **🎮 Button Cheat** |
| [Sonic Advance 3](Sonic-Advance-3-B3SE) | `B3SE` | `comm-016` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** · **🎮 Button Cheat** |
| [Sonic Advance 3](Sonic-Advance-3-B3SP) | `B3SP` | `comm-016` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Sonic Advance 3](Sonic-Advance-3-B3SP-2) | `B3SP` | `comm-016` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Sonic Advance 3](Sonic-Advance-3-B3SJ) | `B3SJ` | `comm-016` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Sonic Advance 3](Sonic-Advance-3-B3SJ-2) | `B3SJ` | `comm-016` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Sonic Advance 3](Sonic-Advance-3-B3SJ-3) | `B3SJ` | `comm-016` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Sonic Battle](Sonic-Battle) | `BSBE` | `comm-001` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Sonic Pinball Party](Sonic-Pinball-Party) | `A3VE` | `comm-016` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Sonic Pinball Party](Sonic-Pinball-Party-A3VP) | `A3VP` | `comm-016` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** · **Late-Game Save** |
| [Sonic Pinball Party](Sonic-Pinball-Party-A86J) | `A86J` | `comm-016` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Sound of Thunder, A](Sound-of-Thunder-A) | `A3QE` | `—` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Space Channel 5 - Ulala's Cosmic Attack](Space-Channel-5-Ulalas-Cosmic-Attack) | `A5UE` | `comm-061` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Space Hexcite - Maetel Legend EX](Space-Hexcite-Maetel-Legend-EX) | `AJSJ` | `comm-004` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Space Invaders](Space-Invaders) | `AIDE` | `comm-008` | **Save format** · **DirectSound (2 samples)** · **💾 MultiBoot** · **🎮 4P Link** |
| [Spider-Man - Battle for New York](Spider-Man-Battle-for-New-York) | `BC9E` | `unclustered` | **DirectSound (6 samples)** · **📺 Joybus** · **💾 MultiBoot** |
| [Spider-Man - Mysterio's Menace](Spider-Man-Mysterios-Menace) | `ASEE` | `comm-008` | BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Spider-Man 2](Spider-Man-2) | `BSPE` | `comm-004` | **DirectSound (12 samples)** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Spider-Man 2](Spider-Man-2-BSPI) | `BSPI` | `comm-004` | **DirectSound (12 samples)** · **📺 Joybus** · **💾 MultiBoot** |
| [SpongeBob SquarePants - SuperSponge](SpongeBob-SquarePants-SuperSponge) | `ASPE` | `comm-044` | BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [SpongeBob SquarePants and Friends - Battle for Volcano Island](SpongeBob-SquarePants-and-Friends-Battle-for-Volcano-Island) | `BNVP` | `comm-003` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Spy Hunter](Spy-Hunter) | `AHNE` | `—` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Spy Kids Challenger](Spy-Kids-Challenger) | `A2KE` | `—` | **Save format** |
| [Spyro - Attack of the Rhynocs](Spyro-Attack-of-the-Rhynocs) | `AOWE` | `comm-003` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Spyro - Season of Ice](Spyro-Season-of-Ice) | `ASYE` | `comm-003` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Spyro 2 - Season of Flame](Spyro-2-Season-of-Flame) | `A2SE` | `comm-003` | **Save format** · **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [Spyro Advance](Spyro-Advance) | `A4SJ` | `comm-003` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Spyro Orange - The Cortex Conspiracy](Spyro-Orange-The-Cortex-Conspiracy) | `BSTE` | `comm-005` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **Late-Game Save** |
| [Spyro Superpack - Spyro - Season of Ice + Spyro 2 - Season of Flame](Spyro-Superpack-Spyro-Season-of-Ice-Spyro-2-Season-of-Flame) | `B8SE` | `comm-003` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [SSX Tricky](SSX-Tricky) | `AXYE` | `comm-001` | **Save format** · **💾 MultiBoot** |
| [Star Wars - Episode III - Revenge of the Sith](Star-Wars-Episode-III-Revenge-of-the-Sith) | `BE3E` | `comm-019` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Star Wars Trilogy - Apprentice of the Force](Star-Wars-Trilogy-Apprentice-of-the-Force) | `BCKE` | `comm-019` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Starsky & Hutch](Starsky-and-Hutch) | `AYHE` | `—` | **💾 MultiBoot** · **🎮 Button Cheat** |
| [Strawberry Shortcake - Ice Cream Island - Riding Camp](Strawberry-Shortcake-Ice-Cream-Island-Riding-Camp) | `B35P` | `—` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Strawberry Shortcake - Sweet Dreams](Strawberry-Shortcake-Sweet-Dreams) | `B4TE` | `comm-031` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [Street Fighter Alpha 3](Street-Fighter-Alpha-3) | `AZUE` | `—` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Street Fighter Alpha 3](Street-Fighter-Alpha-3-AZUP) | `AZUP` | `—` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Street Racing Syndicate](Street-Racing-Syndicate) | `BCZE` | `comm-002` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Sum of All Fears, The](Sum-of-All-Fears-The) | `AA6E` | `comm-007` | **Save format** · **Verified checksum** · **💾 MultiBoot** |
| [Summon Night - Craft Sword Monogatari - Hajimari no Ishi](Summon-Night-Craft-Sword-Monogatari-Hajimari-no-Ishi) | `B3CJ` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Enhanced (Logo)** · **🎮 Button Cheat** |
| [Summon Night - Craft Sword Monogatari 2](Summon-Night-Craft-Sword-Monogatari-2) | `BSKJ` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Enhanced (Logo)** |
| [Summon Night - Swordcraft Story 2](Summon-Night-Swordcraft-Story-2) | `BSKE` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Enhanced (Logo)** |
| [Super Bubble Pop](Super-Bubble-Pop) | `AVZP` | `comm-003` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Super Mario Advance](Super-Mario-Advance) | `AMAE` | `comm-009` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Super Mario Advance 2 - Super Mario World](Super-Mario-Advance-2-Super-Mario-World) | `AA2E` | `comm-001` | **Save format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** · **Late-Game Save** |
| [Super Mario Advance 3 - Yoshi's Island](Super-Mario-Advance-3-Yoshis-Island) | `A3AE` | `comm-001` | **Save format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** · **Late-Game Save** |
| [Super Mario Advance 3 - Yoshi's Island](Super-Mario-Advance-3-Yoshis-Island-A3AP) | `A3AP` | `comm-001` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Super Mario Advance 4 - Super Mario 3 + Mario Brothers](Super-Mario-Advance-4-Super-Mario-3-Mario-Brothers) | `AX4J` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** · **🔌 e-Reader Link** |
| [Super Mario Advance 4 - Super Mario 3 + Mario Brothers](Super-Mario-Advance-4-Super-Mario-3-Mario-Brothers-AX4J) | `AX4J` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** · **🔌 e-Reader Link** |
| [Super Mario Advance 4 - Super Mario 3 + Mario Brothers](Super-Mario-Advance-4-Super-Mario-3-Mario-Brothers-AX4J-2) | `AX4J` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** · **🔌 e-Reader Link** |
| [Super Mario Advance 4 - Super Mario 3 + Mario Brothers](Super-Mario-Advance-4-Super-Mario-3-Mario-Brothers-AX4J-3) | `AX4J` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** · **🔌 e-Reader Link** |
| [Super Mario Advance 4 - Super Mario 3 + Mario Brothers](Super-Mario-Advance-4-Super-Mario-3-Mario-Brothers-AX4J-4) | `AX4J` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** · **🔌 e-Reader Link** |
| [Super Mario Advance 4 - Super Mario Bros. 3](Super-Mario-Advance-4-Super-Mario-Bros-3) | `AX4E` | `comm-001` | **Save format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** · **🔌 e-Reader Link** |
| [Super Mario Advance 4 - Super Mario Bros. 3](Super-Mario-Advance-4-Super-Mario-Bros-3-AX4E) | `AX4E` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** · **🔌 e-Reader Link** |
| [Super Mario Advance 4 - Super Mario Bros. 3](Super-Mario-Advance-4-Super-Mario-Bros-3-AX4E-2) | `AX4E` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** · **🔌 e-Reader Link** |
| [Super Mario Advance 4 - Super Mario Bros. 3](Super-Mario-Advance-4-Super-Mario-Bros-3-AX4E-3) | `AX4E` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** · **🔌 e-Reader Link** |
| [Super Mario Advance 4 - Super Mario Bros. 3](Super-Mario-Advance-4-Super-Mario-Bros-3-AX4P) | `AX4P` | `comm-001` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** · **🔌 e-Reader Link** · **Late-Game Save** |
| [Super Mario Advance 4 - Super Mario Bros. 3](Super-Mario-Advance-4-Super-Mario-Bros-3-AX4P-2) | `AX4P` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** · **🔌 e-Reader Link** · **Late-Game Save** |
| [Super Mario Advance 4 - Super Mario Bros. 3](Super-Mario-Advance-4-Super-Mario-Bros-3-AX4P-3) | `AX4P` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** · **🔌 e-Reader Link** · **Late-Game Save** |
| [Super Mario Advance 4 - Super Mario Bros. 3](Super-Mario-Advance-4-Super-Mario-Bros-3-AX4P-4) | `AX4P` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** · **🔌 e-Reader Link** · **Late-Game Save** |
| [Super Monkey Ball Jr.](Super-Monkey-Ball-Jr) | `ALUP` | `comm-009` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** · **Late-Game Save** |
| [Super Puzzle Fighter II](Super-Puzzle-Fighter-II) | `AZ8E` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Super Real Mahjong Dousoukai](Super-Real-Mahjong-Dousoukai) | `BDMJ` | `comm-010` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Super Robot Taisen - Original Generation](Super-Robot-Taisen-Original-Generation) | `AOGE` | `comm-001` | **Save format** · **Verified checksum** |
| [Super Robot Taisen - Original Generation 2](Super-Robot-Taisen-Original-Generation-2) | `A2TE` | `comm-041` | **Save format** · **Verified checksum** |
| [Super Robot Taisen D](Super-Robot-Taisen-D) | `A6SJ` | `comm-010` | **💾 MultiBoot** · **🎮 Button Cheat** |
| [Super Robot Taisen J](Super-Robot-Taisen-J) | `B6JJ` | `comm-010` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Surf's Up](Surfs-Up) | `BXUX` | `comm-019` | **Save format** · **💾 MultiBoot** |
| [Sutakomi - Star Communicator](Sutakomi-Star-Communicator) | `ASKJ` | `—` | **📺 Joybus** · **🎮 4P Link** · **🔌 Mobile Adapter GB (CGB-005)** |
| [Sword of Mana](Sword-of-Mana) | `AVSE` | `comm-009` | **Save file + format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |

### T

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Tactics Ogre - The Knight of Lodis](Tactics-Ogre-The-Knight-of-Lodis) | `ATOE` | `comm-002` | **Save file + format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** · **Text/Scene Deep-Dive** |
| [Tak 2 - The Staff of Dreams](Tak-2-The-Staff-of-Dreams) | `BT9X` | `comm-004` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** |
| [Tak and the Power of Juju](Tak-and-the-Power-of-Juju) | `BJUE` | `comm-004` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Tales of Phantasia](Tales-of-Phantasia) | `AN8E` | `comm-001` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Tales of Phantasia](Tales-of-Phantasia-BTEE) | `BTEE` | `—` | **Save format** · **Verified checksum** |
| [Tales of the World - Summoner's Lineage](Tales-of-the-World-Summoners-Lineage) | `A9PJ` | `comm-009` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Tantei Gakuen Q - Kyuukyoku Trick ni Idome!](Tantei-Gakuen-Q-Kyuukyoku-Trick-ni-Idome) | `BTIJ` | `comm-001` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Teenage Mutant Ninja Turtles Double Pack](Teenage-Mutant-Ninja-Turtles-Double-Pack) | `BT8E` | `comm-002` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Tekken Advance](Tekken-Advance) | `ATKE` | `comm-011` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Tennis Masters Series 2003](Tennis-Masters-Series-2003) | `AT8P` | `comm-002` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Tennis no Ouji-sama - Genius Boys Academy](Tennis-no-Ouji-sama-Genius-Boys-Academy) | `ATIJ` | `comm-014` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Tennis no Ouji-sama 2003 - Cool Blue](Tennis-no-Ouji-sama-2003-Cool-Blue) | `A9LJ` | `comm-014` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Tennis no Ouji-sama 2003 - Passion Red](Tennis-no-Ouji-sama-2003-Passion-Red) | `A8RJ` | `comm-014` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Tennis no Ouji-sama 2004 - Glorious Gold](Tennis-no-Ouji-sama-2004-Glorious-Gold) | `B4GJ` | `comm-014` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Tennis no Ouji-sama 2004 - Stylish Silver](Tennis-no-Ouji-sama-2004-Stylish-Silver) | `B4SJ` | `comm-014` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [TG Rally](TG-Rally) | `BTGP` | `comm-023` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [The Legend of Zelda - The Minish Cap](The-Legend-of-Zelda-The-Minish-Cap) | `AZCE` | `comm-021` | **Save format** · **Verified checksum** · **Text/Scene Deep-Dive** |
| [Three-in-One Pack - Connect Four + Perfection + Trouble](Three-in-One-Pack-Connect-Four-Perfection-Trouble) | `B65E` | `comm-026` | **💾 MultiBoot** · **🎮 Button Cheat** |
| [Three-in-One Pack - Risk + Battleship + Clue](Three-in-One-Pack-Risk-Battleship-Clue) | `B66E` | `—` | **💾 MultiBoot** · **🎮 Button Cheat** |
| [Three-in-One Pack - Sorry! + Aggravation + Scrabble Junior](Three-in-One-Pack-Sorry-Aggravation-Scrabble-Junior) | `B67E` | `comm-026` | BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Thunder Alley](Thunder-Alley) | `BTHE` | `comm-036` | **💾 MultiBoot** · **🎮 Button Cheat** |
| [Tiger Woods PGA Tour 2004](Tiger-Woods-PGA-Tour-2004) | `BTWE` | `comm-029` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Tim Burton's The Nightmare Before Christmas - The Pumpkin King](Tim-Burtons-The-Nightmare-Before-Christmas-The-Pumpkin-King) | `BNCE` | `—` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Tiny Toon Adventures - Wacky Stackers](Tiny-Toon-Adventures-Wacky-Stackers) | `AWSE` | `comm-004` | **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Titeuf - Mega Compet](Titeuf-Mega-Compet) | `BTCF` | `comm-003` | **💾 MultiBoot** · **🎮 Button Cheat** |
| [TMNT - Teenage Mutant Ninja Turtles](TMNT-Teenage-Mutant-Ninja-Turtles) | `BEXP` | `comm-019` | **Save file + format** · **💾 MultiBoot** |
| [TOCA World Touring Cars](TOCA-World-Touring-Cars) | `ATQP` | `comm-070` | **Save format** · BIOS assets · **🎮 4P Link** |
| [Tokimeki Yume Series 1 - Ohanaya-san ni Narou!](Tokimeki-Yume-Series-1-Ohanaya-san-ni-Narou) | `AF7J` | `comm-002` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Tokyo Xtreme Racer Advance](Tokyo-Xtreme-Racer-Advance) | `BTZE` | `comm-026` | **🎮 4P Link** · **🎮 Button Cheat** |
| [Tom Clancy's Rainbow Six - Rogue Spear](Tom-Clancys-Rainbow-Six-Rogue-Spear) | `AR6E` | `comm-007` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Tom Clancy's Splinter Cell](Tom-Clancys-Splinter-Cell) | `AO4E` | `comm-019` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Tom Clancy's Splinter Cell - Pandora Tomorrow](Tom-Clancys-Splinter-Cell-Pandora-Tomorrow) | `BSLP` | `comm-019` | **Save format** · **💾 MultiBoot** |
| [Tomato Adventure](Tomato-Adventure) | `AGLJ` | `comm-004` | BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Tony Hawk's American Sk8land](Tony-Hawks-American-Sk8land) | `BH9E` | `comm-005` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **Text/Scene Deep-Dive** |
| [Tony Hawk's American Sk8land](Tony-Hawks-American-Sk8land-BH9P) | `BH9P` | `comm-005` | **Save format** · **📺 Joybus** · **💾 MultiBoot** |
| [Tony Hawk's Downhill Jam](Tony-Hawks-Downhill-Jam) | `BXSE` | `comm-005` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Tony Hawk's Pro Skater 2](Tony-Hawks-Pro-Skater-2) | `ATHE` | `—` | **Save format** · **Verified checksum** · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Tony Hawk's Pro Skater 2](Tony-Hawks-Pro-Skater-2-ATHE) | `ATHE` | `—` | **Save format** · **Verified checksum** · **🎮 Button Cheat** |
| [Tony Hawk's Pro Skater 3](Tony-Hawks-Pro-Skater-3) | `AT3F` | `comm-008` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Tony Hawk's Underground](Tony-Hawks-Underground) | `BTOE` | `comm-005` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Top Gear GT Championship](Top-Gear-GT-Championship) | `ATCE` | `comm-009` | **Save format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Top Gun - Combat Zones](Top-Gun-Combat-Zones) | `A2YE` | `comm-042` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [Top Gun - Firestorm Advance](Top-Gun-Firestorm-Advance) | `ATGE` | `comm-026` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Top Spin 2](Top-Spin-2) | `B27P` | `comm-007` | **Save format** · **📺 Joybus** · **💾 MultiBoot** |
| [Totally Spies!](Totally-Spies) | `BTUE` | `comm-003` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Tottoko Hamutarou - Hamu-Hamu Sports](Tottoko-Hamutarou-Hamu-Hamu-Sports) | `B85A` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🔌 Game Boy Player Enhanced (Logo)** |
| [Tottoko Hamutarou 4 - Nijiiro Daikoushin Dechu](Tottoko-Hamutarou-4-Nijiiro-Daikoushin-Dechu) | `A84J` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🔌 Game Boy Player Enhanced (Logo)** |
| [Trollz - Hair Affair!](Trollz-Hair-Affair) | `BT6P` | `comm-004` | **Save format** · **💾 MultiBoot** |
| [Tron 2.0 - Killer App](Tron-2-0-Killer-App) | `BTNP` | `comm-003` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Turbo Turtle Adventure](Turbo-Turtle-Adventure) | `AK3E` | `comm-001` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Turok - Evolution](Turok-Evolution) | `AT4E` | `comm-004` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |

### U

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Ueki no Housoku - Jingi Sakuretsu! Nouryokusha Battle](Ueki-no-Housoku-Jingi-Sakuretsu-Nouryokusha-Battle) | `BUHJ` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Game Boy Player Rumble (libgbp)** |
| [Ultimate Beach Soccer](Ultimate-Beach-Soccer) | `AVEE` | `comm-007` | **Save format** · **📺 Joybus** · **💾 MultiBoot** |
| [Ultimate Card Games](Ultimate-Card-Games) | `BUCE` | `comm-005` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Ultimate Muscle - The Kinnikuman Legacy - The Path of the Superhero](Ultimate-Muscle-The-Kinnikuman-Legacy-The-Path-of-the-Superhero) | `AK2E` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Urbz, The - Sims in the City](Urbz-The-Sims-in-the-City) | `BOCE` | `comm-006` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |

### V

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [V-Master Cross](V-Master-Cross) | `AVMJ` | `—` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [V.I.P.](V-I-P) | `AVPP` | `comm-020` | BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Vattroller X](Vattroller-X) | `BRXJ` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🎮 Button Cheat** |
| [Vattroller X - Taikenban](Vattroller-X-Taikenban) | `BRXJ` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** · **🎮 Button Cheat** |
| [Virtual Kasparov](Virtual-Kasparov) | `AVKP` | `comm-042` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |

### W

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Wagamama Fairy Mirumo de Pon! - Dokidoki Memorial Panic](Wagamama-Fairy-Mirumo-de-Pon-Dokidoki-Memorial-Panic) | `BMIJ` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Wagamama Fairy Mirumo de Pon! - Nazo no Kagi to Shinjitsu no Tobira](Wagamama-Fairy-Mirumo-de-Pon-Nazo-no-Kagi-to-Shinjitsu-no-Tobira) | `BWPJ` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Wagamama Fairy Mirumo de Pon! - Yume no Kakera](Wagamama-Fairy-Mirumo-de-Pon-Yume-no-Kakera) | `BWFJ` | `—` | **📺 Joybus** · **🎮 Button Cheat** |
| [Wakeboarding Unleashed Featuring Shaun Murray](Wakeboarding-Unleashed-Featuring-Shaun-Murray) | `AWDE` | `comm-009` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Wanko de Kururin! Wancle](Wanko-de-Kururin-Wancle) | `BWKJ` | `comm-018` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Wario Land 4](Wario-Land-4) | `AWAE` | `comm-047` | **Save format** · **Verified checksum** · **💾 MultiBoot** |
| [WarioWare - Twisted!](WarioWare-Twisted) | `RZWE` | `—` | **Save format** · **Verified checksum** · **📳 Rumble Motor** · **🎯 Tilt / Gyro Sensor** · **📺 Joybus** · **💾 MultiBoot** |
| [WarioWare, Inc. - Minigame Mania](WarioWare-Inc-Minigame-Mania) | `AZWP` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **Late-Game Save** |
| [Wer Wird Millionaer](Wer-Wird-Millionaer) | `A55D` | `comm-051` | **VRAM/PRAM probe** · **📺 Joybus** · **💾 MultiBoot** |
| [Whistle! - Dai-37-kai Tokyo-to Chuugakkou Sougou Taiiku Soccer Taikai](Whistle-Dai-37-kai-Tokyo-to-Chuugakkou-Sougou-Taiiku-Soccer-Taikai) | `A73J` | `comm-001` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Winter Sports](Winter-Sports) | `BWYP` | `—` | **Save format** · **📺 Joybus** |
| [WinX Club - Quest for the Codex](WinX-Club-Quest-for-the-Codex) | `BWVE` | `comm-004` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Wizardry Summoner](Wizardry-Summoner) | `AWZJ` | `comm-002` | **Save format** · **🎮 4P Link** |
| [Wolfenstein 3D](Wolfenstein-3D) | `AWOE` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [World Advance Soccer - Shouri e no Michi](World-Advance-Soccer-Shouri-e-no-Michi) | `AASJ` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [World Poker Tour](World-Poker-Tour) | `B26E` | `comm-086` | **VRAM/PRAM probe** · **💾 MultiBoot** |
| [WTA Tour Tennis](WTA-Tour-Tennis) | `ATEE` | `comm-069` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [WTA Tour Tennis Pocket](WTA-Tour-Tennis-Pocket) | `ACIJ` | `comm-069` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |

### X

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [X-Men - The Official Game](X-Men-The-Official-Game) | `B3XE` | `comm-007` | **Save format** |

### Y

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Yggdra Union - We'll Never Fight Alone](Yggdra-Union-Well-Never-Fight-Alone) | `BYUP` | `—` | **Save format** · **💾 MultiBoot** |
| [Yoshi no Banyuuinryoku](Yoshi-no-Banyuuinryoku) | `KYGJ` | `—` | **🎯 Tilt / Gyro Sensor** · **💾 MultiBoot** |
| [Yoshi Topsy-Turvy](Yoshi-Topsy-Turvy) | `KYGE` | `—` | **🎯 Tilt / Gyro Sensor** · **💾 MultiBoot** |
| [Yoshi's Universal Gravitation](Yoshis-Universal-Gravitation) | `KYGP` | `—` | **🎯 Tilt / Gyro Sensor** · **💾 MultiBoot** |
| [Yu-Gi-Oh! - 7 Trials to Glory - World Championship Tournament 2005](Yu-Gi-Oh-7-Trials-to-Glory-World-Championship-Tournament-2005) | `BY7E` | `comm-014` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Yu-Gi-Oh! - Day of the Duelist - World Championship Tournament 2005](Yu-Gi-Oh-Day-of-the-Duelist-World-Championship-Tournament-2005) | `BYOP` | `comm-014` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Yu-Gi-Oh! - Destiny Board Traveler](Yu-Gi-Oh-Destiny-Board-Traveler) | `BYDP` | `comm-001` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Yu-Gi-Oh! - Reshef of Destruction](Yu-Gi-Oh-Reshef-of-Destruction) | `AY8E` | `comm-002` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Yu-Gi-Oh! - Ultimate Masters - World Championship Tournament 2006](Yu-Gi-Oh-Ultimate-Masters-World-Championship-Tournament-2006) | `BY6E` | `comm-014` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Yu-Gi-Oh! Double Pack](Yu-Gi-Oh-Double-Pack) | `BY2E` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Yu-Gi-Oh! Double Pack 2](Yu-Gi-Oh-Double-Pack-2) | `BYVE` | `comm-001` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Yu-Gi-Oh! Duel Monsters 5 Expert 1](Yu-Gi-Oh-Duel-Monsters-5-Expert-1) | `AY5J` | `comm-014` | **💾 MultiBoot** · **🎮 4P Link** · **🔌 Mobile Adapter GB (CGB-005)** |
| [Yu-Gi-Oh! Duel Monsters 6 Expert 2](Yu-Gi-Oh-Duel-Monsters-6-Expert-2) | `AY6J` | `comm-014` | **Save format** · **🎮 4P Link** |
| [Yu-Gi-Oh! Duel Monsters 7 - Kettou Toshi Densetsu](Yu-Gi-Oh-Duel-Monsters-7-Kettou-Toshi-Densetsu) | `AY7J` | `comm-002` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Yu-Gi-Oh! Duel Monsters GX - Mezase Duel King!](Yu-Gi-Oh-Duel-Monsters-GX-Mezase-Duel-King) | `BYGJ` | `comm-014` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Yu-Gi-Oh! Duel Monsters International 2](Yu-Gi-Oh-Duel-Monsters-International-2) | `BYIJ` | `comm-014` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Yu-Gi-Oh! GX - Duel Academy](Yu-Gi-Oh-GX-Duel-Academy) | `BYGE` | `comm-014` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Yuujou no Victory Goal 4v4 Arashi - Get the Goal!!](Yuujou-no-Victory-Goal-4v4-Arashi-Get-the-Goal) | `A4VJ` | `comm-001` | **Save format** · BIOS assets · **🎮 4P Link** |

### Z

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Zapper - One Wicked Cricket!](Zapper-One-Wicked-Cricket) | `AZPE` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Zatchbell! - Electric Arena](Zatchbell-Electric-Arena) | `A4GE` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Zen-Nihon GT Senshuken](Zen-Nihon-GT-Senshuken) | `AGTJ` | `comm-009` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Mobile Adapter GB (CGB-005)** |
| [Zen-Nihon Shounen Soccer Taikai 2 - Mezase Nihon-ichi!](Zen-Nihon-Shounen-Soccer-Taikai-2-Mezase-Nihon-ichi) | `A2ZJ` | `comm-059` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** · **🎮 Button Cheat** |
| [Zero One](Zero-One) | `AF3J` | `comm-055` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Zero One SP](Zero-One-SP) | `BZOJ` | `comm-055` | BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Zero-Tours](Zero-Tours) | `AZTJ` | `comm-078` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **🔌 Mobile Adapter GB (CGB-005)** |
| [Zettaizetsumei Dangerous Jiisan - Naki no 1-kai - Zettaifukujuu Violence Kouchou - Wagahai ga 1-ban Erainjai!!](Zettaizetsumei-Dangerous-Jiisan-Naki-no-1-kai-Zettaifukujuu-Violence-Kouchou-Wagahai-ga-1-ban-Erainjai) | `BZGJ` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Zettaizetsumei Dangerous Jiisan - Shijou Saikyou no Dogeza](Zettaizetsumei-Dangerous-Jiisan-Shijou-Saikyou-no-Dogeza) | `BZDJ` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 Button Cheat** |
| [Zoids - Legacy](Zoids-Legacy) | `AZ2E` | `comm-056` | **Save file + format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Zoku Bokura no Taiyou - Taiyou Shounen Django](Zoku-Bokura-no-Taiyou-Taiyou-Shounen-Django) | `U32J` | `—` | **⏰ Real-Time Clock (RTC)** · **☀️ Solar Sensor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Zoku Bokura no Taiyou - Taiyou Shounen Django](Zoku-Bokura-no-Taiyou-Taiyou-Shounen-Django-U32J) | `U32J` | `—` | **⏰ Real-Time Clock (RTC)** · **☀️ Solar Sensor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Zooo - Action Puzzle Game](Zooo-Action-Puzzle-Game) | `BMZP` | `comm-057` | **Save format** · BIOS assets · **💾 MultiBoot** |

# gbakit

Welcome to the wiki for [gbakit](https://github.com/JidouGhost-TL/gbakit), a clean-room Rust toolkit and research archive for studying Game Boy Advance (AGB) software, built on [formatkit](https://github.com/JidouGhost-TL/formatkit).

## Using gbakit

[gbakit](Getting-Started) inspects GBA cartridge headers and SDK tags, decodes/encodes all GBA BIOS compression formats (`LZ77`, `RLE`, `Huffman 4/8-bit`, `BitUnPack`, `Diff8`/`Diff16`), renders PPU graphics (`4bpp`/`8bpp` tiles, OAM sprites, text BGs, Mode 3/4, bitmap fonts), parses DirectSound & `m4a` audio, compiles SoundFont 2.04 (`.sf2`) virtual soundbanks, and verifies/repairs GBA battery saves (`.sav`). Start with **[Getting Started](Getting-Started)** and **[Architecture](Architecture)**.

## Full Corpus Browser (3,377 ROMs & 3,485 Screenshots)

Browse the complete searchable corpus of **3,377 GBA ROMs** (**1,708 header families**, **3,485 bounded screenshots**, **91 live VRAM tile sheets**, and **3,036 trace-guided Ghidra analyses**) in the interactive web browser:

- **Launch Full Corpus Browser:** **[https://jidoughost-tl.github.io/gbakit/](https://jidoughost-tl.github.io/gbakit/)**

**Browse by topic:** [Getting Started](Getting-Started) · [Graphics & PPU Asset Extraction](Graphics-PPU-Asset-Extraction) · [Romhack Patching (UPS & BPS)](Romhack-Patching-UPS-BPS) · [Verified Debug Menus](Debug-Menu-Patches) (50 titles) · [Cartridge Hardware](Cartridge-Hardware) (78 titles: [Hardware Sensors](Hardware-Sensors)) · [Link & Multiplayer](Link-Multiplayer) (3,082 titles: [Wireless RFU](Wireless-Adapter-RFU) · [Joybus Protocol Bridge](GameCube-Joybus) · [MultiBoot Museum](MultiBoot-Museum)) · [Save data](Save-Data) (215 games) · [M4A Audio & SoundFont 2](Audio-M4A-Sound-Engine) · [Common data formats](Common-Data-Formats) · [Engine & SDK communities](Engine-SDK-Communities) (91) · [Hardware MMIO](Ghidra-Hardware-MMIO) · [Architecture](Architecture)

## Featured Researched Games (494 Titles)

Each game page includes screenshots, header/community metadata, BIOS asset counts, live VRAM/PRAM or DirectSound audio data, and links to detailed save-format maps where reverse-engineered.

Jump to: [A](#a) [B](#b) [C](#c) [D](#d) [E](#e) [F](#f) [G](#g) [H](#h) [I](#i) [J](#j) [K](#k) [L](#l) [M](#m) [N](#n) [O](#o) [P](#p) [R](#r) [S](#s) [T](#t) [U](#u) [V](#v) [W](#w) [Y](#y) [Z](#z)

### #

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [007 - NightFire](007-NightFire) | `A7OE` | `—` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [2 Games in 1 - Sonic Battle + Sonic Pinball Party](2-Games-in-1-Sonic-Battle-Sonic-Pinball-Party) | `BW6P` | `comm-016` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [2 Games in 1! - Dragon Ball Z - Buu's Fury + Dragon Ball GT - Transformation](2-Games-in-1-Dragon-Ball-Z-Buus-Fury-Dragon-Ball-GT-Transformation) | `BUFE` | `comm-024` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |

### A

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Activision Anthology](Activision-Anthology) | `BAVE` | `comm-003` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Advance Guardian Heroes](Advance-Guardian-Heroes) | `BGCE` | `comm-001` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Advance Wars](Advance-Wars) | `AWRP` | `comm-009` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Advance Wars 2 - Black Hole Rising](Advance-Wars-2-Black-Hole-Rising) | `AW2E` | `comm-009` | **Save file + format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Adventures of Jimmy Neutron Boy Genius, The - Attack of the Twonkies](Adventures-of-Jimmy-Neutron-Boy-Genius-The-Attack-of-the-Twonkies) | `BJYE` | `comm-023` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** |
| [Aero the Acro-Bat](Aero-the-Acro-Bat) | `AAOE` | `comm-002` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** |
| [AGB Aging Cartridge](AGB-Aging-Cartridge) | `TCHK` | `comm-001` | **Save file + format** · **📺 Joybus** · **🎮 4P Link** |
| [AirForce Delta Storm](AirForce-Delta-Storm) | `AAKE` | `comm-066` | **VRAM/PRAM probe** · **💾 MultiBoot** |
| [Aladdin](Aladdin) | `AJ6J` | `comm-076` | **Save file + format** · **Verified checksum** · **VRAM/PRAM probe** · **💾 MultiBoot** |
| [Aladdin](Aladdin-BADE) | `BADE` | `comm-076` | **Save format** · **Verified checksum** · **💾 MultiBoot** |
| [Aladdin](Aladdin-BADE-2) | `BADE` | `comm-076` | **Save format** · **Verified checksum** |
| [Aladdin](Aladdin-BADP) | `BADP` | `comm-076` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [All-Star Baseball 2004](All-Star-Baseball-2004) | `ASNB` | `comm-009` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [All-Star Baseball 2004](All-Star-Baseball-2004-AA3E) | `AA3E` | `comm-009` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Arthur and the Invisibles](Arthur-and-the-Invisibles) | `B2NE` | `comm-003` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [ATV - Quad Power Racing](ATV-Quad-Power-Racing) | `AQRE` | `comm-023` | **VRAM/PRAM probe** · **💾 MultiBoot** |

### B

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Backyard Baseball](Backyard-Baseball) | `ACKE` | `comm-053` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Barbie as The Island Princess](Barbie-as-The-Island-Princess) | `BBNE` | `comm-088` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Barnyard](Barnyard) | `BBYX` | `comm-003` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Baseball Advance](Baseball-Advance) | `ABPE` | `comm-068` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Bionicle - Matoran Adventures](Bionicle-Matoran-Adventures) | `A5AE` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Bionicle Heroes](Bionicle-Heroes) | `BIHP` | `comm-006` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [bit Generations - Boundish](bit-Generations-Boundish) | `BVDJ` | `comm-091` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [bit Generations - Coloris](bit-Generations-Coloris) | `BVAJ` | `comm-001` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [bit Generations - Dialhex](bit-Generations-Dialhex) | `BVBJ` | `comm-090` | **VRAM/PRAM probe** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [bit Generations - Digidrive](bit-Generations-Digidrive) | `BVHJ` | `comm-002` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Blender Bros.](Blender-Bros) | `ABRE` | `comm-010` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Boktai - The Sun Is in Your Hand](Boktai-The-Sun-Is-in-Your-Hand) | `A3IJ` | `comm-010` | BIOS assets · **⏰ Real-Time Clock (RTC)** · **☀️ Solar Sensor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Boktai - The Sun Is in Your Hand](Boktai-The-Sun-Is-in-Your-Hand-U3IP) | `U3IP` | `—` | **⏰ Real-Time Clock (RTC)** · **☀️ Solar Sensor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Boktai - The Sun Is in Your Hand](Boktai-The-Sun-Is-in-Your-Hand-U3IE) | `U3IE` | `—` | **⏰ Real-Time Clock (RTC)** · **☀️ Solar Sensor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Boktai 2 - Solar Boy Django](Boktai-2-Solar-Boy-Django) | `U32P` | `—` | **⏰ Real-Time Clock (RTC)** · **☀️ Solar Sensor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Boktai 2 - Solar Boy Django](Boktai-2-Solar-Boy-Django-U32E) | `U32E` | `—` | **⏰ Real-Time Clock (RTC)** · **☀️ Solar Sensor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Bokura no Taiyou - Taiyou Action RPG](Bokura-no-Taiyou-Taiyou-Action-RPG) | `U3IJ` | `—` | **⏰ Real-Time Clock (RTC)** · **☀️ Solar Sensor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Bomberman Max 2 - Blue Advance](Bomberman-Max-2-Blue-Advance) | `AMHP` | `comm-079` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Bomberman Max 2 - Blue Advance](Bomberman-Max-2-Blue-Advance-AMHE) | `AMHE` | `comm-079` | **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Bomberman Max 2 - Red Advance](Bomberman-Max-2-Red-Advance) | `AMYP` | `comm-079` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Bookworm](Bookworm) | `BKWE` | `comm-003` | **DirectSound (6 samples)** · **💾 MultiBoot** |
| [Bouken Yuuki Pluster World - Pluston GP](Bouken-Yuuki-Pluster-World-Pluston-GP) | `A2PJ` | `comm-010` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Boulder Dash EX](Boulder-Dash-EX) | `ABDP` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Bratz](Bratz) | `A2RE` | `comm-020` | **Save file + format** · **Verified checksum** · **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Bratz - Rock Angelz](Bratz-Rock-Angelz) | `BRRE` | `comm-001` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Breath of Fire](Breath-of-Fire) | `ABFE` | `comm-067` | **Save file + format** · BIOS assets · **🎮 4P Link** |
| [Breath of Fire II](Breath-of-Fire-II) | `AB2E` | `comm-067` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Brother Bear](Brother-Bear) | `BBRE` | `comm-005` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Bubble Bobble - Old & New](Bubble-Bobble-Old-and-New) | `A2BJ` | `comm-002` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |

### C

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Carrera Power Slide](Carrera-Power-Slide) | `AEDP` | `comm-004` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Cars](Cars) | `BCAE` | `comm-004` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Castlevania - Aria of Sorrow](Castlevania-Aria-of-Sorrow) | `A2CP` | `comm-048` | **Save file + format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Castlevania - Aria of Sorrow](Castlevania-Aria-of-Sorrow-A2CE) | `A2CE` | `comm-048` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Castlevania - Byakuya no Concerto](Castlevania-Byakuya-no-Concerto) | `ACHJ` | `comm-048` | **Save file + format** · **💾 MultiBoot** |
| [Castlevania - Circle of the Moon](Castlevania-Circle-of-the-Moon) | `AAME` | `comm-009` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Castlevania - Harmony of Dissonance](Castlevania-Harmony-of-Dissonance) | `BCHE` | `comm-015` | **Save format** · **Verified checksum** |
| [Charlie and the Chocolate Factory](Charlie-and-the-Chocolate-Factory) | `BCFE` | `comm-029` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** |
| [Chicken Shoot](Chicken-Shoot) | `B6FE` | `comm-087` | **VRAM/PRAM probe** · **DirectSound (2 samples)** · **💾 MultiBoot** · **🎮 4P Link** |
| [Chronicles of Narnia, The - The Lion, the Witch and the Wardrobe](Chronicles-of-Narnia-The-The-Lion-the-Witch-and-the-Wardrobe) | `B2WE` | `comm-006` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Cinderella - Magical Dreams](Cinderella-Magical-Dreams) | `BCDP` | `comm-020` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Classic NES Series - Donkey Kong](Classic-NES-Series-Donkey-Kong) | `FDKE` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Classic NES Series - Dr. Mario](Classic-NES-Series-Dr-Mario) | `FDME` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Classic NES Series - Ice Climber](Classic-NES-Series-Ice-Climber) | `FICE` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Classic NES Series - Pac-Man](Classic-NES-Series-Pac-Man) | `FP7E` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Classic NES Series - Super Mario Bros.](Classic-NES-Series-Super-Mario-Bros) | `FSME` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Classic NES Series - Xevious](Classic-NES-Series-Xevious) | `FXVE` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Colin McRae Rally 2.0](Colin-McRae-Rally-2-0) | `ACME` | `comm-070` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Crash Bandicoot Purple - Ripto's Rampage](Crash-Bandicoot-Purple-Riptos-Rampage) | `BD4E` | `comm-005` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Crash of the Titans](Crash-of-the-Titans) | `BQCE` | `comm-006` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** |
| [Crazy Chase](Crazy-Chase) | `ACCE` | `comm-035` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [Crazy Taxi - Catch a Ride](Crazy-Taxi-Catch-a-Ride) | `A3CE` | `comm-060` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [Croket! 4 - Bank no Mori no Mamorigami](Croket-4-Bank-no-Mori-no-Mamorigami) | `BK4J` | `comm-001` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Crushed Baseball](Crushed-Baseball) | `BCBE` | `comm-006` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Cubix - Robots for Everyone - Clash 'N Bash](Cubix-Robots-for-Everyone-Clash-N-Bash) | `ACXE` | `comm-025` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |

### D

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Dai-mahjong.](Dai-mahjong) | `AHMJ` | `comm-075` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Danny Phantom - The Ultimate Enemy](Danny-Phantom-The-Ultimate-Enemy) | `BUEE` | `comm-001` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Derby Stallion Advance](Derby-Stallion-Advance) | `A8PJ` | `comm-063` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Di Gi Charat - DigiCommunication](Di-Gi-Charat-DigiCommunication) | `A3OJ` | `comm-050` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Diadroids World - Evil Teikoku no Yabou](Diadroids-World-Evil-Teikoku-no-Yabou) | `ADDJ` | `—` | **Save file + format** · **Verified checksum** · **📺 Joybus** |
| [Diddy Kong Pilot](Diddy-Kong-Pilot) | `RARE` | `comm-002` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Digimon - Battle Spirit](Digimon-Battle-Spirit) | `A8SP` | `comm-011` | **Save file + format** · **Verified checksum** |
| [Digimon - Battle Spirit 2](Digimon-Battle-Spirit-2) | `BDSP` | `comm-011` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Digimon Racing](Digimon-Racing) | `BDGE` | `comm-006` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Digimon Racing](Digimon-Racing-BDJJ) | `BDJJ` | `comm-006` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Digimon Racing](Digimon-Racing-BDGP) | `BDGP` | `comm-006` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Disney Sports - Basketball](Disney-Sports-Basketball) | `A2AE` | `comm-009` | **Save file + format** · **Verified checksum** · **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Disney Sports - Snowboarding](Disney-Sports-Snowboarding) | `A5DE` | `comm-009` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [DK - King of Swing](DK-King-of-Swing) | `BBKP` | `comm-001` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Donkey Kong Country](Donkey-Kong-Country) | `A5NE` | `comm-002` | **Save format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Donkey Kong Country 2](Donkey-Kong-Country-2) | `B2DE` | `comm-002` | **Save format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Donkey Kong Country 3](Donkey-Kong-Country-3) | `BDQE` | `comm-002` | **Save format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** |
| [Doom II](Doom-II) | `A9DE` | `comm-008` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Doraemon - Dokodemo Walker](Doraemon-Dokodemo-Walker) | `ADPJ` | `comm-054` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Dragon Ball Z - Bukuu Tougeki](Dragon-Ball-Z-Bukuu-Tougeki) | `AZJJ` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Dragon Ball Z - Buu's Fury](Dragon-Ball-Z-Buus-Fury) | `BDBE` | `comm-003` | **Save format** · **Verified checksum** |
| [Dragon Ball Z - Buu's Fury](Dragon-Ball-Z-Buus-Fury-BG3E) | `BG3E` | `comm-024` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Dragon Ball Z - The Legacy of Goku II](Dragon-Ball-Z-The-Legacy-of-Goku-II) | `ALFE` | `comm-024` | **VRAM/PRAM probe** · **📺 Joybus** · **💾 MultiBoot** |
| [Dragon Ball Z - The Legacy of Goku II](Dragon-Ball-Z-The-Legacy-of-Goku-II-B2LE) | `B2LE` | `comm-003` | **Save format** · **Verified checksum** |
| [Dragon Ball Z - The Legacy of Goku II](Dragon-Ball-Z-The-Legacy-of-Goku-II-ALFP) | `ALFP` | `comm-024` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** |
| [Dragon Quest Monsters - Caravan Heart](Dragon-Quest-Monsters-Caravan-Heart) | `A9HJ` | `comm-065` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [Drake & Josh](Drake-and-Josh) | `AJYE` | `comm-015` | **VRAM/PRAM probe** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Drill Dozer](Drill-Dozer) | `V49E` | `—` | **📳 Rumble Motor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Drill Dozer](Drill-Dozer-V49P) | `V49P` | `—` | **📳 Rumble Motor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Driv3r](Driv3r) | `B3RE` | `comm-003` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** |
| [Driven](Driven) | `ADVE` | `comm-071` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Driver 2 Advance](Driver-2-Advance) | `ADUE` | `comm-036` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [Duel Masters - Sempai Legends](Duel-Masters-Sempai-Legends) | `AA9E` | `comm-003` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |

### E

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [E.T. - The Extra-Terrestrial](E-T-The-Extra-Terrestrial) | `AETE` | `comm-072` | **VRAM/PRAM probe** · **💾 MultiBoot** |
| [Eragon](Eragon) | `BENP` | `comm-006` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [ESPN X-Games Skateboarding](ESPN-X-Games-Skateboarding) | `AXSP` | `comm-004` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [EZ-Talk - Shokyuu Hen 1](EZ-Talk-Shokyuu-Hen-1) | `A22J` | `comm-011` | **Save file + format** · **Verified checksum** · **VRAM/PRAM probe** · **💾 MultiBoot** |

### F

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [F-Zero - Falcon Densetsu](F-Zero-Falcon-Densetsu) | `BFZJ` | `comm-011` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Famicom Mini 01 - Super Mario Bros.](Famicom-Mini-01-Super-Mario-Bros) | `FSMJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 02 - Donkey Kong](Famicom-Mini-02-Donkey-Kong) | `FDKJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 03 - Ice Climber](Famicom-Mini-03-Ice-Climber) | `FICJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 06 - Pac-Man](Famicom-Mini-06-Pac-Man) | `FPMJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 07 - Xevious](Famicom-Mini-07-Xevious) | `FXVJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 08 - Mappy](Famicom-Mini-08-Mappy) | `FMPJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 11 - Mario Bros.](Famicom-Mini-11-Mario-Bros) | `FMBJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 12 - Clu Clu Land](Famicom-Mini-12-Clu-Clu-Land) | `FCLJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 13 - Balloon Fight](Famicom-Mini-13-Balloon-Fight) | `FBFJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 14 - Wrecking Crew](Famicom-Mini-14-Wrecking-Crew) | `FWCJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 15 - Dr. Mario](Famicom-Mini-15-Dr-Mario) | `FDMJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 16 - Dig Dug](Famicom-Mini-16-Dig-Dug) | `FDDJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 18 - Makaimura](Famicom-Mini-18-Makaimura) | `FMKJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 19 - Twin Bee](Famicom-Mini-19-Twin-Bee) | `FTWJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini 30 - SD Gundam World - Gachapon Senshi Scramble Wars](Famicom-Mini-30-SD-Gundam-World-Gachapon-Senshi-Scramble-Wars) | `FSDJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Famicom Mini Collection](Famicom-Mini-Collection) | `FICC` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Fantastic 4](Fantastic-4) | `BF4P` | `comm-008` | **DirectSound (9 samples)** · **💾 MultiBoot** · **🎮 4P Link** |
| [Fantastic 4](Fantastic-4-BF4E) | `BF4E` | `comm-008` | **DirectSound (9 samples)** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Fantastic 4](Fantastic-4-BF4X) | `BF4X` | `comm-008` | **DirectSound (9 samples)** · **💾 MultiBoot** · **🎮 4P Link** |
| [Fantastic 4 - Flame On](Fantastic-4-Flame-On) | `BH4E` | `comm-008` | **DirectSound (5 samples)** · **💾 MultiBoot** · **🎮 4P Link** |
| [Fantastic 4 - Flame On](Fantastic-4-Flame-On-BH4P) | `BH4P` | `comm-008` | **DirectSound (5 samples)** · **💾 MultiBoot** · **🎮 4P Link** |
| [Fantastici 4, I](Fantastici-4-I) | `BF4I` | `comm-008` | **DirectSound (9 samples)** · **💾 MultiBoot** · **🎮 4P Link** |
| [Field of Nine - Digital Edition 2001](Field-of-Nine-Digital-Edition-2001) | `AF9J` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Final Fantasy I & II - Dawn of Souls](Final-Fantasy-I-and-II-Dawn-of-Souls) | `BFFE` | `—` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** |
| [Final Fantasy I & II - Dawn of Souls](Final-Fantasy-I-and-II-Dawn-of-Souls-BFFE) | `BFFE` | `—` | **Save format** · **Verified checksum** |
| [Final Fantasy IV Advance](Final-Fantasy-IV-Advance) | `BZ4E` | `—` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** |
| [Final Fantasy Tactics Advance](Final-Fantasy-Tactics-Advance) | `AFXE` | `comm-002` | **Save file + format** · BIOS assets · **💾 MultiBoot** |
| [Final Fantasy V Advance](Final-Fantasy-V-Advance) | `BZ5E` | `—` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** |
| [Final Fantasy VI Advance](Final-Fantasy-VI-Advance) | `BZ6E` | `—` | **Save format** · **Verified checksum** · **💾 MultiBoot** |
| [Final Fight One](Final-Fight-One) | `AFFE` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Fire Emblem](Fire-Emblem) | `AE7E` | `—` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Fire Emblem - Rekka no Ken](Fire-Emblem-Rekka-no-Ken) | `AFEJ` | `comm-009` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Fire Emblem - The Sacred Stones](Fire-Emblem-The-Sacred-Stones) | `BE8E` | `—` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Franklin the Turtle](Franklin-the-Turtle) | `BFKP` | `comm-006` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Franklin's Great Adventures](Franklins-Great-Adventures) | `BFLP` | `comm-006` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |

### G

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Galidor - Defenders of the Outer Dimension](Galidor-Defenders-of-the-Outer-Dimension) | `AG8E` | `comm-004` | **Save file + format** · **Verified checksum** · BIOS assets |
| [Game & Watch Gallery 4](Game-and-Watch-Gallery-4) | `AQWE` | `comm-011` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Ganbare! Dodge Fighters](Ganbare-Dodge-Fighters) | `BG8J` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Golden Sun](Golden-Sun) | `AGSE` | `comm-046` | **Save file + format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Golden Sun - Die Vergessene Epoche](Golden-Sun-Die-Vergessene-Epoche) | `AGFD` | `comm-046` | **VRAM/PRAM probe** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Golden Sun - The Lost Age](Golden-Sun-The-Lost-Age) | `ALVE` | `comm-002` | **Save format** · **Verified checksum** |
| [Golden Sun - The Lost Age](Golden-Sun-The-Lost-Age-AGFE) | `AGFE` | `comm-046` | **Save format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Guilty Gear X - Advance Edition](Guilty-Gear-X-Advance-Edition) | `AGXE` | `comm-073` | **VRAM/PRAM probe** · **💾 MultiBoot** |
| [Gunstar Super Heroes](Gunstar-Super-Heroes) | `BHGE` | `comm-001` | **Save format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Gunstar Super Heroes](Gunstar-Super-Heroes-BHGE) | `BHGE` | `comm-001` | **Save format** · **Verified checksum** |
| [Gyakuten Saiban 2](Gyakuten-Saiban-2) | `A3GJ` | `comm-049` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |

### H

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Hajime no Ippo - The Fighting!](Hajime-no-Ippo-The-Fighting) | `A2HJ` | `comm-001` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Hamster Club 4 - Shigetchi Daidassou](Hamster-Club-4-Shigetchi-Daidassou) | `A4KJ` | `comm-043` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Hamster Monogatari 3 GBA](Hamster-Monogatari-3-GBA) | `A83J` | `comm-012` | **VRAM/PRAM probe** · **🎮 4P Link** |
| [Hamtaro - Ham-Ham Games](Hamtaro-Ham-Ham-Games) | `B85A` | `comm-001` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Hamtaro - Ham-Ham Games](Hamtaro-Ham-Ham-Games-B85P) | `B85P` | `comm-001` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Hamtaro - Ham-Ham Heartbreak](Hamtaro-Ham-Ham-Heartbreak) | `AH3P` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Hamtaro - Rainbow Rescue](Hamtaro-Rainbow-Rescue) | `A84E` | `comm-001` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Happy Feet](Happy-Feet) | `BH3P` | `comm-015` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Harry Potter and the Chamber of Secrets](Harry-Potter-and-the-Chamber-of-Secrets) | `A7HE` | `comm-004` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Harry Potter and the Order of the Phoenix](Harry-Potter-and-the-Order-of-the-Phoenix) | `BJXE` | `comm-006` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** |
| [Harry Potter and the Prisoner of Azkaban](Harry-Potter-and-the-Prisoner-of-Azkaban) | `BHTE` | `comm-006` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Harry Potter and the Sorcerer's Stone](Harry-Potter-and-the-Sorcerers-Stone) | `AHRE` | `comm-004` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Harvest Moon - Friends of Mineral Town](Harvest-Moon-Friends-of-Mineral-Town) | `A4OH` | `—` | **Save format** · **Verified checksum** |
| [Harvest Moon - Friends of Mineral Town](Harvest-Moon-Friends-of-Mineral-Town-A4NE) | `A4NE` | `comm-009` | **Save file + format** · **📺 Joybus** · **💾 MultiBoot** |
| [Harvest Moon - More Friends of Mineral Town](Harvest-Moon-More-Friends-of-Mineral-Town) | `BFGE` | `comm-009` | **Save file + format** · **📺 Joybus** · **💾 MultiBoot** |
| [Harvest Moon - More Friends of Mineral Town](Harvest-Moon-More-Friends-of-Mineral-Town-BFGE) | `BFGE` | `comm-009` | **Save format** · **Verified checksum** |
| [Hatena Satena](Hatena-Satena) | `AHSJ` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Hello Kitty Collection - Miracle Fashion Maker](Hello-Kitty-Collection-Miracle-Fashion-Maker) | `AKTJ` | `comm-027` | **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [High Heat Major League Baseball 2003](High-Heat-Major-League-Baseball-2003) | `AHHE` | `comm-074` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Hoshi no Kirby - Yume no Izumi Deluxe](Hoshi-no-Kirby-Yume-no-Izumi-Deluxe) | `A7KJ` | `—` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Hunter X Hunter - Minna Tomodachi Daisakusen!!](Hunter-X-Hunter-Minna-Tomodachi-Daisakusen) | `A8NJ` | `comm-014` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |

### I

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [I Spy Challenger!](I-Spy-Challenger) | `A4CE` | `—` | **Save file + format** · **Verified checksum** · **DirectSound (31 samples)** |
| [Ice Age 2 - The Meltdown](Ice-Age-2-The-Meltdown) | `BIAP` | `comm-006` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [IK+](IK) | `A3KE` | `comm-033` | **VRAM/PRAM probe** |
| [Inuyasha - Naraku no Wana! Mayoi no Mori no Shoutaijou](Inuyasha-Naraku-no-Wana-Mayoi-no-Mori-no-Shoutaijou) | `AIYJ` | `comm-039` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Iridion II](Iridion-II) | `1234` | `comm-005` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |

### J

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Jikkyou World Soccer Pocket 2](Jikkyou-World-Soccer-Pocket-2) | `AJKJ` | `comm-009` | **Save file + format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Jurassic Park III - Dino Attack](Jurassic-Park-III-Dino-Attack) | `AJQP` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |

### K

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Kami no Kijutsu - Illusion of the Evil Eyes](Kami-no-Kijutsu-Illusion-of-the-Evil-Eyes) | `AG2J` | `comm-045` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Karnaaj Rally](Karnaaj-Rally) | `AYKE` | `—` | **Save file + format** · **💾 MultiBoot** |
| [Keroro Gunsou - Taiketsu! Gekisou Keronprix Daisakusen de Arimasu!!](Keroro-Gunsou-Taiketsu-Gekisou-Keronprix-Daisakusen-de-Arimasu) | `BKJJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Kim Possible 2 - Drakken's Demise](Kim-Possible-2-Drakkens-Demise) | `BKME` | `comm-015` | **DirectSound (5 samples)** · **💾 MultiBoot** |
| [Kim Possible 2 - Drakken's Demise](Kim-Possible-2-Drakkens-Demise-BKMP) | `BKMP` | `comm-015` | **DirectSound (5 samples)** · **💾 MultiBoot** |
| [Kingdom Hearts - Chain of Memories](Kingdom-Hearts-Chain-of-Memories) | `B8CE` | `comm-001` | **Save file + format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Kirby & The Amazing Mirror](Kirby-and-The-Amazing-Mirror) | `B8KE` | `comm-016` | **Save format** · **Verified checksum** |
| [Kirby & The Amazing Mirror](Kirby-and-The-Amazing-Mirror-B8KE) | `B8KE` | `comm-016` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Kirby - Nightmare in Dream Land](Kirby-Nightmare-in-Dream-Land) | `A7KE` | `—` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Kiss x Kiss - Seirei Gakuen](Kiss-x-Kiss-Seirei-Gakuen) | `B2KJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Klonoa - Empire of Dreams](Klonoa-Empire-of-Dreams) | `BKTE` | `comm-001` | **Save format** · **Verified checksum** |
| [Konjiki no Gashbell!! The Card Battle for GBA](Konjiki-no-Gashbell-The-Card-Battle-for-GBA) | `BKEJ` | `—` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Korokoro Puzzle - Happy Panecchu!](Korokoro-Puzzle-Happy-Panecchu) | `KHPJ` | `—` | **🎯 Tilt / Gyro Sensor** · **💾 MultiBoot** · **🎮 4P Link** |
| [Kouchuu Ouja Mushiking - Greatest Champion e no Michi](Kouchuu-Ouja-Mushiking-Greatest-Champion-e-no-Michi) | `BK6J` | `comm-001` | **Save file + format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Koukou Juken Advance Series Eigo Koubun Hen - 26 Units Shuuroku](Koukou-Juken-Advance-Series-Eigo-Koubun-Hen-26-Units-Shuuroku) | `A54J` | `comm-011` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Koukou Juken Advance Series Eijukugo Hen - 650 Phrases Shuuroku](Koukou-Juken-Advance-Series-Eijukugo-Hen-650-Phrases-Shuuroku) | `A53J` | `comm-011` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Koukou Juken Advance Series Eitango Hen - 2000 Words Shuuroku](Koukou-Juken-Advance-Series-Eitango-Hen-2000-Words-Shuuroku) | `A52J` | `comm-011` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |

### L

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Legend of Spyro, The - A New Beginning](Legend-of-Spyro-The-A-New-Beginning) | `B3YP` | `comm-003` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Legend of Spyro, The - The Eternal Night](Legend-of-Spyro-The-The-Eternal-Night) | `BU7P` | `comm-006` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Legend of Zelda, The - A Link to the Past & Four Swords](Legend-of-Zelda-The-A-Link-to-the-Past-and-Four-Swords) | `AZLE` | `comm-001` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Legend of Zelda, The - A Link to the Past & Four Swords](Legend-of-Zelda-The-A-Link-to-the-Past-and-Four-Swords-AZLP) | `AZLP` | `comm-001` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Legends of Wrestling II](Legends-of-Wrestling-II) | `A2LE` | `comm-004` | **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Legendz - Buhwarhaneun Siryeonyi Seom](Legendz-Buhwarhaneun-Siryeonyi-Seom) | `BLJK` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Legendz - Sign of Nekuromu](Legendz-Sign-of-Nekuromu) | `BLVJ` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Legendz - Yomigaeru Shiren no Shima](Legendz-Yomigaeru-Shiren-no-Shima) | `BLJJ` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [LEGO Star Wars - The Video Game](LEGO-Star-Wars-The-Video-Game) | `BLWE` | `comm-006` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Lemony Snicket's A Series of Unfortunate Events](Lemony-Snickets-A-Series-of-Unfortunate-Events) | `BLYX` | `comm-006` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Little Buster Q](Little-Buster-Q) | `ALQJ` | `comm-078` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Little Einsteins](Little-Einsteins) | `BEIE` | `comm-089` | **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Lord of the Rings, The - Nakatsukuni Daisanki](Lord-of-the-Rings-The-Nakatsukuni-Daisanki) | `B3AJ` | `comm-006` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Lord of the Rings, The - The Third Age](Lord-of-the-Rings-The-The-Third-Age) | `B3AE` | `comm-006` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Lord of the Rings, The - The Two Towers](Lord-of-the-Rings-The-The-Two-Towers) | `ALPE` | `comm-004` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |

### M

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Madden NFL 2002](Madden-NFL-2002) | `A2ME` | `comm-032` | **VRAM/PRAM probe** · **💾 MultiBoot** |
| [Magi Nation](Magi-Nation) | `A2IJ` | `comm-007` | **VRAM/PRAM probe** · **💾 MultiBoot** |
| [Magical Quest 3 Starring Mickey & Donald](Magical-Quest-3-Starring-Mickey-and-Donald) | `BMQE` | `comm-040` | **Save file + format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Magical Quest Starring Mickey & Minnie](Magical-Quest-Starring-Mickey-and-Minnie) | `A3MP` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Mario & Luigi - Superstar Saga](Mario-and-Luigi-Superstar-Saga) | `A88E` | `comm-001` | **Save file + format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour) | `BMGD` | `comm-046` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGU) | `BMGU` | `comm-046` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGP) | `BMGP` | `comm-046` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGF) | `BMGF` | `comm-046` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGP-2) | `BMGP` | `comm-046` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGS) | `BMGS` | `comm-046` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGI) | `BMGI` | `comm-046` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGE) | `BMGE` | `comm-046` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGE-2) | `BMGE` | `comm-046` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Golf - GBA Tour](Mario-Golf-GBA-Tour) | `BMGJ` | `comm-046` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Golf - GBA Tour](Mario-Golf-GBA-Tour-BMGJ) | `BMGJ` | `comm-046` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Party Advance](Mario-Party-Advance) | `B8ME` | `comm-001` | **Save format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Mario Pinball Land](Mario-Pinball-Land) | `BMVE` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Mario Power Tennis](Mario-Power-Tennis) | `BTMP` | `comm-046` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Power Tennis](Mario-Power-Tennis-BTMP) | `BTMP` | `comm-046` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Tennis - Power Tour](Mario-Tennis-Power-Tour) | `BTME` | `comm-046` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Tennis - Power Tour](Mario-Tennis-Power-Tour-BTME) | `BTME` | `comm-046` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Tennis Advance](Mario-Tennis-Advance) | `BTMJ` | `comm-046` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Tennis Advance](Mario-Tennis-Advance-BTMJ) | `BTMJ` | `comm-046` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario vs. Donkey Kong](Mario-vs-Donkey-Kong) | `BM5E` | `—` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Matantei Loki Ragnarok - Gensou no Labyrinth](Matantei-Loki-Ragnarok-Gensou-no-Labyrinth) | `BMRJ` | `comm-002` | **Save file + format** · **Verified checksum** · **🎮 4P Link** |
| [Mawaru - Made in Wario](Mawaru-Made-in-Wario) | `RZWJ` | `—` | **📳 Rumble Motor** · **🎯 Tilt / Gyro Sensor** · **📺 Joybus** · **💾 MultiBoot** |
| [Medarot Ni Core - Kabuto](Medarot-Ni-Core-Kabuto) | `A5KJ` | `comm-013` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Meet the Robinsons](Meet-the-Robinsons) | `BRHP` | `comm-001` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Megaman & Bass](Megaman-and-Bass) | `A6ME` | `comm-062` | **VRAM/PRAM probe** · **💾 MultiBoot** |
| [Megaman - Battle Network 4 - Red Sun](Megaman-Battle-Network-4-Red-Sun) | `B4WE` | `comm-001` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Megaman - Battle Network 4 - Red Sun](Megaman-Battle-Network-4-Red-Sun-B4WE) | `B4WE` | `comm-001` | **Save format** · **Verified checksum** |
| [Megaman - Battle Network 5 - Team Colonel](Megaman-Battle-Network-5-Team-Colonel) | `BRKP` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 5 - Team Colonel](Megaman-Battle-Network-5-Team-Colonel-BRKE) | `BRKE` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 5 - Team Colonel](Megaman-Battle-Network-5-Team-Colonel-BRKE-2) | `BRKE` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 5 - Team Colonel](Megaman-Battle-Network-5-Team-Colonel-BRKP) | `BRKP` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 5 - Team Protoman](Megaman-Battle-Network-5-Team-Protoman) | `BRBP` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 5 - Team Protoman](Megaman-Battle-Network-5-Team-Protoman-BRBE) | `BRBE` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 5 - Team Protoman](Megaman-Battle-Network-5-Team-Protoman-BRBE-2) | `BRBE` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 5 - Team Protoman](Megaman-Battle-Network-5-Team-Protoman-BRBP) | `BRBP` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 6 - Cybeast Falzar](Megaman-Battle-Network-6-Cybeast-Falzar) | `BR6E` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 6 - Cybeast Falzar](Megaman-Battle-Network-6-Cybeast-Falzar-BR6P) | `BR6P` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 6 - Cybeast Falzar](Megaman-Battle-Network-6-Cybeast-Falzar-BR6P-2) | `BR6P` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 6 - Cybeast Falzar](Megaman-Battle-Network-6-Cybeast-Falzar-BR6E) | `BR6E` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 6 - Cybeast Gregar](Megaman-Battle-Network-6-Cybeast-Gregar) | `BR5E` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 6 - Cybeast Gregar](Megaman-Battle-Network-6-Cybeast-Gregar-BR5E) | `BR5E` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 6 - Cybeast Gregar](Megaman-Battle-Network-6-Cybeast-Gregar-BR5P) | `BR5P` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 6 - Cybeast Gregar](Megaman-Battle-Network-6-Cybeast-Gregar-BR5P-2) | `BR5P` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman Zero](Megaman-Zero) | `AZCE` | `comm-021` | **Save format** · **Verified checksum** · **💾 MultiBoot** |
| [Megaman Zero 2](Megaman-Zero-2) | `A62E` | `comm-021` | **Save format** · **Verified checksum** |
| [Megaman Zero 2](Megaman-Zero-2-A62E) | `A62E` | `comm-021` | **Save format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Megaman Zero 2](Megaman-Zero-2-A62E-2) | `A62E` | `comm-021` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Megaman Zero 3](Megaman-Zero-3) | `BZ3E` | `comm-021` | **Save format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Megaman Zero 3](Megaman-Zero-3-BZ3E) | `BZ3E` | `comm-021` | **Save format** · **Verified checksum** |
| [Megaman Zero 4](Megaman-Zero-4) | `B4ZE` | `comm-021` | **Save format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** |
| [Metal Max 2 Kai](Metal-Max-2-Kai) | `A9TJ` | `comm-022` | **VRAM/PRAM probe** |
| [Metroid - Zero Mission](Metroid-Zero-Mission) | `BMXP` | `comm-047` | **DirectSound (77 samples)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Metroid - Zero Mission](Metroid-Zero-Mission-BMXP) | `BMXP` | `comm-047` | **Save file + format** · **Verified checksum** · **DirectSound (77 samples)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Metroid - Zero Mission](Metroid-Zero-Mission-BMXJ) | `BMXJ` | `comm-047` | **DirectSound (77 samples)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Metroid - Zero Mission](Metroid-Zero-Mission-BMXE) | `BMXE` | `comm-047` | **DirectSound (77 samples)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Metroid - Zero Mission](Metroid-Zero-Mission-BMXJ-2) | `BMXJ` | `comm-047` | **DirectSound (77 samples)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Metroid - Zero Mission](Metroid-Zero-Mission-BMXE-2) | `BMXE` | `comm-047` | **Save format** · **Verified checksum** · **DirectSound (77 samples)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Metroid - Zero Mission](Metroid-Zero-Mission-BMXP-2) | `BMXP` | `comm-047` | **Save file + format** · **Verified checksum** · **DirectSound (77 samples)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Metroid - Zero Mission](Metroid-Zero-Mission-BMXE-3) | `BMXE` | `comm-047` | **DirectSound (77 samples)** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Metroid Fusion](Metroid-Fusion) | `AMTE` | `comm-047` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** |
| [Metroid Fusion](Metroid-Fusion-AMTP) | `AMTP` | `comm-047` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** |
| [Metroid Fusion](Metroid-Fusion-METJ) | `METJ` | `comm-047` | **Save file + format** · **Verified checksum** · **DirectSound (111 samples)** · **📺 Joybus** · **💾 MultiBoot** |
| [Metroid Fusion](Metroid-Fusion-METJ-2) | `METJ` | `comm-047` | **DirectSound (111 samples)** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Mickey to Minnie no Magical Quest 2](Mickey-to-Minnie-no-Magical-Quest-2) | `A29J` | `comm-040` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Mini Moni. - Mika no Happy Morning Chatty](Mini-Moni-Mika-no-Happy-Morning-Chatty) | `AHCJ` | `comm-011` | **Save file + format** · **💾 MultiBoot** |
| [Mini Moni. - Onegai Ohoshi-sama!](Mini-Moni-Onegai-Ohoshi-sama) | `AOHJ` | `comm-080` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Minna de Puyo Puyo](Minna-de-Puyo-Puyo) | `APYJ` | `comm-002` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Minna no Shiiku Series 1 - Boku no Kabutomushi](Minna-no-Shiiku-Series-1-Boku-no-Kabutomushi) | `AB7J` | `comm-009` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Minna no Soft Series - Zooo](Minna-no-Soft-Series-Zooo) | `BMZJ` | `comm-057` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Miteluode - Lingdian Renwu](Miteluode-Lingdian-Renwu) | `BMXC` | `comm-047` | **DirectSound (77 samples)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Miteluode Ronghe](Miteluode-Ronghe) | `AMTC` | `comm-047` | **VRAM/PRAM probe** · **📺 Joybus** · **💾 MultiBoot** |
| [Momotarou Dentetsu G - Gold Deck o Tsukure!](Momotarou-Dentetsu-G-Gold-Deck-o-Tsukure) | `BM2J` | `—` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Monster Gate - Ooinaru Dungeon - Fuuin no Orb](Monster-Gate-Ooinaru-Dungeon-Fuuin-no-Orb) | `A6GJ` | `comm-052` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Monster Rancher Advance](Monster-Rancher-Advance) | `AMFE` | `comm-058` | **Save format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Monster Rancher Advance 2](Monster-Rancher-Advance-2) | `A2QE` | `comm-058` | **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Mortal Kombat - Tournament Edition](Mortal-Kombat-Tournament-Edition) | `AW4E` | `comm-084` | **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Mother 1+2](Mother-1-2) | `A2UJ` | `—` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** |
| [Mother 3](Mother-3) | `A3UJ` | `comm-009` | **Save format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** |

### N

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Naruto - Konoha Senki](Naruto-Konoha-Senki) | `AUEJ` | `comm-056` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Next Generation Tennis](Next-Generation-Tennis) | `ATXP` | `comm-008` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [NFL Blitz 2002](NFL-Blitz-2002) | `ABZE` | `comm-006` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [No No No Puzzle Chailien](No-No-No-Puzzle-Chailien) | `BKRJ` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |

### O

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [One Piece - Going Baseball - Kaizoku Yakyuu](One-Piece-Going-Baseball-Kaizoku-Yakyuu) | `B08J` | `comm-085` | **VRAM/PRAM probe** · **🎮 4P Link** |
| [Oshaberi Inko Club](Oshaberi-Inko-Club) | `AICJ` | `comm-038` | **VRAM/PRAM probe** · **💾 MultiBoot** |
| [Oshare Wanko](Oshare-Wanko) | `A5SJ` | `comm-018` | **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |

### P

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Payback](Payback) | `BPKP` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Penny Racers](Penny-Racers) | `AQAP` | `comm-011` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Phalanx](Phalanx) | `APXP` | `comm-035` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Pinball of the Dead, The](Pinball-of-the-Dead-The) | `APDP` | `comm-002` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Pinball Tycoon](Pinball-Tycoon) | `A2TE` | `comm-041` | **VRAM/PRAM probe** |
| [Pinobee & Phoebee](Pinobee-and-Phoebee) | `AP6J` | `comm-028` | **VRAM/PRAM probe** · **💾 MultiBoot** |
| [Pirates of the Caribbean - Dead Man's Chest](Pirates-of-the-Caribbean-Dead-Mans-Chest) | `B8QE` | `comm-006` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** |
| [Pitfall - L'Expedition Perdue](Pitfall-LExpedition-Perdue) | `BPHF` | `comm-008` | **DirectSound (7 samples)** · **💾 MultiBoot** |
| [Pitfall - The Lost Expedition](Pitfall-The-Lost-Expedition) | `BPHE` | `comm-008` | **DirectSound (7 samples)** · **💾 MultiBoot** |
| [Pitfall - The Lost Expedition](Pitfall-The-Lost-Expedition-BPHP) | `BPHP` | `comm-008` | **DirectSound (7 samples)** · **💾 MultiBoot** |
| [Pocket Monsters - Emerald](Pocket-Monsters-Emerald) | `BPEJ` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pocket Monsters - FireRed](Pocket-Monsters-FireRed) | `BPRJ` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pocket Monsters - FireRed](Pocket-Monsters-FireRed-BPRJ) | `BPRJ` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pocket Monsters - LeafGreen](Pocket-Monsters-LeafGreen) | `BPGJ` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pocket Monsters - LeafGreen](Pocket-Monsters-LeafGreen-BPGJ) | `BPGJ` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pocket Monsters - Ruby](Pocket-Monsters-Ruby) | `AXVJ` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pocket Monsters - Ruby](Pocket-Monsters-Ruby-AXVJ) | `AXVJ` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pocket Monsters - Ruby](Pocket-Monsters-Ruby-AXVJ-2) | `AXVJ` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pocket Monsters - Sapphire](Pocket-Monsters-Sapphire) | `AXPJ` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pocket Monsters - Sapphire](Pocket-Monsters-Sapphire-AXPJ) | `AXPJ` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pocket Monsters - Sapphire](Pocket-Monsters-Sapphire-AXPJ-2) | `AXPJ` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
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
| [Pokemon - Edicion Esmeralda](Pokemon-Edicion-Esmeralda) | `BPES` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pokemon - Edicion Rojo Fuego](Pokemon-Edicion-Rojo-Fuego) | `BPRS` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pokemon - Edicion Rubi](Pokemon-Edicion-Rubi) | `AXVS` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Edicion Rubi](Pokemon-Edicion-Rubi-AXVS) | `AXVS` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Edicion Verde Hoja](Pokemon-Edicion-Verde-Hoja) | `BPGS` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pokemon - Edicion Zafiro](Pokemon-Edicion-Zafiro) | `AXPS` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Edicion Zafiro](Pokemon-Edicion-Zafiro-AXPS) | `AXPS` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Emerald Version](Pokemon-Emerald-Version) | `BPEE` | `—` | **Save format** · **Verified checksum** · **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pokemon - Feuerrote Edition](Pokemon-Feuerrote-Edition) | `BPRD` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pokemon - FireRed Version](Pokemon-FireRed-Version) | `BPRE` | `comm-016` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pokemon - FireRed Version](Pokemon-FireRed-Version-BPRE) | `BPRE` | `comm-016` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pokemon - LeafGreen Version](Pokemon-LeafGreen-Version) | `BPGE` | `comm-016` | **Save format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pokemon - LeafGreen Version](Pokemon-LeafGreen-Version-BPGE) | `BPGE` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pokemon - Rubin-Edition](Pokemon-Rubin-Edition) | `AXVD` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Rubin-Edition](Pokemon-Rubin-Edition-AXVD) | `AXVD` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Rubin-Edition](Pokemon-Rubin-Edition-AXVD-2) | `AXVD` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Ruby Version](Pokemon-Ruby-Version) | `AXVE` | `—` | **Save format** · **Verified checksum** · **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Ruby Version](Pokemon-Ruby-Version-AXVE) | `AXVE` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Ruby Version](Pokemon-Ruby-Version-AXVE-2) | `AXVE` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Saphir-Edition](Pokemon-Saphir-Edition) | `AXPD` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Saphir-Edition](Pokemon-Saphir-Edition-AXPD) | `AXPD` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Sapphire Version](Pokemon-Sapphire-Version) | `AXPE` | `—` | **Save format** · **Verified checksum** · **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Sapphire Version](Pokemon-Sapphire-Version-AXPE) | `AXPE` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Sapphire Version](Pokemon-Sapphire-Version-AXPE-2) | `AXPE` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Smaragd-Edition](Pokemon-Smaragd-Edition) | `BPED` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pokemon - Version Emeraude](Pokemon-Version-Emeraude) | `BPEF` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pokemon - Version Rouge Feu](Pokemon-Version-Rouge-Feu) | `BPRF` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pokemon - Version Rubis](Pokemon-Version-Rubis) | `AXVF` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Version Rubis](Pokemon-Version-Rubis-AXVF) | `AXVF` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Version Saphir](Pokemon-Version-Saphir) | `AXPF` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Version Saphir](Pokemon-Version-Saphir-AXPF) | `AXPF` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Version Vert Feuille](Pokemon-Version-Vert-Feuille) | `BPGF` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pokemon - Versione Rosso Fuoco](Pokemon-Versione-Rosso-Fuoco) | `BPRI` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pokemon - Versione Rubino](Pokemon-Versione-Rubino) | `AXVI` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Versione Rubino](Pokemon-Versione-Rubino-AXVI) | `AXVI` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Versione Smeraldo](Pokemon-Versione-Smeraldo) | `BPEI` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pokemon - Versione Verde Foglia](Pokemon-Versione-Verde-Foglia) | `BPGI` | `comm-016` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Pokemon - Versione Zaffiro](Pokemon-Versione-Zaffiro) | `AXPI` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Versione Zaffiro](Pokemon-Versione-Zaffiro-AXPI) | `AXPI` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon Mystery Dungeon - Red Rescue Team](Pokemon-Mystery-Dungeon-Red-Rescue-Team) | `B24E` | `comm-001` | **Save format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Pokemon Pinball - Ruby & Sapphire](Pokemon-Pinball-Ruby-and-Sapphire) | `BPPJ` | `comm-011` | **📳 Rumble Motor** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon Pinball - Ruby & Sapphire](Pokemon-Pinball-Ruby-and-Sapphire-BPPE) | `BPPE` | `comm-011` | **Save format** · **Verified checksum** · BIOS assets · **📳 Rumble Motor** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon Pinball - Ruby & Sapphire](Pokemon-Pinball-Ruby-and-Sapphire-BPPP) | `BPPP` | `comm-011` | **📳 Rumble Motor** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon Pinball - Ruby & Sapphire](Pokemon-Pinball-Ruby-and-Sapphire-BPPJ) | `BPPJ` | `comm-011` | **📳 Rumble Motor** · **💾 MultiBoot** · **🎮 4P Link** |
| [Polarium Advance](Polarium-Advance) | `BIIE` | `comm-002` | **Save file + format** |
| [Polly Pocket! - Super Splash Island](Polly-Pocket-Super-Splash-Island) | `AOTE` | `comm-081` | **VRAM/PRAM probe** · BIOS assets |
| [Power Pro Kun Pocket 5](Power-Pro-Kun-Pocket-5) | `A5PJ` | `comm-030` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Premier Action Soccer](Premier-Action-Soccer) | `BAQP` | `comm-006` | **Save file + format** · **Verified checksum** |
| [Pro Yakyuu Team o Tsukurou! Advance](Pro-Yakyuu-Team-o-Tsukurou-Advance) | `ALMJ` | `comm-077` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Puyo Puyo Fever](Puyo-Puyo-Fever) | `BPFJ` | `comm-001` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |

### R

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Racing Gears Advance](Racing-Gears-Advance) | `BRAP` | `comm-004` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Rayman - Hoodlums' Revenge](Rayman-Hoodlums-Revenge) | `BRYP` | `comm-004` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Revenge of Shinobi, The](Revenge-of-Shinobi-The) | `A3RE` | `comm-029` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [Robopon 2 - Cross Version](Robopon-2-Cross-Version) | `ACVE` | `comm-010` | **Save format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Robots](Robots) | `BRTP` | `comm-006` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Rockman EXE 4.5 - Real Operation](Rockman-EXE-4-5-Real-Operation) | `BR4J` | `—` | **⏰ Real-Time Clock (RTC)** · **💾 MultiBoot** · **🎮 4P Link** |
| [Rockman EXE 4.5 - Real Operation](Rockman-EXE-4-5-Real-Operation-BR4J) | `BR4J` | `—` | **⏰ Real-Time Clock (RTC)** · **💾 MultiBoot** · **🎮 4P Link** |
| [Rockman EXE 5 - Team of Blues](Rockman-EXE-5-Team-of-Blues) | `BRBJ` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Rockman EXE 5 - Team of Blues](Rockman-EXE-5-Team-of-Blues-BRBJ) | `BRBJ` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Rockman EXE 5 - Team of Colonel](Rockman-EXE-5-Team-of-Colonel) | `BRKJ` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Rockman EXE 5 - Team of Colonel](Rockman-EXE-5-Team-of-Colonel-BRKJ) | `BRKJ` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Rockman EXE 6 - Dennoujuu Falzar](Rockman-EXE-6-Dennoujuu-Falzar) | `BR6J` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Rockman EXE 6 - Dennoujuu Falzar](Rockman-EXE-6-Dennoujuu-Falzar-BR6J) | `BR6J` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Rockman EXE 6 - Dennoujuu Gregar](Rockman-EXE-6-Dennoujuu-Gregar) | `BR5J` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Rockman EXE 6 - Dennoujuu Gregar](Rockman-EXE-6-Dennoujuu-Gregar-BR5J) | `BR5J` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Rocky](Rocky) | `AR8E` | `comm-082` | **VRAM/PRAM probe** · BIOS assets |

### S

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Sabrina the Teenage Witch - Potion Commotion](Sabrina-the-Teenage-Witch-Potion-Commotion) | `A3BE` | `comm-019` | **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Salt Lake 2002](Salt-Lake-2002) | `AS5E` | `comm-083` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [Scooby-Doo](Scooby-Doo) | `AP8P` | `comm-004` | **Save file + format** · **💾 MultiBoot** |
| [Screw Breaker - Goushin DoriRureRo](Screw-Breaker-Goushin-DoriRureRo) | `V49J` | `—` | **📳 Rumble Motor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Sennen Kazoku](Sennen-Kazoku) | `BKAJ` | `—` | **⏰ Real-Time Clock (RTC)** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Sennen Kazoku](Sennen-Kazoku-BKAJ) | `BKAJ` | `—` | **⏰ Real-Time Clock (RTC)** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Sennen Kazoku](Sennen-Kazoku-BKAJ-2) | `BKAJ` | `—` | **⏰ Real-Time Clock (RTC)** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Serious Sam Advance](Serious-Sam-Advance) | `AENE` | `comm-044` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Shaman King - Master of Spirits](Shaman-King-Master-of-Spirits) | `BSOP` | `comm-014` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **🎮 4P Link** |
| [Shaman King - Master of Spirits 2](Shaman-King-Master-of-Spirits-2) | `B2MP` | `comm-014` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Shaman King Card Game - Chou Senjiryakketsu 2](Shaman-King-Card-Game-Chou-Senjiryakketsu-2) | `AKAJ` | `comm-002` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Shimura Ken no Baka Tonosama - Bakushou Tenka Touitsu Game](Shimura-Ken-no-Baka-Tonosama-Bakushou-Tenka-Touitsu-Game) | `A64J` | `comm-034` | **VRAM/PRAM probe** · **🎮 4P Link** |
| [Shin Bokura no Taiyou - Gyakushuu no Sabata](Shin-Bokura-no-Taiyou-Gyakushuu-no-Sabata) | `U33J` | `—` | **⏰ Real-Time Clock (RTC)** · **☀️ Solar Sensor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Shin Megami Tensei - Devil Children - Puzzle de Call!](Shin-Megami-Tensei-Devil-Children-Puzzle-de-Call) | `A8ZJ` | `comm-064` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Shining Force - Resurrection of the Dark Dragon](Shining-Force-Resurrection-of-the-Dark-Dragon) | `AF5E` | `comm-001` | **Save format** · **💾 MultiBoot** |
| [Shiren Monsters - Netsal](Shiren-Monsters-Netsal) | `ANVJ` | `—` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Shrek - Hassle at the Castle](Shrek-Hassle-at-the-Castle) | `AH4P` | `comm-037` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Shrek - Hassle at the Castle](Shrek-Hassle-at-the-Castle-AH4E) | `AH4E` | `comm-037` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Shrek - Super Slam](Shrek-Super-Slam) | `B4UE` | `comm-006` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Shrek - Super Slam](Shrek-Super-Slam-B4UP) | `B4UP` | `comm-006` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Shrek the Third](Shrek-the-Third) | `B3HP` | `comm-005` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** |
| [SimCity 2000](SimCity-2000) | `A5CE` | `comm-017` | **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Sims 2, The - Pets](Sims-2-The-Pets) | `B4OX` | `comm-015` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Sims, The - Bustin' Out](Sims-The-Bustin-Out) | `ASIE` | `comm-006` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Snap Kid's](Snap-Kids) | `AEAJ` | `—` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Sonic Advance](Sonic-Advance) | `ASOJ` | `comm-016` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Sonic Advance](Sonic-Advance-ASOP) | `ASOP` | `comm-016` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Sonic Advance 2](Sonic-Advance-2) | `AS2E` | `—` | **Save format** · **Verified checksum** |
| [Sonic Advance 2](Sonic-Advance-2-A2NE) | `A2NE` | `comm-016` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Sonic Advance 3](Sonic-Advance-3) | `B3SE` | `comm-016` | **Save format** · **Verified checksum** |
| [Sonic Pinball Party](Sonic-Pinball-Party) | `A3VE` | `comm-016` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Sonic Pinball Party](Sonic-Pinball-Party-A86J) | `A86J` | `comm-016` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Sonic Pinball Party](Sonic-Pinball-Party-A3VP) | `A3VP` | `comm-016` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Space Channel 5 - Ulala's Cosmic Attack](Space-Channel-5-Ulalas-Cosmic-Attack) | `A5UE` | `comm-061` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Spider-Man - Battle for New York](Spider-Man-Battle-for-New-York) | `BC9E` | `unclustered` | **DirectSound (6 samples)** · **📺 Joybus** · **💾 MultiBoot** |
| [Spider-Man 2](Spider-Man-2) | `BSPE` | `comm-004` | **DirectSound (12 samples)** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Spider-Man 2](Spider-Man-2-BSPI) | `BSPI` | `comm-004` | **DirectSound (12 samples)** · **📺 Joybus** · **💾 MultiBoot** |
| [SpongeBob SquarePants and Friends - Battle for Volcano Island](SpongeBob-SquarePants-and-Friends-Battle-for-Volcano-Island) | `BNVP` | `comm-003` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Spyro 2 - Season of Flame](Spyro-2-Season-of-Flame) | `A2SE` | `comm-003` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [Spyro Orange - The Cortex Conspiracy](Spyro-Orange-The-Cortex-Conspiracy) | `BSTE` | `comm-005` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Strawberry Shortcake - Sweet Dreams](Strawberry-Shortcake-Sweet-Dreams) | `B4TE` | `comm-031` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [Super Bubble Pop](Super-Bubble-Pop) | `AVZP` | `comm-003` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Super Mario Advance](Super-Mario-Advance) | `AMAE` | `comm-009` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Super Mario Advance 2 - Super Mario World](Super-Mario-Advance-2-Super-Mario-World) | `AA2E` | `comm-001` | **Save format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Super Mario Advance 3 - Yoshi's Island](Super-Mario-Advance-3-Yoshis-Island) | `A3AE` | `comm-001` | **Save format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Super Mario Advance 3 - Yoshi's Island](Super-Mario-Advance-3-Yoshis-Island-A3AP) | `A3AP` | `comm-001` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Super Mario Advance 4 - Super Mario Bros. 3](Super-Mario-Advance-4-Super-Mario-Bros-3) | `AX4P` | `comm-001` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Super Mario Advance 4 - Super Mario Bros. 3](Super-Mario-Advance-4-Super-Mario-Bros-3-AX4E) | `AX4E` | `comm-001` | **Save format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Super Monkey Ball Jr.](Super-Monkey-Ball-Jr) | `ALUP` | `comm-009` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Super Robot Taisen - Original Generation](Super-Robot-Taisen-Original-Generation) | `AOGE` | `comm-001` | **Save format** · **Verified checksum** |
| [Super Robot Taisen - Original Generation 2](Super-Robot-Taisen-Original-Generation-2) | `A2TE` | `comm-041` | **Save format** · **Verified checksum** |
| [Sword of Mana](Sword-of-Mana) | `AVSE` | `comm-009` | **Save file + format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |

### T

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Tactics Ogre - The Knight of Lodis](Tactics-Ogre-The-Knight-of-Lodis) | `ATOE` | `comm-002` | **Save file + format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Tales of Phantasia](Tales-of-Phantasia) | `BTEE` | `—` | **Save format** · **Verified checksum** |
| [The Legend of Zelda - The Minish Cap](The-Legend-of-Zelda-The-Minish-Cap) | `AZCE` | `comm-021` | **Save format** · **Verified checksum** |
| [TMNT - Teenage Mutant Ninja Turtles](TMNT-Teenage-Mutant-Ninja-Turtles) | `BEXP` | `comm-019` | **Save file + format** · **💾 MultiBoot** |
| [Tom Clancy's Rainbow Six - Rogue Spear](Tom-Clancys-Rainbow-Six-Rogue-Spear) | `AR6E` | `comm-007` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Tony Hawk's Pro Skater 2](Tony-Hawks-Pro-Skater-2) | `ATHE` | `—` | **Save format** · **Verified checksum** · **💾 MultiBoot** |
| [Tony Hawk's Pro Skater 2](Tony-Hawks-Pro-Skater-2-ATHE) | `ATHE` | `—` | **Save format** · **Verified checksum** |
| [Tony Hawk's Pro Skater 3](Tony-Hawks-Pro-Skater-3) | `AT3F` | `comm-008` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Top Gear GT Championship](Top-Gear-GT-Championship) | `ATCE` | `comm-009` | **Save format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** |
| [Top Gun - Combat Zones](Top-Gun-Combat-Zones) | `A2YE` | `comm-042` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [Top Gun - Firestorm Advance](Top-Gun-Firestorm-Advance) | `ATGE` | `comm-026` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Tottoko Hamutarou - Hamu-Hamu Sports](Tottoko-Hamutarou-Hamu-Hamu-Sports) | `B85A` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |

### U

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Urbz, The - Sims in the City](Urbz-The-Sims-in-the-City) | `BOCE` | `comm-006` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |

### V

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Vattroller X](Vattroller-X) | `BRXJ` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Vattroller X - Taikenban](Vattroller-X-Taikenban) | `BRXJ` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |

### W

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Wagamama Fairy Mirumo de Pon! - Dokidoki Memorial Panic](Wagamama-Fairy-Mirumo-de-Pon-Dokidoki-Memorial-Panic) | `BMIJ` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Wagamama Fairy Mirumo de Pon! - Nazo no Kagi to Shinjitsu no Tobira](Wagamama-Fairy-Mirumo-de-Pon-Nazo-no-Kagi-to-Shinjitsu-no-Tobira) | `BWPJ` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Wario Land 4](Wario-Land-4) | `AWAE` | `comm-047` | **Save format** · **Verified checksum** · **💾 MultiBoot** |
| [WarioWare - Twisted!](WarioWare-Twisted) | `RZWE` | `—` | **Save format** · **Verified checksum** · **📳 Rumble Motor** · **🎯 Tilt / Gyro Sensor** · **📺 Joybus** · **💾 MultiBoot** |
| [WarioWare, Inc. - Minigame Mania](WarioWare-Inc-Minigame-Mania) | `AZWP` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Wer Wird Millionaer](Wer-Wird-Millionaer) | `A55D` | `comm-051` | **VRAM/PRAM probe** · **📺 Joybus** · **💾 MultiBoot** |
| [World Poker Tour](World-Poker-Tour) | `B26E` | `comm-086` | **VRAM/PRAM probe** · **💾 MultiBoot** |
| [WTA Tour Tennis Pocket](WTA-Tour-Tennis-Pocket) | `ACIJ` | `comm-069` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |

### Y

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Yoshi no Banyuuinryoku](Yoshi-no-Banyuuinryoku) | `KYGJ` | `—` | **🎯 Tilt / Gyro Sensor** · **💾 MultiBoot** |
| [Yoshi Topsy-Turvy](Yoshi-Topsy-Turvy) | `KYGE` | `—` | **🎯 Tilt / Gyro Sensor** · **💾 MultiBoot** |
| [Yoshi's Universal Gravitation](Yoshis-Universal-Gravitation) | `KYGP` | `—` | **🎯 Tilt / Gyro Sensor** · **💾 MultiBoot** |
| [Yu-Gi-Oh! - Destiny Board Traveler](Yu-Gi-Oh-Destiny-Board-Traveler) | `BYDP` | `comm-001` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Yu-Gi-Oh! - Reshef of Destruction](Yu-Gi-Oh-Reshef-of-Destruction) | `AY8E` | `comm-002` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Yu-Gi-Oh! Duel Monsters 7 - Kettou Toshi Densetsu](Yu-Gi-Oh-Duel-Monsters-7-Kettou-Toshi-Densetsu) | `AY7J` | `comm-002` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Yu-Gi-Oh! Duel Monsters GX - Mezase Duel King!](Yu-Gi-Oh-Duel-Monsters-GX-Mezase-Duel-King) | `BYGJ` | `comm-014` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |

### Z

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Zen-Nihon Shounen Soccer Taikai 2 - Mezase Nihon-ichi!](Zen-Nihon-Shounen-Soccer-Taikai-2-Mezase-Nihon-ichi) | `A2ZJ` | `comm-059` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Zero One](Zero-One) | `AF3J` | `comm-055` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [Zoids - Legacy](Zoids-Legacy) | `AZ2E` | `comm-056` | **Save file + format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Zoku Bokura no Taiyou - Taiyou Shounen Django](Zoku-Bokura-no-Taiyou-Taiyou-Shounen-Django) | `U32J` | `—` | **⏰ Real-Time Clock (RTC)** · **☀️ Solar Sensor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Zoku Bokura no Taiyou - Taiyou Shounen Django](Zoku-Bokura-no-Taiyou-Taiyou-Shounen-Django-U32J) | `U32J` | `—` | **⏰ Real-Time Clock (RTC)** · **☀️ Solar Sensor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |

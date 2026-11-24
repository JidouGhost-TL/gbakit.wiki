# gbakit

Welcome to the wiki for [gbakit](https://github.com/JidouGhost-TL/gbakit), a clean-room Rust toolkit and research archive for studying Game Boy Advance (AGB) software, built on [formatkit](https://github.com/JidouGhost-TL/formatkit).

## Using gbakit

[gbakit](Getting-Started) inspects GBA cartridge headers and SDK tags, decodes/encodes all GBA BIOS compression formats (`LZ77`, `RLE`, `Huffman 4/8-bit`, `BitUnPack`, `Diff8`/`Diff16`), renders PPU graphics (`4bpp`/`8bpp` tiles, OAM sprites, text BGs, Mode 3/4, bitmap fonts), parses DirectSound & `m4a` audio, and verifies/repairs GBA battery saves (`.sav`). Start with **[Getting Started](Getting-Started)** and **[Architecture](Architecture)**.

## Full Corpus Browser (3,377 ROMs & 3,485 Screenshots)

Browse the complete searchable corpus of **3,377 GBA ROMs** (**1,708 header families**, **3,485 bounded screenshots**, **91 live VRAM tile sheets**, and **3,036 trace-guided Ghidra analyses**) in the interactive web browser:

- **Launch Full Corpus Browser:** **[https://jidoughost-tl.github.io/gbakit/](https://jidoughost-tl.github.io/gbakit/)**

**Browse by topic:** [Getting Started](Getting-Started) · [Audio Engines](Audio-Engines) (10 engines) · [Debug Menus](Debug-Menus) (82 patches) · [Button-Combo Cheats](Button-Combo-Cheats) (193) · [Non-Retail Cartridges](Non-Retail-Cartridges) (357 ROMs: 32 GBA Video · Kiosk · Factory Test · Aftermarket) · [Cartridge Hardware](Cartridge-Hardware) (78 titles) · [Link & Multiplayer](Link-Multiplayer) (3,082 titles: [Wireless RFU](Wireless-Adapter-RFU) · [Joybus](GameCube-Joybus) · [MultiBoot Museum](MultiBoot-Museum)) · [Save data](Save-Data) (531 games) · [Common data formats](Common-Data-Formats) · [Engine & SDK communities](Engine-SDK-Communities) (91) · [Hardware MMIO](Ghidra-Hardware-MMIO) · [Architecture](Architecture)

## Featured Researched Games (772 Titles)

Each game page includes screenshots, header/community metadata, BIOS asset counts, live VRAM/PRAM or DirectSound audio data, and links to detailed save-format maps where reverse-engineered.

Jump to: [A](#a) [B](#b) [C](#c) [D](#d) [E](#e) [F](#f) [G](#g) [H](#h) [I](#i) [J](#j) [K](#k) [L](#l) [M](#m) [N](#n) [O](#o) [P](#p) [R](#r) [S](#s) [T](#t) [U](#u) [V](#v) [W](#w) [X](#x) [Y](#y) [Z](#z)

### #

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [007 - Everything or Nothing](007-Everything-or-Nothing) | `BJBJ` | `comm-006` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [007 - NightFire](007-NightFire) | `A7OE` | `—` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [2 Games in 1 - Scooby-Doo! - Mystery Mayhem + Scooby-Doo and the Cyber Chase](2-Games-in-1-Scooby-Doo-Mystery-Mayhem-Scooby-Doo-and-the-Cyber-Chase) | `BCVE` | `comm-015` | **Save format** · **📺 Joybus** · **💾 MultiBoot** |
| [2 Games in 1 - Sonic Battle + Sonic Pinball Party](2-Games-in-1-Sonic-Battle-Sonic-Pinball-Party) | `BW6P` | `comm-016` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [2 Games in 1! - Dragon Ball Z - Buu's Fury + Dragon Ball GT - Transformation](2-Games-in-1-Dragon-Ball-Z-Buus-Fury-Dragon-Ball-GT-Transformation) | `BUFE` | `comm-024` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |

### A

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Ace Lightning](Ace-Lightning) | `ALXP` | `comm-004` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Activision Anthology](Activision-Anthology) | `BAVE` | `comm-003` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Advance GTA](Advance-GTA) | `AG7J` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Advance Guardian Heroes](Advance-Guardian-Heroes) | `BGCE` | `comm-001` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Advance Wars](Advance-Wars) | `AWRP` | `comm-009` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Advance Wars 2 - Black Hole Rising](Advance-Wars-2-Black-Hole-Rising) | `AW2E` | `comm-009` | **Save file + format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Adventures of Jimmy Neutron Boy Genius, The - Attack of the Twonkies](Adventures-of-Jimmy-Neutron-Boy-Genius-The-Attack-of-the-Twonkies) | `BJYE` | `comm-023` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** |
| [Aero the Acro-Bat](Aero-the-Acro-Bat) | `AAOE` | `comm-002` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** |
| [AGB Aging Cartridge](AGB-Aging-Cartridge) | `TCHK` | `comm-001` | **Save file + format** · **📺 Joybus** · **🎮 4P Link** |
| [AirForce Delta Storm](AirForce-Delta-Storm) | `AAKE` | `comm-066` | **VRAM/PRAM probe** · **💾 MultiBoot** |
| [Aladdin](Aladdin) | `BADP` | `comm-076` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Aladdin](Aladdin-BADE) | `BADE` | `comm-076` | **Save format** · **Verified checksum** · **💾 MultiBoot** |
| [Aladdin](Aladdin-AJ6J) | `AJ6J` | `comm-076` | **Save file + format** · **Verified checksum** · **VRAM/PRAM probe** · **💾 MultiBoot** |
| [Aladdin](Aladdin-BADE-2) | `BADE` | `comm-076` | **Save format** · **Verified checksum** |
| [All-Star Baseball 2004](All-Star-Baseball-2004) | `AA3E` | `comm-009` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [All-Star Baseball 2004](All-Star-Baseball-2004-ASNB) | `ASNB` | `comm-009` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [All-Star Baseball 2004 Featuring Derek Jeter](All-Star-Baseball-2004-Featuring-Derek-Jeter) | `AA7E` | `comm-009` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Angel Collection - Mezase! Gakuen no Fashion Leader](Angel-Collection-Mezase-Gakuen-no-Fashion-Leader) | `AFNJ` | `comm-018` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Angelique](Angelique) | `AAGJ` | `comm-013` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Animal Mania - Dokidoki Aishou Check](Animal-Mania-Dokidoki-Aishou-Check) | `AANJ` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Ant Bully, The](Ant-Bully-The) | `BUYE` | `comm-015` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Ao-Zora to Nakama-tachi - Yume no Bouken](Ao-Zora-to-Nakama-tachi-Yume-no-Bouken) | `AAZJ` | `comm-018` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Arthur and the Invisibles](Arthur-and-the-Invisibles) | `B2NE` | `comm-003` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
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
| [Bionicle Heroes](Bionicle-Heroes) | `BIHP` | `comm-006` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [bit Generations - Boundish](bit-Generations-Boundish) | `BVDJ` | `comm-091` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [bit Generations - Coloris](bit-Generations-Coloris) | `BVAJ` | `comm-001` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [bit Generations - Dialhex](bit-Generations-Dialhex) | `BVBJ` | `comm-090` | **VRAM/PRAM probe** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [bit Generations - Digidrive](bit-Generations-Digidrive) | `BVHJ` | `comm-002` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Black Belt Challenge](Black-Belt-Challenge) | `AB6P` | `—` | **Save format** · **💾 MultiBoot** |
| [Blackthorne](Blackthorne) | `AQXE` | `comm-002` | **Save format** |
| [Blender Bros.](Blender-Bros) | `ABRE` | `comm-010` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Boktai - The Sun Is in Your Hand](Boktai-The-Sun-Is-in-Your-Hand) | `A3IJ` | `comm-010` | BIOS assets · **⏰ Real-Time Clock (RTC)** · **☀️ Solar Sensor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Boktai - The Sun Is in Your Hand](Boktai-The-Sun-Is-in-Your-Hand-U3IE) | `U3IE` | `—` | **⏰ Real-Time Clock (RTC)** · **☀️ Solar Sensor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Boktai - The Sun Is in Your Hand](Boktai-The-Sun-Is-in-Your-Hand-U3IP) | `U3IP` | `—` | **⏰ Real-Time Clock (RTC)** · **☀️ Solar Sensor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Boktai 2 - Solar Boy Django](Boktai-2-Solar-Boy-Django) | `U32P` | `—` | **⏰ Real-Time Clock (RTC)** · **☀️ Solar Sensor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Boktai 2 - Solar Boy Django](Boktai-2-Solar-Boy-Django-U32E) | `U32E` | `—` | **⏰ Real-Time Clock (RTC)** · **☀️ Solar Sensor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Bokura no Taiyou - Taiyou Action RPG](Bokura-no-Taiyou-Taiyou-Action-RPG) | `U3IJ` | `—` | **⏰ Real-Time Clock (RTC)** · **☀️ Solar Sensor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Bomberman Max 2 - Blue Advance](Bomberman-Max-2-Blue-Advance) | `AMHP` | `comm-079` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Bomberman Max 2 - Blue Advance](Bomberman-Max-2-Blue-Advance-AMHE) | `AMHE` | `comm-079` | **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Bomberman Max 2 - Red Advance](Bomberman-Max-2-Red-Advance) | `AMYP` | `comm-079` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Bookworm](Bookworm) | `BKWE` | `comm-003` | **DirectSound (6 samples)** · **💾 MultiBoot** |
| [Bouken Yuuki Pluster World - Pluston GP](Bouken-Yuuki-Pluster-World-Pluston-GP) | `A2PJ` | `comm-010` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Boukyaku no Senritsu](Boukyaku-no-Senritsu) | `BBSJ` | `—` | **Save format** · **💾 MultiBoot** |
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
| [Cabbage Patch Kids - The Patch Puppy Rescue](Cabbage-Patch-Kids-The-Patch-Puppy-Rescue) | `BCGP` | `comm-015` | **Save format** · **💾 MultiBoot** |
| [Cardcaptor Sakura - Sakura Card Hen - Sakura to Card to Otomodachi](Cardcaptor-Sakura-Sakura-Card-Hen-Sakura-to-Card-to-Otomodachi) | `BKSJ` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Carrera Power Slide](Carrera-Power-Slide) | `AEDP` | `comm-004` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Cars](Cars) | `BCAE` | `comm-004` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Castlevania - Aria of Sorrow](Castlevania-Aria-of-Sorrow) | `A2CP` | `comm-048` | **Save file + format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Castlevania - Aria of Sorrow](Castlevania-Aria-of-Sorrow-A2CE) | `A2CE` | `comm-048` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Castlevania - Byakuya no Concerto](Castlevania-Byakuya-no-Concerto) | `ACHJ` | `comm-048` | **Save file + format** · **💾 MultiBoot** |
| [Castlevania - Circle of the Moon](Castlevania-Circle-of-the-Moon) | `AAME` | `comm-009` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Castlevania - Harmony of Dissonance](Castlevania-Harmony-of-Dissonance) | `BCHE` | `comm-015` | **Save format** · **Verified checksum** |
| [Castlevania Double Pack](Castlevania-Double-Pack) | `BXKE` | `comm-048` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Catz](Catz) | `AN3E` | `comm-002` | **Save format** · BIOS assets · **🎮 4P Link** |
| [Charlie and the Chocolate Factory](Charlie-and-the-Chocolate-Factory) | `BCFE` | `comm-029` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** |
| [Chicken Shoot](Chicken-Shoot) | `B6FE` | `comm-087` | **VRAM/PRAM probe** · **DirectSound (2 samples)** · **💾 MultiBoot** · **🎮 4P Link** |
| [Chocobo Land - A Game of Dice](Chocobo-Land-A-Game-of-Dice) | `A5BJ` | `—` | **Save format** · **💾 MultiBoot** |
| [Choro Q Advance 2](Choro-Q-Advance-2) | `AQ2J` | `comm-011` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Chronicles of Narnia, The - The Lion, the Witch and the Wardrobe](Chronicles-of-Narnia-The-The-Lion-the-Witch-and-the-Wardrobe) | `B2WE` | `comm-006` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Cinderella - Magical Dreams](Cinderella-Magical-Dreams) | `BCDP` | `comm-020` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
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
| [Colin McRae Rally 2.0](Colin-McRae-Rally-2-0) | `ACME` | `comm-070` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Crash & Spyro Superpack - Spyro Orange - The Cortex Conspiracy + Crash Bandicoot Purple - Ripto's Rampage](Crash-and-Spyro-Superpack-Spyro-Orange-The-Cortex-Conspiracy-Crash-Bandicoot-Purple-Riptos-Rampage) | `B53E` | `comm-005` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Crash Bandicoot Purple - Ripto's Rampage](Crash-Bandicoot-Purple-Riptos-Rampage) | `BD4E` | `comm-005` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Crash Nitro Kart](Crash-Nitro-Kart) | `BCNE` | `comm-005` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Crash of the Titans](Crash-of-the-Titans) | `BQCE` | `comm-006` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** |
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
| [Daisenryaku for Game Boy Advance](Daisenryaku-for-Game-Boy-Advance) | `ADSJ` | `comm-009` | **Save format** · BIOS assets · **🎮 4P Link** |
| [Dancing Sword - Senkou](Dancing-Sword-Senkou) | `A9SJ` | `—` | **Save format** · **💾 MultiBoot** |
| [Danny Phantom - The Ultimate Enemy](Danny-Phantom-The-Ultimate-Enemy) | `BUEE` | `comm-001` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [DemiKids - Light Version](DemiKids-Light-Version) | `AL4E` | `comm-002` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Densetsu no Stafy 2](Densetsu-no-Stafy-2) | `AVFJ` | `—` | **Save format** · **💾 MultiBoot** |
| [Densetsu no Stafy 3](Densetsu-no-Stafy-3) | `B3DJ` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Derby Stallion Advance](Derby-Stallion-Advance) | `A8PJ` | `comm-063` | **Save format** · **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Di Gi Charat - DigiCommunication](Di-Gi-Charat-DigiCommunication) | `A3OJ` | `comm-050` | **Save format** · **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Diadroids World - Evil Teikoku no Yabou](Diadroids-World-Evil-Teikoku-no-Yabou) | `ADDJ` | `—` | **Save file + format** · **Verified checksum** · **📺 Joybus** |
| [Diddy Kong Pilot](Diddy-Kong-Pilot) | `RARE` | `comm-002` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Digimon - Battle Spirit](Digimon-Battle-Spirit) | `A8SP` | `comm-011` | **Save file + format** · **Verified checksum** |
| [Digimon - Battle Spirit 2](Digimon-Battle-Spirit-2) | `BDSP` | `comm-011` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Digimon Racing](Digimon-Racing) | `BDJJ` | `comm-006` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Digimon Racing](Digimon-Racing-BDGP) | `BDGP` | `comm-006` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Digimon Racing](Digimon-Racing-BDGE) | `BDGE` | `comm-006` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Disney Princess - Royal Adventure](Disney-Princess-Royal-Adventure) | `BQNP` | `comm-088` | **Save format** · **💾 MultiBoot** |
| [Disney Sports - Basketball](Disney-Sports-Basketball) | `A2AE` | `comm-009` | **Save file + format** · **Verified checksum** · **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Disney Sports - Motocross](Disney-Sports-Motocross) | `AOME` | `comm-016` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Disney Sports - Snowboarding](Disney-Sports-Snowboarding) | `A5DE` | `comm-009` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [DK - King of Swing](DK-King-of-Swing) | `BBKP` | `comm-001` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Dogz](Dogz) | `B82E` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Dogz - Fashion](Dogz-Fashion) | `BFEP` | `comm-018` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Dokodemo Taikyoku - Yakuman Advance](Dokodemo-Taikyoku-Yakuman-Advance) | `AYAJ` | `comm-002` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Donkey Kong Country](Donkey-Kong-Country) | `A5NE` | `comm-002` | **Save format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Donkey Kong Country 2](Donkey-Kong-Country-2) | `B2DE` | `comm-002` | **Save format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Donkey Kong Country 3](Donkey-Kong-Country-3) | `BDQE` | `comm-002` | **Save format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** |
| [Doom II](Doom-II) | `A9DE` | `comm-008` | **Save format** · **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Doraemon - Dokodemo Walker](Doraemon-Dokodemo-Walker) | `ADPJ` | `comm-054` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Dr. Seuss' The Cat in the Hat](Dr-Seuss-The-Cat-in-the-Hat) | `AQTE` | `comm-003` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Dr. Sudoku](Dr-Sudoku) | `BUOE` | `comm-057` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Dragon Ball - Advanced Adventure](Dragon-Ball-Advanced-Adventure) | `BDVE` | `comm-016` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Dragon Ball Z - Bukuu Tougeki](Dragon-Ball-Z-Bukuu-Tougeki) | `AZJJ` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Dragon Ball Z - Buu's Fury](Dragon-Ball-Z-Buus-Fury) | `BG3E` | `comm-024` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Dragon Ball Z - Buu's Fury](Dragon-Ball-Z-Buus-Fury-BDBE) | `BDBE` | `comm-003` | **Save format** · **Verified checksum** |
| [Dragon Ball Z - Collectible Card Game](Dragon-Ball-Z-Collectible-Card-Game) | `ADZE` | `—` | **Save format** · **📺 Joybus** · **💾 MultiBoot** |
| [Dragon Ball Z - The Legacy of Goku II](Dragon-Ball-Z-The-Legacy-of-Goku-II) | `ALFP` | `comm-024` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** |
| [Dragon Ball Z - The Legacy of Goku II](Dragon-Ball-Z-The-Legacy-of-Goku-II-B2LE) | `B2LE` | `comm-003` | **Save format** · **Verified checksum** |
| [Dragon Ball Z - The Legacy of Goku II](Dragon-Ball-Z-The-Legacy-of-Goku-II-ALFE) | `ALFE` | `comm-024` | **VRAM/PRAM probe** · **📺 Joybus** · **💾 MultiBoot** |
| [Dragon Quest Monsters - Caravan Heart](Dragon-Quest-Monsters-Caravan-Heart) | `A9HJ` | `comm-065` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [Drake & Josh](Drake-and-Josh) | `AJYE` | `comm-015` | **VRAM/PRAM probe** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Drill Dozer](Drill-Dozer) | `V49E` | `—` | **📳 Rumble Motor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Drill Dozer](Drill-Dozer-V49P) | `V49P` | `—` | **📳 Rumble Motor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Driv3r](Driv3r) | `B3RE` | `comm-003` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** |
| [Driven](Driven) | `ADVE` | `comm-071` | **Save format** · **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Driver 2 Advance](Driver-2-Advance) | `ADUE` | `comm-036` | **Save format** · **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [Duel Masters - Sempai Legends](Duel-Masters-Sempai-Legends) | `AA9E` | `comm-003` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Dynasty Warriors Advance](Dynasty-Warriors-Advance) | `B36E` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |

### E

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [E.T. - The Extra-Terrestrial](E-T-The-Extra-Terrestrial) | `AETE` | `comm-072` | **VRAM/PRAM probe** · **💾 MultiBoot** |
| [Ed, Edd n Eddy - Jawbreakers!](Ed-Edd-n-Eddy-Jawbreakers) | `AE3E` | `comm-001` | **Save format** · BIOS assets |
| [Ed, Edd n Eddy - The Mis-Edventures](Ed-Edd-n-Eddy-The-Mis-Edventures) | `BEDP` | `comm-015` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Elemix!](Elemix) | `AEKJ` | `—` | **Save format** |
| [Eragon](Eragon) | `BENP` | `comm-006` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [ESPN Great Outdoor Games - Bass 2002](ESPN-Great-Outdoor-Games-Bass-2002) | `AMGE` | `comm-002` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [ESPN Winter X-Games Snowboarding 2002](ESPN-Winter-X-Games-Snowboarding-2002) | `AWXE` | `comm-002` | **Save format** · **💾 MultiBoot** |
| [ESPN X-Games Skateboarding](ESPN-X-Games-Skateboarding) | `AXSP` | `comm-004` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Extreme Skate Adventure](Extreme-Skate-Adventure) | `BESE` | `comm-005` | **Save format** · **📺 Joybus** · **💾 MultiBoot** |
| [EZ-Talk - Shokyuu Hen 1](EZ-Talk-Shokyuu-Hen-1) | `A22J` | `comm-011` | **Save file + format** · **Verified checksum** · **VRAM/PRAM probe** · **💾 MultiBoot** |

### F

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [F-Zero - Climax](F-Zero-Climax) | `BFTJ` | `comm-011` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [F-Zero - Falcon Densetsu](F-Zero-Falcon-Densetsu) | `BFZJ` | `comm-011` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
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
| [Fantastic 4](Fantastic-4) | `BF4X` | `comm-008` | **DirectSound (9 samples)** · **💾 MultiBoot** · **🎮 4P Link** |
| [Fantastic 4](Fantastic-4-BF4P) | `BF4P` | `comm-008` | **Save format** · **DirectSound (9 samples)** · **💾 MultiBoot** · **🎮 4P Link** |
| [Fantastic 4](Fantastic-4-BF4E) | `BF4E` | `comm-008` | **DirectSound (9 samples)** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Fantastic 4 - Flame On](Fantastic-4-Flame-On) | `BH4E` | `comm-008` | **Save format** · **DirectSound (5 samples)** · **💾 MultiBoot** · **🎮 4P Link** |
| [Fantastic 4 - Flame On](Fantastic-4-Flame-On-BH4P) | `BH4P` | `comm-008` | **DirectSound (5 samples)** · **💾 MultiBoot** · **🎮 4P Link** |
| [Fantastici 4, I](Fantastici-4-I) | `BF4I` | `comm-008` | **DirectSound (9 samples)** · **💾 MultiBoot** · **🎮 4P Link** |
| [Field of Nine - Digital Edition 2001](Field-of-Nine-Digital-Edition-2001) | `AF9J` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [FILA Decathlon](FILA-Decathlon) | `AFLP` | `comm-008` | **Save format** · BIOS assets · **🎮 4P Link** |
| [Final Fantasy I & II - Dawn of Souls](Final-Fantasy-I-and-II-Dawn-of-Souls) | `BFFE` | `—` | **Save format** · **Verified checksum** |
| [Final Fantasy I & II - Dawn of Souls](Final-Fantasy-I-and-II-Dawn-of-Souls-BFFE) | `BFFE` | `—` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** |
| [Final Fantasy IV Advance](Final-Fantasy-IV-Advance) | `BZ4E` | `—` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** |
| [Final Fantasy Tactics Advance](Final-Fantasy-Tactics-Advance) | `AFXE` | `comm-002` | **Save file + format** · BIOS assets · **💾 MultiBoot** |
| [Final Fantasy V Advance](Final-Fantasy-V-Advance) | `BZ5E` | `—` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** |
| [Final Fantasy VI Advance](Final-Fantasy-VI-Advance) | `BZ6E` | `—` | **Save format** · **Verified checksum** · **💾 MultiBoot** |
| [Final Fight One](Final-Fight-One) | `AFFE` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Final Fire Pro Wrestling - Yume no Dantai Unei!](Final-Fire-Pro-Wrestling-Yume-no-Dantai-Unei) | `AFWJ` | `comm-009` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Fire Emblem](Fire-Emblem) | `AE7E` | `—` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Fire Emblem - Rekka no Ken](Fire-Emblem-Rekka-no-Ken) | `AFEJ` | `comm-009` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Fire Emblem - The Sacred Stones](Fire-Emblem-The-Sacred-Stones) | `BE8E` | `—` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Fire Pro Wrestling](Fire-Pro-Wrestling) | `AFPE` | `comm-009` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Fire Pro Wrestling 2](Fire-Pro-Wrestling-2) | `AFYE` | `comm-009` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Formation Soccer 2002](Formation-Soccer-2002) | `AFMJ` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Franklin the Turtle](Franklin-the-Turtle) | `BFKP` | `comm-006` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Franklin's Great Adventures](Franklins-Great-Adventures) | `BFLP` | `comm-006` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Frogger - Mahou no Kuni no Daibouken](Frogger-Mahou-no-Kuni-no-Daibouken) | `AFBJ` | `comm-004` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Frogger's Adventures - Temple of the Frog](Froggers-Adventures-Temple-of-the-Frog) | `AFRE` | `comm-004` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Frogger's Journey - The Forgotten Relic](Froggers-Journey-The-Forgotten-Relic) | `BFJE` | `comm-004` | **Save format** · **📺 Joybus** · **💾 MultiBoot** |
| [Futari wa Pretty Cure - Arienaai! Yume no Sono wa Daimeikyuu](Futari-wa-Pretty-Cure-Arienaai-Yume-no-Sono-wa-Daimeikyuu) | `BFPJ` | `comm-001` | **Save format** · BIOS assets · **💾 MultiBoot** |

### G

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Gachinko Pro Yakyuu](Gachinko-Pro-Yakyuu) | `ANYJ` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Galaxy Angel Game Boy Advance - Moridakusan Tenshi no Full-Course - Okawari Jiyuu](Galaxy-Angel-Game-Boy-Advance-Moridakusan-Tenshi-no-Full-Course-Okawari-Jiyuu) | `AGZJ` | `comm-009` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Galidor - Defenders of the Outer Dimension](Galidor-Defenders-of-the-Outer-Dimension) | `AG8E` | `comm-004` | **Save file + format** · **Verified checksum** · BIOS assets |
| [Game & Watch Gallery 4](Game-and-Watch-Gallery-4) | `AQWE` | `comm-011` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Ganbare! Dodge Fighters](Ganbare-Dodge-Fighters) | `BG8J` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Gauntlet - Dark Legacy](Gauntlet-Dark-Legacy) | `AYGE` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Glucoboy](Glucoboy) | `BJGE` | `comm-028` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Goemon - New Age Shutsudou!](Goemon-New-Age-Shutsudou) | `AGNJ` | `—` | **Save format** · **💾 MultiBoot** |
| [Golden Sun](Golden-Sun) | `AGSE` | `comm-046` | **Save file + format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Golden Sun - Die Vergessene Epoche](Golden-Sun-Die-Vergessene-Epoche) | `AGFD` | `comm-046` | **VRAM/PRAM probe** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Golden Sun - The Lost Age](Golden-Sun-The-Lost-Age) | `AGFE` | `comm-046` | **Save format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Golden Sun - The Lost Age](Golden-Sun-The-Lost-Age-ALVE) | `ALVE` | `comm-002` | **Save format** · **Verified checksum** |
| [Green Eggs and Ham by Dr. Seuss](Green-Eggs-and-Ham-by-Dr-Seuss) | `BUSE` | `comm-004` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Greg Hastings' Tournament Paintball Max'd](Greg-Hastings-Tournament-Paintball-Maxd) | `BGQE` | `comm-001` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Groove Adventure Rave - Hikari to Yami no Daikessen](Groove-Adventure-Rave-Hikari-to-Yami-no-Daikessen) | `ARVJ` | `comm-045` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Guilty Gear X - Advance Edition](Guilty-Gear-X-Advance-Edition) | `AGXE` | `comm-073` | **VRAM/PRAM probe** · **💾 MultiBoot** |
| [Gunstar Super Heroes](Gunstar-Super-Heroes) | `BHGE` | `comm-001` | **Save format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Gunstar Super Heroes](Gunstar-Super-Heroes-BHGE) | `BHGE` | `comm-001` | **Save format** · **Verified checksum** |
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
| [Hamtaro - Ham-Ham Games](Hamtaro-Ham-Ham-Games) | `B85A` | `comm-001` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Hamtaro - Ham-Ham Games](Hamtaro-Ham-Ham-Games-B85P) | `B85P` | `comm-001` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Hamtaro - Ham-Ham Heartbreak](Hamtaro-Ham-Ham-Heartbreak) | `AH3P` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Hamtaro - Rainbow Rescue](Hamtaro-Rainbow-Rescue) | `A84E` | `comm-001` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Happy Feet](Happy-Feet) | `BH3P` | `comm-015` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Hardcore Pinball](Hardcore-Pinball) | `AH6E` | `comm-007` | **Save format** |
| [Harobots - Robo Hero Battling!!](Harobots-Robo-Hero-Battling) | `AHQJ` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Harry Potter - Quidditch World Cup](Harry-Potter-Quidditch-World-Cup) | `BHPJ` | `comm-007` | **Save format** · **📺 Joybus** · **💾 MultiBoot** |
| [Harry Potter and the Chamber of Secrets](Harry-Potter-and-the-Chamber-of-Secrets) | `A7HE` | `comm-004` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Harry Potter and the Order of the Phoenix](Harry-Potter-and-the-Order-of-the-Phoenix) | `BJXE` | `comm-006` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** |
| [Harry Potter and the Prisoner of Azkaban](Harry-Potter-and-the-Prisoner-of-Azkaban) | `BHTE` | `comm-006` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Harry Potter and the Sorcerer's Stone](Harry-Potter-and-the-Sorcerers-Stone) | `AHRE` | `comm-004` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Harvest Moon - Friends of Mineral Town](Harvest-Moon-Friends-of-Mineral-Town) | `A4NE` | `comm-009` | **Save file + format** · **📺 Joybus** · **💾 MultiBoot** |
| [Harvest Moon - Friends of Mineral Town](Harvest-Moon-Friends-of-Mineral-Town-A4OH) | `A4OH` | `—` | **Save format** · **Verified checksum** |
| [Harvest Moon - More Friends of Mineral Town](Harvest-Moon-More-Friends-of-Mineral-Town) | `BFGE` | `comm-009` | **Save format** · **Verified checksum** |
| [Harvest Moon - More Friends of Mineral Town](Harvest-Moon-More-Friends-of-Mineral-Town-BFGE) | `BFGE` | `comm-009` | **Save file + format** · **📺 Joybus** · **💾 MultiBoot** |
| [Hatena Satena](Hatena-Satena) | `AHSJ` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Hello Kitty Collection - Miracle Fashion Maker](Hello-Kitty-Collection-Miracle-Fashion-Maker) | `AKTJ` | `comm-027` | **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [High Heat Major League Baseball 2003](High-Heat-Major-League-Baseball-2003) | `AHHE` | `comm-074` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Hikaru no Go](Hikaru-no-Go) | `AHKJ` | `comm-007` | **Save format** · **💾 MultiBoot** |
| [Hikaru no Go 2](Hikaru-no-Go-2) | `AKEJ` | `comm-001` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Hitsuji no Kimochi.](Hitsuji-no-Kimochi) | `AHIJ` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Hoshi no Kirby - Yume no Izumi Deluxe](Hoshi-no-Kirby-Yume-no-Izumi-Deluxe) | `A7KJ` | `—` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Hugo - The Evil Mirror](Hugo-The-Evil-Mirror) | `AHJE` | `comm-006` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Hunter X Hunter - Minna Tomodachi Daisakusen!!](Hunter-X-Hunter-Minna-Tomodachi-Daisakusen) | `A8NJ` | `comm-014` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |

### I

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [I Spy Challenger!](I-Spy-Challenger) | `A4CE` | `—` | **Save file + format** · **Verified checksum** · **DirectSound (31 samples)** |
| [Ice Age 2 - The Meltdown](Ice-Age-2-The-Meltdown) | `BIAP` | `comm-006` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [IK+](IK) | `A3KE` | `comm-033` | **VRAM/PRAM probe** |
| [Incredible Hulk, The](Incredible-Hulk-The) | `AHLE` | `comm-009` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Initial D - Another Stage](Initial-D-Another-Stage) | `AINJ` | `—` | **Save format** |
| [International Superstar Soccer](International-Superstar-Soccer) | `AISP` | `comm-002` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Inuyasha - Naraku no Wana! Mayoi no Mori no Shoutaijou](Inuyasha-Naraku-no-Wana-Mayoi-no-Mori-no-Shoutaijou) | `AIYJ` | `comm-039` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Invincible Iron Man, The](Invincible-Iron-Man-The) | `AIOE` | `comm-008` | **Save format** · **DirectSound (3 samples)** · BIOS assets · **💾 MultiBoot** |
| [Iridion II](Iridion-II) | `1234` | `comm-005` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [Isseki Hatchou - Kore 1ppon de 8shurui!](Isseki-Hatchou-Kore-1ppon-de-8shurui) | `AIEJ` | `comm-002` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |

### J

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [J.League Pocket](J-League-Pocket) | `AJPJ` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [J.League Winning Eleven Advance 2002](J-League-Winning-Eleven-Advance-2002) | `A2JJ` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Jazz Jackrabbit](Jazz-Jackrabbit) | `AJJE` | `comm-005` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Jikkyou World Soccer Pocket 2](Jikkyou-World-Soccer-Pocket-2) | `AJKJ` | `comm-009` | **Save file + format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Jonny Moseley Mad Trix](Jonny-Moseley-Mad-Trix) | `AJME` | `comm-004` | **Save format** · **💾 MultiBoot** |
| [Jurassic Park III - Dino Attack](Jurassic-Park-III-Dino-Attack) | `AJQP` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Jurassic Park III - The DNA Factor](Jurassic-Park-III-The-DNA-Factor) | `ADNE` | `comm-004` | **Save format** · **💾 MultiBoot** |
| [Justice League - Injustice for All](Justice-League-Injustice-for-All) | `AJLE` | `comm-035` | **Save format** · BIOS assets · **💾 MultiBoot** |

### K

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Kaeru B Back](Kaeru-B-Back) | `AKDJ` | `comm-001` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Kami no Kijutsu - Illusion of the Evil Eyes](Kami-no-Kijutsu-Illusion-of-the-Evil-Eyes) | `AG2J` | `comm-045` | **Save format** · **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Karnaaj Rally](Karnaaj-Rally) | `AYKE` | `—` | **Save file + format** · **💾 MultiBoot** |
| [Keroro Gunsou - Taiketsu! Gekisou Keronprix Daisakusen de Arimasu!!](Keroro-Gunsou-Taiketsu-Gekisou-Keronprix-Daisakusen-de-Arimasu) | `BKJJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Kid Paddle](Kid-Paddle) | `BYLP` | `comm-003` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Kid Paddle](Kid-Paddle-BD6E) | `BD6E` | `comm-003` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Kill Switch](Kill-Switch) | `BKHP` | `comm-005` | **Save format** · **💾 MultiBoot** |
| [Kim Possible 2 - Drakken's Demise](Kim-Possible-2-Drakkens-Demise) | `BKME` | `comm-015` | **Save format** · **DirectSound (5 samples)** · **💾 MultiBoot** |
| [Kim Possible 2 - Drakken's Demise](Kim-Possible-2-Drakkens-Demise-BKMP) | `BKMP` | `comm-015` | **DirectSound (5 samples)** · **💾 MultiBoot** |
| [King Kong - The Official Game of the Movie](King-Kong-The-Official-Game-of-the-Movie) | `BKQP` | `comm-019` | **Save format** · **💾 MultiBoot** |
| [King of Fighters EX 2, The - Howling Blood](King-of-Fighters-EX-2-The-Howling-Blood) | `AEXE` | `comm-004` | **Save format** · **📺 Joybus** · **💾 MultiBoot** |
| [King of Fighters EX, The - NeoBlood](King-of-Fighters-EX-The-NeoBlood) | `AKOE` | `comm-073` | **Save format** · **💾 MultiBoot** |
| [Kingdom Hearts - Chain of Memories](Kingdom-Hearts-Chain-of-Memories) | `B8CE` | `comm-001` | **Save file + format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Kinniku Banzuke - Kongou-kun no Daibouken!](Kinniku-Banzuke-Kongou-kun-no-Daibouken) | `AK4J` | `comm-002` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Kirby & The Amazing Mirror](Kirby-and-The-Amazing-Mirror) | `B8KE` | `comm-016` | **Save format** · **Verified checksum** |
| [Kirby & The Amazing Mirror](Kirby-and-The-Amazing-Mirror-B8KE) | `B8KE` | `comm-016` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Kirby - Nightmare in Dream Land](Kirby-Nightmare-in-Dream-Land) | `A7KE` | `—` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Kisekko Gurumii - Chesty to Nuigurumi-tachi no Mahou no Bouken](Kisekko-Gurumii-Chesty-to-Nuigurumi-tachi-no-Mahou-no-Bouken) | `A2VJ` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Kiss x Kiss - Seirei Gakuen](Kiss-x-Kiss-Seirei-Gakuen) | `B2KJ` | `—` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Klonoa - Empire of Dreams](Klonoa-Empire-of-Dreams) | `BKTE` | `comm-001` | **Save format** · **Verified checksum** |
| [Klonoa - Empire of Dreams](Klonoa-Empire-of-Dreams-AKLE) | `AKLE` | `comm-009` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Klonoa 2 - Dream Champ Tournament](Klonoa-2-Dream-Champ-Tournament) | `AN6E` | `comm-009` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Konjiki no Gashbell!! The Card Battle for GBA](Konjiki-no-Gashbell-The-Card-Battle-for-GBA) | `BKEJ` | `—` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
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
| [Lara Croft Tomb Raider - Legend](Lara-Croft-Tomb-Raider-Legend) | `BL8E` | `comm-025` | **Save format** · **💾 MultiBoot** |
| [Legend of Spyro, The - A New Beginning](Legend-of-Spyro-The-A-New-Beginning) | `B3YP` | `comm-003` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Legend of Spyro, The - The Eternal Night](Legend-of-Spyro-The-The-Eternal-Night) | `BU7P` | `comm-006` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Legend of Zelda, The - A Link to the Past & Four Swords](Legend-of-Zelda-The-A-Link-to-the-Past-and-Four-Swords) | `AZLE` | `comm-001` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Legend of Zelda, The - A Link to the Past & Four Swords](Legend-of-Zelda-The-A-Link-to-the-Past-and-Four-Swords-AZLP) | `AZLP` | `comm-001` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Legend of Zelda, The - The Minish Cap](Legend-of-Zelda-The-The-Minish-Cap) | `BZME` | `comm-001` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Legends of Wrestling II](Legends-of-Wrestling-II) | `A2LE` | `comm-004` | **Save format** · **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Legendz - Buhwarhaneun Siryeonyi Seom](Legendz-Buhwarhaneun-Siryeonyi-Seom) | `BLJK` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Legendz - Sign of Nekuromu](Legendz-Sign-of-Nekuromu) | `BLVJ` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Legendz - Yomigaeru Shiren no Shima](Legendz-Yomigaeru-Shiren-no-Shima) | `BLJJ` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [LEGO Island 2 - The Brickster's Revenge](LEGO-Island-2-The-Bricksters-Revenge) | `AL2P` | `comm-004` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [LEGO Racers 2](LEGO-Racers-2) | `ALRE` | `comm-004` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [LEGO Star Wars - The Video Game](LEGO-Star-Wars-The-Video-Game) | `BLWE` | `comm-006` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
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
| [Magical Quest 2 Starring Mickey & Minnie](Magical-Quest-2-Starring-Mickey-and-Minnie) | `AQMP` | `comm-040` | **Save file + format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Magical Quest 3 Starring Mickey & Donald](Magical-Quest-3-Starring-Mickey-and-Donald) | `BMQE` | `comm-040` | **Save file + format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Magical Quest Starring Mickey & Minnie](Magical-Quest-Starring-Mickey-and-Minnie) | `A3MP` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Magical Vacation](Magical-Vacation) | `AMVJ` | `comm-009` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Marie, Elie & Anis no Atelier - Soyokaze kara no Dengon](Marie-Elie-and-Anis-no-Atelier-Soyokaze-kara-no-Dengon) | `ANSJ` | `—` | **Save format** · **💾 MultiBoot** |
| [Mario & Luigi - Superstar Saga](Mario-and-Luigi-Superstar-Saga) | `A88E` | `comm-001` | **Save file + format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour) | `BMGI` | `comm-046` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGD) | `BMGD` | `comm-046` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGE) | `BMGE` | `comm-046` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGS) | `BMGS` | `comm-046` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGF) | `BMGF` | `comm-046` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGU) | `BMGU` | `comm-046` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGP) | `BMGP` | `comm-046` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGP-2) | `BMGP` | `comm-046` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGE-2) | `BMGE` | `comm-046` | BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Golf - GBA Tour](Mario-Golf-GBA-Tour) | `BMGJ` | `comm-046` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Golf - GBA Tour](Mario-Golf-GBA-Tour-BMGJ) | `BMGJ` | `comm-046` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Party Advance](Mario-Party-Advance) | `B8ME` | `comm-001` | **Save format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Mario Pinball Land](Mario-Pinball-Land) | `BMVE` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Mario Power Tennis](Mario-Power-Tennis) | `BTMP` | `comm-046` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Power Tennis](Mario-Power-Tennis-BTMP) | `BTMP` | `comm-046` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Tennis - Power Tour](Mario-Tennis-Power-Tour) | `BTME` | `comm-046` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Tennis - Power Tour](Mario-Tennis-Power-Tour-BTME) | `BTME` | `comm-046` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Tennis Advance](Mario-Tennis-Advance) | `BTMJ` | `comm-046` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario Tennis Advance](Mario-Tennis-Advance-BTMJ) | `BTMJ` | `comm-046` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Mario vs. Donkey Kong](Mario-vs-Donkey-Kong) | `BM5E` | `—` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Marvel - Ultimate Alliance](Marvel-Ultimate-Alliance) | `B4ME` | `comm-006` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Matantei Loki Ragnarok - Gensou no Labyrinth](Matantei-Loki-Ragnarok-Gensou-no-Labyrinth) | `BMRJ` | `comm-002` | **Save file + format** · **Verified checksum** · **🎮 4P Link** |
| [Mawaru - Made in Wario](Mawaru-Made-in-Wario) | `RZWJ` | `—` | **📳 Rumble Motor** · **🎯 Tilt / Gyro Sensor** · **📺 Joybus** · **💾 MultiBoot** |
| [Medarot Ni Core - Kabuto](Medarot-Ni-Core-Kabuto) | `A5KJ` | `comm-013` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Meet the Robinsons](Meet-the-Robinsons) | `BRHP` | `comm-001` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Megaman & Bass](Megaman-and-Bass) | `A6ME` | `comm-062` | **VRAM/PRAM probe** · **💾 MultiBoot** |
| [Megaman & Bass](Megaman-and-Bass-A6ME) | `A6ME` | `comm-062` | **Save format** · **💾 MultiBoot** |
| [Megaman - Battle Network 4 - Red Sun](Megaman-Battle-Network-4-Red-Sun) | `B4WE` | `comm-001` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Megaman - Battle Network 4 - Red Sun](Megaman-Battle-Network-4-Red-Sun-B4WE) | `B4WE` | `comm-001` | **Save format** · **Verified checksum** |
| [Megaman - Battle Network 5 - Team Colonel](Megaman-Battle-Network-5-Team-Colonel) | `BRKP` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 5 - Team Colonel](Megaman-Battle-Network-5-Team-Colonel-BRKE) | `BRKE` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 5 - Team Colonel](Megaman-Battle-Network-5-Team-Colonel-BRKE-2) | `BRKE` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 5 - Team Colonel](Megaman-Battle-Network-5-Team-Colonel-BRKP) | `BRKP` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 5 - Team Protoman](Megaman-Battle-Network-5-Team-Protoman) | `BRBE` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 5 - Team Protoman](Megaman-Battle-Network-5-Team-Protoman-BRBP) | `BRBP` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 5 - Team Protoman](Megaman-Battle-Network-5-Team-Protoman-BRBE) | `BRBE` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 5 - Team Protoman](Megaman-Battle-Network-5-Team-Protoman-BRBP-2) | `BRBP` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 6 - Cybeast Falzar](Megaman-Battle-Network-6-Cybeast-Falzar) | `BR6P` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 6 - Cybeast Falzar](Megaman-Battle-Network-6-Cybeast-Falzar-BR6P) | `BR6P` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 6 - Cybeast Falzar](Megaman-Battle-Network-6-Cybeast-Falzar-BR6E) | `BR6E` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 6 - Cybeast Falzar](Megaman-Battle-Network-6-Cybeast-Falzar-BR6E-2) | `BR6E` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 6 - Cybeast Gregar](Megaman-Battle-Network-6-Cybeast-Gregar) | `BR5P` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 6 - Cybeast Gregar](Megaman-Battle-Network-6-Cybeast-Gregar-BR5P) | `BR5P` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 6 - Cybeast Gregar](Megaman-Battle-Network-6-Cybeast-Gregar-BR5E) | `BR5E` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman - Battle Network 6 - Cybeast Gregar](Megaman-Battle-Network-6-Cybeast-Gregar-BR5E-2) | `BR5E` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Megaman Zero](Megaman-Zero) | `AZCE` | `comm-021` | **Save format** · **Verified checksum** · **💾 MultiBoot** |
| [Megaman Zero 2](Megaman-Zero-2) | `A62E` | `comm-021` | **Save format** · **Verified checksum** |
| [Megaman Zero 2](Megaman-Zero-2-A62E) | `A62E` | `comm-021` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Megaman Zero 2](Megaman-Zero-2-A62E-2) | `A62E` | `comm-021` | **Save format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Megaman Zero 3](Megaman-Zero-3) | `BZ3E` | `comm-021` | **Save format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Megaman Zero 3](Megaman-Zero-3-BZ3E) | `BZ3E` | `comm-021` | **Save format** · **Verified checksum** |
| [Megaman Zero 4](Megaman-Zero-4) | `B4ZE` | `comm-021` | **Save format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** |
| [Metal Max 2 Kai](Metal-Max-2-Kai) | `A9TJ` | `comm-022` | **VRAM/PRAM probe** |
| [Metalgun Slinger](Metalgun-Slinger) | `AAPJ` | `comm-001` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Metroid - Zero Mission](Metroid-Zero-Mission) | `BMXJ` | `comm-047` | **DirectSound (77 samples)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Metroid - Zero Mission](Metroid-Zero-Mission-BMXP) | `BMXP` | `comm-047` | **Save file + format** · **Verified checksum** · **DirectSound (77 samples)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Metroid - Zero Mission](Metroid-Zero-Mission-BMXP-2) | `BMXP` | `comm-047` | **Save file + format** · **Verified checksum** · **DirectSound (77 samples)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Metroid - Zero Mission](Metroid-Zero-Mission-BMXP-3) | `BMXP` | `comm-047` | **DirectSound (77 samples)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Metroid - Zero Mission](Metroid-Zero-Mission-BMXE) | `BMXE` | `comm-047` | **DirectSound (77 samples)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Metroid - Zero Mission](Metroid-Zero-Mission-BMXE-2) | `BMXE` | `comm-047` | **DirectSound (77 samples)** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Metroid - Zero Mission](Metroid-Zero-Mission-BMXJ) | `BMXJ` | `comm-047` | **DirectSound (77 samples)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Metroid - Zero Mission](Metroid-Zero-Mission-BMXE-3) | `BMXE` | `comm-047` | **Save format** · **Verified checksum** · **DirectSound (77 samples)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Metroid Fusion](Metroid-Fusion) | `AMTP` | `comm-047` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** |
| [Metroid Fusion](Metroid-Fusion-METJ) | `METJ` | `comm-047` | **DirectSound (111 samples)** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Metroid Fusion](Metroid-Fusion-AMTE) | `AMTE` | `comm-047` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** |
| [Metroid Fusion](Metroid-Fusion-METJ-2) | `METJ` | `comm-047` | **Save file + format** · **Verified checksum** · **DirectSound (111 samples)** · **📺 Joybus** · **💾 MultiBoot** |
| [Mickey to Minnie no Magical Quest 2](Mickey-to-Minnie-no-Magical-Quest-2) | `A29J` | `comm-040` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Mike Tyson Boxing](Mike-Tyson-Boxing) | `AM9P` | `comm-008` | **Save format** · **📺 Joybus** · **💾 MultiBoot** |
| [Mike Tyson Boxing](Mike-Tyson-Boxing-AM6E) | `AM6E` | `comm-008` | **Save format** · **📺 Joybus** · **💾 MultiBoot** |
| [Mini Moni. - Mika no Happy Morning Chatty](Mini-Moni-Mika-no-Happy-Morning-Chatty) | `AHCJ` | `comm-011` | **Save file + format** · **💾 MultiBoot** |
| [Mini Moni. - Onegai Ohoshi-sama!](Mini-Moni-Onegai-Ohoshi-sama) | `AOHJ` | `comm-080` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Minna de Puyo Puyo](Minna-de-Puyo-Puyo) | `APYJ` | `comm-002` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Minna no Shiiku Series 1 - Boku no Kabutomushi](Minna-no-Shiiku-Series-1-Boku-no-Kabutomushi) | `AB7J` | `comm-009` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Minna no Soft Series - Minna no Shougi](Minna-no-Soft-Series-Minna-no-Shougi) | `BSGJ` | `comm-057` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Minna no Soft Series - Shanghai](Minna-no-Soft-Series-Shanghai) | `BSHJ` | `comm-027` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Minna no Soft Series - Zooo](Minna-no-Soft-Series-Zooo) | `BMZJ` | `comm-057` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Miteluode - Lingdian Renwu](Miteluode-Lingdian-Renwu) | `BMXC` | `comm-047` | **DirectSound (77 samples)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Miteluode Ronghe](Miteluode-Ronghe) | `AMTC` | `comm-047` | **VRAM/PRAM probe** · **📺 Joybus** · **💾 MultiBoot** |
| [Momotarou Dentetsu G - Gold Deck o Tsukure!](Momotarou-Dentetsu-G-Gold-Deck-o-Tsukure) | `BM2J` | `—` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Momotarou Matsuri](Momotarou-Matsuri) | `AMMJ` | `—` | **Save format** · **📺 Joybus** · **💾 MultiBoot** |
| [Monster Force](Monster-Force) | `AM8P` | `—` | **Save file + format** |
| [Monster Gate](Monster-Gate) | `ANFJ` | `comm-052` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Monster Gate - Ooinaru Dungeon - Fuuin no Orb](Monster-Gate-Ooinaru-Dungeon-Fuuin-no-Orb) | `A6GJ` | `comm-052` | **Save format** · **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Monster Guardians](Monster-Guardians) | `AMNJ` | `comm-004` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Monster House](Monster-House) | `BQ7P` | `comm-015` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Monster Jam - Maximum Destruction](Monster-Jam-Maximum-Destruction) | `AJAE` | `comm-004` | **Save format** · **💾 MultiBoot** |
| [Monster Rancher Advance](Monster-Rancher-Advance) | `AMFE` | `comm-058` | **Save format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Monster Rancher Advance 2](Monster-Rancher-Advance-2) | `A2QE` | `comm-058` | **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Monster Truck Madness](Monster-Truck-Madness) | `BMTE` | `comm-023` | **Save format** · **💾 MultiBoot** |
| [Mortal Kombat - Deadly Alliance](Mortal-Kombat-Deadly-Alliance) | `AXDP` | `comm-084` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Mortal Kombat - Tournament Edition](Mortal-Kombat-Tournament-Edition) | `AW4E` | `comm-084` | **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Mother 1+2](Mother-1-2) | `A2UJ` | `—` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** |
| [Mother 3](Mother-3) | `A3UJ` | `comm-009` | **Save format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** |
| [MotoGP](MotoGP) | `AM4J` | `comm-005` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Mr. Driller 2](Mr-Driller-2) | `BR2E` | `comm-002` | **Save format** · **💾 MultiBoot** |
| [Mugenborg](Mugenborg) | `AG6J` | `comm-002` | **Save format** · **📺 Joybus** · **💾 MultiBoot** |
| [Muppet Pinball Mayhem](Muppet-Pinball-Mayhem) | `AMWE` | `comm-004` | **Save format** · **💾 MultiBoot** |

### N

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Nakayoshi Pet Advance Series 1 - Kawaii Hamster](Nakayoshi-Pet-Advance-Series-1-Kawaii-Hamster) | `AH7J` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Nakayoshi Pet Advance Series 2 - Kawaii Koinu](Nakayoshi-Pet-Advance-Series-2-Kawaii-Koinu) | `AI7J` | `comm-002` | **Save format** · BIOS assets · **🎮 4P Link** |
| [Napoleon](Napoleon) | `ANPJ` | `comm-011` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Naruto - Konoha Senki](Naruto-Konoha-Senki) | `AUEJ` | `comm-056` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Naruto - Ninja Council](Naruto-Ninja-Council) | `A7AE` | `comm-002` | **Save format** · **💾 MultiBoot** |
| [Next Generation Tennis](Next-Generation-Tennis) | `ATXP` | `comm-008` | **Save file + format** · **Verified checksum** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [NFL Blitz 2002](NFL-Blitz-2002) | `ABZE` | `comm-006` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [NHL 2002](NHL-2002) | `ANLE` | `comm-032` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Nicktoons Racing](Nicktoons-Racing) | `ANQE` | `comm-001` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Ninja Cop](Ninja-Cop) | `ANXP` | `comm-002` | **Save format** · **💾 MultiBoot** |
| [Nintendo MP3 Player](Nintendo-MP3-Player) | `ZMDE` | `—` | **Save format** · **💾 MultiBoot** |
| [No No No Puzzle Chailien](No-No-No-Puzzle-Chailien) | `BKRJ` | `comm-001` | BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |

### O

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Ohanaya-san Monogatari GBA - Iyashikei Ohanaya-san Ikusei Game](Ohanaya-san-Monogatari-GBA-Iyashikei-Ohanaya-san-Ikusei-Game) | `A87J` | `comm-002` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [One Piece - Going Baseball - Kaizoku Yakyuu](One-Piece-Going-Baseball-Kaizoku-Yakyuu) | `B08J` | `comm-085` | **VRAM/PRAM probe** · **🎮 4P Link** |
| [Open Season](Open-Season) | `BOAE` | `comm-019` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Oshaberi Inko Club](Oshaberi-Inko-Club) | `AICJ` | `comm-038` | **VRAM/PRAM probe** · **💾 MultiBoot** |
| [Oshare Wanko](Oshare-Wanko) | `A5SJ` | `comm-018` | **Save format** · **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Over the Hedge - Hammy Goes Nuts!](Over-the-Hedge-Hammy-Goes-Nuts) | `BH7E` | `comm-005` | **Save format** · BIOS assets · **📺 Joybus** |

### P

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Payback](Payback) | `BPKP` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Penny Racers](Penny-Racers) | `AQAP` | `comm-011` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Phalanx](Phalanx) | `APXP` | `comm-035` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Pia Carrot e Youkoso!! 3.3](Pia-Carrot-e-Youkoso-3-3) | `BP3J` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pinball Challenge Deluxe](Pinball-Challenge-Deluxe) | `APLP` | `—` | **Save format** · **💾 MultiBoot** |
| [Pinball of the Dead, The](Pinball-of-the-Dead-The) | `APDP` | `comm-002` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Pinball Tycoon](Pinball-Tycoon) | `A2TE` | `comm-041` | **VRAM/PRAM probe** |
| [Pinobee & Phoebee](Pinobee-and-Phoebee) | `AP6J` | `comm-028` | **VRAM/PRAM probe** · **💾 MultiBoot** |
| [Pinobee no Daibouken](Pinobee-no-Daibouken) | `APBJ` | `comm-028` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pirates of the Caribbean - Dead Man's Chest](Pirates-of-the-Caribbean-Dead-Mans-Chest) | `B8QE` | `comm-006` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** |
| [Pitfall - L'Expedition Perdue](Pitfall-LExpedition-Perdue) | `BPHF` | `comm-008` | **DirectSound (7 samples)** · **💾 MultiBoot** |
| [Pitfall - The Lost Expedition](Pitfall-The-Lost-Expedition) | `BPHE` | `comm-008` | **Save format** · **DirectSound (7 samples)** · **💾 MultiBoot** |
| [Pitfall - The Lost Expedition](Pitfall-The-Lost-Expedition-BPHP) | `BPHP` | `comm-008` | **DirectSound (7 samples)** · **💾 MultiBoot** |
| [Pixeline i Pixieland](Pixeline-i-Pixieland) | `BQ9Q` | `comm-006` | **Save format** |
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
| [Pokemon - Ruby Version](Pokemon-Ruby-Version) | `AXVE` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Ruby Version](Pokemon-Ruby-Version-AXVE) | `AXVE` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Ruby Version](Pokemon-Ruby-Version-AXVE-2) | `AXVE` | `—` | **Save format** · **Verified checksum** · **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Saphir-Edition](Pokemon-Saphir-Edition) | `AXPD` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Saphir-Edition](Pokemon-Saphir-Edition-AXPD) | `AXPD` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Sapphire Version](Pokemon-Sapphire-Version) | `AXPE` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Sapphire Version](Pokemon-Sapphire-Version-AXPE) | `AXPE` | `—` | **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon - Sapphire Version](Pokemon-Sapphire-Version-AXPE-2) | `AXPE` | `—` | **Save format** · **Verified checksum** · **⏰ Real-Time Clock (RTC)** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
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
| [Pokemon Pinball - Ruby & Sapphire](Pokemon-Pinball-Ruby-and-Sapphire) | `BPPE` | `comm-011` | **Save format** · **Verified checksum** · BIOS assets · **📳 Rumble Motor** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon Pinball - Ruby & Sapphire](Pokemon-Pinball-Ruby-and-Sapphire-BPPP) | `BPPP` | `comm-011` | **📳 Rumble Motor** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon Pinball - Ruby & Sapphire](Pokemon-Pinball-Ruby-and-Sapphire-BPPJ) | `BPPJ` | `comm-011` | **📳 Rumble Motor** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pokemon Pinball - Ruby & Sapphire](Pokemon-Pinball-Ruby-and-Sapphire-BPPJ-2) | `BPPJ` | `comm-011` | **📳 Rumble Motor** · **💾 MultiBoot** · **🎮 4P Link** |
| [Polarium Advance](Polarium-Advance) | `BIIE` | `comm-002` | **Save file + format** |
| [Polly Pocket! - Super Splash Island](Polly-Pocket-Super-Splash-Island) | `AOTE` | `comm-081` | **VRAM/PRAM probe** · BIOS assets |
| [Power Poke Dash](Power-Poke-Dash) | `BBQJ` | `comm-030` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Power Pro Kun Pocket 1, 2](Power-Pro-Kun-Pocket-1-2) | `B8PJ` | `comm-030` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Power Pro Kun Pocket 3](Power-Pro-Kun-Pocket-3) | `AP3J` | `comm-002` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Power Pro Kun Pocket 4](Power-Pro-Kun-Pocket-4) | `AP4J` | `comm-030` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Power Pro Kun Pocket 5](Power-Pro-Kun-Pocket-5) | `A5PJ` | `comm-030` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Power Pro Kun Pocket 5](Power-Pro-Kun-Pocket-5-A5PJ) | `A5PJ` | `comm-030` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Power Pro Kun Pocket 6](Power-Pro-Kun-Pocket-6) | `BP6J` | `comm-030` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Power Pro Kun Pocket 7](Power-Pro-Kun-Pocket-7) | `BP7J` | `comm-030` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Powerpuff Girls, The - Mojo Jojo A-Go-Go](Powerpuff-Girls-The-Mojo-Jojo-A-Go-Go) | `APTP` | `comm-008` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Premier Action Soccer](Premier-Action-Soccer) | `BAQP` | `comm-006` | **Save file + format** · **Verified checksum** |
| [Prince of Persia - The Sands of Time](Prince-of-Persia-The-Sands-of-Time) | `BPYE` | `comm-019` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Prince of Persia - The Sands of Time & Lara Croft Tomb Raider - The Prophecy](Prince-of-Persia-The-Sands-of-Time-and-Lara-Croft-Tomb-Raider-The-Prophecy) | `B2QP` | `comm-019` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Pro Yakyuu Team o Tsukurou! Advance](Pro-Yakyuu-Team-o-Tsukurou-Advance) | `ALMJ` | `comm-077` | **Save format** · **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Puyo Puyo Fever](Puyo-Puyo-Fever) | `BPFJ` | `comm-001` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Pyuu to Fuku! Jaguar - Byoo to Deru! Megane-kun](Pyuu-to-Fuku-Jaguar-Byoo-to-Deru-Megane-kun) | `BPBJ` | `comm-001` | **Save format** · BIOS assets · **💾 MultiBoot** |

### R

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Racing Gears Advance](Racing-Gears-Advance) | `BRAP` | `comm-004` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Rayman - Hoodlums' Revenge](Rayman-Hoodlums-Revenge) | `BRYP` | `comm-004` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Rayman - Raving Rabbids](Rayman-Raving-Rabbids) | `BQ3E` | `comm-005` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Rayman 3](Rayman-3) | `AYZE` | `comm-019` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Relaxuma na Mainichi](Relaxuma-na-Mainichi) | `BR9J` | `comm-001` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Revenge of Shinobi, The](Revenge-of-Shinobi-The) | `A3RE` | `comm-029` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [River City Ransom EX](River-City-Ransom-EX) | `BDTE` | `comm-002` | **Save format** · BIOS assets |
| [Robopon 2 - Cross Version](Robopon-2-Cross-Version) | `ACVE` | `comm-010` | **Save format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Robopon 2 - Ring Version](Robopon-2-Ring-Version) | `ARPE` | `comm-010` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Robot Wars - Extreme Destruction](Robot-Wars-Extreme-Destruction) | `ARSP` | `comm-003` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Robots](Robots) | `BRTP` | `comm-006` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Rock 'N Roll Racing](Rock-N-Roll-Racing) | `A4RE` | `comm-002` | **Save format** · **🎮 4P Link** |
| [Rockman & Forte](Rockman-and-Forte) | `AFCJ` | `comm-062` | **Save format** · **💾 MultiBoot** |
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
| [RPG Tsukuru Advance](RPG-Tsukuru-Advance) | `A8TJ` | `comm-001` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |

### S

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Sabrina the Teenage Witch - Potion Commotion](Sabrina-the-Teenage-Witch-Potion-Commotion) | `A3BE` | `comm-019` | **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Salt Lake 2002](Salt-Lake-2002) | `AS5E` | `comm-083` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [Santa Claus Jr. Advance](Santa-Claus-Jr-Advance) | `AXXP` | `—` | **Save format** |
| [Scooby-Doo](Scooby-Doo) | `AP8P` | `comm-004` | **Save file + format** · **💾 MultiBoot** |
| [Scooby-Doo! - Mystery Mayhem](Scooby-Doo-Mystery-Mayhem) | `BMME` | `comm-015` | **Save format** · **📺 Joybus** · **💾 MultiBoot** |
| [Screw Breaker - Goushin DoriRureRo](Screw-Breaker-Goushin-DoriRureRo) | `V49J` | `—` | **📳 Rumble Motor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [SEGA Rally Championship](SEGA-Rally-Championship) | `AYLE` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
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
| [Shimura Ken no Baka Tonosama - Bakushou Tenka Touitsu Game](Shimura-Ken-no-Baka-Tonosama-Bakushou-Tenka-Touitsu-Game) | `A64J` | `comm-034` | **Save format** · **VRAM/PRAM probe** · **🎮 4P Link** |
| [Shin Bokura no Taiyou - Gyakushuu no Sabata](Shin-Bokura-no-Taiyou-Gyakushuu-no-Sabata) | `U33J` | `—` | **⏰ Real-Time Clock (RTC)** · **☀️ Solar Sensor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Shin Megami Tensei](Shin-Megami-Tensei) | `AAUJ` | `comm-002` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Shin Megami Tensei - Devil Children - Puzzle de Call!](Shin-Megami-Tensei-Devil-Children-Puzzle-de-Call) | `A8ZJ` | `comm-064` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Shin Megami Tensei II](Shin-Megami-Tensei-II) | `A5TJ` | `comm-002` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Shining Force - Resurrection of the Dark Dragon](Shining-Force-Resurrection-of-the-Dark-Dragon) | `AF5E` | `comm-001` | **Save format** · **💾 MultiBoot** |
| [Shiren Monsters - Netsal](Shiren-Monsters-Netsal) | `ANVJ` | `—` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Shrek - Hassle at the Castle](Shrek-Hassle-at-the-Castle) | `AH4P` | `comm-037` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Shrek - Hassle at the Castle](Shrek-Hassle-at-the-Castle-AH4E) | `AH4E` | `comm-037` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Shrek - Reekin' Havoc](Shrek-Reekin-Havoc) | `AOIE` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Shrek - Smash n' Crash Racing](Shrek-Smash-n-Crash-Racing) | `B4IE` | `comm-008` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Shrek - Super Slam](Shrek-Super-Slam) | `B4UE` | `comm-006` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Shrek - Super Slam](Shrek-Super-Slam-B4UP) | `B4UP` | `comm-006` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Shrek - Swamp Kart Speedway](Shrek-Swamp-Kart-Speedway) | `AS4E` | `comm-004` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Shrek the Third](Shrek-the-Third) | `B3HP` | `comm-005` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** |
| [Silent Scope](Silent-Scope) | `AIPE` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Silk to Cotton](Silk-to-Cotton) | `A7IJ` | `comm-001` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [SimCity 2000](SimCity-2000) | `A5CE` | `comm-017` | **Save format** · **VRAM/PRAM probe** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Simple 2960 Tomodachi Series Vol. 4 - The Trump - Minna de Asoberu 12 Shurui no Trump Game](Simple-2960-Tomodachi-Series-Vol-4-The-Trump-Minna-de-Asoberu-12-Shurui-no-Trump-Game) | `BS4J` | `comm-027` | **Save format** · **🎮 4P Link** |
| [Sims 2, The - Pets](Sims-2-The-Pets) | `B4OX` | `comm-015` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Sims, The - Bustin' Out](Sims-The-Bustin-Out) | `ASIE` | `comm-006` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Sister Princess - RePure](Sister-Princess-RePure) | `A4PJ` | `comm-009` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Sitafei De Chuanshuo](Sitafei-De-Chuanshuo) | `ASTC` | `comm-011` | **Save format** · **💾 MultiBoot** |
| [Snap Kid's](Snap-Kids) | `AEAJ` | `—` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Soccer Mania](Soccer-Mania) | `ALSE` | `comm-004` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Sonic Advance](Sonic-Advance) | `ASOJ` | `comm-016` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Sonic Advance](Sonic-Advance-ASOP) | `ASOP` | `comm-016` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Sonic Advance 2](Sonic-Advance-2) | `A2NE` | `comm-016` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Sonic Advance 2](Sonic-Advance-2-AS2E) | `AS2E` | `—` | **Save format** · **Verified checksum** |
| [Sonic Advance 3](Sonic-Advance-3) | `B3SE` | `comm-016` | **Save format** · **Verified checksum** |
| [Sonic Battle](Sonic-Battle) | `BSBE` | `comm-001` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Sonic Pinball Party](Sonic-Pinball-Party) | `A3VE` | `comm-016` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Sonic Pinball Party](Sonic-Pinball-Party-A3VP) | `A3VP` | `comm-016` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Sonic Pinball Party](Sonic-Pinball-Party-A86J) | `A86J` | `comm-016` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Space Channel 5 - Ulala's Cosmic Attack](Space-Channel-5-Ulalas-Cosmic-Attack) | `A5UE` | `comm-061` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Space Hexcite - Maetel Legend EX](Space-Hexcite-Maetel-Legend-EX) | `AJSJ` | `comm-004` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Space Invaders](Space-Invaders) | `AIDE` | `comm-008` | **Save format** · **DirectSound (2 samples)** · **💾 MultiBoot** · **🎮 4P Link** |
| [Spider-Man - Battle for New York](Spider-Man-Battle-for-New-York) | `BC9E` | `unclustered` | **DirectSound (6 samples)** · **📺 Joybus** · **💾 MultiBoot** |
| [Spider-Man 2](Spider-Man-2) | `BSPE` | `comm-004` | **DirectSound (12 samples)** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Spider-Man 2](Spider-Man-2-BSPI) | `BSPI` | `comm-004` | **DirectSound (12 samples)** · **📺 Joybus** · **💾 MultiBoot** |
| [SpongeBob SquarePants and Friends - Battle for Volcano Island](SpongeBob-SquarePants-and-Friends-Battle-for-Volcano-Island) | `BNVP` | `comm-003` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Spy Hunter](Spy-Hunter) | `AHNE` | `—` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Spy Kids Challenger](Spy-Kids-Challenger) | `A2KE` | `—` | **Save format** |
| [Spyro - Attack of the Rhynocs](Spyro-Attack-of-the-Rhynocs) | `AOWE` | `comm-003` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Spyro - Season of Ice](Spyro-Season-of-Ice) | `ASYE` | `comm-003` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Spyro 2 - Season of Flame](Spyro-2-Season-of-Flame) | `A2SE` | `comm-003` | **Save format** · **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [Spyro Advance](Spyro-Advance) | `A4SJ` | `comm-003` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Spyro Orange - The Cortex Conspiracy](Spyro-Orange-The-Cortex-Conspiracy) | `BSTE` | `comm-005` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Spyro Superpack - Spyro - Season of Ice + Spyro 2 - Season of Flame](Spyro-Superpack-Spyro-Season-of-Ice-Spyro-2-Season-of-Flame) | `B8SE` | `comm-003` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [SSX Tricky](SSX-Tricky) | `AXYE` | `comm-001` | **Save format** · **💾 MultiBoot** |
| [Star Wars - Episode III - Revenge of the Sith](Star-Wars-Episode-III-Revenge-of-the-Sith) | `BE3E` | `comm-019` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Star Wars Trilogy - Apprentice of the Force](Star-Wars-Trilogy-Apprentice-of-the-Force) | `BCKE` | `comm-019` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Strawberry Shortcake - Ice Cream Island - Riding Camp](Strawberry-Shortcake-Ice-Cream-Island-Riding-Camp) | `B35P` | `—` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Strawberry Shortcake - Sweet Dreams](Strawberry-Shortcake-Sweet-Dreams) | `B4TE` | `comm-031` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [Street Fighter Alpha 3](Street-Fighter-Alpha-3) | `AZUP` | `—` | **Save format** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Street Racing Syndicate](Street-Racing-Syndicate) | `BCZE` | `comm-002` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Sum of All Fears, The](Sum-of-All-Fears-The) | `AA6E` | `comm-007` | **Save format** · **Verified checksum** · **💾 MultiBoot** |
| [Super Bubble Pop](Super-Bubble-Pop) | `AVZP` | `comm-003` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Super Mario Advance](Super-Mario-Advance) | `AMAE` | `comm-009` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Super Mario Advance 2 - Super Mario World](Super-Mario-Advance-2-Super-Mario-World) | `AA2E` | `comm-001` | **Save format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Super Mario Advance 3 - Yoshi's Island](Super-Mario-Advance-3-Yoshis-Island) | `A3AP` | `comm-001` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Super Mario Advance 3 - Yoshi's Island](Super-Mario-Advance-3-Yoshis-Island-A3AE) | `A3AE` | `comm-001` | **Save format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Super Mario Advance 4 - Super Mario Bros. 3](Super-Mario-Advance-4-Super-Mario-Bros-3) | `AX4E` | `comm-001` | **Save format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Super Mario Advance 4 - Super Mario Bros. 3](Super-Mario-Advance-4-Super-Mario-Bros-3-AX4P) | `AX4P` | `comm-001` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Super Monkey Ball Jr.](Super-Monkey-Ball-Jr) | `ALUP` | `comm-009` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Super Puzzle Fighter II](Super-Puzzle-Fighter-II) | `AZ8E` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Super Robot Taisen - Original Generation](Super-Robot-Taisen-Original-Generation) | `AOGE` | `comm-001` | **Save format** · **Verified checksum** |
| [Super Robot Taisen - Original Generation 2](Super-Robot-Taisen-Original-Generation-2) | `A2TE` | `comm-041` | **Save format** · **Verified checksum** |
| [Surf's Up](Surfs-Up) | `BXUX` | `comm-019` | **Save format** · **💾 MultiBoot** |
| [Sword of Mana](Sword-of-Mana) | `AVSE` | `comm-009` | **Save file + format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |

### T

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Tactics Ogre - The Knight of Lodis](Tactics-Ogre-The-Knight-of-Lodis) | `ATOE` | `comm-002` | **Save file + format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Tak 2 - The Staff of Dreams](Tak-2-The-Staff-of-Dreams) | `BT9X` | `comm-004` | **Save file + format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** |
| [Tak and the Power of Juju](Tak-and-the-Power-of-Juju) | `BJUE` | `comm-004` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Tales of Phantasia](Tales-of-Phantasia) | `BTEE` | `—` | **Save format** · **Verified checksum** |
| [Tales of the World - Summoner's Lineage](Tales-of-the-World-Summoners-Lineage) | `A9PJ` | `comm-009` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Tantei Gakuen Q - Kyuukyoku Trick ni Idome!](Tantei-Gakuen-Q-Kyuukyoku-Trick-ni-Idome) | `BTIJ` | `comm-001` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Tekken Advance](Tekken-Advance) | `ATKE` | `comm-011` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Tennis Masters Series 2003](Tennis-Masters-Series-2003) | `AT8P` | `comm-002` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Tennis no Ouji-sama 2003 - Cool Blue](Tennis-no-Ouji-sama-2003-Cool-Blue) | `A9LJ` | `comm-014` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Tennis no Ouji-sama 2003 - Passion Red](Tennis-no-Ouji-sama-2003-Passion-Red) | `A8RJ` | `comm-014` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Tennis no Ouji-sama 2004 - Glorious Gold](Tennis-no-Ouji-sama-2004-Glorious-Gold) | `B4GJ` | `comm-014` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Tennis no Ouji-sama 2004 - Stylish Silver](Tennis-no-Ouji-sama-2004-Stylish-Silver) | `B4SJ` | `comm-014` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [TG Rally](TG-Rally) | `BTGP` | `comm-023` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [The Legend of Zelda - The Minish Cap](The-Legend-of-Zelda-The-Minish-Cap) | `AZCE` | `comm-021` | **Save format** · **Verified checksum** |
| [Tiger Woods PGA Tour 2004](Tiger-Woods-PGA-Tour-2004) | `BTWE` | `comm-029` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Tim Burton's The Nightmare Before Christmas - The Pumpkin King](Tim-Burtons-The-Nightmare-Before-Christmas-The-Pumpkin-King) | `BNCE` | `—` | **Save format** · **Verified checksum** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [TMNT - Teenage Mutant Ninja Turtles](TMNT-Teenage-Mutant-Ninja-Turtles) | `BEXP` | `comm-019` | **Save file + format** · **💾 MultiBoot** |
| [TOCA World Touring Cars](TOCA-World-Touring-Cars) | `ATQP` | `comm-070` | **Save format** · BIOS assets · **🎮 4P Link** |
| [Tom Clancy's Rainbow Six - Rogue Spear](Tom-Clancys-Rainbow-Six-Rogue-Spear) | `AR6E` | `comm-007` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Tom Clancy's Splinter Cell](Tom-Clancys-Splinter-Cell) | `AO4E` | `comm-019` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Tom Clancy's Splinter Cell - Pandora Tomorrow](Tom-Clancys-Splinter-Cell-Pandora-Tomorrow) | `BSLP` | `comm-019` | **Save format** · **💾 MultiBoot** |
| [Tony Hawk's American Sk8land](Tony-Hawks-American-Sk8land) | `BH9P` | `comm-005` | **Save format** · **📺 Joybus** · **💾 MultiBoot** |
| [Tony Hawk's Downhill Jam](Tony-Hawks-Downhill-Jam) | `BXSE` | `comm-005` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Tony Hawk's Pro Skater 2](Tony-Hawks-Pro-Skater-2) | `ATHE` | `—` | **Save format** · **Verified checksum** |
| [Tony Hawk's Pro Skater 2](Tony-Hawks-Pro-Skater-2-ATHE) | `ATHE` | `—` | **Save format** · **Verified checksum** · **💾 MultiBoot** |
| [Tony Hawk's Pro Skater 3](Tony-Hawks-Pro-Skater-3) | `AT3F` | `comm-008` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Tony Hawk's Underground](Tony-Hawks-Underground) | `BTOE` | `comm-005` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** |
| [Top Gear GT Championship](Top-Gear-GT-Championship) | `ATCE` | `comm-009` | **Save format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** |
| [Top Gun - Combat Zones](Top-Gun-Combat-Zones) | `A2YE` | `comm-042` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [Top Gun - Firestorm Advance](Top-Gun-Firestorm-Advance) | `ATGE` | `comm-026` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Top Spin 2](Top-Spin-2) | `B27P` | `comm-007` | **Save format** · **📺 Joybus** · **💾 MultiBoot** |
| [Totally Spies!](Totally-Spies) | `BTUE` | `comm-003` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Tottoko Hamutarou - Hamu-Hamu Sports](Tottoko-Hamutarou-Hamu-Hamu-Sports) | `B85A` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Trollz - Hair Affair!](Trollz-Hair-Affair) | `BT6P` | `comm-004` | **Save format** · **💾 MultiBoot** |
| [Tron 2.0 - Killer App](Tron-2-0-Killer-App) | `BTNP` | `comm-003` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Turbo Turtle Adventure](Turbo-Turtle-Adventure) | `AK3E` | `comm-001` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |

### U

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Ultimate Beach Soccer](Ultimate-Beach-Soccer) | `AVEE` | `comm-007` | **Save format** · **📺 Joybus** · **💾 MultiBoot** |
| [Ultimate Card Games](Ultimate-Card-Games) | `BUCE` | `comm-005` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [Ultimate Muscle - The Kinnikuman Legacy - The Path of the Superhero](Ultimate-Muscle-The-Kinnikuman-Legacy-The-Path-of-the-Superhero) | `AK2E` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Urbz, The - Sims in the City](Urbz-The-Sims-in-the-City) | `BOCE` | `comm-006` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |

### V

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Vattroller X](Vattroller-X) | `BRXJ` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Vattroller X - Taikenban](Vattroller-X-Taikenban) | `BRXJ` | `comm-001` | **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Virtual Kasparov](Virtual-Kasparov) | `AVKP` | `comm-042` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |

### W

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Wagamama Fairy Mirumo de Pon! - Dokidoki Memorial Panic](Wagamama-Fairy-Mirumo-de-Pon-Dokidoki-Memorial-Panic) | `BMIJ` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Wagamama Fairy Mirumo de Pon! - Nazo no Kagi to Shinjitsu no Tobira](Wagamama-Fairy-Mirumo-de-Pon-Nazo-no-Kagi-to-Shinjitsu-no-Tobira) | `BWPJ` | `comm-001` | **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Wakeboarding Unleashed Featuring Shaun Murray](Wakeboarding-Unleashed-Featuring-Shaun-Murray) | `AWDE` | `comm-009` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Wanko de Kururin! Wancle](Wanko-de-Kururin-Wancle) | `BWKJ` | `comm-018` | **Save format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Wario Land 4](Wario-Land-4) | `AWAE` | `comm-047` | **Save format** · **Verified checksum** · **💾 MultiBoot** |
| [WarioWare - Twisted!](WarioWare-Twisted) | `RZWE` | `—` | **Save format** · **Verified checksum** · **📳 Rumble Motor** · **🎯 Tilt / Gyro Sensor** · **📺 Joybus** · **💾 MultiBoot** |
| [WarioWare, Inc. - Minigame Mania](WarioWare-Inc-Minigame-Mania) | `AZWP` | `—` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** |
| [Wer Wird Millionaer](Wer-Wird-Millionaer) | `A55D` | `comm-051` | **VRAM/PRAM probe** · **📺 Joybus** · **💾 MultiBoot** |
| [Whistle! - Dai-37-kai Tokyo-to Chuugakkou Sougou Taiiku Soccer Taikai](Whistle-Dai-37-kai-Tokyo-to-Chuugakkou-Sougou-Taiiku-Soccer-Taikai) | `A73J` | `comm-001` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Winter Sports](Winter-Sports) | `BWYP` | `—` | **Save format** · **📺 Joybus** |
| [WinX Club - Quest for the Codex](WinX-Club-Quest-for-the-Codex) | `BWVE` | `comm-004` | **Save format** · BIOS assets · **💾 MultiBoot** |
| [Wizardry Summoner](Wizardry-Summoner) | `AWZJ` | `comm-002` | **Save format** · **🎮 4P Link** |
| [World Advance Soccer - Shouri e no Michi](World-Advance-Soccer-Shouri-e-no-Michi) | `AASJ` | `—` | **Save format** · **💾 MultiBoot** · **🎮 4P Link** |
| [World Poker Tour](World-Poker-Tour) | `B26E` | `comm-086` | **VRAM/PRAM probe** · **💾 MultiBoot** |
| [WTA Tour Tennis Pocket](WTA-Tour-Tennis-Pocket) | `ACIJ` | `comm-069` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |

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
| [Yu-Gi-Oh! - Destiny Board Traveler](Yu-Gi-Oh-Destiny-Board-Traveler) | `BYDP` | `comm-001` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Yu-Gi-Oh! - Reshef of Destruction](Yu-Gi-Oh-Reshef-of-Destruction) | `AY8E` | `comm-002` | **Save file + format** · **Verified checksum** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Yu-Gi-Oh! Double Pack](Yu-Gi-Oh-Double-Pack) | `BY2E` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Yu-Gi-Oh! Duel Monsters 6 Expert 2](Yu-Gi-Oh-Duel-Monsters-6-Expert-2) | `AY6J` | `comm-014` | **Save format** · **🎮 4P Link** |
| [Yu-Gi-Oh! Duel Monsters 7 - Kettou Toshi Densetsu](Yu-Gi-Oh-Duel-Monsters-7-Kettou-Toshi-Densetsu) | `AY7J` | `comm-002` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Yu-Gi-Oh! Duel Monsters GX - Mezase Duel King!](Yu-Gi-Oh-Duel-Monsters-GX-Mezase-Duel-King) | `BYGJ` | `comm-014` | **Save file + format** · **Verified checksum** · **💾 MultiBoot** · **🎮 4P Link** |
| [Yuujou no Victory Goal 4v4 Arashi - Get the Goal!!](Yuujou-no-Victory-Goal-4v4-Arashi-Get-the-Goal) | `A4VJ` | `comm-001` | **Save format** · BIOS assets · **🎮 4P Link** |

### Z

| Game | Code | Community | What's here |
| --- | --- | --- | --- |
| [Zapper - One Wicked Cricket!](Zapper-One-Wicked-Cricket) | `AZPE` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Zatchbell! - Electric Arena](Zatchbell-Electric-Arena) | `A4GE` | `comm-002` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Zen-Nihon GT Senshuken](Zen-Nihon-GT-Senshuken) | `AGTJ` | `comm-009` | **Save format** · BIOS assets · **💾 MultiBoot** · **🎮 4P Link** |
| [Zen-Nihon Shounen Soccer Taikai 2 - Mezase Nihon-ichi!](Zen-Nihon-Shounen-Soccer-Taikai-2-Mezase-Nihon-ichi) | `A2ZJ` | `comm-059` | **VRAM/PRAM probe** · **💾 MultiBoot** · **🎮 4P Link** |
| [Zero One](Zero-One) | `AF3J` | `comm-055` | **VRAM/PRAM probe** · BIOS assets · **💾 MultiBoot** |
| [Zoids - Legacy](Zoids-Legacy) | `AZ2E` | `comm-056` | **Save file + format** · BIOS assets · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** |
| [Zoku Bokura no Taiyou - Taiyou Shounen Django](Zoku-Bokura-no-Taiyou-Taiyou-Shounen-Django) | `U32J` | `—` | **⏰ Real-Time Clock (RTC)** · **☀️ Solar Sensor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Zoku Bokura no Taiyou - Taiyou Shounen Django](Zoku-Bokura-no-Taiyou-Taiyou-Shounen-Django-U32J) | `U32J` | `—` | **⏰ Real-Time Clock (RTC)** · **☀️ Solar Sensor** · **📺 Joybus** · **💾 MultiBoot** · **🎮 4P Link** · **📡 Wireless** |
| [Zooo - Action Puzzle Game](Zooo-Action-Puzzle-Game) | `BMZP` | `comm-057` | **Save format** · BIOS assets · **💾 MultiBoot** |

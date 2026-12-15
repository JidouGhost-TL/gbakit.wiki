# GBA Save Data (1,451 Built-In Definitions · 531 Deep Save Maps)

`gbakit` includes **1,451 built-in GBA save definitions** (`100.0%` of active battery-backed canonical retail GBA ROMs across EEPROM 512 B / 8 KiB, SRAM 32 KiB, and Flash 64 KiB / 128 KiB). You can decode, edit, and repair `.sav` / `.srm` files with zero setup in the **[Offline Browser Workbench Save Editor ↗](https://jidoughost-tl.github.io/gbakit/workbench/)** (see **[Browser Workbench Guide](Workbench-Guide)**), or script save edits and checksum repairs from the command line using **[How to Edit & Repair Saves](How-To-Edit-Saves)**.

> **Looking for ready-to-play late-game saves or zero-patch unlocks?** Browse downloadable `.sav` files across all 5 media types (including the 1986 NES *Metroid* unlock in `BMXE`) in **[Late-Game Saves & Unlocks](Late-Game-Saves)**.

### Plain-English Table Legend

- **Code:** 4-character GBA cartridge Game Code from the ROM header. The **4th character** indicates region (`E` = USA, `P` = Europe, `J` = Japan, `D`/`F`/`I`/`S`/`X` = regional European builds).
- **Conf (`HIGH` / `MEDIUM` / `LOW`):** Reverse-engineering confidence level based on how many live save dumps and Ghidra read/write routines confirmed the layout.
- **Callers:** Number of distinct ARM/Thumb game functions observed reading or writing the save buffer.
- **Verified Checksum(s) — `(OK)` vs. `(unver)` vs. `—`:**
  - `(OK)`: Checksum algorithm and byte range are live-verified against real `.sav` dumps; `gbakit save fix` and the Workbench **Fix Checksums** button automatically recompute it.
  - `(unver)`: Candidate checksum location detected statically but not yet confirmed against a live save dump. **Can you still edit an `(unver)` save?** Yes — you can decode and inspect fields safely, and test edits on a **backup copy**, though `save fix` will not repair unverified checksums.
  - `—`: No checksum detected in the save layout (or checksums are not used by this title).
- **Save Map:** Links to the full byte-offset breakdown and field table for that title.

<details>
<summary>Verification Methodology (<code>gba-saves</code> Schema v2 Registry)</summary>

Clean-room battery save (`.sav`) reverse-engineering index derived from real `.sav` binaries, paired emulator save states (`.ss`), and trace-guided Ghidra decompilation (`17,879` mapped fields, `98.41%` of definitions with 4+ fields, `1,016` definitions with machine-verifiable checksums across 54+ algorithms, `1,121` with magic signatures, `34 / 34` live-verified Classic NES / Famicom Mini `EEPROM_V124` definitions). Includes reversible `SaveTransform` (`XorKeyMask` & `DynamicRotate`) for encrypted SRAM, `editable: false` guards on magic/checksum bytes, blank `0x00`/`0xFF` anti-fabrication guards, and transactional `fix_checksums_safe` repair. Unified live `libmgba` parity & counterfactual fuzzing verified `593 / 696` live non-blank `.sav` files (`0` verify errors) and `244` `PROVEN_COUNTERFACTUAL` (`corrupt → reject` + `fix → accept`). Every embedded definition exports to declarative `formatkit.schema/1` JSON via `gbakit save export-schema <game_code> -o <out.schema.json>` (`1,451 / 1,451` CI parity including `CopyGroup` mirror sync). Updated 2026-12-15.

</details>

| Game | Code | Community | Conf | Fields | Callers | Verified Checksum(s) | Save Map |
| --- | --- | --- | --- | ---: | ---: | --- | --- |
| [007 - Everything or Nothing](007-Everything-or-Nothing) | `BJBJ` | `comm-006` | `HIGH` | 4 | 2 | — | [Save map](007-Everything-or-Nothing-Save-map) |
| [007 - NightFire](007-NightFire) | `A7OE` | `—` | `HIGH` | 4 | 2 | `sum16_le@0x7e` (OK) | [Save map](007-NightFire-Save-map) |
| [2 Games in 1 - Scooby-Doo! - Mystery Mayhem + Scooby-Doo and the Cyber Chase](2-Games-in-1-Scooby-Doo-Mystery-Mayhem-Scooby-Doo-and-the-Cyber-Chase) | `BCVE` | `comm-015` | `HIGH` | 4 | 2 | — | [Save map](2-Games-in-1-Scooby-Doo-Mystery-Mayhem-Scooby-Doo-and-the-Cyber-Chase-Save-map) |
| [2 Games in 1 - Sonic Battle + Sonic Pinball Party](2-Games-in-1-Sonic-Battle-Sonic-Pinball-Party) | `BW6P` | `comm-016` | `HIGH` | 4 | 1 | `unknown@0x8000` (OK) | [Save map](2-Games-in-1-Sonic-Battle-Sonic-Pinball-Party-Save-map) |
| [Ace Lightning](Ace-Lightning) | `ALXP` | `comm-004` | `HIGH` | 3 | 2 | — | [Save map](Ace-Lightning-Save-map) |
| [Activision Anthology](Activision-Anthology) | `BAVE` | `comm-003` | `HIGH` | 2 | 1 | `unknown@0x0` (OK) | [Save map](Activision-Anthology-Save-map) |
| [Advance GTA](Advance-GTA) | `AG7J` | `comm-002` | `HIGH` | 4 | 2 | — | [Save map](Advance-GTA-Save-map) |
| [Advance Guardian Heroes](Advance-Guardian-Heroes) | `BGCE` | `comm-001` | `HIGH` | 3 | 1 | `unknown@0x0` (OK) | [Save map](Advance-Guardian-Heroes-Save-map) |
| [Advance Wars](Advance-Wars-AWRP) | `AWRP` | `comm-009` | `MEDIUM` | 13 | 2 | `sum8@0xf006` (unver), `xor8@0xf007` (OK) | [Save map](Advance-Wars-AWRP-Save-map) |
| [Advance Wars 2 - Black Hole Rising](Advance-Wars-2-Black-Hole-Rising) | `AW2E` | `comm-009` | `MEDIUM` | 19 | 2 | `unknown@0xf004` (unver), `unknown@0xf006` (unver) | [Save map](Advance-Wars-2-Black-Hole-Rising-Save-map) |
| [Adventures of Jimmy Neutron Boy Genius, The - Attack of the Twonkies](Adventures-of-Jimmy-Neutron-Boy-Genius-The-Attack-of-the-Twonkies) | `BJYE` | `comm-023` | `MEDIUM` | 10 | 3 | `custom@0x24` (unver) | [Save map](Adventures-of-Jimmy-Neutron-Boy-Genius-The-Attack-of-the-Twonkies-Save-map) |
| [Aero the Acro-Bat](Aero-the-Acro-Bat) | `AAOE` | `comm-002` | `HIGH` | 2 | 1 | `unknown@0x0` (OK) | [Save map](Aero-the-Acro-Bat-Save-map) |
| [AGB Aging Cartridge](AGB-Aging-Cartridge) | `TCHK` | `comm-001` | `MEDIUM` | 5 | 3 | — | [Save map](AGB-Aging-Cartridge-Save-map) |
| [Aladdin](Aladdin) | `BADE` | `comm-076` | `HIGH` | 5 | 1 | `sum16_le@0x1e` (unver) | [Save map](Aladdin-Save-map) |
| [Aladdin](Aladdin-BADE) | `BADE` | `comm-076` | `HIGH` | 5 | 1 | `sum16_le@0x1e` (unver) | [Save map](Aladdin-BADE-Save-map) |
| [Aladdin](Aladdin-BADP) | `BADP` | `comm-076` | `MEDIUM` | 15 | 7 | `sum8@0x20` (OK) | [Save map](Aladdin-BADP-Save-map) |
| [Aladdin](Aladdin-AJ6J) | `AJ6J` | `comm-076` | `HIGH` | 2 | 1 | `unknown@0x0` (OK) | [Save map](Aladdin-AJ6J-Save-map) |
| [All-Star Baseball 2004](All-Star-Baseball-2004) | `AA3E` | `comm-009` | `MEDIUM` | 27 | 3 | `sum16_le@0xa` (OK), `sum16_le@0x1a` (OK) | [Save map](All-Star-Baseball-2004-Save-map) |
| [All-Star Baseball 2004](All-Star-Baseball-2004-ASNB) | `ASNB` | `comm-009` | `MEDIUM` | 71 | 3 | `sum8@0xa` (OK), `sum8@0x1a` (OK) | [Save map](All-Star-Baseball-2004-ASNB-Save-map) |
| [All-Star Baseball 2004 Featuring Derek Jeter](All-Star-Baseball-2004-Featuring-Derek-Jeter) | `AA7E` | `comm-009` | `HIGH` | 4 | 2 | — | [Save map](All-Star-Baseball-2004-Featuring-Derek-Jeter-Save-map) |
| [Angel Collection - Mezase! Gakuen no Fashion Leader](Angel-Collection-Mezase-Gakuen-no-Fashion-Leader) | `AFNJ` | `comm-018` | `HIGH` | 4 | 2 | — | [Save map](Angel-Collection-Mezase-Gakuen-no-Fashion-Leader-Save-map) |
| [Angelique](Angelique) | `AAGJ` | `comm-013` | `HIGH` | 4 | 2 | — | [Save map](Angelique-Save-map) |
| [Animal Mania - Dokidoki Aishou Check](Animal-Mania-Dokidoki-Aishou-Check) | `AANJ` | `—` | `HIGH` | 4 | 2 | — | [Save map](Animal-Mania-Dokidoki-Aishou-Check-Save-map) |
| [Ant Bully, The](Ant-Bully-The) | `BUYE` | `comm-015` | `HIGH` | 4 | 2 | — | [Save map](Ant-Bully-The-Save-map) |
| [Ao-Zora to Nakama-tachi - Yume no Bouken](Ao-Zora-to-Nakama-tachi-Yume-no-Bouken) | `AAZJ` | `comm-018` | `HIGH` | 4 | 2 | — | [Save map](Ao-Zora-to-Nakama-tachi-Yume-no-Bouken-Save-map) |
| [Arthur and the Invisibles](Arthur-and-the-Invisibles) | `B2NE` | `comm-003` | `MEDIUM` | 16 | 4 | `sum8@0x7` (OK), `sum8@0xf` (OK) | [Save map](Arthur-and-the-Invisibles-Save-map) |
| [Babar to the Rescue](Babar-to-the-Rescue) | `BBVE` | `comm-006` | `HIGH` | 4 | 2 | — | [Save map](Babar-to-the-Rescue-Save-map) |
| [Backyard Basketball](Backyard-Basketball) | `AYBE` | `comm-003` | `HIGH` | 3 | 2 | — | [Save map](Backyard-Basketball-Save-map) |
| [Backyard Sports - Basketball 2007](Backyard-Sports-Basketball-2007) | `BB7E` | `comm-003` | `HIGH` | 3 | 2 | — | [Save map](Backyard-Sports-Basketball-2007-Save-map) |
| [Banjo-Pilot](Banjo-Pilot) | `BAJE` | `comm-002` | `HIGH` | 4 | 2 | — | [Save map](Banjo-Pilot-Save-map) |
| [Barbie as The Island Princess](Barbie-as-The-Island-Princess) | `BBNE` | `comm-088` | `HIGH` | 3 | 2 | — | [Save map](Barbie-as-The-Island-Princess-Save-map) |
| [Barbie Diaries, The - High School Mystery](Barbie-Diaries-The-High-School-Mystery) | `BBIE` | `comm-031` | `HIGH` | 3 | 2 | — | [Save map](Barbie-Diaries-The-High-School-Mystery-Save-map) |
| [Barnyard](Barnyard) | `BBYX` | `comm-003` | `MEDIUM` | 12 | 5 | `custom@0x198c` (OK), `custom@0xc` (unver) | [Save map](Barnyard-Save-map) |
| [BB Ball](BB-Ball) | `A8LJ` | `comm-001` | `HIGH` | 3 | 2 | — | [Save map](BB-Ball-Save-map) |
| [Best Friends - Hunde & Katzen](Best-Friends-Hunde-and-Katzen) | `BHBP` | `comm-006` | `HIGH` | 3 | 2 | — | [Save map](Best-Friends-Hunde-and-Katzen-Save-map) |
| [Beyblade G-Revolution](Beyblade-G-Revolution) | `BB2E` | `comm-017` | `HIGH` | 3 | 2 | — | [Save map](Beyblade-G-Revolution-Save-map) |
| [Bibi und Tina - Ferien auf dem Martinshof](Bibi-und-Tina-Ferien-auf-dem-Martinshof) | `BUXD` | `comm-007` | `HIGH` | 3 | 2 | — | [Save map](Bibi-und-Tina-Ferien-auf-dem-Martinshof-Save-map) |
| [Biene Maja, Die - Klatschmohnwiese in Gefahr](Biene-Maja-Die-Klatschmohnwiese-in-Gefahr) | `BKFX` | `comm-006` | `HIGH` | 3 | 2 | — | [Save map](Biene-Maja-Die-Klatschmohnwiese-in-Gefahr-Save-map) |
| [Big Mutha Truckers](Big-Mutha-Truckers) | `B63P` | `comm-002` | `HIGH` | 3 | 2 | — | [Save map](Big-Mutha-Truckers-Save-map) |
| [Bionicle - Matoran Adventures](Bionicle-Matoran-Adventures) | `A5AE` | `—` | `MEDIUM` | 22 | 2 | `sum16_le@0x116` (OK) | [Save map](Bionicle-Matoran-Adventures-Save-map) |
| [Bionicle Heroes](Bionicle-Heroes) | `BIHP` | `comm-006` | `MEDIUM` | 20 | 5 | `sum16_le@0x10` (OK), `sum16_le@0x9e` (unver) | [Save map](Bionicle-Heroes-Save-map) |
| [Black Belt Challenge](Black-Belt-Challenge) | `AB6P` | `—` | `HIGH` | 3 | 2 | — | [Save map](Black-Belt-Challenge-Save-map) |
| [Blackthorne](Blackthorne) | `AQXE` | `comm-002` | `HIGH` | 3 | 2 | — | [Save map](Blackthorne-Save-map) |
| [Blender Bros.](Blender-Bros) | `ABRE` | `comm-010` | `MEDIUM` | 12 | 3 | `custom@0x8` (OK) | [Save map](Blender-Bros-Save-map) |
| [Bomberman Max 2 - Blue Advance](Bomberman-Max-2-Blue-Advance-AMHP) | `AMHP` | `comm-079` | `MEDIUM` | 6 | 2 | `unknown@None` (unver) | [Save map](Bomberman-Max-2-Blue-Advance-AMHP-Save-map) |
| [Bomberman Max 2 - Red Advance](Bomberman-Max-2-Red-Advance) | `AMYP` | `comm-079` | `MEDIUM` | 10 | 4 | `sum8@0xf` (OK) | [Save map](Bomberman-Max-2-Red-Advance-Save-map) |
| [Boukyaku no Senritsu](Boukyaku-no-Senritsu) | `BBSJ` | `—` | `HIGH` | 4 | 2 | — | [Save map](Boukyaku-no-Senritsu-Save-map) |
| [Boulder Dash EX](Boulder-Dash-EX-ABDP) | `ABDP` | `—` | `MEDIUM` | 11 | 2 | `sum32_le@0x14` (OK) | [Save map](Boulder-Dash-EX-ABDP-Save-map) |
| [Bratz](Bratz) | `A2RE` | `comm-020` | `MEDIUM` | 18 | 3 | `sum8@0x1c` (unver), `sum8@0x194` (unver) | [Save map](Bratz-Save-map) |
| [Bratz - Rock Angelz](Bratz-Rock-Angelz) | `BRRE` | `comm-001` | `LOW` | 7 | 2 | `sum8@0x121` (OK) | [Save map](Bratz-Rock-Angelz-Save-map) |
| [Breath of Fire](Breath-of-Fire) | `ABFE` | `comm-067` | `HIGH` | 4 | 1 | `sum16_le@0x0` (unver) | [Save map](Breath-of-Fire-Save-map) |
| [Brother Bear](Brother-Bear) | `BBRE` | `comm-005` | `LOW` | 14 | 5 | `unknown@0x4` (OK), `unknown@0x4` (unver) | [Save map](Brother-Bear-Save-map) |
| [Cabbage Patch Kids - The Patch Puppy Rescue](Cabbage-Patch-Kids-The-Patch-Puppy-Rescue) | `BCGP` | `comm-015` | `HIGH` | 4 | 2 | — | [Save map](Cabbage-Patch-Kids-The-Patch-Puppy-Rescue-Save-map) |
| [Cardcaptor Sakura - Sakura Card Hen - Sakura to Card to Otomodachi](Cardcaptor-Sakura-Sakura-Card-Hen-Sakura-to-Card-to-Otomodachi) | `BKSJ` | `comm-002` | `HIGH` | 3 | 2 | — | [Save map](Cardcaptor-Sakura-Sakura-Card-Hen-Sakura-to-Card-to-Otomodachi-Save-map) |
| [Carrera Power Slide](Carrera-Power-Slide) | `AEDP` | `comm-004` | `HIGH` | 15 | 4 | `custom@0x1` (OK), `crc32@0x3` (OK) | [Save map](Carrera-Power-Slide-Save-map) |
| [Cars](Cars) | `BCAE` | `comm-004` | `MEDIUM` | 5 | 2 | `sum16_le@0xd6` (OK) | [Save map](Cars-Save-map) |
| [Castlevania - Aria of Sorrow](Castlevania-Aria-of-Sorrow-A2CP) | `A2CP` | `comm-048` | `LOW` | 5 | 4 | — | [Save map](Castlevania-Aria-of-Sorrow-A2CP-Save-map) |
| [Castlevania - Byakuya no Concerto](Castlevania-Byakuya-no-Concerto) | `ACHJ` | `comm-048` | `MEDIUM` | 6 | 3 | — | [Save map](Castlevania-Byakuya-no-Concerto-Save-map) |
| [Castlevania - Circle of the Moon](Castlevania-Circle-of-the-Moon) | `AAME` | `comm-009` | `MEDIUM` | 5 | 3 | `sum8@0x9` (OK) | [Save map](Castlevania-Circle-of-the-Moon-Save-map) |
| [Castlevania - Harmony of Dissonance](Castlevania-Harmony-of-Dissonance-BCHE) | `BCHE` | `comm-015` | `HIGH` | 6 | 1 | `sum32_le@0xc` (unver) | [Save map](Castlevania-Harmony-of-Dissonance-BCHE-Save-map) |
| [Castlevania Double Pack](Castlevania-Double-Pack) | `BXKE` | `comm-048` | `HIGH` | 4 | 2 | — | [Save map](Castlevania-Double-Pack-Save-map) |
| [Catz](Catz) | `AN3E` | `comm-002` | `HIGH` | 3 | 2 | — | [Save map](Catz-Save-map) |
| [Charlie and the Chocolate Factory](Charlie-and-the-Chocolate-Factory) | `BCFE` | `comm-029` | `MEDIUM` | 10 | 2 | `sum8@0x120` (OK) | [Save map](Charlie-and-the-Chocolate-Factory-Save-map) |
| [Chocobo Land - A Game of Dice](Chocobo-Land-A-Game-of-Dice) | `A5BJ` | `—` | `HIGH` | 4 | 2 | — | [Save map](Chocobo-Land-A-Game-of-Dice-Save-map) |
| [Choro Q Advance 2](Choro-Q-Advance-2) | `AQ2J` | `comm-011` | `HIGH` | 4 | 2 | — | [Save map](Choro-Q-Advance-2-Save-map) |
| [Cinderella - Magical Dreams](Cinderella-Magical-Dreams) | `BCDP` | `comm-020` | `MEDIUM` | 18 | 4 | `sum32_le@0x44` (OK) | [Save map](Cinderella-Magical-Dreams-Save-map) |
| [Classic NES Series - Bomberman](Classic-NES-Series-Bomberman) | `FBME` | `—` | `HIGH` | 4 | 2 | — | [Save map](Classic-NES-Series-Bomberman-Save-map) |
| [Classic NES Series - Castlevania](Classic-NES-Series-Castlevania) | `FADE` | `—` | `HIGH` | 4 | 2 | — | [Save map](Classic-NES-Series-Castlevania-Save-map) |
| [Classic NES Series - Donkey Kong](Classic-NES-Series-Donkey-Kong) | `FDKE` | `—` | `HIGH` | 4 | 2 | — | [Save map](Classic-NES-Series-Donkey-Kong-Save-map) |
| [Classic NES Series - Dr. Mario](Classic-NES-Series-Dr-Mario) | `FDME` | `—` | `HIGH` | 4 | 2 | — | [Save map](Classic-NES-Series-Dr-Mario-Save-map) |
| [Classic NES Series - Excitebike](Classic-NES-Series-Excitebike) | `FEBE` | `—` | `HIGH` | 4 | 2 | — | [Save map](Classic-NES-Series-Excitebike-Save-map) |
| [Classic NES Series - Ice Climber](Classic-NES-Series-Ice-Climber) | `FICE` | `—` | `HIGH` | 4 | 2 | — | [Save map](Classic-NES-Series-Ice-Climber-Save-map) |
| [Classic NES Series - Metroid](Classic-NES-Series-Metroid) | `FMRE` | `—` | `HIGH` | 4 | 2 | — | [Save map](Classic-NES-Series-Metroid-Save-map) |
| [Classic NES Series - Pac-Man](Classic-NES-Series-Pac-Man) | `FP7E` | `—` | `HIGH` | 4 | 2 | — | [Save map](Classic-NES-Series-Pac-Man-Save-map) |
| [Classic NES Series - Super Mario Bros.](Classic-NES-Series-Super-Mario-Bros) | `FSME` | `—` | `HIGH` | 4 | 2 | — | [Save map](Classic-NES-Series-Super-Mario-Bros-Save-map) |
| [Classic NES Series - Xevious](Classic-NES-Series-Xevious) | `FXVE` | `—` | `HIGH` | 4 | 2 | — | [Save map](Classic-NES-Series-Xevious-Save-map) |
| [Classic NES Series - Zelda II - The Adventure of Link](Classic-NES-Series-Zelda-II-The-Adventure-of-Link) | `FLBE` | `—` | `HIGH` | 4 | 2 | — | [Save map](Classic-NES-Series-Zelda-II-The-Adventure-of-Link-Save-map) |
| [Crash & Spyro Superpack - Spyro Orange - The Cortex Conspiracy + Crash Bandicoot Purple - Ripto's Rampage](Crash-and-Spyro-Superpack-Spyro-Orange-The-Cortex-Conspiracy-Crash-Bandicoot-Purple-Riptos-Rampage) | `B53E` | `comm-005` | `HIGH` | 3 | 2 | — | [Save map](Crash-and-Spyro-Superpack-Spyro-Orange-The-Cortex-Conspiracy-Crash-Bandicoot-Purple-Riptos-Rampage-Save-map) |
| [Crash Bandicoot Purple - Ripto's Rampage](Crash-Bandicoot-Purple-Riptos-Rampage) | `BD4E` | `comm-005` | `MEDIUM` | 23 | 6 | `crc16@0x7a` (OK) | [Save map](Crash-Bandicoot-Purple-Riptos-Rampage-Save-map) |
| [Crash Nitro Kart](Crash-Nitro-Kart) | `BCNE` | `comm-005` | `HIGH` | 3 | 2 | — | [Save map](Crash-Nitro-Kart-Save-map) |
| [Crash of the Titans](Crash-of-the-Titans) | `BQCE` | `comm-006` | `MEDIUM` | 10 | 5 | `custom@0x16` (OK), `custom@0xb6` (unver) | [Save map](Crash-of-the-Titans-Save-map) |
| [Croket! - Yume no Banker Survival!](Croket-Yume-no-Banker-Survival) | `A6CJ` | `comm-001` | `HIGH` | 4 | 2 | — | [Save map](Croket-Yume-no-Banker-Survival-Save-map) |
| [Croket! 4 - Bank no Mori no Mamorigami](Croket-4-Bank-no-Mori-no-Mamorigami) | `BK4J` | `comm-001` | `LOW` | 10 | 2 | `unknown@0x7f` (unver) | [Save map](Croket-4-Bank-no-Mori-no-Mamorigami-Save-map) |
| [Daisenryaku for Game Boy Advance](Daisenryaku-for-Game-Boy-Advance) | `ADSJ` | `comm-009` | `HIGH` | 4 | 2 | — | [Save map](Daisenryaku-for-Game-Boy-Advance-Save-map) |
| [Dancing Sword - Senkou](Dancing-Sword-Senkou) | `A9SJ` | `—` | `HIGH` | 4 | 2 | — | [Save map](Dancing-Sword-Senkou-Save-map) |
| [Danny Phantom - The Ultimate Enemy](Danny-Phantom-The-Ultimate-Enemy) | `BUEE` | `comm-001` | `MEDIUM` | 15 | 3 | `sum8@0x172` (OK) | [Save map](Danny-Phantom-The-Ultimate-Enemy-Save-map) |
| [DemiKids - Light Version](DemiKids-Light-Version) | `AL4E` | `comm-002` | `HIGH` | 3 | 2 | — | [Save map](DemiKids-Light-Version-Save-map) |
| [Densetsu no Stafy 2](Densetsu-no-Stafy-2) | `AVFJ` | `—` | `HIGH` | 4 | 2 | — | [Save map](Densetsu-no-Stafy-2-Save-map) |
| [Densetsu no Stafy 3](Densetsu-no-Stafy-3) | `B3DJ` | `—` | `HIGH` | 4 | 2 | — | [Save map](Densetsu-no-Stafy-3-Save-map) |
| [Derby Stallion Advance](Derby-Stallion-Advance) | `A8PJ` | `comm-063` | `HIGH` | 3 | 2 | — | [Save map](Derby-Stallion-Advance-Save-map) |
| [Di Gi Charat - DigiCommunication](Di-Gi-Charat-DigiCommunication) | `A3OJ` | `comm-050` | `HIGH` | 3 | 2 | — | [Save map](Di-Gi-Charat-DigiCommunication-Save-map) |
| [Diadroids World - Evil Teikoku no Yabou](Diadroids-World-Evil-Teikoku-no-Yabou) | `ADDJ` | `—` | `MEDIUM` | 10 | 4 | `sum16_le@0x228` (OK) | [Save map](Diadroids-World-Evil-Teikoku-no-Yabou-Save-map) |
| [Diddy Kong Pilot](Diddy-Kong-Pilot) | `RARE` | `comm-002` | `MEDIUM` | 11 | 2 | `custom@0xfe` (unver) | [Save map](Diddy-Kong-Pilot-Save-map) |
| [Digimon - Battle Spirit](Digimon-Battle-Spirit) | `A8SP` | `comm-011` | `MEDIUM` | 21 | 3 | `sum8@0xcf` (OK) | [Save map](Digimon-Battle-Spirit-Save-map) |
| [Digimon - Battle Spirit 2](Digimon-Battle-Spirit-2) | `BDSP` | `comm-011` | `MEDIUM` | 10 | 6 | `sum32_le@0x88` (OK) | [Save map](Digimon-Battle-Spirit-2-Save-map) |
| [Digimon Racing](Digimon-Racing) | `BDGE` | `comm-006` | `HIGH` | 4 | 2 | — | [Save map](Digimon-Racing-Save-map) |
| [Disney Princess - Royal Adventure](Disney-Princess-Royal-Adventure) | `BQNP` | `comm-088` | `HIGH` | 3 | 2 | — | [Save map](Disney-Princess-Royal-Adventure-Save-map) |
| [Disney Sports - Basketball](Disney-Sports-Basketball) | `A2AE` | `comm-009` | `MEDIUM` | 17 | 3 | `unknown@0x10` (unver) | [Save map](Disney-Sports-Basketball-Save-map) |
| [Disney Sports - Motocross](Disney-Sports-Motocross) | `AOME` | `comm-016` | `HIGH` | 4 | 2 | — | [Save map](Disney-Sports-Motocross-Save-map) |
| [Disney Sports - Snowboarding](Disney-Sports-Snowboarding) | `A5DE` | `comm-009` | `MEDIUM` | 13 | 1 | `unknown@0x0` (unver), `unknown@0x146` (unver) | [Save map](Disney-Sports-Snowboarding-Save-map) |
| [DK - King of Swing](DK-King-of-Swing) | `BBKP` | `comm-001` | `MEDIUM` | 11 | 3 | `sum32_le@0x341c` (OK) | [Save map](DK-King-of-Swing-Save-map) |
| [Dogz](Dogz) | `B82E` | `comm-002` | `HIGH` | 4 | 2 | — | [Save map](Dogz-Save-map) |
| [Dogz - Fashion](Dogz-Fashion) | `BFEP` | `comm-018` | `HIGH` | 4 | 2 | — | [Save map](Dogz-Fashion-Save-map) |
| [Dokodemo Taikyoku - Yakuman Advance](Dokodemo-Taikyoku-Yakuman-Advance) | `AYAJ` | `comm-002` | `HIGH` | 3 | 2 | — | [Save map](Dokodemo-Taikyoku-Yakuman-Advance-Save-map) |
| [Donkey Kong Country](Donkey-Kong-Country) | `A5NE` | `comm-002` | `HIGH` | 5 | 1 | `sum16_le@0x7e` (unver) | [Save map](Donkey-Kong-Country-Save-map) |
| [Donkey Kong Country 2](Donkey-Kong-Country-2) | `B2DE` | `comm-002` | `HIGH` | 6 | 1 | `sum16_le@0x7fe` (unver) | [Save map](Donkey-Kong-Country-2-Save-map) |
| [Donkey Kong Country 3](Donkey-Kong-Country-3) | `BDQE` | `comm-002` | `HIGH` | 6 | 1 | `sum16_le@0x9e` (unver) | [Save map](Donkey-Kong-Country-3-Save-map) |
| [Doom II](Doom-II) | `A9DE` | `comm-008` | `HIGH` | 3 | 2 | — | [Save map](Doom-II-Save-map) |
| [Dr. Seuss' The Cat in the Hat](Dr-Seuss-The-Cat-in-the-Hat) | `AQTE` | `comm-003` | `HIGH` | 3 | 2 | — | [Save map](Dr-Seuss-The-Cat-in-the-Hat-Save-map) |
| [Dr. Sudoku](Dr-Sudoku) | `BUOE` | `comm-057` | `HIGH` | 4 | 2 | — | [Save map](Dr-Sudoku-Save-map) |
| [Dragon Ball - Advanced Adventure](Dragon-Ball-Advanced-Adventure) | `BDVE` | `comm-016` | `HIGH` | 3 | 2 | — | [Save map](Dragon-Ball-Advanced-Adventure-Save-map) |
| [Dragon Ball Z - Bukuu Tougeki](Dragon-Ball-Z-Bukuu-Tougeki) | `AZJJ` | `—` | `LOW` | 16 | 2 | `unknown@0xc` (unver) | [Save map](Dragon-Ball-Z-Bukuu-Tougeki-Save-map) |
| [Dragon Ball Z - Buu's Fury](Dragon-Ball-Z-Buus-Fury) | `BDBE` | `comm-003` | `HIGH` | 5 | 1 | `sum16_le@0x7e` (unver) | [Save map](Dragon-Ball-Z-Buus-Fury-Save-map) |
| [Dragon Ball Z - Collectible Card Game](Dragon-Ball-Z-Collectible-Card-Game) | `ADZE` | `—` | `HIGH` | 4 | 2 | — | [Save map](Dragon-Ball-Z-Collectible-Card-Game-Save-map) |
| [Dragon Ball Z - The Legacy of Goku II](Dragon-Ball-Z-The-Legacy-of-Goku-II-B2LE) | `B2LE` | `comm-003` | `HIGH` | 5 | 1 | `sum16_le@0x7e` (unver) | [Save map](Dragon-Ball-Z-The-Legacy-of-Goku-II-B2LE-Save-map) |
| [Dragon Ball Z - The Legacy of Goku II](Dragon-Ball-Z-The-Legacy-of-Goku-II-ALFP) | `ALFP` | `comm-024` | `LOW` | 3 | 2 | `custom@0x0` (unver) | [Save map](Dragon-Ball-Z-The-Legacy-of-Goku-II-ALFP-Save-map) |
| [Driv3r](Driv3r) | `B3RE` | `comm-003` | `MEDIUM` | 8 | 2 | `sum8@0x0` (OK) | [Save map](Driv3r-Save-map) |
| [Driven](Driven) | `ADVE` | `comm-071` | `HIGH` | 3 | 2 | — | [Save map](Driven-Save-map) |
| [Driver 2 Advance](Driver-2-Advance) | `ADUE` | `comm-036` | `HIGH` | 4 | 2 | — | [Save map](Driver-2-Advance-Save-map) |
| [Duel Masters - Sempai Legends](Duel-Masters-Sempai-Legends) | `AA9E` | `comm-003` | `MEDIUM` | 25 | 3 | `custom@0x0` (OK) | [Save map](Duel-Masters-Sempai-Legends-Save-map) |
| [Dynasty Warriors Advance](Dynasty-Warriors-Advance) | `B36E` | `—` | `HIGH` | 3 | 2 | — | [Save map](Dynasty-Warriors-Advance-Save-map) |
| [Ed, Edd n Eddy - Jawbreakers!](Ed-Edd-n-Eddy-Jawbreakers) | `AE3E` | `comm-001` | `HIGH` | 3 | 2 | — | [Save map](Ed-Edd-n-Eddy-Jawbreakers-Save-map) |
| [Ed, Edd n Eddy - The Mis-Edventures](Ed-Edd-n-Eddy-The-Mis-Edventures-BEDP) | `BEDP` | `comm-015` | `HIGH` | 4 | 2 | — | [Save map](Ed-Edd-n-Eddy-The-Mis-Edventures-BEDP-Save-map) |
| [Elemix!](Elemix) | `AEKJ` | `—` | `HIGH` | 4 | 2 | — | [Save map](Elemix-Save-map) |
| [Eragon](Eragon) | `BENP` | `comm-006` | `MEDIUM` | 13 | 3 | `custom@0xe` (OK), `custom@-0x1` (unver) | [Save map](Eragon-Save-map) |
| [ESPN Great Outdoor Games - Bass 2002](ESPN-Great-Outdoor-Games-Bass-2002) | `AMGE` | `comm-002` | `HIGH` | 4 | 2 | — | [Save map](ESPN-Great-Outdoor-Games-Bass-2002-Save-map) |
| [ESPN Winter X-Games Snowboarding 2002](ESPN-Winter-X-Games-Snowboarding-2002) | `AWXE` | `comm-002` | `HIGH` | 4 | 2 | — | [Save map](ESPN-Winter-X-Games-Snowboarding-2002-Save-map) |
| [ESPN X-Games Skateboarding](ESPN-X-Games-Skateboarding) | `AXSP` | `comm-004` | `MEDIUM` | 15 | 3 | `sum32@0x8` (unver), `custom@0x0` (unver) | [Save map](ESPN-X-Games-Skateboarding-Save-map) |
| [Extreme Skate Adventure](Extreme-Skate-Adventure) | `BESE` | `comm-005` | `HIGH` | 3 | 2 | — | [Save map](Extreme-Skate-Adventure-Save-map) |
| [EZ-Talk - Shokyuu Hen 1](EZ-Talk-Shokyuu-Hen-1) | `A22J` | `comm-011` | `MEDIUM` | 7 | 2 | `unknown@0x28` (unver) | [Save map](EZ-Talk-Shokyuu-Hen-1-Save-map) |
| [F-Zero - Climax](F-Zero-Climax-BFTJ) | `BFTJ` | `comm-011` | `HIGH` | 4 | 2 | — | [Save map](F-Zero-Climax-BFTJ-Save-map) |
| [F-Zero - Falcon Densetsu](F-Zero-Falcon-Densetsu) | `BFZJ` | `comm-011` | `MEDIUM` | 19 | 7 | `sum8@0x0` (OK), `sum8@0x8` (OK) | [Save map](F-Zero-Falcon-Densetsu-Save-map) |
| [F-Zero - Maximum Velocity](F-Zero-Maximum-Velocity) | `AFZE` | `comm-011` | `HIGH` | 4 | 2 | — | [Save map](F-Zero-Maximum-Velocity-Save-map) |
| [Famicom Mini - Dai-2-ji Super Robot Taisen](Famicom-Mini-Dai-2-ji-Super-Robot-Taisen) | `FSRJ` | `—` | `HIGH` | 4 | 2 | — | [Save map](Famicom-Mini-Dai-2-ji-Super-Robot-Taisen-Save-map) |
| [Famicom Mini 05 - Zelda no Densetsu 1 - The Hyrule Fantasy](Famicom-Mini-05-Zelda-no-Densetsu-1-The-Hyrule-Fantasy) | `FZLJ` | `—` | `HIGH` | 3 | 2 | — | [Save map](Famicom-Mini-05-Zelda-no-Densetsu-1-The-Hyrule-Fantasy-Save-map) |
| [Famicom Mini 06 - Pac-Man](Famicom-Mini-06-Pac-Man) | `FPMJ` | `—` | `HIGH` | 3 | 2 | — | [Save map](Famicom-Mini-06-Pac-Man-Save-map) |
| [Famicom Mini 08 - Mappy](Famicom-Mini-08-Mappy) | `FMPJ` | `—` | `HIGH` | 3 | 2 | — | [Save map](Famicom-Mini-08-Mappy-Save-map) |
| [Famicom Mini 10 - Star Soldier](Famicom-Mini-10-Star-Soldier) | `FSOJ` | `—` | `HIGH` | 3 | 2 | — | [Save map](Famicom-Mini-10-Star-Soldier-Save-map) |
| [Famicom Mini 12 - Clu Clu Land](Famicom-Mini-12-Clu-Clu-Land) | `FCLJ` | `—` | `HIGH` | 4 | 2 | — | [Save map](Famicom-Mini-12-Clu-Clu-Land-Save-map) |
| [Famicom Mini 13 - Balloon Fight](Famicom-Mini-13-Balloon-Fight) | `FBFJ` | `—` | `HIGH` | 4 | 2 | — | [Save map](Famicom-Mini-13-Balloon-Fight-Save-map) |
| [Famicom Mini 14 - Wrecking Crew](Famicom-Mini-14-Wrecking-Crew) | `FWCJ` | `—` | `HIGH` | 4 | 2 | — | [Save map](Famicom-Mini-14-Wrecking-Crew-Save-map) |
| [Famicom Mini 16 - Dig Dug](Famicom-Mini-16-Dig-Dug) | `FDDJ` | `—` | `HIGH` | 4 | 2 | — | [Save map](Famicom-Mini-16-Dig-Dug-Save-map) |
| [Famicom Mini 17 - Takahashi Meijin no Bouken-jima](Famicom-Mini-17-Takahashi-Meijin-no-Bouken-jima) | `FTBJ` | `—` | `HIGH` | 4 | 2 | — | [Save map](Famicom-Mini-17-Takahashi-Meijin-no-Bouken-jima-Save-map) |
| [Famicom Mini 18 - Makaimura](Famicom-Mini-18-Makaimura) | `FMKJ` | `—` | `HIGH` | 4 | 2 | — | [Save map](Famicom-Mini-18-Makaimura-Save-map) |
| [Famicom Mini 19 - Twin Bee](Famicom-Mini-19-Twin-Bee) | `FTWJ` | `—` | `HIGH` | 4 | 2 | — | [Save map](Famicom-Mini-19-Twin-Bee-Save-map) |
| [Famicom Mini 20 - Ganbare Goemon! - Karakuri Douchuu](Famicom-Mini-20-Ganbare-Goemon-Karakuri-Douchuu) | `FGGJ` | `—` | `HIGH` | 4 | 2 | — | [Save map](Famicom-Mini-20-Ganbare-Goemon-Karakuri-Douchuu-Save-map) |
| [Famicom Mini 22 - Nazo no Murasame Jou](Famicom-Mini-22-Nazo-no-Murasame-Jou) | `FNMJ` | `—` | `HIGH` | 4 | 2 | — | [Save map](Famicom-Mini-22-Nazo-no-Murasame-Jou-Save-map) |
| [Famicom Mini 24 - Hikari Shinwa - Palthena no Kagami](Famicom-Mini-24-Hikari-Shinwa-Palthena-no-Kagami) | `FPTJ` | `—` | `HIGH` | 4 | 2 | — | [Save map](Famicom-Mini-24-Hikari-Shinwa-Palthena-no-Kagami-Save-map) |
| [Famicom Mini 26 - Famicom Mukashibanashi - Shin Onigashima - Zen, Kouhen](Famicom-Mini-26-Famicom-Mukashibanashi-Shin-Onigashima-Zen-Kouhen) | `FFMJ` | `—` | `HIGH` | 4 | 2 | — | [Save map](Famicom-Mini-26-Famicom-Mukashibanashi-Shin-Onigashima-Zen-Kouhen-Save-map) |
| [Famicom Mini 27 - Famicom Tantei Club - Kieta Koukeisha - Zen, Kouhen](Famicom-Mini-27-Famicom-Tantei-Club-Kieta-Koukeisha-Zen-Kouhen) | `FTKJ` | `—` | `HIGH` | 4 | 2 | — | [Save map](Famicom-Mini-27-Famicom-Tantei-Club-Kieta-Koukeisha-Zen-Kouhen-Save-map) |
| [Famicom Mini 28 - Famicom Tantei Club Part II - Ushiro ni Tatsu Shoujo - Zen, Kouhen](Famicom-Mini-28-Famicom-Tantei-Club-Part-II-Ushiro-ni-Tatsu-Shoujo-Zen-Kouhen) | `FTUJ` | `—` | `HIGH` | 4 | 2 | — | [Save map](Famicom-Mini-28-Famicom-Tantei-Club-Part-II-Ushiro-ni-Tatsu-Shoujo-Zen-Kouhen-Save-map) |
| [Famicom Mini 30 - SD Gundam World - Gachapon Senshi Scramble Wars](Famicom-Mini-30-SD-Gundam-World-Gachapon-Senshi-Scramble-Wars) | `FSDJ` | `—` | `HIGH` | 4 | 2 | — | [Save map](Famicom-Mini-30-SD-Gundam-World-Gachapon-Senshi-Scramble-Wars-Save-map) |
| [Family Tennis Advance](Family-Tennis-Advance) | `AATJ` | `comm-013` | `HIGH` | 4 | 2 | — | [Save map](Family-Tennis-Advance-Save-map) |
| [Fantastic 4](Fantastic-4-BF4P) | `BF4P` | `comm-008` | `HIGH` | 3 | 2 | — | [Save map](Fantastic-4-BF4P-Save-map) |
| [Fantastic 4 - Flame On](Fantastic-4-Flame-On) | `BH4E` | `comm-008` | `HIGH` | 3 | 2 | — | [Save map](Fantastic-4-Flame-On-Save-map) |
| [Field of Nine - Digital Edition 2001](Field-of-Nine-Digital-Edition-2001) | `AF9J` | `—` | `HIGH` | 29 | 5 | `crc16@0x0` (OK) | [Save map](Field-of-Nine-Digital-Edition-2001-Save-map) |
| [FILA Decathlon](FILA-Decathlon) | `AFLP` | `comm-008` | `HIGH` | 4 | 2 | — | [Save map](FILA-Decathlon-Save-map) |
| [Final Fantasy I & II - Dawn of Souls](Final-Fantasy-I-and-II-Dawn-of-Souls) | `BFFE` | `—` | `HIGH` | 5 | 1 | `sum32_le@0x10` (unver) | [Save map](Final-Fantasy-I-and-II-Dawn-of-Souls-Save-map) |
| [Final Fantasy I & II - Dawn of Souls](Final-Fantasy-I-and-II-Dawn-of-Souls-BFFE) | `BFFE` | `—` | `HIGH` | 5 | 1 | `zero_sum8@0x1f` (unver) | [Save map](Final-Fantasy-I-and-II-Dawn-of-Souls-BFFE-Save-map) |
| [Final Fantasy IV Advance](Final-Fantasy-IV-Advance) | `BZ4E` | `—` | `HIGH` | 8 | 1 | `sum16_le@0x17fe` (unver) | [Save map](Final-Fantasy-IV-Advance-Save-map) |
| [Final Fantasy Tactics Advance](Final-Fantasy-Tactics-Advance) | `AFXE` | `comm-002` | `HIGH` | 2 | 1 | `unknown@0x0` (unver) | [Save map](Final-Fantasy-Tactics-Advance-Save-map) |
| [Final Fantasy V Advance](Final-Fantasy-V-Advance) | `BZ5E` | `—` | `HIGH` | 7 | 1 | `sum16_le@0x17fe` (unver) | [Save map](Final-Fantasy-V-Advance-Save-map) |
| [Final Fantasy VI Advance](Final-Fantasy-VI-Advance) | `BZ6E` | `—` | `HIGH` | 7 | 1 | `sum16_le@0x17fe` (unver) | [Save map](Final-Fantasy-VI-Advance-Save-map) |
| [Final Fight One](Final-Fight-One) | `AFFE` | `—` | `MEDIUM` | 15 | 4 | `sum16_le@0xf8` (OK) | [Save map](Final-Fight-One-Save-map) |
| [Final Fire Pro Wrestling - Yume no Dantai Unei!](Final-Fire-Pro-Wrestling-Yume-no-Dantai-Unei) | `AFWJ` | `comm-009` | `HIGH` | 4 | 2 | — | [Save map](Final-Fire-Pro-Wrestling-Yume-no-Dantai-Unei-Save-map) |
| [Fire Emblem](Fire-Emblem) | `AE7E` | `—` | `HIGH` | 9 | 1 | `sum16_le@0x1ffe` (unver) | [Save map](Fire-Emblem-Save-map) |
| [Fire Emblem - Rekka no Ken](Fire-Emblem-Rekka-no-Ken) | `AFEJ` | `comm-009` | `MEDIUM` | 26 | 6 | `custom@0x60` (OK), `custom@0x7098` (OK) | [Save map](Fire-Emblem-Rekka-no-Ken-Save-map) |
| [Fire Emblem - The Sacred Stones](Fire-Emblem-The-Sacred-Stones) | `BE8E` | `—` | `HIGH` | 21 | 1 | `sum16_le@0x1ffe` (unver) | [Save map](Fire-Emblem-The-Sacred-Stones-Save-map) |
| [Fire Pro Wrestling](Fire-Pro-Wrestling) | `AFPE` | `comm-009` | `HIGH` | 4 | 2 | — | [Save map](Fire-Pro-Wrestling-Save-map) |
| [Fire Pro Wrestling 2](Fire-Pro-Wrestling-2) | `AFYE` | `comm-009` | `HIGH` | 4 | 2 | — | [Save map](Fire-Pro-Wrestling-2-Save-map) |
| [Formation Soccer 2002](Formation-Soccer-2002) | `AFMJ` | `comm-002` | `HIGH` | 4 | 2 | — | [Save map](Formation-Soccer-2002-Save-map) |
| [Franklin the Turtle](Franklin-the-Turtle) | `BFKP` | `comm-006` | `LOW` | 7 | 2 | `unknown@0x0` (unver) | [Save map](Franklin-the-Turtle-Save-map) |
| [Franklin's Great Adventures](Franklins-Great-Adventures) | `BFLP` | `comm-006` | `MEDIUM` | 4 | 2 | `sum8@0x4` (unver) | [Save map](Franklins-Great-Adventures-Save-map) |
| [Frogger - Mahou no Kuni no Daibouken](Frogger-Mahou-no-Kuni-no-Daibouken) | `AFBJ` | `comm-004` | `HIGH` | 4 | 2 | — | [Save map](Frogger-Mahou-no-Kuni-no-Daibouken-Save-map) |
| [Frogger's Adventures - Temple of the Frog](Froggers-Adventures-Temple-of-the-Frog) | `AFRE` | `comm-004` | `HIGH` | 3 | 2 | — | [Save map](Froggers-Adventures-Temple-of-the-Frog-Save-map) |
| [Frogger's Journey - The Forgotten Relic](Froggers-Journey-The-Forgotten-Relic) | `BFJE` | `comm-004` | `HIGH` | 4 | 2 | — | [Save map](Froggers-Journey-The-Forgotten-Relic-Save-map) |
| [Futari wa Pretty Cure - Arienaai! Yume no Sono wa Daimeikyuu](Futari-wa-Pretty-Cure-Arienaai-Yume-no-Sono-wa-Daimeikyuu) | `BFPJ` | `comm-001` | `HIGH` | 4 | 2 | — | [Save map](Futari-wa-Pretty-Cure-Arienaai-Yume-no-Sono-wa-Daimeikyuu-Save-map) |
| [Gachinko Pro Yakyuu](Gachinko-Pro-Yakyuu) | `ANYJ` | `comm-002` | `HIGH` | 4 | 2 | — | [Save map](Gachinko-Pro-Yakyuu-Save-map) |
| [Galaxy Angel Game Boy Advance - Moridakusan Tenshi no Full-Course - Okawari Jiyuu](Galaxy-Angel-Game-Boy-Advance-Moridakusan-Tenshi-no-Full-Course-Okawari-Jiyuu) | `AGZJ` | `comm-009` | `HIGH` | 4 | 2 | — | [Save map](Galaxy-Angel-Game-Boy-Advance-Moridakusan-Tenshi-no-Full-Course-Okawari-Jiyuu-Save-map) |
| [Galidor - Defenders of the Outer Dimension](Galidor-Defenders-of-the-Outer-Dimension) | `AG8E` | `comm-004` | `MEDIUM` | 23 | 7 | `sum16_le@0x1` (OK) | [Save map](Galidor-Defenders-of-the-Outer-Dimension-Save-map) |
| [Game & Watch Gallery 4](Game-and-Watch-Gallery-4) | `AQWE` | `comm-011` | `MEDIUM` | 20 | 5 | `custom@0xe` (OK) | [Save map](Game-and-Watch-Gallery-4-Save-map) |
| [Gauntlet - Dark Legacy](Gauntlet-Dark-Legacy) | `AYGE` | `—` | `HIGH` | 3 | 2 | — | [Save map](Gauntlet-Dark-Legacy-Save-map) |
| [Glucoboy](Glucoboy) | `BJGE` | `comm-028` | `HIGH` | 4 | 2 | — | [Save map](Glucoboy-Save-map) |
| [Goemon - New Age Shutsudou!](Goemon-New-Age-Shutsudou) | `AGNJ` | `—` | `HIGH` | 4 | 2 | — | [Save map](Goemon-New-Age-Shutsudou-Save-map) |
| [Golden Sun](Golden-Sun) | `AGSE` | `comm-046` | `LOW` | 0 | 2 | — | [Save map](Golden-Sun-Save-map) |
| [Golden Sun - The Lost Age](Golden-Sun-The-Lost-Age) | `AGFE` | `comm-046` | `HIGH` | 4 | 1 | `sum32_le@0x2ff0` (unver) | [Save map](Golden-Sun-The-Lost-Age-Save-map) |
| [Golden Sun - The Lost Age](Golden-Sun-The-Lost-Age-ALVE) | `ALVE` | `comm-002` | `HIGH` | 4 | 1 | `sum32_le@0x2ff0` (unver) | [Save map](Golden-Sun-The-Lost-Age-ALVE-Save-map) |
| [Green Eggs and Ham by Dr. Seuss](Green-Eggs-and-Ham-by-Dr-Seuss) | `BUSE` | `comm-004` | `HIGH` | 4 | 2 | — | [Save map](Green-Eggs-and-Ham-by-Dr-Seuss-Save-map) |
| [Greg Hastings' Tournament Paintball Max'd](Greg-Hastings-Tournament-Paintball-Maxd) | `BGQE` | `comm-001` | `HIGH` | 3 | 2 | — | [Save map](Greg-Hastings-Tournament-Paintball-Maxd-Save-map) |
| [Groove Adventure Rave - Hikari to Yami no Daikessen](Groove-Adventure-Rave-Hikari-to-Yami-no-Daikessen) | `ARVJ` | `comm-045` | `HIGH` | 3 | 2 | — | [Save map](Groove-Adventure-Rave-Hikari-to-Yami-no-Daikessen-Save-map) |
| [Gunstar Super Heroes](Gunstar-Super-Heroes) | `BHGE` | `comm-001` | `HIGH` | 5 | 1 | `sum16_le@0x3e` (unver) | [Save map](Gunstar-Super-Heroes-Save-map) |
| [Gunstar Super Heroes](Gunstar-Super-Heroes-BHGE) | `BHGE` | `comm-001` | `HIGH` | 5 | 1 | `sum16_le@0x3e` (unver) | [Save map](Gunstar-Super-Heroes-BHGE-Save-map) |
| [Hachiemon](Hachiemon) | `A8EJ` | `comm-013` | `HIGH` | 4 | 2 | — | [Save map](Hachiemon-Save-map) |
| [Hajime no Ippo - The Fighting!](Hajime-no-Ippo-The-Fighting) | `A2HJ` | `comm-001` | `HIGH` | 4 | 2 | — | [Save map](Hajime-no-Ippo-The-Fighting-Save-map) |
| [Hamepane - Tokyo Mew Mew](Hamepane-Tokyo-Mew-Mew) | `AM7J` | `comm-039` | `HIGH` | 3 | 2 | — | [Save map](Hamepane-Tokyo-Mew-Mew-Save-map) |
| [Hamster Paradise - Pure Heart](Hamster-Paradise-Pure-Heart) | `A82J` | `comm-018` | `HIGH` | 4 | 2 | — | [Save map](Hamster-Paradise-Pure-Heart-Save-map) |
| [Hamster Paradise Advanchu](Hamster-Paradise-Advanchu) | `AHAJ` | `comm-018` | `HIGH` | 4 | 2 | — | [Save map](Hamster-Paradise-Advanchu-Save-map) |
| [Hamtaro - Ham-Ham Games](Hamtaro-Ham-Ham-Games-B85A) | `B85A` | `comm-001` | `MEDIUM` | 15 | 4 | `sum16_le@0x208` (unver) | [Save map](Hamtaro-Ham-Ham-Games-B85A-Save-map) |
| [Hamtaro - Ham-Ham Heartbreak](Hamtaro-Ham-Ham-Heartbreak-AH3P) | `AH3P` | `—` | `MEDIUM` | 11 | 2 | `custom@0x6` (OK) | [Save map](Hamtaro-Ham-Ham-Heartbreak-AH3P-Save-map) |
| [Hamtaro - Rainbow Rescue](Hamtaro-Rainbow-Rescue) | `A84E` | `comm-001` | `MEDIUM` | 21 | 3 | `sum32_le@0x3ffc` (OK) | [Save map](Hamtaro-Rainbow-Rescue-Save-map) |
| [Happy Feet](Happy-Feet) | `BH3P` | `comm-015` | `MEDIUM` | 16 | 4 | `sum16_le@0x6` (OK), `sum16_le@0x0` (OK) | [Save map](Happy-Feet-Save-map) |
| [Hardcore Pinball](Hardcore-Pinball) | `AH6E` | `comm-007` | `HIGH` | 3 | 2 | — | [Save map](Hardcore-Pinball-Save-map) |
| [Harobots - Robo Hero Battling!!](Harobots-Robo-Hero-Battling) | `AHQJ` | `comm-002` | `HIGH` | 4 | 2 | — | [Save map](Harobots-Robo-Hero-Battling-Save-map) |
| [Harry Potter - Quidditch World Cup](Harry-Potter-Quidditch-World-Cup) | `BHPJ` | `comm-007` | `HIGH` | 3 | 2 | — | [Save map](Harry-Potter-Quidditch-World-Cup-Save-map) |
| [Harry Potter and the Chamber of Secrets](Harry-Potter-and-the-Chamber-of-Secrets) | `A7HE` | `comm-004` | `MEDIUM` | 12 | 2 | `custom@0x0` (unver) | [Save map](Harry-Potter-and-the-Chamber-of-Secrets-Save-map) |
| [Harry Potter and the Order of the Phoenix](Harry-Potter-and-the-Order-of-the-Phoenix) | `BJXE` | `comm-006` | `MEDIUM` | 6 | 3 | `custom@0x1fa` (OK), `unknown@0x1fe` (unver) | [Save map](Harry-Potter-and-the-Order-of-the-Phoenix-Save-map) |
| [Harry Potter and the Prisoner of Azkaban](Harry-Potter-and-the-Prisoner-of-Azkaban) | `BHTE` | `comm-006` | `MEDIUM` | 14 | 8 | `custom@0xe` (OK), `custom@0x36` (OK) | [Save map](Harry-Potter-and-the-Prisoner-of-Azkaban-Save-map) |
| [Harry Potter and the Sorcerer's Stone](Harry-Potter-and-the-Sorcerers-Stone) | `AHRE` | `comm-004` | `MEDIUM` | 5 | 4 | `sum8@0x8` (OK) | [Save map](Harry-Potter-and-the-Sorcerers-Stone-Save-map) |
| [Harvest Moon - Friends of Mineral Town](Harvest-Moon-Friends-of-Mineral-Town) | `A4NE` | `comm-009` | `MEDIUM` | 4 | 3 | `unknown@0x0` (unver) | [Save map](Harvest-Moon-Friends-of-Mineral-Town-Save-map) |
| [Harvest Moon - Friends of Mineral Town](Harvest-Moon-Friends-of-Mineral-Town-A4OH) | `A4OH` | `—` | `HIGH` | 6 | 1 | `sum32_le@0xffc` (unver) | [Save map](Harvest-Moon-Friends-of-Mineral-Town-A4OH-Save-map) |
| [Harvest Moon - More Friends of Mineral Town](Harvest-Moon-More-Friends-of-Mineral-Town) | `BFGE` | `comm-009` | `HIGH` | 5 | 1 | `sum32_le@0xffc` (unver) | [Save map](Harvest-Moon-More-Friends-of-Mineral-Town-Save-map) |
| [Harvest Moon - More Friends of Mineral Town](Harvest-Moon-More-Friends-of-Mineral-Town-BFGE) | `BFGE` | `comm-009` | `HIGH` | 4 | 1 | `unknown@0x0` (unver) | [Save map](Harvest-Moon-More-Friends-of-Mineral-Town-BFGE-Save-map) |
| [Hatena Satena](Hatena-Satena) | `AHSJ` | `—` | `MEDIUM` | 19 | 7 | `custom@0x7dc6` (OK), `custom@0x7f7a` (OK) | [Save map](Hatena-Satena-Save-map) |
| [Hikaru no Go](Hikaru-no-Go) | `AHKJ` | `comm-007` | `HIGH` | 4 | 2 | — | [Save map](Hikaru-no-Go-Save-map) |
| [Hikaru no Go 2](Hikaru-no-Go-2) | `AKEJ` | `comm-001` | `HIGH` | 4 | 2 | — | [Save map](Hikaru-no-Go-2-Save-map) |
| [Hitsuji no Kimochi.](Hitsuji-no-Kimochi) | `AHIJ` | `comm-002` | `HIGH` | 4 | 2 | — | [Save map](Hitsuji-no-Kimochi-Save-map) |
| [Hoshi no Kirby - Yume no Izumi Deluxe](Hoshi-no-Kirby-Yume-no-Izumi-Deluxe) | `A7KJ` | `—` | `LOW` | 6 | 0 | `unknown@0x270` (unver) | [Save map](Hoshi-no-Kirby-Yume-no-Izumi-Deluxe-Save-map) |
| [Hugo - The Evil Mirror](Hugo-The-Evil-Mirror) | `AHJE` | `comm-006` | `HIGH` | 4 | 2 | — | [Save map](Hugo-The-Evil-Mirror-Save-map) |
| [I Spy Challenger!](I-Spy-Challenger) | `A4CE` | `—` | `MEDIUM` | 16 | 8 | `sum8@0x1a6` (OK) | [Save map](I-Spy-Challenger-Save-map) |
| [Ice Age 2 - The Meltdown](Ice-Age-2-The-Meltdown) | `BIAP` | `comm-006` | `MEDIUM` | 12 | 6 | `custom@0x8` (OK), `custom@0x36` (unver) | [Save map](Ice-Age-2-The-Meltdown-Save-map) |
| [Incredible Hulk, The](Incredible-Hulk-The) | `AHLE` | `comm-009` | `HIGH` | 3 | 2 | — | [Save map](Incredible-Hulk-The-Save-map) |
| [Initial D - Another Stage](Initial-D-Another-Stage) | `AINJ` | `—` | `HIGH` | 4 | 2 | — | [Save map](Initial-D-Another-Stage-Save-map) |
| [International Superstar Soccer](International-Superstar-Soccer) | `AISP` | `comm-002` | `HIGH` | 3 | 2 | — | [Save map](International-Superstar-Soccer-Save-map) |
| [Invincible Iron Man, The](Invincible-Iron-Man-The) | `AIOE` | `comm-008` | `HIGH` | 3 | 2 | — | [Save map](Invincible-Iron-Man-The-Save-map) |
| [Isseki Hatchou - Kore 1ppon de 8shurui!](Isseki-Hatchou-Kore-1ppon-de-8shurui) | `AIEJ` | `comm-002` | `HIGH` | 4 | 2 | — | [Save map](Isseki-Hatchou-Kore-1ppon-de-8shurui-Save-map) |
| [J.League Pocket](J-League-Pocket) | `AJPJ` | `comm-002` | `HIGH` | 4 | 2 | — | [Save map](J-League-Pocket-Save-map) |
| [J.League Winning Eleven Advance 2002](J-League-Winning-Eleven-Advance-2002) | `A2JJ` | `—` | `HIGH` | 3 | 2 | — | [Save map](J-League-Winning-Eleven-Advance-2002-Save-map) |
| [Jazz Jackrabbit](Jazz-Jackrabbit) | `AJJE` | `comm-005` | `HIGH` | 4 | 2 | — | [Save map](Jazz-Jackrabbit-Save-map) |
| [Jikkyou World Soccer Pocket 2](Jikkyou-World-Soccer-Pocket-2) | `AJKJ` | `comm-009` | `LOW` | 5 | 1 | — | [Save map](Jikkyou-World-Soccer-Pocket-2-Save-map) |
| [Jonny Moseley Mad Trix](Jonny-Moseley-Mad-Trix) | `AJME` | `comm-004` | `HIGH` | 4 | 2 | — | [Save map](Jonny-Moseley-Mad-Trix-Save-map) |
| [Jurassic Park III - Dino Attack](Jurassic-Park-III-Dino-Attack) | `AJQP` | `—` | `HIGH` | 16 | 3 | `sum32_le@0x1f8` (OK), `custom@0x1fc` (OK) | [Save map](Jurassic-Park-III-Dino-Attack-Save-map) |
| [Jurassic Park III - The DNA Factor](Jurassic-Park-III-The-DNA-Factor) | `ADNE` | `comm-004` | `HIGH` | 4 | 2 | — | [Save map](Jurassic-Park-III-The-DNA-Factor-Save-map) |
| [Justice League - Injustice for All](Justice-League-Injustice-for-All) | `AJLE` | `comm-035` | `HIGH` | 4 | 2 | — | [Save map](Justice-League-Injustice-for-All-Save-map) |
| [Kaeru B Back](Kaeru-B-Back) | `AKDJ` | `comm-001` | `HIGH` | 4 | 2 | — | [Save map](Kaeru-B-Back-Save-map) |
| [Kami no Kijutsu - Illusion of the Evil Eyes](Kami-no-Kijutsu-Illusion-of-the-Evil-Eyes) | `AG2J` | `comm-045` | `HIGH` | 4 | 2 | — | [Save map](Kami-no-Kijutsu-Illusion-of-the-Evil-Eyes-Save-map) |
| [Karnaaj Rally](Karnaaj-Rally) | `AYKE` | `—` | `LOW` | 2 | 0 | — | [Save map](Karnaaj-Rally-Save-map) |
| [Kid Paddle](Kid-Paddle) | `BD6E` | `comm-003` | `HIGH` | 4 | 2 | — | [Save map](Kid-Paddle-Save-map) |
| [Kid Paddle](Kid-Paddle-BYLP) | `BYLP` | `comm-003` | `HIGH` | 4 | 2 | — | [Save map](Kid-Paddle-BYLP-Save-map) |
| [Kill Switch](Kill-Switch) | `BKHP` | `comm-005` | `HIGH` | 3 | 2 | — | [Save map](Kill-Switch-Save-map) |
| [Kim Possible 2 - Drakken's Demise](Kim-Possible-2-Drakkens-Demise) | `BKME` | `comm-015` | `HIGH` | 4 | 2 | — | [Save map](Kim-Possible-2-Drakkens-Demise-Save-map) |
| [King Kong - The Official Game of the Movie](King-Kong-The-Official-Game-of-the-Movie) | `BKQP` | `comm-019` | `HIGH` | 3 | 2 | — | [Save map](King-Kong-The-Official-Game-of-the-Movie-Save-map) |
| [King of Fighters EX 2, The - Howling Blood](King-of-Fighters-EX-2-The-Howling-Blood) | `AEXE` | `comm-004` | `HIGH` | 3 | 2 | — | [Save map](King-of-Fighters-EX-2-The-Howling-Blood-Save-map) |
| [King of Fighters EX, The - NeoBlood](King-of-Fighters-EX-The-NeoBlood) | `AKOE` | `comm-073` | `HIGH` | 4 | 2 | — | [Save map](King-of-Fighters-EX-The-NeoBlood-Save-map) |
| [Kingdom Hearts - Chain of Memories](Kingdom-Hearts-Chain-of-Memories) | `B8CE` | `comm-001` | `LOW` | 0 | 2 | — | [Save map](Kingdom-Hearts-Chain-of-Memories-Save-map) |
| [Kinniku Banzuke - Kongou-kun no Daibouken!](Kinniku-Banzuke-Kongou-kun-no-Daibouken) | `AK4J` | `comm-002` | `HIGH` | 4 | 2 | — | [Save map](Kinniku-Banzuke-Kongou-kun-no-Daibouken-Save-map) |
| [Kirby & The Amazing Mirror](Kirby-and-The-Amazing-Mirror) | `B8KE` | `comm-016` | `HIGH` | 4 | 1 | `sum16_le@0x0` (unver) | [Save map](Kirby-and-The-Amazing-Mirror-Save-map) |
| [Kirby & The Amazing Mirror](Kirby-and-The-Amazing-Mirror-B8KE) | `B8KE` | `comm-016` | `HIGH` | 6 | 1 | `triple_sum16_complement@0x0` (unver) | [Save map](Kirby-and-The-Amazing-Mirror-B8KE-Save-map) |
| [Kirby - Nightmare in Dream Land](Kirby-Nightmare-in-Dream-Land) | `A7KE` | `—` | `HIGH` | 11 | 1 | `sum16_le@0x272` (unver) | [Save map](Kirby-Nightmare-in-Dream-Land-Save-map) |
| [Kisekko Gurumii - Chesty to Nuigurumi-tachi no Mahou no Bouken](Kisekko-Gurumii-Chesty-to-Nuigurumi-tachi-no-Mahou-no-Bouken) | `A2VJ` | `comm-002` | `HIGH` | 3 | 2 | — | [Save map](Kisekko-Gurumii-Chesty-to-Nuigurumi-tachi-no-Mahou-no-Bouken-Save-map) |
| [Klonoa - Empire of Dreams](Klonoa-Empire-of-Dreams) | `AKLE` | `comm-009` | `HIGH` | 3 | 2 | — | [Save map](Klonoa-Empire-of-Dreams-Save-map) |
| [Klonoa - Empire of Dreams](Klonoa-Empire-of-Dreams-BKTE) | `BKTE` | `comm-001` | `HIGH` | 5 | 1 | `sum16_le@0xe` (unver) | [Save map](Klonoa-Empire-of-Dreams-BKTE-Save-map) |
| [Klonoa 2 - Dream Champ Tournament](Klonoa-2-Dream-Champ-Tournament) | `AN6E` | `comm-009` | `HIGH` | 3 | 2 | — | [Save map](Klonoa-2-Dream-Champ-Tournament-Save-map) |
| [Kotoba no Puzzle - Mojipittan Advance](Kotoba-no-Puzzle-Mojipittan-Advance) | `A8MJ` | `—` | `HIGH` | 4 | 2 | — | [Save map](Kotoba-no-Puzzle-Mojipittan-Advance-Save-map) |
| [Kouchuu Ouja Mushiking - Greatest Champion e no Michi](Kouchuu-Ouja-Mushiking-Greatest-Champion-e-no-Michi) | `BK6J` | `comm-001` | `LOW` | 7 | 0 | — | [Save map](Kouchuu-Ouja-Mushiking-Greatest-Champion-e-no-Michi-Save-map) |
| [Koukou Juken Advance Series Eigo Koubun Hen - 26 Units Shuuroku](Koukou-Juken-Advance-Series-Eigo-Koubun-Hen-26-Units-Shuuroku) | `A54J` | `comm-011` | `MEDIUM` | 6 | 4 | `unknown@0x0` (unver) | [Save map](Koukou-Juken-Advance-Series-Eigo-Koubun-Hen-26-Units-Shuuroku-Save-map) |
| [Koukou Juken Advance Series Eijukugo Hen - 650 Phrases Shuuroku](Koukou-Juken-Advance-Series-Eijukugo-Hen-650-Phrases-Shuuroku) | `A53J` | `comm-011` | `LOW` | 5 | 2 | `unknown@0x0` (unver) | [Save map](Koukou-Juken-Advance-Series-Eijukugo-Hen-650-Phrases-Shuuroku-Save-map) |
| [Koukou Juken Advance Series Eitango Hen - 2000 Words Shuuroku](Koukou-Juken-Advance-Series-Eitango-Hen-2000-Words-Shuuroku) | `A52J` | `comm-011` | `MEDIUM` | 4 | 2 | `unknown@0x0` (unver) | [Save map](Koukou-Juken-Advance-Series-Eitango-Hen-2000-Words-Shuuroku-Save-map) |
| [Kunio-kun Nekketsu Collection 1](Kunio-kun-Nekketsu-Collection-1) | `B9AJ` | `comm-002` | `HIGH` | 3 | 2 | — | [Save map](Kunio-kun-Nekketsu-Collection-1-Save-map) |
| [Kunio-kun Nekketsu Collection 2](Kunio-kun-Nekketsu-Collection-2) | `B9BJ` | `comm-002` | `HIGH` | 3 | 2 | — | [Save map](Kunio-kun-Nekketsu-Collection-2-Save-map) |
| [Kunio-kun Nekketsu Collection 3](Kunio-kun-Nekketsu-Collection-3) | `B9CJ` | `comm-002` | `HIGH` | 3 | 2 | — | [Save map](Kunio-kun-Nekketsu-Collection-3-Save-map) |
| [Kurukuru Kururin](Kurukuru-Kururin) | `AKRP` | `comm-011` | `HIGH` | 4 | 2 | — | [Save map](Kurukuru-Kururin-Save-map) |
| [Kururin Paradise](Kururin-Paradise) | `A9QJ` | `comm-011` | `HIGH` | 4 | 2 | — | [Save map](Kururin-Paradise-Save-map) |
| [Lady Sia](Lady-Sia) | `ALDE` | `comm-004` | `HIGH` | 4 | 2 | — | [Save map](Lady-Sia-Save-map) |
| [Lara Croft Tomb Raider - Legend](Lara-Croft-Tomb-Raider-Legend) | `BL8E` | `comm-025` | `HIGH` | 4 | 2 | — | [Save map](Lara-Croft-Tomb-Raider-Legend-Save-map) |
| [Legend of Spyro, The - A New Beginning](Legend-of-Spyro-The-A-New-Beginning) | `B3YP` | `comm-003` | `MEDIUM` | 36 | 7 | `custom@0x8` (OK), `custom@0x788` (OK) | [Save map](Legend-of-Spyro-The-A-New-Beginning-Save-map) |
| [Legend of Spyro, The - The Eternal Night](Legend-of-Spyro-The-The-Eternal-Night) | `BU7P` | `comm-006` | `MEDIUM` | 15 | 6 | `custom@0xe` (OK), `custom@0x4e` (OK) | [Save map](Legend-of-Spyro-The-The-Eternal-Night-Save-map) |
| [Legend of Zelda, The - A Link to the Past & Four Swords](Legend-of-Zelda-The-A-Link-to-the-Past-and-Four-Swords) | `AZLE` | `comm-001` | `HIGH` | 8 | 1 | — | [Save map](Legend-of-Zelda-The-A-Link-to-the-Past-and-Four-Swords-Save-map) |
| [Legend of Zelda, The - A Link to the Past & Four Swords](Legend-of-Zelda-The-A-Link-to-the-Past-and-Four-Swords-AZLP) | `AZLP` | `comm-001` | `MEDIUM` | 16 | 4 | `custom@0x0` (unver), `unknown@0x0` (unver) | [Save map](Legend-of-Zelda-The-A-Link-to-the-Past-and-Four-Swords-AZLP-Save-map) |
| [Legend of Zelda, The - The Minish Cap](Legend-of-Zelda-The-The-Minish-Cap) | `BZME` | `comm-001` | `HIGH` | 4 | 2 | — | [Save map](Legend-of-Zelda-The-The-Minish-Cap-Save-map) |
| [Legends of Wrestling II](Legends-of-Wrestling-II) | `A2LE` | `comm-004` | `HIGH` | 3 | 2 | — | [Save map](Legends-of-Wrestling-II-Save-map) |
| [LEGO Island 2 - The Brickster's Revenge](LEGO-Island-2-The-Bricksters-Revenge) | `AL2P` | `comm-004` | `HIGH` | 3 | 2 | — | [Save map](LEGO-Island-2-The-Bricksters-Revenge-Save-map) |
| [LEGO Racers 2](LEGO-Racers-2) | `ALRE` | `comm-004` | `HIGH` | 3 | 2 | — | [Save map](LEGO-Racers-2-Save-map) |
| [LEGO Star Wars - The Video Game](LEGO-Star-Wars-The-Video-Game) | `BLWE` | `comm-006` | `MEDIUM` | 18 | 5 | `sum16_le@0xe` (OK), `sum16_le@0xae` (unver) | [Save map](LEGO-Star-Wars-The-Video-Game-Save-map) |
| [LEGO Star Wars II - The Original Trilogy](LEGO-Star-Wars-II-The-Original-Trilogy) | `BL7E` | `comm-006` | `HIGH` | 4 | 2 | — | [Save map](LEGO-Star-Wars-II-The-Original-Trilogy-Save-map) |
| [Lemony Snicket's A Series of Unfortunate Events](Lemony-Snickets-A-Series-of-Unfortunate-Events) | `BLYX` | `comm-006` | `MEDIUM` | 14 | 4 | `sum16_le@0xe` (OK), `sum16_le@0x9e` (unver) | [Save map](Lemony-Snickets-A-Series-of-Unfortunate-Events-Save-map) |
| [Lilo & Stitch 2](Lilo-and-Stitch-2) | `BLSP` | `comm-001` | `HIGH` | 3 | 2 | — | [Save map](Lilo-and-Stitch-2-Save-map) |
| [Lord of the Rings, The - Ou no Kikan](Lord-of-the-Rings-The-Ou-no-Kikan) | `BLRJ` | `comm-006` | `HIGH` | 4 | 2 | — | [Save map](Lord-of-the-Rings-The-Ou-no-Kikan-Save-map) |
| [Lord of the Rings, The - The Fellowship of the Ring](Lord-of-the-Rings-The-The-Fellowship-of-the-Ring) | `ALOE` | `comm-003` | `HIGH` | 4 | 2 | — | [Save map](Lord-of-the-Rings-The-The-Fellowship-of-the-Ring-Save-map) |
| [Lord of the Rings, The - The Third Age](Lord-of-the-Rings-The-The-Third-Age) | `B3AE` | `comm-006` | `LOW` | 10 | 0 | `unknown@0x0` (unver) | [Save map](Lord-of-the-Rings-The-The-Third-Age-Save-map) |
| [Lord of the Rings, The - The Two Towers](Lord-of-the-Rings-The-The-Two-Towers) | `ALPE` | `comm-004` | `MEDIUM` | 13 | 3 | `sum16_le@0x18` (OK), `sum16_le@0x90` (OK) | [Save map](Lord-of-the-Rings-The-The-Two-Towers-Save-map) |
| [Love Hina Advance - Shukufuku no Kane wa Naru Kana](Love-Hina-Advance-Shukufuku-no-Kane-wa-Naru-Kana) | `ALHJ` | `comm-009` | `HIGH` | 4 | 2 | — | [Save map](Love-Hina-Advance-Shukufuku-no-Kane-wa-Naru-Kana-Save-map) |
| [Madden NFL 2002](Madden-NFL-2002) | `A2ME` | `comm-032` | `HIGH` | 3 | 2 | — | [Save map](Madden-NFL-2002-Save-map) |
| [Madden NFL 2003](Madden-NFL-2003) | `ANJE` | `comm-032` | `HIGH` | 4 | 2 | — | [Save map](Madden-NFL-2003-Save-map) |
| [Madden NFL 2004](Madden-NFL-2004) | `BMDE` | `comm-032` | `HIGH` | 4 | 2 | — | [Save map](Madden-NFL-2004-Save-map) |
| [Madden NFL 2005](Madden-NFL-2005) | `BMFE` | `comm-003` | `HIGH` | 4 | 2 | — | [Save map](Madden-NFL-2005-Save-map) |
| [Magi Nation](Magi-Nation) | `A2IJ` | `comm-007` | `HIGH` | 3 | 2 | — | [Save map](Magi-Nation-Save-map) |
| [Magical Quest 2 Starring Mickey & Minnie](Magical-Quest-2-Starring-Mickey-and-Minnie-AQMP) | `AQMP` | `comm-040` | `HIGH` | 3 | 2 | — | [Save map](Magical-Quest-2-Starring-Mickey-and-Minnie-AQMP-Save-map) |
| [Magical Quest 3 Starring Mickey & Donald](Magical-Quest-3-Starring-Mickey-and-Donald) | `BMQE` | `comm-040` | `LOW` | 4 | 2 | — | [Save map](Magical-Quest-3-Starring-Mickey-and-Donald-Save-map) |
| [Magical Quest Starring Mickey & Minnie](Magical-Quest-Starring-Mickey-and-Minnie) | `A3MP` | `—` | `MEDIUM` | 9 | 2 | `sum16_le@0x7e` (unver) | [Save map](Magical-Quest-Starring-Mickey-and-Minnie-Save-map) |
| [Magical Vacation](Magical-Vacation) | `AMVJ` | `comm-009` | `HIGH` | 3 | 2 | — | [Save map](Magical-Vacation-Save-map) |
| [Marie, Elie & Anis no Atelier - Soyokaze kara no Dengon](Marie-Elie-and-Anis-no-Atelier-Soyokaze-kara-no-Dengon) | `ANSJ` | `—` | `HIGH` | 4 | 2 | — | [Save map](Marie-Elie-and-Anis-no-Atelier-Soyokaze-kara-no-Dengon-Save-map) |
| [Mario & Luigi - Superstar Saga](Mario-and-Luigi-Superstar-Saga) | `A88E` | `comm-001` | `LOW` | 4 | 3 | — | [Save map](Mario-and-Luigi-Superstar-Saga-Save-map) |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour) | `BMGE` | `comm-046` | `HIGH` | 4 | 1 | `sum16_le@0x2` (OK) | [Save map](Mario-Golf-Advance-Tour-Save-map) |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGU) | `BMGU` | `comm-046` | `MEDIUM` | 14 | 2 | `sum16_le@0x2` (OK) | [Save map](Mario-Golf-Advance-Tour-BMGU-Save-map) |
| [Mario Party Advance](Mario-Party-Advance) | `B8ME` | `comm-001` | `HIGH` | 6 | 1 | `sum16_le@0xffe` (unver) | [Save map](Mario-Party-Advance-Save-map) |
| [Mario Pinball Land](Mario-Pinball-Land) | `BMVE` | `—` | `MEDIUM` | 15 | 4 | `sum32_le@0x94` (unver), `sum32_le@0x1f4` (unver) | [Save map](Mario-Pinball-Land-Save-map) |
| [Mario Tennis - Power Tour](Mario-Tennis-Power-Tour) | `BTME` | `comm-046` | `HIGH` | 4 | 1 | `sum16_le@0x2` (OK) | [Save map](Mario-Tennis-Power-Tour-Save-map) |
| [Mario vs. Donkey Kong](Mario-vs-Donkey-Kong) | `BM5E` | `—` | `HIGH` | 5 | 1 | `sum16_le@0xffe` (unver) | [Save map](Mario-vs-Donkey-Kong-Save-map) |
| [Marvel - Ultimate Alliance](Marvel-Ultimate-Alliance) | `B4ME` | `comm-006` | `HIGH` | 3 | 2 | — | [Save map](Marvel-Ultimate-Alliance-Save-map) |
| [Matantei Loki Ragnarok - Gensou no Labyrinth](Matantei-Loki-Ragnarok-Gensou-no-Labyrinth) | `BMRJ` | `comm-002` | `MEDIUM` | 10 | 5 | `custom@0x8e` (unver) | [Save map](Matantei-Loki-Ragnarok-Gensou-no-Labyrinth-Save-map) |
| [Meet the Robinsons](Meet-the-Robinsons) | `BRHP` | `comm-001` | `MEDIUM` | 14 | 5 | `custom@0x54` (OK) | [Save map](Meet-the-Robinsons-Save-map) |
| [Megaman & Bass](Megaman-and-Bass) | `A6ME` | `comm-062` | `HIGH` | 4 | 2 | — | [Save map](Megaman-and-Bass-Save-map) |
| [Megaman - Battle Network 4 - Red Sun](Megaman-Battle-Network-4-Red-Sun) | `B4WE` | `comm-001` | `HIGH` | 5 | 1 | `sum32_le@0x34` (unver) | [Save map](Megaman-Battle-Network-4-Red-Sun-Save-map) |
| [Megaman - Battle Network 4 - Red Sun](Megaman-Battle-Network-4-Red-Sun-B4WE) | `B4WE` | `comm-001` | `HIGH` | 6 | 1 | `sum32_offset16@0x34` (unver) | [Save map](Megaman-Battle-Network-4-Red-Sun-B4WE-Save-map) |
| [Megaman Zero](Megaman-Zero) | `AZCE` | `comm-021` | `HIGH` | 5 | 1 | `sum32_le@0x4` (unver) | [Save map](Megaman-Zero-Save-map) |
| [Megaman Zero 2](Megaman-Zero-2) | `A62E` | `comm-021` | `HIGH` | 4 | 1 | `sum32_le@0x4` (unver) | [Save map](Megaman-Zero-2-Save-map) |
| [Megaman Zero 2](Megaman-Zero-2-A62E) | `A62E` | `comm-021` | `HIGH` | 4 | 1 | `sum32_le@0x4` (unver) | [Save map](Megaman-Zero-2-A62E-Save-map) |
| [Megaman Zero 3](Megaman-Zero-3) | `BZ3E` | `comm-021` | `HIGH` | 4 | 1 | `sum32_le@0x4` (unver) | [Save map](Megaman-Zero-3-Save-map) |
| [Megaman Zero 3](Megaman-Zero-3-BZ3E) | `BZ3E` | `comm-021` | `HIGH` | 5 | 1 | `sum32_le@0x4` (unver) | [Save map](Megaman-Zero-3-BZ3E-Save-map) |
| [Megaman Zero 4](Megaman-Zero-4) | `B4ZE` | `comm-021` | `HIGH` | 4 | 1 | `sum32_le@0x4` (unver) | [Save map](Megaman-Zero-4-Save-map) |
| [Metalgun Slinger](Metalgun-Slinger) | `AAPJ` | `comm-001` | `HIGH` | 4 | 2 | — | [Save map](Metalgun-Slinger-Save-map) |
| [Metroid - Zero Mission](Metroid-Zero-Mission) | `BMXE` | `comm-047` | `HIGH` | 5 | 1 | `sum32_with_complement@0x10` (unver) | [Save map](Metroid-Zero-Mission-Save-map) |
| [Metroid - Zero Mission](Metroid-Zero-Mission-BMXP) | `BMXP` | `comm-047` | `MEDIUM` | 15 | 3 | `sum32_le@0x0` (OK), `xor8@0x4` (OK) | [Save map](Metroid-Zero-Mission-BMXP-Save-map) |
| [Metroid - Zero Mission](Metroid-Zero-Mission-BMXP-2) | `BMXP` | `comm-047` | `MEDIUM` | 18 | 3 | `custom@0x0` (OK), `custom@0x6d40` (OK) | [Save map](Metroid-Zero-Mission-BMXP-2-Save-map) |
| [Metroid Fusion](Metroid-Fusion) | `AMTE` | `comm-047` | `HIGH` | 6 | 1 | `sum32_with_complement@0x10` (unver) | [Save map](Metroid-Fusion-Save-map) |
| [Metroid Fusion](Metroid-Fusion-AMTP) | `AMTP` | `comm-047` | `LOW` | 8 | 2 | `sum32_le@0x7040` (unver) | [Save map](Metroid-Fusion-AMTP-Save-map) |
| [Metroid Fusion](Metroid-Fusion-METJ-2) | `METJ` | `comm-047` | `MEDIUM` | 14 | 2 | `sum32_le@0x0` (OK) | [Save map](Metroid-Fusion-METJ-2-Save-map) |
| [Mike Tyson Boxing](Mike-Tyson-Boxing) | `AM6E` | `comm-008` | `HIGH` | 3 | 2 | — | [Save map](Mike-Tyson-Boxing-Save-map) |
| [Mike Tyson Boxing](Mike-Tyson-Boxing-AM9P) | `AM9P` | `comm-008` | `HIGH` | 3 | 2 | — | [Save map](Mike-Tyson-Boxing-AM9P-Save-map) |
| [Mini Moni. - Mika no Happy Morning Chatty](Mini-Moni-Mika-no-Happy-Morning-Chatty) | `AHCJ` | `comm-011` | `MEDIUM` | 8 | 2 | — | [Save map](Mini-Moni-Mika-no-Happy-Morning-Chatty-Save-map) |
| [Minna de Puyo Puyo](Minna-de-Puyo-Puyo) | `APYJ` | `comm-002` | `MEDIUM` | 15 | 1 | `unknown@0xc` (unver), `unknown@0xe` (unver) | [Save map](Minna-de-Puyo-Puyo-Save-map) |
| [Minna no Shiiku Series 1 - Boku no Kabutomushi](Minna-no-Shiiku-Series-1-Boku-no-Kabutomushi) | `AB7J` | `comm-009` | `MEDIUM` | 5 | 2 | `sum8@0x3033` (OK) | [Save map](Minna-no-Shiiku-Series-1-Boku-no-Kabutomushi-Save-map) |
| [Minna no Soft Series - Minna no Shougi](Minna-no-Soft-Series-Minna-no-Shougi) | `BSGJ` | `comm-057` | `HIGH` | 3 | 2 | — | [Save map](Minna-no-Soft-Series-Minna-no-Shougi-Save-map) |
| [Minna no Soft Series - Shanghai](Minna-no-Soft-Series-Shanghai) | `BSHJ` | `comm-027` | `HIGH` | 3 | 2 | — | [Save map](Minna-no-Soft-Series-Shanghai-Save-map) |
| [Momotarou Matsuri](Momotarou-Matsuri) | `AMMJ` | `—` | `HIGH` | 3 | 2 | — | [Save map](Momotarou-Matsuri-Save-map) |
| [Monster Force](Monster-Force) | `AM8P` | `—` | `HIGH` | 4 | 2 | — | [Save map](Monster-Force-Save-map) |
| [Monster Gate](Monster-Gate) | `ANFJ` | `comm-052` | `HIGH` | 3 | 2 | — | [Save map](Monster-Gate-Save-map) |
| [Monster Gate - Ooinaru Dungeon - Fuuin no Orb](Monster-Gate-Ooinaru-Dungeon-Fuuin-no-Orb) | `A6GJ` | `comm-052` | `HIGH` | 3 | 2 | — | [Save map](Monster-Gate-Ooinaru-Dungeon-Fuuin-no-Orb-Save-map) |
| [Monster Guardians](Monster-Guardians) | `AMNJ` | `comm-004` | `HIGH` | 4 | 2 | — | [Save map](Monster-Guardians-Save-map) |
| [Monster House](Monster-House) | `BQ7P` | `comm-015` | `HIGH` | 3 | 2 | — | [Save map](Monster-House-Save-map) |
| [Monster Jam - Maximum Destruction](Monster-Jam-Maximum-Destruction) | `AJAE` | `comm-004` | `HIGH` | 4 | 2 | — | [Save map](Monster-Jam-Maximum-Destruction-Save-map) |
| [Monster Rancher Advance](Monster-Rancher-Advance) | `AMFE` | `comm-058` | `HIGH` | 5 | 1 | `sum32_le@0x10` (unver) | [Save map](Monster-Rancher-Advance-Save-map) |
| [Monster Truck Madness](Monster-Truck-Madness) | `BMTE` | `comm-023` | `HIGH` | 4 | 2 | — | [Save map](Monster-Truck-Madness-Save-map) |
| [Mortal Kombat - Deadly Alliance](Mortal-Kombat-Deadly-Alliance) | `AXDP` | `comm-084` | `HIGH` | 4 | 2 | — | [Save map](Mortal-Kombat-Deadly-Alliance-Save-map) |
| [Mother 1+2](Mother-1-2) | `A2UJ` | `—` | `MEDIUM` | 9 | 3 | `sum32_le@0x7f08` (OK), `sum32_le@0x7f18` (OK) | [Save map](Mother-1-2-Save-map) |
| [Mother 3](Mother-3) | `A3UJ` | `comm-009` | `HIGH` | 17 | 1 | `sum16_le@0x4ffe` (unver) | [Save map](Mother-3-Save-map) |
| [MotoGP](MotoGP) | `AM4J` | `comm-005` | `HIGH` | 4 | 2 | — | [Save map](MotoGP-Save-map) |
| [Mr. Driller 2](Mr-Driller-2) | `BR2E` | `comm-002` | `HIGH` | 4 | 2 | — | [Save map](Mr-Driller-2-Save-map) |
| [Mugenborg](Mugenborg) | `AG6J` | `comm-002` | `HIGH` | 3 | 2 | — | [Save map](Mugenborg-Save-map) |
| [Muppet Pinball Mayhem](Muppet-Pinball-Mayhem) | `AMWE` | `comm-004` | `HIGH` | 4 | 2 | — | [Save map](Muppet-Pinball-Mayhem-Save-map) |
| [Nakayoshi Pet Advance Series 1 - Kawaii Hamster](Nakayoshi-Pet-Advance-Series-1-Kawaii-Hamster) | `AH7J` | `comm-002` | `HIGH` | 3 | 2 | — | [Save map](Nakayoshi-Pet-Advance-Series-1-Kawaii-Hamster-Save-map) |
| [Nakayoshi Pet Advance Series 2 - Kawaii Koinu](Nakayoshi-Pet-Advance-Series-2-Kawaii-Koinu) | `AI7J` | `comm-002` | `HIGH` | 3 | 2 | — | [Save map](Nakayoshi-Pet-Advance-Series-2-Kawaii-Koinu-Save-map) |
| [Napoleon](Napoleon) | `ANPJ` | `comm-011` | `HIGH` | 4 | 2 | — | [Save map](Napoleon-Save-map) |
| [Naruto - Ninja Council](Naruto-Ninja-Council) | `A7AE` | `comm-002` | `HIGH` | 4 | 2 | — | [Save map](Naruto-Ninja-Council-Save-map) |
| [Next Generation Tennis](Next-Generation-Tennis) | `ATXP` | `comm-008` | `MEDIUM` | 25 | 3 | `custom@0x0` (OK), `custom@0x4` (OK) | [Save map](Next-Generation-Tennis-Save-map) |
| [NHL 2002](NHL-2002) | `ANLE` | `comm-032` | `HIGH` | 4 | 2 | — | [Save map](NHL-2002-Save-map) |
| [Nicktoons Racing](Nicktoons-Racing) | `ANQE` | `comm-001` | `HIGH` | 3 | 2 | — | [Save map](Nicktoons-Racing-Save-map) |
| [Ninja Cop](Ninja-Cop) | `ANXP` | `comm-002` | `HIGH` | 4 | 2 | — | [Save map](Ninja-Cop-Save-map) |
| [Nintendo MP3 Player](Nintendo-MP3-Player) | `ZMDE` | `—` | `HIGH` | 3 | 2 | — | [Save map](Nintendo-MP3-Player-Save-map) |
| [Ohanaya-san Monogatari GBA - Iyashikei Ohanaya-san Ikusei Game](Ohanaya-san-Monogatari-GBA-Iyashikei-Ohanaya-san-Ikusei-Game) | `A87J` | `comm-002` | `HIGH` | 4 | 2 | — | [Save map](Ohanaya-san-Monogatari-GBA-Iyashikei-Ohanaya-san-Ikusei-Game-Save-map) |
| [Open Season](Open-Season) | `BOAE` | `comm-019` | `HIGH` | 3 | 2 | — | [Save map](Open-Season-Save-map) |
| [Oshare Wanko](Oshare-Wanko) | `A5SJ` | `comm-018` | `HIGH` | 4 | 2 | — | [Save map](Oshare-Wanko-Save-map) |
| [Over the Hedge - Hammy Goes Nuts!](Over-the-Hedge-Hammy-Goes-Nuts) | `BH7E` | `comm-005` | `HIGH` | 4 | 2 | — | [Save map](Over-the-Hedge-Hammy-Goes-Nuts-Save-map) |
| [Payback](Payback) | `BPKP` | `—` | `MEDIUM` | 14 | 6 | `custom@0x8` (OK) | [Save map](Payback-Save-map) |
| [Penny Racers](Penny-Racers) | `AQAP` | `comm-011` | `MEDIUM` | 15 | 5 | `unknown@0x0` (unver) | [Save map](Penny-Racers-Save-map) |
| [Phalanx](Phalanx) | `APXP` | `comm-035` | `MEDIUM` | 9 | 4 | `sum16_le@0x0` (unver), `sum16_le@0x0` (unver) | [Save map](Phalanx-Save-map) |
| [Pia Carrot e Youkoso!! 3.3](Pia-Carrot-e-Youkoso-3-3) | `BP3J` | `—` | `HIGH` | 4 | 2 | — | [Save map](Pia-Carrot-e-Youkoso-3-3-Save-map) |
| [Pinball Challenge Deluxe](Pinball-Challenge-Deluxe) | `APLP` | `—` | `HIGH` | 3 | 2 | — | [Save map](Pinball-Challenge-Deluxe-Save-map) |
| [Pinball of the Dead, The](Pinball-of-the-Dead-The) | `APDP` | `comm-002` | `MEDIUM` | 12 | 2 | `custom@-0x1` (unver), `unknown@0xb` (unver) | [Save map](Pinball-of-the-Dead-The-Save-map) |
| [Pinobee no Daibouken](Pinobee-no-Daibouken) | `APBJ` | `comm-028` | `HIGH` | 4 | 2 | — | [Save map](Pinobee-no-Daibouken-Save-map) |
| [Pirates of the Caribbean - Dead Man's Chest](Pirates-of-the-Caribbean-Dead-Mans-Chest) | `B8QE` | `comm-006` | `MEDIUM` | 15 | 5 | `custom@0x16` (OK), `custom@0x106` (unver) | [Save map](Pirates-of-the-Caribbean-Dead-Mans-Chest-Save-map) |
| [Pitfall - The Lost Expedition](Pitfall-The-Lost-Expedition) | `BPHE` | `comm-008` | `HIGH` | 3 | 2 | — | [Save map](Pitfall-The-Lost-Expedition-Save-map) |
| [Pixeline i Pixieland](Pixeline-i-Pixieland) | `BQ9Q` | `comm-006` | `HIGH` | 3 | 2 | — | [Save map](Pixeline-i-Pixieland-Save-map) |
| [Poke Inu](Poke-Inu) | `BTDJ` | `comm-002` | `HIGH` | 4 | 2 | — | [Save map](Poke-Inu-Save-map) |
| [Pokemon - Emerald Version](Pokemon-Emerald-Version) | `BPEE` | `—` | `HIGH` | 2 | 1 | `sum32_fold16@0xff6` (unver) | [Save map](Pokemon-Emerald-Version-Save-map) |
| [Pokemon - FireRed Version](Pokemon-FireRed-Version-BPRE) | `BPRE` | `comm-016` | `HIGH` | 8 | 1 | `sum32_fold16@0xff6` (unver) | [Save map](Pokemon-FireRed-Version-BPRE-Save-map) |
| [Pokemon - LeafGreen Version](Pokemon-LeafGreen-Version) | `BPGE` | `comm-016` | `HIGH` | 2 | 1 | `sum32_fold16@0xff6` (unver) | [Save map](Pokemon-LeafGreen-Version-Save-map) |
| [Pokemon - Ruby Version](Pokemon-Ruby-Version) | `AXVE` | `—` | `HIGH` | 2 | 1 | `sum32_fold16@0xff6` (unver) | [Save map](Pokemon-Ruby-Version-Save-map) |
| [Pokemon - Sapphire Version](Pokemon-Sapphire-Version) | `AXPE` | `—` | `HIGH` | 2 | 1 | `sum32_fold16@0xff6` (unver) | [Save map](Pokemon-Sapphire-Version-Save-map) |
| [Pokemon Mystery Dungeon - Red Rescue Team](Pokemon-Mystery-Dungeon-Red-Rescue-Team) | `B24E` | `comm-001` | `HIGH` | 15 | 1 | `sum32_le@0x3ffc` (unver) | [Save map](Pokemon-Mystery-Dungeon-Red-Rescue-Team-Save-map) |
| [Pokemon Pinball - Ruby & Sapphire](Pokemon-Pinball-Ruby-and-Sapphire) | `BPPE` | `comm-011` | `HIGH` | 7 | 1 | `sum32_le@0x1ffc` (unver) | [Save map](Pokemon-Pinball-Ruby-and-Sapphire-Save-map) |
| [Polarium Advance](Polarium-Advance) | `BIIE` | `comm-002` | `LOW` | 10 | 0 | — | [Save map](Polarium-Advance-Save-map) |
| [Power Poke Dash](Power-Poke-Dash) | `BBQJ` | `comm-030` | `HIGH` | 4 | 2 | — | [Save map](Power-Poke-Dash-Save-map) |
| [Power Pro Kun Pocket 1, 2](Power-Pro-Kun-Pocket-1-2) | `B8PJ` | `comm-030` | `HIGH` | 4 | 2 | — | [Save map](Power-Pro-Kun-Pocket-1-2-Save-map) |
| [Power Pro Kun Pocket 3](Power-Pro-Kun-Pocket-3) | `AP3J` | `comm-002` | `HIGH` | 4 | 2 | — | [Save map](Power-Pro-Kun-Pocket-3-Save-map) |
| [Power Pro Kun Pocket 4](Power-Pro-Kun-Pocket-4) | `AP4J` | `comm-030` | `HIGH` | 4 | 2 | — | [Save map](Power-Pro-Kun-Pocket-4-Save-map) |
| [Power Pro Kun Pocket 5](Power-Pro-Kun-Pocket-5) | `A5PJ` | `comm-030` | `HIGH` | 4 | 2 | — | [Save map](Power-Pro-Kun-Pocket-5-Save-map) |
| [Power Pro Kun Pocket 6](Power-Pro-Kun-Pocket-6) | `BP6J` | `comm-030` | `HIGH` | 4 | 2 | — | [Save map](Power-Pro-Kun-Pocket-6-Save-map) |
| [Power Pro Kun Pocket 7](Power-Pro-Kun-Pocket-7) | `BP7J` | `comm-030` | `HIGH` | 4 | 2 | — | [Save map](Power-Pro-Kun-Pocket-7-Save-map) |
| [Powerpuff Girls, The - Mojo Jojo A-Go-Go](Powerpuff-Girls-The-Mojo-Jojo-A-Go-Go) | `APTP` | `comm-008` | `HIGH` | 4 | 2 | — | [Save map](Powerpuff-Girls-The-Mojo-Jojo-A-Go-Go-Save-map) |
| [Premier Action Soccer](Premier-Action-Soccer) | `BAQP` | `comm-006` | `MEDIUM` | 6 | 2 | `unknown@0x1ffc` (unver) | [Save map](Premier-Action-Soccer-Save-map) |
| [Prince of Persia - The Sands of Time](Prince-of-Persia-The-Sands-of-Time) | `BPYE` | `comm-019` | `HIGH` | 3 | 2 | — | [Save map](Prince-of-Persia-The-Sands-of-Time-Save-map) |
| [Prince of Persia - The Sands of Time & Lara Croft Tomb Raider - The Prophecy](Prince-of-Persia-The-Sands-of-Time-and-Lara-Croft-Tomb-Raider-The-Prophecy) | `B2QP` | `comm-019` | `HIGH` | 3 | 2 | — | [Save map](Prince-of-Persia-The-Sands-of-Time-and-Lara-Croft-Tomb-Raider-The-Prophecy-Save-map) |
| [Pro Yakyuu Team o Tsukurou! Advance](Pro-Yakyuu-Team-o-Tsukurou-Advance) | `ALMJ` | `comm-077` | `HIGH` | 4 | 2 | — | [Save map](Pro-Yakyuu-Team-o-Tsukurou-Advance-Save-map) |
| [Puyo Puyo Fever](Puyo-Puyo-Fever) | `BPFJ` | `comm-001` | `MEDIUM` | 7 | 1 | `sum16_be@0x190` (OK) | [Save map](Puyo-Puyo-Fever-Save-map) |
| [Pyuu to Fuku! Jaguar - Byoo to Deru! Megane-kun](Pyuu-to-Fuku-Jaguar-Byoo-to-Deru-Megane-kun) | `BPBJ` | `comm-001` | `HIGH` | 4 | 2 | — | [Save map](Pyuu-to-Fuku-Jaguar-Byoo-to-Deru-Megane-kun-Save-map) |
| [Racing Gears Advance](Racing-Gears-Advance) | `BRAP` | `comm-004` | `MEDIUM` | 7 | 5 | `unknown@0xc` (unver), `xor16_le@0x14` (unver) | [Save map](Racing-Gears-Advance-Save-map) |
| [Rayman - Hoodlums' Revenge](Rayman-Hoodlums-Revenge) | `BRYP` | `comm-004` | `MEDIUM` | 21 | 6 | `sum16_le@0x0` (OK), `sum16_le@0x68` (OK) | [Save map](Rayman-Hoodlums-Revenge-Save-map) |
| [Rayman - Raving Rabbids](Rayman-Raving-Rabbids) | `BQ3E` | `comm-005` | `HIGH` | 3 | 2 | — | [Save map](Rayman-Raving-Rabbids-Save-map) |
| [Rayman 3](Rayman-3) | `AYZE` | `comm-019` | `HIGH` | 3 | 2 | — | [Save map](Rayman-3-Save-map) |
| [Relaxuma na Mainichi](Relaxuma-na-Mainichi) | `BR9J` | `comm-001` | `HIGH` | 4 | 2 | — | [Save map](Relaxuma-na-Mainichi-Save-map) |
| [River City Ransom EX](River-City-Ransom-EX) | `BDTE` | `comm-002` | `HIGH` | 4 | 2 | — | [Save map](River-City-Ransom-EX-Save-map) |
| [Robopon 2 - Cross Version](Robopon-2-Cross-Version) | `ACVE` | `comm-010` | `MEDIUM` | 5 | 3 | `sum8@0x19` (OK) | [Save map](Robopon-2-Cross-Version-Save-map) |
| [Robopon 2 - Ring Version](Robopon-2-Ring-Version) | `ARPE` | `comm-010` | `HIGH` | 3 | 2 | — | [Save map](Robopon-2-Ring-Version-Save-map) |
| [Robot Wars - Extreme Destruction](Robot-Wars-Extreme-Destruction) | `ARSP` | `comm-003` | `HIGH` | 4 | 2 | — | [Save map](Robot-Wars-Extreme-Destruction-Save-map) |
| [Robots](Robots) | `BRTP` | `comm-006` | `MEDIUM` | 13 | 5 | `sum16_le@0x18` (OK), `sum16_le@0xb8` (unver) | [Save map](Robots-Save-map) |
| [Rock 'N Roll Racing](Rock-N-Roll-Racing) | `A4RE` | `comm-002` | `HIGH` | 3 | 2 | — | [Save map](Rock-N-Roll-Racing-Save-map) |
| [Rockman & Forte](Rockman-and-Forte) | `AFCJ` | `comm-062` | `HIGH` | 4 | 2 | — | [Save map](Rockman-and-Forte-Save-map) |
| [RPG Tsukuru Advance](RPG-Tsukuru-Advance) | `A8TJ` | `comm-001` | `HIGH` | 4 | 2 | — | [Save map](RPG-Tsukuru-Advance-Save-map) |
| [Santa Claus Jr. Advance](Santa-Claus-Jr-Advance) | `AXXP` | `—` | `HIGH` | 4 | 2 | — | [Save map](Santa-Claus-Jr-Advance-Save-map) |
| [Scooby-Doo](Scooby-Doo) | `AP8P` | `comm-004` | `MEDIUM` | 9 | 4 | `unknown@0x0` (unver) | [Save map](Scooby-Doo-Save-map) |
| [Scooby-Doo! - Mystery Mayhem](Scooby-Doo-Mystery-Mayhem) | `BMME` | `comm-015` | `HIGH` | 4 | 2 | — | [Save map](Scooby-Doo-Mystery-Mayhem-Save-map) |
| [SEGA Rally Championship](SEGA-Rally-Championship) | `AYLE` | `—` | `HIGH` | 4 | 2 | — | [Save map](SEGA-Rally-Championship-Save-map) |
| [Shaman King - Master of Spirits](Shaman-King-Master-of-Spirits) | `BSOP` | `comm-014` | `MEDIUM` | 47 | 5 | `sum16_le@0x59c` (OK) | [Save map](Shaman-King-Master-of-Spirits-Save-map) |
| [Shaman King - Master of Spirits 2](Shaman-King-Master-of-Spirits-2) | `B2MP` | `comm-014` | `MEDIUM` | 32 | 6 | `sum16_le@0x388` (OK) | [Save map](Shaman-King-Master-of-Spirits-2-Save-map) |
| [Shaman King Card Game - Chou Senjiryakketsu 2](Shaman-King-Card-Game-Chou-Senjiryakketsu-2) | `AKAJ` | `comm-002` | `MEDIUM` | 40 | 7 | `custom@0x8` (OK), `custom@0xa` (OK) | [Save map](Shaman-King-Card-Game-Chou-Senjiryakketsu-2-Save-map) |
| [Shamu's Deep Sea Adventures](Shamus-Deep-Sea-Adventures) | `BBAE` | `comm-006` | `HIGH` | 3 | 2 | — | [Save map](Shamus-Deep-Sea-Adventures-Save-map) |
| [Sheep](Sheep) | `AEPP` | `comm-002` | `HIGH` | 4 | 2 | — | [Save map](Sheep-Save-map) |
| [Shifting Gears - Road Trip](Shifting-Gears-Road-Trip) | `A6RE` | `comm-011` | `HIGH` | 4 | 2 | — | [Save map](Shifting-Gears-Road-Trip-Save-map) |
| [Shimura Ken no Baka Tonosama - Bakushou Tenka Touitsu Game](Shimura-Ken-no-Baka-Tonosama-Bakushou-Tenka-Touitsu-Game) | `A64J` | `comm-034` | `HIGH` | 4 | 2 | — | [Save map](Shimura-Ken-no-Baka-Tonosama-Bakushou-Tenka-Touitsu-Game-Save-map) |
| [Shin Megami Tensei](Shin-Megami-Tensei) | `AAUJ` | `comm-002` | `HIGH` | 3 | 2 | — | [Save map](Shin-Megami-Tensei-Save-map) |
| [Shin Megami Tensei II](Shin-Megami-Tensei-II) | `A5TJ` | `comm-002` | `HIGH` | 3 | 2 | — | [Save map](Shin-Megami-Tensei-II-Save-map) |
| [Shining Force - Resurrection of the Dark Dragon](Shining-Force-Resurrection-of-the-Dark-Dragon) | `AF5E` | `comm-001` | `HIGH` | 3 | 1 | `xor16_le@0x2` (unver) | [Save map](Shining-Force-Resurrection-of-the-Dark-Dragon-Save-map) |
| [Shiren Monsters - Netsal](Shiren-Monsters-Netsal) | `ANVJ` | `—` | `MEDIUM` | 12 | 3 | `custom@0x0` (OK), `custom@0x5000` (unver) | [Save map](Shiren-Monsters-Netsal-Save-map) |
| [Shrek - Hassle at the Castle](Shrek-Hassle-at-the-Castle-AH4P) | `AH4P` | `comm-037` | `MEDIUM` | 18 | 2 | `custom@0xc` (unver) | [Save map](Shrek-Hassle-at-the-Castle-AH4P-Save-map) |
| [Shrek - Reekin' Havoc](Shrek-Reekin-Havoc) | `AOIE` | `—` | `HIGH` | 4 | 2 | — | [Save map](Shrek-Reekin-Havoc-Save-map) |
| [Shrek - Smash n' Crash Racing](Shrek-Smash-n-Crash-Racing) | `B4IE` | `comm-008` | `HIGH` | 3 | 2 | — | [Save map](Shrek-Smash-n-Crash-Racing-Save-map) |
| [Shrek - Super Slam](Shrek-Super-Slam) | `B4UE` | `comm-006` | `HIGH` | 4 | 2 | — | [Save map](Shrek-Super-Slam-Save-map) |
| [Shrek - Swamp Kart Speedway](Shrek-Swamp-Kart-Speedway) | `AS4E` | `comm-004` | `HIGH` | 4 | 2 | — | [Save map](Shrek-Swamp-Kart-Speedway-Save-map) |
| [Shrek the Third](Shrek-the-Third) | `B3HP` | `comm-005` | `LOW` | 13 | 2 | `unknown@0xc` (unver) | [Save map](Shrek-the-Third-Save-map) |
| [Silent Scope](Silent-Scope) | `AIPE` | `—` | `HIGH` | 4 | 2 | — | [Save map](Silent-Scope-Save-map) |
| [Silk to Cotton](Silk-to-Cotton) | `A7IJ` | `comm-001` | `HIGH` | 4 | 2 | — | [Save map](Silk-to-Cotton-Save-map) |
| [SimCity 2000](SimCity-2000) | `A5CE` | `comm-017` | `HIGH` | 4 | 2 | — | [Save map](SimCity-2000-Save-map) |
| [Simple 2960 Tomodachi Series Vol. 4 - The Trump - Minna de Asoberu 12 Shurui no Trump Game](Simple-2960-Tomodachi-Series-Vol-4-The-Trump-Minna-de-Asoberu-12-Shurui-no-Trump-Game) | `BS4J` | `comm-027` | `HIGH` | 4 | 2 | — | [Save map](Simple-2960-Tomodachi-Series-Vol-4-The-Trump-Minna-de-Asoberu-12-Shurui-no-Trump-Game-Save-map) |
| [Sims 2, The - Pets](Sims-2-The-Pets) | `B4OX` | `comm-015` | `MEDIUM` | 20 | 6 | `sum16_le@0x0` (OK), `sum16_le@0x2` (OK) | [Save map](Sims-2-The-Pets-Save-map) |
| [Sims, The - Bustin' Out](Sims-The-Bustin-Out) | `ASIE` | `comm-006` | `MEDIUM` | 13 | 5 | `custom@0xe` (OK), `custom@0x806` (unver) | [Save map](Sims-The-Bustin-Out-Save-map) |
| [Sister Princess - RePure](Sister-Princess-RePure) | `A4PJ` | `comm-009` | `HIGH` | 3 | 2 | — | [Save map](Sister-Princess-RePure-Save-map) |
| [Sitafei De Chuanshuo](Sitafei-De-Chuanshuo) | `ASTC` | `comm-011` | `HIGH` | 4 | 2 | — | [Save map](Sitafei-De-Chuanshuo-Save-map) |
| [Snap Kid's](Snap-Kids) | `AEAJ` | `—` | `MEDIUM` | 17 | 4 | `sum8@0x7d58` (OK) | [Save map](Snap-Kids-Save-map) |
| [Soccer Mania](Soccer-Mania) | `ALSE` | `comm-004` | `HIGH` | 3 | 2 | — | [Save map](Soccer-Mania-Save-map) |
| [Sonic Advance](Sonic-Advance-ASOP) | `ASOP` | `comm-016` | `MEDIUM` | 14 | 4 | `sum32_le@0x42c` (OK) | [Save map](Sonic-Advance-ASOP-Save-map) |
| [Sonic Advance](Sonic-Advance-ASOJ) | `ASOJ` | `comm-016` | `MEDIUM` | 14 | 3 | `unknown@0x0` (unver) | [Save map](Sonic-Advance-ASOJ-Save-map) |
| [Sonic Advance 2](Sonic-Advance-2-AS2E) | `AS2E` | `—` | `HIGH` | 5 | 1 | `sum32_le@0x42c` (unver) | [Save map](Sonic-Advance-2-AS2E-Save-map) |
| [Sonic Advance 3](Sonic-Advance-3) | `B3SE` | `comm-016` | `HIGH` | 5 | 1 | `sum32_le@0x42c` (unver) | [Save map](Sonic-Advance-3-Save-map) |
| [Sonic Battle](Sonic-Battle) | `BSBE` | `comm-001` | `HIGH` | 4 | 2 | — | [Save map](Sonic-Battle-Save-map) |
| [Sonic Pinball Party](Sonic-Pinball-Party) | `A3VE` | `comm-016` | `MEDIUM` | 14 | 2 | `unknown@0xffe` (unver) | [Save map](Sonic-Pinball-Party-Save-map) |
| [Sonic Pinball Party](Sonic-Pinball-Party-A3VP) | `A3VP` | `comm-016` | `MEDIUM` | 20 | 5 | `custom@0xffe` (OK) | [Save map](Sonic-Pinball-Party-A3VP-Save-map) |
| [Sonic Pinball Party](Sonic-Pinball-Party-A86J) | `A86J` | `comm-016` | `MEDIUM` | 31 | 5 | `sum16_le@0xffe` (OK) | [Save map](Sonic-Pinball-Party-A86J-Save-map) |
| [Space Hexcite - Maetel Legend EX](Space-Hexcite-Maetel-Legend-EX) | `AJSJ` | `comm-004` | `HIGH` | 3 | 2 | — | [Save map](Space-Hexcite-Maetel-Legend-EX-Save-map) |
| [Space Invaders](Space-Invaders) | `AIDE` | `comm-008` | `HIGH` | 3 | 2 | — | [Save map](Space-Invaders-Save-map) |
| [SpongeBob SquarePants and Friends - Battle for Volcano Island](SpongeBob-SquarePants-and-Friends-Battle-for-Volcano-Island) | `BNVP` | `comm-003` | `MEDIUM` | 14 | 6 | `custom@0x1d0` (OK), `custom@0xc` (unver) | [Save map](SpongeBob-SquarePants-and-Friends-Battle-for-Volcano-Island-Save-map) |
| [Spy Hunter](Spy-Hunter) | `AHNE` | `—` | `HIGH` | 4 | 2 | — | [Save map](Spy-Hunter-Save-map) |
| [Spy Kids Challenger](Spy-Kids-Challenger) | `A2KE` | `—` | `HIGH` | 4 | 2 | — | [Save map](Spy-Kids-Challenger-Save-map) |
| [Spyro - Attack of the Rhynocs](Spyro-Attack-of-the-Rhynocs) | `AOWE` | `comm-003` | `HIGH` | 3 | 2 | — | [Save map](Spyro-Attack-of-the-Rhynocs-Save-map) |
| [Spyro - Season of Ice](Spyro-Season-of-Ice) | `ASYE` | `comm-003` | `HIGH` | 3 | 2 | — | [Save map](Spyro-Season-of-Ice-Save-map) |
| [Spyro 2 - Season of Flame](Spyro-2-Season-of-Flame) | `A2SE` | `comm-003` | `HIGH` | 3 | 2 | — | [Save map](Spyro-2-Season-of-Flame-Save-map) |
| [Spyro Advance](Spyro-Advance) | `A4SJ` | `comm-003` | `HIGH` | 3 | 2 | — | [Save map](Spyro-Advance-Save-map) |
| [Spyro Orange - The Cortex Conspiracy](Spyro-Orange-The-Cortex-Conspiracy) | `BSTE` | `comm-005` | `MEDIUM` | 20 | 4 | `crc16@0xa4` (OK) | [Save map](Spyro-Orange-The-Cortex-Conspiracy-Save-map) |
| [Spyro Superpack - Spyro - Season of Ice + Spyro 2 - Season of Flame](Spyro-Superpack-Spyro-Season-of-Ice-Spyro-2-Season-of-Flame) | `B8SE` | `comm-003` | `HIGH` | 3 | 2 | — | [Save map](Spyro-Superpack-Spyro-Season-of-Ice-Spyro-2-Season-of-Flame-Save-map) |
| [SSX Tricky](SSX-Tricky) | `AXYE` | `comm-001` | `HIGH` | 4 | 2 | — | [Save map](SSX-Tricky-Save-map) |
| [Star Wars - Episode III - Revenge of the Sith](Star-Wars-Episode-III-Revenge-of-the-Sith) | `BE3E` | `comm-019` | `HIGH` | 3 | 2 | — | [Save map](Star-Wars-Episode-III-Revenge-of-the-Sith-Save-map) |
| [Star Wars Trilogy - Apprentice of the Force](Star-Wars-Trilogy-Apprentice-of-the-Force) | `BCKE` | `comm-019` | `HIGH` | 3 | 2 | — | [Save map](Star-Wars-Trilogy-Apprentice-of-the-Force-Save-map) |
| [Strawberry Shortcake - Ice Cream Island - Riding Camp](Strawberry-Shortcake-Ice-Cream-Island-Riding-Camp) | `B35P` | `—` | `HIGH` | 3 | 2 | — | [Save map](Strawberry-Shortcake-Ice-Cream-Island-Riding-Camp-Save-map) |
| [Street Fighter Alpha 3](Street-Fighter-Alpha-3-AZUP) | `AZUP` | `—` | `HIGH` | 4 | 2 | — | [Save map](Street-Fighter-Alpha-3-AZUP-Save-map) |
| [Street Racing Syndicate](Street-Racing-Syndicate) | `BCZE` | `comm-002` | `HIGH` | 3 | 2 | — | [Save map](Street-Racing-Syndicate-Save-map) |
| [Sum of All Fears, The](Sum-of-All-Fears-The) | `AA6E` | `comm-007` | `HIGH` | 4 | 2 | `sum8@0x93` (unver) | [Save map](Sum-of-All-Fears-The-Save-map) |
| [Super Bubble Pop](Super-Bubble-Pop) | `AVZP` | `comm-003` | `MEDIUM` | 8 | 3 | `unknown@0x0` (unver) | [Save map](Super-Bubble-Pop-Save-map) |
| [Super Mario Advance](Super-Mario-Advance) | `AMAE` | `comm-009` | `MEDIUM` | 18 | 4 | `custom@0x2` (OK), `custom@-0x1` (unver) | [Save map](Super-Mario-Advance-Save-map) |
| [Super Mario Advance 2 - Super Mario World](Super-Mario-Advance-2-Super-Mario-World) | `AA2E` | `comm-001` | `HIGH` | 6 | 1 | `sum16_le@0x8` (unver) | [Save map](Super-Mario-Advance-2-Super-Mario-World-Save-map) |
| [Super Mario Advance 3 - Yoshi's Island](Super-Mario-Advance-3-Yoshis-Island) | `A3AE` | `comm-001` | `HIGH` | 6 | 1 | `sum16_le@0x8` (unver) | [Save map](Super-Mario-Advance-3-Yoshis-Island-Save-map) |
| [Super Mario Advance 3 - Yoshi's Island](Super-Mario-Advance-3-Yoshis-Island-A3AP) | `A3AP` | `comm-001` | `MEDIUM` | 19 | 3 | `custom@0x10` (OK), `custom@0x20` (OK) | [Save map](Super-Mario-Advance-3-Yoshis-Island-A3AP-Save-map) |
| [Super Mario Advance 4 - Super Mario Bros. 3](Super-Mario-Advance-4-Super-Mario-Bros-3) | `AX4E` | `comm-001` | `HIGH` | 7 | 1 | `sum16_le@0x8` (unver) | [Save map](Super-Mario-Advance-4-Super-Mario-Bros-3-Save-map) |
| [Super Mario Advance 4 - Super Mario Bros. 3](Super-Mario-Advance-4-Super-Mario-Bros-3-AX4P) | `AX4P` | `comm-001` | `MEDIUM` | 16 | 6 | `sum16_le@0x8` (OK), `sum16_le@0x4` (OK) | [Save map](Super-Mario-Advance-4-Super-Mario-Bros-3-AX4P-Save-map) |
| [Super Monkey Ball Jr.](Super-Monkey-Ball-Jr) | `ALUP` | `comm-009` | `HIGH` | 24 | 4 | `crc16@0x38` (OK), `crc16@0x34` (OK) | [Save map](Super-Monkey-Ball-Jr-Save-map) |
| [Super Puzzle Fighter II](Super-Puzzle-Fighter-II) | `AZ8E` | `comm-002` | `HIGH` | 4 | 2 | — | [Save map](Super-Puzzle-Fighter-II-Save-map) |
| [Super Robot Taisen - Original Generation](Super-Robot-Taisen-Original-Generation) | `AOGE` | `comm-001` | `HIGH` | 5 | 1 | `sum32_le@0x20` (unver) | [Save map](Super-Robot-Taisen-Original-Generation-Save-map) |
| [Super Robot Taisen - Original Generation 2](Super-Robot-Taisen-Original-Generation-2) | `A2TE` | `comm-041` | `HIGH` | 5 | 1 | `sum32_le@0x1ffc` (unver) | [Save map](Super-Robot-Taisen-Original-Generation-2-Save-map) |
| [Surf's Up](Surfs-Up) | `BXUX` | `comm-019` | `HIGH` | 3 | 2 | — | [Save map](Surfs-Up-Save-map) |
| [Sword of Mana](Sword-of-Mana) | `AVSE` | `comm-009` | `HIGH` | 2 | 1 | `sum16_le@0x4002` (unver) | [Save map](Sword-of-Mana-Save-map) |
| [Tactics Ogre - The Knight of Lodis](Tactics-Ogre-The-Knight-of-Lodis) | `ATOE` | `comm-002` | `LOW` | 1 | 0 | `sum32_le@0x0` (unver) | [Save map](Tactics-Ogre-The-Knight-of-Lodis-Save-map) |
| [Tak 2 - The Staff of Dreams](Tak-2-The-Staff-of-Dreams) | `BT9X` | `comm-004` | `HIGH` | 4 | 2 | `sum16_le@0x12` (unver) | [Save map](Tak-2-The-Staff-of-Dreams-Save-map) |
| [Tak and the Power of Juju](Tak-and-the-Power-of-Juju) | `BJUE` | `comm-004` | `HIGH` | 3 | 2 | — | [Save map](Tak-and-the-Power-of-Juju-Save-map) |
| [Tales of Phantasia](Tales-of-Phantasia-BTEE) | `BTEE` | `—` | `HIGH` | 6 | 1 | `sum32_le@0x10` (unver) | [Save map](Tales-of-Phantasia-BTEE-Save-map) |
| [Tales of the World - Summoner's Lineage](Tales-of-the-World-Summoners-Lineage) | `A9PJ` | `comm-009` | `HIGH` | 3 | 2 | — | [Save map](Tales-of-the-World-Summoners-Lineage-Save-map) |
| [Tantei Gakuen Q - Kyuukyoku Trick ni Idome!](Tantei-Gakuen-Q-Kyuukyoku-Trick-ni-Idome) | `BTIJ` | `comm-001` | `HIGH` | 4 | 2 | — | [Save map](Tantei-Gakuen-Q-Kyuukyoku-Trick-ni-Idome-Save-map) |
| [Tekken Advance](Tekken-Advance) | `ATKE` | `comm-011` | `HIGH` | 4 | 2 | — | [Save map](Tekken-Advance-Save-map) |
| [Tennis Masters Series 2003](Tennis-Masters-Series-2003) | `AT8P` | `comm-002` | `HIGH` | 4 | 2 | — | [Save map](Tennis-Masters-Series-2003-Save-map) |
| [Tennis no Ouji-sama 2003 - Cool Blue](Tennis-no-Ouji-sama-2003-Cool-Blue) | `A9LJ` | `comm-014` | `HIGH` | 4 | 2 | — | [Save map](Tennis-no-Ouji-sama-2003-Cool-Blue-Save-map) |
| [Tennis no Ouji-sama 2003 - Passion Red](Tennis-no-Ouji-sama-2003-Passion-Red) | `A8RJ` | `comm-014` | `HIGH` | 4 | 2 | — | [Save map](Tennis-no-Ouji-sama-2003-Passion-Red-Save-map) |
| [Tennis no Ouji-sama 2004 - Glorious Gold](Tennis-no-Ouji-sama-2004-Glorious-Gold) | `B4GJ` | `comm-014` | `HIGH` | 4 | 2 | — | [Save map](Tennis-no-Ouji-sama-2004-Glorious-Gold-Save-map) |
| [Tennis no Ouji-sama 2004 - Stylish Silver](Tennis-no-Ouji-sama-2004-Stylish-Silver) | `B4SJ` | `comm-014` | `HIGH` | 4 | 2 | — | [Save map](Tennis-no-Ouji-sama-2004-Stylish-Silver-Save-map) |
| [TG Rally](TG-Rally) | `BTGP` | `comm-023` | `HIGH` | 3 | 2 | — | [Save map](TG-Rally-Save-map) |
| [The Legend of Zelda - The Minish Cap](The-Legend-of-Zelda-The-Minish-Cap) | `AZCE` | `comm-021` | `HIGH` | 5 | 1 | `sum32_le@0x4` (unver) | [Save map](The-Legend-of-Zelda-The-Minish-Cap-Save-map) |
| [Tiger Woods PGA Tour 2004](Tiger-Woods-PGA-Tour-2004) | `BTWE` | `comm-029` | `HIGH` | 3 | 2 | — | [Save map](Tiger-Woods-PGA-Tour-2004-Save-map) |
| [Tim Burton's The Nightmare Before Christmas - The Pumpkin King](Tim-Burtons-The-Nightmare-Before-Christmas-The-Pumpkin-King) | `BNCE` | `—` | `HIGH` | 4 | 2 | `sum8@0x17` (unver) | [Save map](Tim-Burtons-The-Nightmare-Before-Christmas-The-Pumpkin-King-Save-map) |
| [TMNT - Teenage Mutant Ninja Turtles](TMNT-Teenage-Mutant-Ninja-Turtles) | `BEXP` | `comm-019` | `MEDIUM` | 10 | 2 | — | [Save map](TMNT-Teenage-Mutant-Ninja-Turtles-Save-map) |
| [TOCA World Touring Cars](TOCA-World-Touring-Cars) | `ATQP` | `comm-070` | `HIGH` | 3 | 2 | — | [Save map](TOCA-World-Touring-Cars-Save-map) |
| [Tom Clancy's Rainbow Six - Rogue Spear](Tom-Clancys-Rainbow-Six-Rogue-Spear) | `AR6E` | `comm-007` | `HIGH` | 50 | 5 | `sum16_le@0x20` (OK), `sum16_le@0xaa` (OK) | [Save map](Tom-Clancys-Rainbow-Six-Rogue-Spear-Save-map) |
| [Tom Clancy's Splinter Cell](Tom-Clancys-Splinter-Cell) | `AO4E` | `comm-019` | `HIGH` | 3 | 2 | — | [Save map](Tom-Clancys-Splinter-Cell-Save-map) |
| [Tom Clancy's Splinter Cell - Pandora Tomorrow](Tom-Clancys-Splinter-Cell-Pandora-Tomorrow) | `BSLP` | `comm-019` | `HIGH` | 3 | 2 | — | [Save map](Tom-Clancys-Splinter-Cell-Pandora-Tomorrow-Save-map) |
| [Tony Hawk's American Sk8land](Tony-Hawks-American-Sk8land-BH9P) | `BH9P` | `comm-005` | `HIGH` | 4 | 2 | — | [Save map](Tony-Hawks-American-Sk8land-BH9P-Save-map) |
| [Tony Hawk's Downhill Jam](Tony-Hawks-Downhill-Jam) | `BXSE` | `comm-005` | `HIGH` | 3 | 2 | — | [Save map](Tony-Hawks-Downhill-Jam-Save-map) |
| [Tony Hawk's Pro Skater 2](Tony-Hawks-Pro-Skater-2) | `ATHE` | `—` | `HIGH` | 6 | 1 | `sum16_le@0x5e` (unver) | [Save map](Tony-Hawks-Pro-Skater-2-Save-map) |
| [Tony Hawk's Pro Skater 2](Tony-Hawks-Pro-Skater-2-ATHE) | `ATHE` | `—` | `HIGH` | 6 | 1 | `sum16_le@0x5e` (unver) | [Save map](Tony-Hawks-Pro-Skater-2-ATHE-Save-map) |
| [Tony Hawk's Pro Skater 3](Tony-Hawks-Pro-Skater-3) | `AT3F` | `comm-008` | `MEDIUM` | 7 | 6 | `sum32_le@0x0` (unver) | [Save map](Tony-Hawks-Pro-Skater-3-Save-map) |
| [Tony Hawk's Underground](Tony-Hawks-Underground) | `BTOE` | `comm-005` | `HIGH` | 4 | 2 | — | [Save map](Tony-Hawks-Underground-Save-map) |
| [Top Gear GT Championship](Top-Gear-GT-Championship) | `ATCE` | `comm-009` | `HIGH` | 6 | 1 | `sum32_le@0x0` (unver) | [Save map](Top-Gear-GT-Championship-Save-map) |
| [Top Spin 2](Top-Spin-2) | `B27P` | `comm-007` | `HIGH` | 3 | 2 | — | [Save map](Top-Spin-2-Save-map) |
| [Totally Spies!](Totally-Spies) | `BTUE` | `comm-003` | `HIGH` | 4 | 2 | — | [Save map](Totally-Spies-Save-map) |
| [Trollz - Hair Affair!](Trollz-Hair-Affair) | `BT6P` | `comm-004` | `HIGH` | 3 | 2 | — | [Save map](Trollz-Hair-Affair-Save-map) |
| [Tron 2.0 - Killer App](Tron-2-0-Killer-App) | `BTNP` | `comm-003` | `HIGH` | 3 | 2 | — | [Save map](Tron-2-0-Killer-App-Save-map) |
| [Turbo Turtle Adventure](Turbo-Turtle-Adventure) | `AK3E` | `comm-001` | `HIGH` | 4 | 2 | — | [Save map](Turbo-Turtle-Adventure-Save-map) |
| [Ultimate Beach Soccer](Ultimate-Beach-Soccer) | `AVEE` | `comm-007` | `HIGH` | 3 | 2 | — | [Save map](Ultimate-Beach-Soccer-Save-map) |
| [Ultimate Card Games](Ultimate-Card-Games) | `BUCE` | `comm-005` | `HIGH` | 3 | 2 | — | [Save map](Ultimate-Card-Games-Save-map) |
| [Ultimate Muscle - The Kinnikuman Legacy - The Path of the Superhero](Ultimate-Muscle-The-Kinnikuman-Legacy-The-Path-of-the-Superhero) | `AK2E` | `comm-002` | `HIGH` | 4 | 2 | — | [Save map](Ultimate-Muscle-The-Kinnikuman-Legacy-The-Path-of-the-Superhero-Save-map) |
| [Urbz, The - Sims in the City](Urbz-The-Sims-in-the-City) | `BOCE` | `comm-006` | `MEDIUM` | 25 | 7 | `sum16_le@0xe` (OK), `sum16_le@0x0` (OK) | [Save map](Urbz-The-Sims-in-the-City-Save-map) |
| [Virtual Kasparov](Virtual-Kasparov) | `AVKP` | `comm-042` | `HIGH` | 3 | 2 | — | [Save map](Virtual-Kasparov-Save-map) |
| [Wakeboarding Unleashed Featuring Shaun Murray](Wakeboarding-Unleashed-Featuring-Shaun-Murray) | `AWDE` | `comm-009` | `HIGH` | 3 | 2 | `sum16_le@0x18` (unver) | [Save map](Wakeboarding-Unleashed-Featuring-Shaun-Murray-Save-map) |
| [Wanko de Kururin! Wancle](Wanko-de-Kururin-Wancle) | `BWKJ` | `comm-018` | `HIGH` | 4 | 2 | — | [Save map](Wanko-de-Kururin-Wancle-Save-map) |
| [Wario Land 4](Wario-Land-4) | `AWAE` | `comm-047` | `HIGH` | 9 | 1 | `sum16_le@0x8fe` (unver) | [Save map](Wario-Land-4-Save-map) |
| [WarioWare - Twisted!](WarioWare-Twisted) | `RZWE` | `—` | `HIGH` | 6 | 1 | `sum16_le@0xffe` (unver) | [Save map](WarioWare-Twisted-Save-map) |
| [WarioWare, Inc. - Minigame Mania](WarioWare-Inc-Minigame-Mania) | `AZWP` | `—` | `MEDIUM` | 19 | 6 | `sum32_le@0x8` (OK) | [Save map](WarioWare-Inc-Minigame-Mania-Save-map) |
| [Whistle! - Dai-37-kai Tokyo-to Chuugakkou Sougou Taiiku Soccer Taikai](Whistle-Dai-37-kai-Tokyo-to-Chuugakkou-Sougou-Taiiku-Soccer-Taikai) | `A73J` | `comm-001` | `HIGH` | 4 | 2 | — | [Save map](Whistle-Dai-37-kai-Tokyo-to-Chuugakkou-Sougou-Taiiku-Soccer-Taikai-Save-map) |
| [Winter Sports](Winter-Sports) | `BWYP` | `—` | `HIGH` | 3 | 2 | — | [Save map](Winter-Sports-Save-map) |
| [WinX Club - Quest for the Codex](WinX-Club-Quest-for-the-Codex) | `BWVE` | `comm-004` | `HIGH` | 3 | 2 | — | [Save map](WinX-Club-Quest-for-the-Codex-Save-map) |
| [Wizardry Summoner](Wizardry-Summoner) | `AWZJ` | `comm-002` | `HIGH` | 4 | 2 | — | [Save map](Wizardry-Summoner-Save-map) |
| [World Advance Soccer - Shouri e no Michi](World-Advance-Soccer-Shouri-e-no-Michi) | `AASJ` | `—` | `HIGH` | 4 | 2 | — | [Save map](World-Advance-Soccer-Shouri-e-no-Michi-Save-map) |
| [X-Men - The Official Game](X-Men-The-Official-Game) | `B3XE` | `comm-007` | `HIGH` | 3 | 2 | — | [Save map](X-Men-The-Official-Game-Save-map) |
| [Yggdra Union - We'll Never Fight Alone](Yggdra-Union-Well-Never-Fight-Alone) | `BYUP` | `—` | `HIGH` | 4 | 2 | — | [Save map](Yggdra-Union-Well-Never-Fight-Alone-Save-map) |
| [Yu-Gi-Oh! - Destiny Board Traveler](Yu-Gi-Oh-Destiny-Board-Traveler) | `BYDP` | `comm-001` | `MEDIUM` | 13 | 4 | `custom@0x4006` (OK), `custom@0x7ffe` (OK) | [Save map](Yu-Gi-Oh-Destiny-Board-Traveler-Save-map) |
| [Yu-Gi-Oh! - Reshef of Destruction](Yu-Gi-Oh-Reshef-of-Destruction) | `AY8E` | `comm-002` | `MEDIUM` | 7 | 3 | `custom@0x401e` (OK), `custom@0x7ffe` (OK) | [Save map](Yu-Gi-Oh-Reshef-of-Destruction-Save-map) |
| [Yu-Gi-Oh! Double Pack](Yu-Gi-Oh-Double-Pack) | `BY2E` | `comm-002` | `HIGH` | 4 | 2 | — | [Save map](Yu-Gi-Oh-Double-Pack-Save-map) |
| [Yu-Gi-Oh! Duel Monsters 6 Expert 2](Yu-Gi-Oh-Duel-Monsters-6-Expert-2) | `AY6J` | `comm-014` | `HIGH` | 3 | 2 | — | [Save map](Yu-Gi-Oh-Duel-Monsters-6-Expert-2-Save-map) |
| [Yu-Gi-Oh! Duel Monsters 7 - Kettou Toshi Densetsu](Yu-Gi-Oh-Duel-Monsters-7-Kettou-Toshi-Densetsu) | `AY7J` | `comm-002` | `MEDIUM` | 16 | 4 | `sum16_le@0x401e` (OK), `sum16_le@0x7ffe` (OK) | [Save map](Yu-Gi-Oh-Duel-Monsters-7-Kettou-Toshi-Densetsu-Save-map) |
| [Yu-Gi-Oh! Duel Monsters GX - Mezase Duel King!](Yu-Gi-Oh-Duel-Monsters-GX-Mezase-Duel-King) | `BYGJ` | `comm-014` | `LOW` | 21 | 8 | `custom@0x0` (unver), `custom@0x0` (unver) | [Save map](Yu-Gi-Oh-Duel-Monsters-GX-Mezase-Duel-King-Save-map) |
| [Yuujou no Victory Goal 4v4 Arashi - Get the Goal!!](Yuujou-no-Victory-Goal-4v4-Arashi-Get-the-Goal) | `A4VJ` | `comm-001` | `HIGH` | 4 | 2 | — | [Save map](Yuujou-no-Victory-Goal-4v4-Arashi-Get-the-Goal-Save-map) |
| [Zapper - One Wicked Cricket!](Zapper-One-Wicked-Cricket) | `AZPE` | `comm-002` | `HIGH` | 4 | 2 | — | [Save map](Zapper-One-Wicked-Cricket-Save-map) |
| [Zatchbell! - Electric Arena](Zatchbell-Electric-Arena) | `A4GE` | `comm-002` | `HIGH` | 4 | 2 | — | [Save map](Zatchbell-Electric-Arena-Save-map) |
| [Zen-Nihon GT Senshuken](Zen-Nihon-GT-Senshuken) | `AGTJ` | `comm-009` | `HIGH` | 4 | 2 | — | [Save map](Zen-Nihon-GT-Senshuken-Save-map) |
| [Zoids - Legacy](Zoids-Legacy) | `AZ2E` | `comm-056` | `HIGH` | 2 | 1 | `sum16_le@0x8` (unver) | [Save map](Zoids-Legacy-Save-map) |
| [Zooo - Action Puzzle Game](Zooo-Action-Puzzle-Game) | `BMZP` | `comm-057` | `HIGH` | 4 | 2 | — | [Save map](Zooo-Action-Puzzle-Game-Save-map) |

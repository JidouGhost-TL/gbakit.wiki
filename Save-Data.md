# GBA Save Data (215 Mapped Formats)

Clean-room battery save (`.sav`) reverse-engineering index derived from real `.sav` binaries, paired emulator save states (`.ss`), and trace-guided Ghidra decompilation. Updated 2026-11-23 06:52 UTC.

> **Dynamic mGBA Counterfactual Fuzzing:** **0** independently verified checksum titles fuzzed (360f cold-boot 3-way counterfactual) — **0** enforced checksum rejection on unrepaired 1-bit corruption, **0** accepted & preserved the repaired 1-bit edit, **0** passed the strict 3-way counterfactual, and **0** produced an observable boot-screen visual delta.

| Game | Code | Community | Conf | Fields | Callers | Verified Checksum(s) | Save Map |
| --- | --- | --- | --- | ---: | ---: | --- | --- |
| [007 - NightFire](007-NightFire) | `A7OE` | `—` | `HIGH` | 4 | 2 | `sum16_le@0x7e` (OK) | [Save map](007-NightFire-Save-map) |
| [2 Games in 1 - Sonic Battle + Sonic Pinball Party](2-Games-in-1-Sonic-Battle-Sonic-Pinball-Party) | `BW6P` | `comm-016` | `HIGH` | 4 | 1 | `unknown@0x8000` (OK) | [Save map](2-Games-in-1-Sonic-Battle-Sonic-Pinball-Party-Save-map) |
| [Activision Anthology](Activision-Anthology) | `BAVE` | `comm-003` | `HIGH` | 2 | 1 | `unknown@0x0` (OK) | [Save map](Activision-Anthology-Save-map) |
| [Advance Guardian Heroes](Advance-Guardian-Heroes) | `BGCE` | `comm-001` | `HIGH` | 3 | 1 | `unknown@0x0` (OK) | [Save map](Advance-Guardian-Heroes-Save-map) |
| [Advance Wars](Advance-Wars) | `AWRP` | `comm-009` | `MEDIUM` | 13 | 2 | `sum8@0xf006` (unver), `xor8@0xf007` (OK) | [Save map](Advance-Wars-Save-map) |
| [Advance Wars 2 - Black Hole Rising](Advance-Wars-2-Black-Hole-Rising) | `AW2E` | `comm-009` | `MEDIUM` | 19 | 2 | `unknown@0xf004` (unver), `unknown@0xf006` (unver) | [Save map](Advance-Wars-2-Black-Hole-Rising-Save-map) |
| [Adventures of Jimmy Neutron Boy Genius, The - Attack of the Twonkies](Adventures-of-Jimmy-Neutron-Boy-Genius-The-Attack-of-the-Twonkies) | `BJYE` | `comm-023` | `MEDIUM` | 10 | 3 | `custom@0x24` (unver) | [Save map](Adventures-of-Jimmy-Neutron-Boy-Genius-The-Attack-of-the-Twonkies-Save-map) |
| [Aero the Acro-Bat](Aero-the-Acro-Bat) | `AAOE` | `comm-002` | `HIGH` | 2 | 1 | `unknown@0x0` (OK) | [Save map](Aero-the-Acro-Bat-Save-map) |
| [AGB Aging Cartridge](AGB-Aging-Cartridge) | `TCHK` | `comm-001` | `MEDIUM` | 5 | 3 | — | [Save map](AGB-Aging-Cartridge-Save-map) |
| [Aladdin](Aladdin) | `AJ6J` | `comm-076` | `HIGH` | 2 | 1 | `unknown@0x0` (OK) | [Save map](Aladdin-Save-map) |
| [Aladdin](Aladdin-BADE) | `BADE` | `comm-076` | `HIGH` | 5 | 1 | `sum16_le@0x1e` (unver) | [Save map](Aladdin-BADE-Save-map) |
| [Aladdin](Aladdin-BADE-2) | `BADE` | `comm-076` | `HIGH` | 5 | 1 | `sum16_le@0x1e` (unver) | [Save map](Aladdin-BADE-2-Save-map) |
| [Aladdin](Aladdin-BADP) | `BADP` | `comm-076` | `MEDIUM` | 15 | 7 | `sum8@0x20` (OK) | [Save map](Aladdin-BADP-Save-map) |
| [All-Star Baseball 2004](All-Star-Baseball-2004) | `ASNB` | `comm-009` | `MEDIUM` | 71 | 3 | `sum8@0xa` (OK), `sum8@0x1a` (OK) | [Save map](All-Star-Baseball-2004-Save-map) |
| [All-Star Baseball 2004](All-Star-Baseball-2004-AA3E) | `AA3E` | `comm-009` | `MEDIUM` | 27 | 3 | `sum16_le@0xa` (OK), `sum16_le@0x1a` (OK) | [Save map](All-Star-Baseball-2004-AA3E-Save-map) |
| [Arthur and the Invisibles](Arthur-and-the-Invisibles) | `B2NE` | `comm-003` | `MEDIUM` | 16 | 4 | `sum8@0x7` (OK), `sum8@0xf` (OK) | [Save map](Arthur-and-the-Invisibles-Save-map) |
| [Barnyard](Barnyard) | `BBYX` | `comm-003` | `MEDIUM` | 12 | 5 | `custom@0x198c` (OK), `custom@0xc` (unver) | [Save map](Barnyard-Save-map) |
| [Bionicle - Matoran Adventures](Bionicle-Matoran-Adventures) | `A5AE` | `—` | `MEDIUM` | 22 | 2 | `sum16_le@0x116` (OK) | [Save map](Bionicle-Matoran-Adventures-Save-map) |
| [Bionicle Heroes](Bionicle-Heroes) | `BIHP` | `comm-006` | `MEDIUM` | 20 | 5 | `sum16_le@0x10` (OK), `sum16_le@0x9e` (unver) | [Save map](Bionicle-Heroes-Save-map) |
| [Blender Bros.](Blender-Bros) | `ABRE` | `comm-010` | `MEDIUM` | 12 | 3 | `custom@0x8` (OK) | [Save map](Blender-Bros-Save-map) |
| [Bomberman Max 2 - Blue Advance](Bomberman-Max-2-Blue-Advance) | `AMHP` | `comm-079` | `MEDIUM` | 6 | 2 | `unknown@None` (unver) | [Save map](Bomberman-Max-2-Blue-Advance-Save-map) |
| [Bomberman Max 2 - Red Advance](Bomberman-Max-2-Red-Advance) | `AMYP` | `comm-079` | `MEDIUM` | 10 | 4 | `sum8@0xf` (OK) | [Save map](Bomberman-Max-2-Red-Advance-Save-map) |
| [Boulder Dash EX](Boulder-Dash-EX) | `ABDP` | `—` | `MEDIUM` | 11 | 2 | `sum32_le@0x14` (OK) | [Save map](Boulder-Dash-EX-Save-map) |
| [Bratz](Bratz) | `A2RE` | `comm-020` | `MEDIUM` | 18 | 3 | `sum8@0x1c` (unver), `sum8@0x194` (unver) | [Save map](Bratz-Save-map) |
| [Bratz - Rock Angelz](Bratz-Rock-Angelz) | `BRRE` | `comm-001` | `LOW` | 7 | 2 | `sum8@0x121` (OK) | [Save map](Bratz-Rock-Angelz-Save-map) |
| [Breath of Fire](Breath-of-Fire) | `ABFE` | `comm-067` | `HIGH` | 4 | 1 | `sum16_le@0x0` (unver) | [Save map](Breath-of-Fire-Save-map) |
| [Brother Bear](Brother-Bear) | `BBRE` | `comm-005` | `LOW` | 14 | 5 | `unknown@0x4` (OK), `unknown@0x4` (unver) | [Save map](Brother-Bear-Save-map) |
| [Carrera Power Slide](Carrera-Power-Slide) | `AEDP` | `comm-004` | `HIGH` | 15 | 4 | `custom@0x1` (OK), `crc32@0x3` (OK) | [Save map](Carrera-Power-Slide-Save-map) |
| [Cars](Cars) | `BCAE` | `comm-004` | `MEDIUM` | 5 | 2 | `sum16_le@0xd6` (OK) | [Save map](Cars-Save-map) |
| [Castlevania - Aria of Sorrow](Castlevania-Aria-of-Sorrow) | `A2CP` | `comm-048` | `LOW` | 5 | 4 | — | [Save map](Castlevania-Aria-of-Sorrow-Save-map) |
| [Castlevania - Byakuya no Concerto](Castlevania-Byakuya-no-Concerto) | `ACHJ` | `comm-048` | `MEDIUM` | 6 | 3 | — | [Save map](Castlevania-Byakuya-no-Concerto-Save-map) |
| [Castlevania - Circle of the Moon](Castlevania-Circle-of-the-Moon) | `AAME` | `comm-009` | `MEDIUM` | 5 | 3 | `sum8@0x9` (OK) | [Save map](Castlevania-Circle-of-the-Moon-Save-map) |
| [Castlevania - Harmony of Dissonance](Castlevania-Harmony-of-Dissonance) | `BCHE` | `comm-015` | `HIGH` | 6 | 1 | `sum32_le@0xc` (unver) | [Save map](Castlevania-Harmony-of-Dissonance-Save-map) |
| [Charlie and the Chocolate Factory](Charlie-and-the-Chocolate-Factory) | `BCFE` | `comm-029` | `MEDIUM` | 10 | 2 | `sum8@0x120` (OK) | [Save map](Charlie-and-the-Chocolate-Factory-Save-map) |
| [Cinderella - Magical Dreams](Cinderella-Magical-Dreams) | `BCDP` | `comm-020` | `MEDIUM` | 18 | 4 | `sum32_le@0x44` (OK) | [Save map](Cinderella-Magical-Dreams-Save-map) |
| [Crash Bandicoot Purple - Ripto's Rampage](Crash-Bandicoot-Purple-Riptos-Rampage) | `BD4E` | `comm-005` | `MEDIUM` | 23 | 6 | `crc16@0x7a` (OK) | [Save map](Crash-Bandicoot-Purple-Riptos-Rampage-Save-map) |
| [Crash of the Titans](Crash-of-the-Titans) | `BQCE` | `comm-006` | `MEDIUM` | 10 | 5 | `custom@0x16` (OK), `custom@0xb6` (unver) | [Save map](Crash-of-the-Titans-Save-map) |
| [Croket! 4 - Bank no Mori no Mamorigami](Croket-4-Bank-no-Mori-no-Mamorigami) | `BK4J` | `comm-001` | `LOW` | 10 | 2 | `unknown@0x7f` (unver) | [Save map](Croket-4-Bank-no-Mori-no-Mamorigami-Save-map) |
| [Danny Phantom - The Ultimate Enemy](Danny-Phantom-The-Ultimate-Enemy) | `BUEE` | `comm-001` | `MEDIUM` | 15 | 3 | `sum8@0x172` (OK) | [Save map](Danny-Phantom-The-Ultimate-Enemy-Save-map) |
| [Diadroids World - Evil Teikoku no Yabou](Diadroids-World-Evil-Teikoku-no-Yabou) | `ADDJ` | `—` | `MEDIUM` | 10 | 4 | `sum16_le@0x228` (OK) | [Save map](Diadroids-World-Evil-Teikoku-no-Yabou-Save-map) |
| [Diddy Kong Pilot](Diddy-Kong-Pilot) | `RARE` | `comm-002` | `MEDIUM` | 11 | 2 | `custom@0xfe` (unver) | [Save map](Diddy-Kong-Pilot-Save-map) |
| [Digimon - Battle Spirit](Digimon-Battle-Spirit) | `A8SP` | `comm-011` | `MEDIUM` | 21 | 3 | `sum8@0xcf` (OK) | [Save map](Digimon-Battle-Spirit-Save-map) |
| [Digimon - Battle Spirit 2](Digimon-Battle-Spirit-2) | `BDSP` | `comm-011` | `MEDIUM` | 10 | 6 | `sum32_le@0x88` (OK) | [Save map](Digimon-Battle-Spirit-2-Save-map) |
| [Disney Sports - Basketball](Disney-Sports-Basketball) | `A2AE` | `comm-009` | `MEDIUM` | 17 | 3 | `unknown@0x10` (unver) | [Save map](Disney-Sports-Basketball-Save-map) |
| [Disney Sports - Snowboarding](Disney-Sports-Snowboarding) | `A5DE` | `comm-009` | `MEDIUM` | 13 | 1 | `unknown@0x0` (unver), `unknown@0x146` (unver) | [Save map](Disney-Sports-Snowboarding-Save-map) |
| [DK - King of Swing](DK-King-of-Swing) | `BBKP` | `comm-001` | `MEDIUM` | 11 | 3 | `sum32_le@0x341c` (OK) | [Save map](DK-King-of-Swing-Save-map) |
| [Donkey Kong Country](Donkey-Kong-Country) | `A5NE` | `comm-002` | `HIGH` | 5 | 1 | `sum16_le@0x7e` (unver) | [Save map](Donkey-Kong-Country-Save-map) |
| [Donkey Kong Country 2](Donkey-Kong-Country-2) | `B2DE` | `comm-002` | `HIGH` | 6 | 1 | `sum16_le@0x7fe` (unver) | [Save map](Donkey-Kong-Country-2-Save-map) |
| [Donkey Kong Country 3](Donkey-Kong-Country-3) | `BDQE` | `comm-002` | `HIGH` | 6 | 1 | `sum16_le@0x9e` (unver) | [Save map](Donkey-Kong-Country-3-Save-map) |
| [Dragon Ball Z - Bukuu Tougeki](Dragon-Ball-Z-Bukuu-Tougeki) | `AZJJ` | `—` | `LOW` | 16 | 2 | `unknown@0xc` (unver) | [Save map](Dragon-Ball-Z-Bukuu-Tougeki-Save-map) |
| [Dragon Ball Z - Buu's Fury](Dragon-Ball-Z-Buus-Fury) | `BDBE` | `comm-003` | `HIGH` | 5 | 1 | `sum16_le@0x7e` (unver) | [Save map](Dragon-Ball-Z-Buus-Fury-Save-map) |
| [Dragon Ball Z - The Legacy of Goku II](Dragon-Ball-Z-The-Legacy-of-Goku-II-B2LE) | `B2LE` | `comm-003` | `HIGH` | 5 | 1 | `sum16_le@0x7e` (unver) | [Save map](Dragon-Ball-Z-The-Legacy-of-Goku-II-B2LE-Save-map) |
| [Dragon Ball Z - The Legacy of Goku II](Dragon-Ball-Z-The-Legacy-of-Goku-II-ALFP) | `ALFP` | `comm-024` | `LOW` | 3 | 2 | `custom@0x0` (unver) | [Save map](Dragon-Ball-Z-The-Legacy-of-Goku-II-ALFP-Save-map) |
| [Driv3r](Driv3r) | `B3RE` | `comm-003` | `MEDIUM` | 8 | 2 | `sum8@0x0` (OK) | [Save map](Driv3r-Save-map) |
| [Duel Masters - Sempai Legends](Duel-Masters-Sempai-Legends) | `AA9E` | `comm-003` | `MEDIUM` | 25 | 3 | `custom@0x0` (OK) | [Save map](Duel-Masters-Sempai-Legends-Save-map) |
| [Eragon](Eragon) | `BENP` | `comm-006` | `MEDIUM` | 13 | 3 | `custom@0xe` (OK), `custom@-0x1` (unver) | [Save map](Eragon-Save-map) |
| [ESPN X-Games Skateboarding](ESPN-X-Games-Skateboarding) | `AXSP` | `comm-004` | `MEDIUM` | 15 | 3 | `sum32@0x8` (unver), `custom@0x0` (unver) | [Save map](ESPN-X-Games-Skateboarding-Save-map) |
| [EZ-Talk - Shokyuu Hen 1](EZ-Talk-Shokyuu-Hen-1) | `A22J` | `comm-011` | `MEDIUM` | 7 | 2 | `unknown@0x28` (unver) | [Save map](EZ-Talk-Shokyuu-Hen-1-Save-map) |
| [F-Zero - Falcon Densetsu](F-Zero-Falcon-Densetsu) | `BFZJ` | `comm-011` | `MEDIUM` | 19 | 7 | `sum8@0x0` (OK), `sum8@0x8` (OK) | [Save map](F-Zero-Falcon-Densetsu-Save-map) |
| [Field of Nine - Digital Edition 2001](Field-of-Nine-Digital-Edition-2001) | `AF9J` | `—` | `HIGH` | 29 | 5 | `crc16@0x0` (OK) | [Save map](Field-of-Nine-Digital-Edition-2001-Save-map) |
| [Final Fantasy I & II - Dawn of Souls](Final-Fantasy-I-and-II-Dawn-of-Souls) | `BFFE` | `—` | `HIGH` | 5 | 1 | `zero_sum8@0x1f` (unver) | [Save map](Final-Fantasy-I-and-II-Dawn-of-Souls-Save-map) |
| [Final Fantasy I & II - Dawn of Souls](Final-Fantasy-I-and-II-Dawn-of-Souls-BFFE) | `BFFE` | `—` | `HIGH` | 5 | 1 | `sum32_le@0x10` (unver) | [Save map](Final-Fantasy-I-and-II-Dawn-of-Souls-BFFE-Save-map) |
| [Final Fantasy IV Advance](Final-Fantasy-IV-Advance) | `BZ4E` | `—` | `HIGH` | 8 | 1 | `sum16_le@0x17fe` (unver) | [Save map](Final-Fantasy-IV-Advance-Save-map) |
| [Final Fantasy Tactics Advance](Final-Fantasy-Tactics-Advance) | `AFXE` | `comm-002` | `HIGH` | 2 | 1 | `unknown@0x0` (unver) | [Save map](Final-Fantasy-Tactics-Advance-Save-map) |
| [Final Fantasy V Advance](Final-Fantasy-V-Advance) | `BZ5E` | `—` | `HIGH` | 7 | 1 | `sum16_le@0x17fe` (unver) | [Save map](Final-Fantasy-V-Advance-Save-map) |
| [Final Fantasy VI Advance](Final-Fantasy-VI-Advance) | `BZ6E` | `—` | `HIGH` | 7 | 1 | `sum16_le@0x17fe` (unver) | [Save map](Final-Fantasy-VI-Advance-Save-map) |
| [Final Fight One](Final-Fight-One) | `AFFE` | `—` | `MEDIUM` | 15 | 4 | `sum16_le@0xf8` (OK) | [Save map](Final-Fight-One-Save-map) |
| [Fire Emblem](Fire-Emblem) | `AE7E` | `—` | `HIGH` | 9 | 1 | `sum16_le@0x1ffe` (unver) | [Save map](Fire-Emblem-Save-map) |
| [Fire Emblem - Rekka no Ken](Fire-Emblem-Rekka-no-Ken) | `AFEJ` | `comm-009` | `MEDIUM` | 26 | 6 | `custom@0x60` (OK), `custom@0x7098` (OK) | [Save map](Fire-Emblem-Rekka-no-Ken-Save-map) |
| [Fire Emblem - The Sacred Stones](Fire-Emblem-The-Sacred-Stones) | `BE8E` | `—` | `HIGH` | 21 | 1 | `sum16_le@0x1ffe` (unver) | [Save map](Fire-Emblem-The-Sacred-Stones-Save-map) |
| [Franklin the Turtle](Franklin-the-Turtle) | `BFKP` | `comm-006` | `LOW` | 7 | 2 | `unknown@0x0` (unver) | [Save map](Franklin-the-Turtle-Save-map) |
| [Franklin's Great Adventures](Franklins-Great-Adventures) | `BFLP` | `comm-006` | `MEDIUM` | 4 | 2 | `sum8@0x4` (unver) | [Save map](Franklins-Great-Adventures-Save-map) |
| [Galidor - Defenders of the Outer Dimension](Galidor-Defenders-of-the-Outer-Dimension) | `AG8E` | `comm-004` | `MEDIUM` | 23 | 7 | `sum16_le@0x1` (OK) | [Save map](Galidor-Defenders-of-the-Outer-Dimension-Save-map) |
| [Game & Watch Gallery 4](Game-and-Watch-Gallery-4) | `AQWE` | `comm-011` | `MEDIUM` | 20 | 5 | `custom@0xe` (OK) | [Save map](Game-and-Watch-Gallery-4-Save-map) |
| [Golden Sun](Golden-Sun) | `AGSE` | `comm-046` | `LOW` | 0 | 2 | — | [Save map](Golden-Sun-Save-map) |
| [Golden Sun - The Lost Age](Golden-Sun-The-Lost-Age) | `ALVE` | `comm-002` | `HIGH` | 4 | 1 | `sum32_le@0x2ff0` (unver) | [Save map](Golden-Sun-The-Lost-Age-Save-map) |
| [Golden Sun - The Lost Age](Golden-Sun-The-Lost-Age-AGFE) | `AGFE` | `comm-046` | `HIGH` | 4 | 1 | `sum32_le@0x2ff0` (unver) | [Save map](Golden-Sun-The-Lost-Age-AGFE-Save-map) |
| [Gunstar Super Heroes](Gunstar-Super-Heroes) | `BHGE` | `comm-001` | `HIGH` | 5 | 1 | `sum16_le@0x3e` (unver) | [Save map](Gunstar-Super-Heroes-Save-map) |
| [Gunstar Super Heroes](Gunstar-Super-Heroes-BHGE) | `BHGE` | `comm-001` | `HIGH` | 5 | 1 | `sum16_le@0x3e` (unver) | [Save map](Gunstar-Super-Heroes-BHGE-Save-map) |
| [Hamtaro - Ham-Ham Games](Hamtaro-Ham-Ham-Games) | `B85A` | `comm-001` | `MEDIUM` | 15 | 4 | `sum16_le@0x208` (unver) | [Save map](Hamtaro-Ham-Ham-Games-Save-map) |
| [Hamtaro - Ham-Ham Heartbreak](Hamtaro-Ham-Ham-Heartbreak) | `AH3P` | `—` | `MEDIUM` | 11 | 2 | `custom@0x6` (OK) | [Save map](Hamtaro-Ham-Ham-Heartbreak-Save-map) |
| [Hamtaro - Rainbow Rescue](Hamtaro-Rainbow-Rescue) | `A84E` | `comm-001` | `MEDIUM` | 21 | 3 | `sum32_le@0x3ffc` (OK) | [Save map](Hamtaro-Rainbow-Rescue-Save-map) |
| [Happy Feet](Happy-Feet) | `BH3P` | `comm-015` | `MEDIUM` | 16 | 4 | `sum16_le@0x6` (OK), `sum16_le@0x0` (OK) | [Save map](Happy-Feet-Save-map) |
| [Harry Potter and the Chamber of Secrets](Harry-Potter-and-the-Chamber-of-Secrets) | `A7HE` | `comm-004` | `MEDIUM` | 12 | 2 | `custom@0x0` (unver) | [Save map](Harry-Potter-and-the-Chamber-of-Secrets-Save-map) |
| [Harry Potter and the Order of the Phoenix](Harry-Potter-and-the-Order-of-the-Phoenix) | `BJXE` | `comm-006` | `MEDIUM` | 6 | 3 | `custom@0x1fa` (OK), `unknown@0x1fe` (unver) | [Save map](Harry-Potter-and-the-Order-of-the-Phoenix-Save-map) |
| [Harry Potter and the Prisoner of Azkaban](Harry-Potter-and-the-Prisoner-of-Azkaban) | `BHTE` | `comm-006` | `MEDIUM` | 14 | 8 | `custom@0xe` (OK), `custom@0x36` (OK) | [Save map](Harry-Potter-and-the-Prisoner-of-Azkaban-Save-map) |
| [Harry Potter and the Sorcerer's Stone](Harry-Potter-and-the-Sorcerers-Stone) | `AHRE` | `comm-004` | `MEDIUM` | 5 | 4 | `sum8@0x8` (OK) | [Save map](Harry-Potter-and-the-Sorcerers-Stone-Save-map) |
| [Harvest Moon - Friends of Mineral Town](Harvest-Moon-Friends-of-Mineral-Town) | `A4OH` | `—` | `HIGH` | 6 | 1 | `sum32_le@0xffc` (unver) | [Save map](Harvest-Moon-Friends-of-Mineral-Town-Save-map) |
| [Harvest Moon - Friends of Mineral Town](Harvest-Moon-Friends-of-Mineral-Town-A4NE) | `A4NE` | `comm-009` | `MEDIUM` | 4 | 3 | `unknown@0x0` (unver) | [Save map](Harvest-Moon-Friends-of-Mineral-Town-A4NE-Save-map) |
| [Harvest Moon - More Friends of Mineral Town](Harvest-Moon-More-Friends-of-Mineral-Town) | `BFGE` | `comm-009` | `HIGH` | 4 | 1 | `unknown@0x0` (unver) | [Save map](Harvest-Moon-More-Friends-of-Mineral-Town-Save-map) |
| [Harvest Moon - More Friends of Mineral Town](Harvest-Moon-More-Friends-of-Mineral-Town-BFGE) | `BFGE` | `comm-009` | `HIGH` | 5 | 1 | `sum32_le@0xffc` (unver) | [Save map](Harvest-Moon-More-Friends-of-Mineral-Town-BFGE-Save-map) |
| [Hatena Satena](Hatena-Satena) | `AHSJ` | `—` | `MEDIUM` | 19 | 7 | `custom@0x7dc6` (OK), `custom@0x7f7a` (OK) | [Save map](Hatena-Satena-Save-map) |
| [Hoshi no Kirby - Yume no Izumi Deluxe](Hoshi-no-Kirby-Yume-no-Izumi-Deluxe) | `A7KJ` | `—` | `LOW` | 6 | 0 | `unknown@0x270` (unver) | [Save map](Hoshi-no-Kirby-Yume-no-Izumi-Deluxe-Save-map) |
| [I Spy Challenger!](I-Spy-Challenger) | `A4CE` | `—` | `MEDIUM` | 16 | 8 | `sum8@0x1a6` (OK) | [Save map](I-Spy-Challenger-Save-map) |
| [Ice Age 2 - The Meltdown](Ice-Age-2-The-Meltdown) | `BIAP` | `comm-006` | `MEDIUM` | 12 | 6 | `custom@0x8` (OK), `custom@0x36` (unver) | [Save map](Ice-Age-2-The-Meltdown-Save-map) |
| [Jikkyou World Soccer Pocket 2](Jikkyou-World-Soccer-Pocket-2) | `AJKJ` | `comm-009` | `LOW` | 5 | 1 | — | [Save map](Jikkyou-World-Soccer-Pocket-2-Save-map) |
| [Jurassic Park III - Dino Attack](Jurassic-Park-III-Dino-Attack) | `AJQP` | `—` | `HIGH` | 16 | 3 | `sum32_le@0x1f8` (OK), `custom@0x1fc` (OK) | [Save map](Jurassic-Park-III-Dino-Attack-Save-map) |
| [Karnaaj Rally](Karnaaj-Rally) | `AYKE` | `—` | `LOW` | 2 | 0 | — | [Save map](Karnaaj-Rally-Save-map) |
| [Kingdom Hearts - Chain of Memories](Kingdom-Hearts-Chain-of-Memories) | `B8CE` | `comm-001` | `LOW` | 0 | 2 | — | [Save map](Kingdom-Hearts-Chain-of-Memories-Save-map) |
| [Kirby & The Amazing Mirror](Kirby-and-The-Amazing-Mirror) | `B8KE` | `comm-016` | `HIGH` | 4 | 1 | `sum16_le@0x0` (unver) | [Save map](Kirby-and-The-Amazing-Mirror-Save-map) |
| [Kirby & The Amazing Mirror](Kirby-and-The-Amazing-Mirror-B8KE) | `B8KE` | `comm-016` | `HIGH` | 6 | 1 | `triple_sum16_complement@0x0` (unver) | [Save map](Kirby-and-The-Amazing-Mirror-B8KE-Save-map) |
| [Kirby - Nightmare in Dream Land](Kirby-Nightmare-in-Dream-Land) | `A7KE` | `—` | `HIGH` | 11 | 1 | `sum16_le@0x272` (unver) | [Save map](Kirby-Nightmare-in-Dream-Land-Save-map) |
| [Klonoa - Empire of Dreams](Klonoa-Empire-of-Dreams) | `BKTE` | `comm-001` | `HIGH` | 5 | 1 | `sum16_le@0xe` (unver) | [Save map](Klonoa-Empire-of-Dreams-Save-map) |
| [Kouchuu Ouja Mushiking - Greatest Champion e no Michi](Kouchuu-Ouja-Mushiking-Greatest-Champion-e-no-Michi) | `BK6J` | `comm-001` | `LOW` | 7 | 0 | — | [Save map](Kouchuu-Ouja-Mushiking-Greatest-Champion-e-no-Michi-Save-map) |
| [Koukou Juken Advance Series Eigo Koubun Hen - 26 Units Shuuroku](Koukou-Juken-Advance-Series-Eigo-Koubun-Hen-26-Units-Shuuroku) | `A54J` | `comm-011` | `MEDIUM` | 6 | 4 | `unknown@0x0` (unver) | [Save map](Koukou-Juken-Advance-Series-Eigo-Koubun-Hen-26-Units-Shuuroku-Save-map) |
| [Koukou Juken Advance Series Eijukugo Hen - 650 Phrases Shuuroku](Koukou-Juken-Advance-Series-Eijukugo-Hen-650-Phrases-Shuuroku) | `A53J` | `comm-011` | `LOW` | 5 | 2 | `unknown@0x0` (unver) | [Save map](Koukou-Juken-Advance-Series-Eijukugo-Hen-650-Phrases-Shuuroku-Save-map) |
| [Koukou Juken Advance Series Eitango Hen - 2000 Words Shuuroku](Koukou-Juken-Advance-Series-Eitango-Hen-2000-Words-Shuuroku) | `A52J` | `comm-011` | `MEDIUM` | 4 | 2 | `unknown@0x0` (unver) | [Save map](Koukou-Juken-Advance-Series-Eitango-Hen-2000-Words-Shuuroku-Save-map) |
| [Legend of Spyro, The - A New Beginning](Legend-of-Spyro-The-A-New-Beginning) | `B3YP` | `comm-003` | `MEDIUM` | 36 | 7 | `custom@0x8` (OK), `custom@0x788` (OK) | [Save map](Legend-of-Spyro-The-A-New-Beginning-Save-map) |
| [Legend of Spyro, The - The Eternal Night](Legend-of-Spyro-The-The-Eternal-Night) | `BU7P` | `comm-006` | `MEDIUM` | 15 | 6 | `custom@0xe` (OK), `custom@0x4e` (OK) | [Save map](Legend-of-Spyro-The-The-Eternal-Night-Save-map) |
| [Legend of Zelda, The - A Link to the Past & Four Swords](Legend-of-Zelda-The-A-Link-to-the-Past-and-Four-Swords) | `AZLE` | `comm-001` | `HIGH` | 8 | 1 | — | [Save map](Legend-of-Zelda-The-A-Link-to-the-Past-and-Four-Swords-Save-map) |
| [Legend of Zelda, The - A Link to the Past & Four Swords](Legend-of-Zelda-The-A-Link-to-the-Past-and-Four-Swords-AZLP) | `AZLP` | `comm-001` | `MEDIUM` | 16 | 4 | `custom@0x0` (unver), `unknown@0x0` (unver) | [Save map](Legend-of-Zelda-The-A-Link-to-the-Past-and-Four-Swords-AZLP-Save-map) |
| [LEGO Star Wars - The Video Game](LEGO-Star-Wars-The-Video-Game) | `BLWE` | `comm-006` | `MEDIUM` | 18 | 5 | `sum16_le@0xe` (OK), `sum16_le@0xae` (unver) | [Save map](LEGO-Star-Wars-The-Video-Game-Save-map) |
| [Lemony Snicket's A Series of Unfortunate Events](Lemony-Snickets-A-Series-of-Unfortunate-Events) | `BLYX` | `comm-006` | `MEDIUM` | 14 | 4 | `sum16_le@0xe` (OK), `sum16_le@0x9e` (unver) | [Save map](Lemony-Snickets-A-Series-of-Unfortunate-Events-Save-map) |
| [Lord of the Rings, The - The Third Age](Lord-of-the-Rings-The-The-Third-Age) | `B3AE` | `comm-006` | `LOW` | 10 | 0 | `unknown@0x0` (unver) | [Save map](Lord-of-the-Rings-The-The-Third-Age-Save-map) |
| [Lord of the Rings, The - The Two Towers](Lord-of-the-Rings-The-The-Two-Towers) | `ALPE` | `comm-004` | `MEDIUM` | 13 | 3 | `sum16_le@0x18` (OK), `sum16_le@0x90` (OK) | [Save map](Lord-of-the-Rings-The-The-Two-Towers-Save-map) |
| [Magical Quest 3 Starring Mickey & Donald](Magical-Quest-3-Starring-Mickey-and-Donald) | `BMQE` | `comm-040` | `LOW` | 4 | 2 | — | [Save map](Magical-Quest-3-Starring-Mickey-and-Donald-Save-map) |
| [Magical Quest Starring Mickey & Minnie](Magical-Quest-Starring-Mickey-and-Minnie) | `A3MP` | `—` | `MEDIUM` | 9 | 2 | `sum16_le@0x7e` (unver) | [Save map](Magical-Quest-Starring-Mickey-and-Minnie-Save-map) |
| [Mario & Luigi - Superstar Saga](Mario-and-Luigi-Superstar-Saga) | `A88E` | `comm-001` | `LOW` | 4 | 3 | — | [Save map](Mario-and-Luigi-Superstar-Saga-Save-map) |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGU) | `BMGU` | `comm-046` | `MEDIUM` | 14 | 2 | `sum16_le@0x2` (OK) | [Save map](Mario-Golf-Advance-Tour-BMGU-Save-map) |
| [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGE) | `BMGE` | `comm-046` | `HIGH` | 4 | 1 | `sum16_le@0x2` (OK) | [Save map](Mario-Golf-Advance-Tour-BMGE-Save-map) |
| [Mario Party Advance](Mario-Party-Advance) | `B8ME` | `comm-001` | `HIGH` | 6 | 1 | `sum16_le@0xffe` (unver) | [Save map](Mario-Party-Advance-Save-map) |
| [Mario Pinball Land](Mario-Pinball-Land) | `BMVE` | `—` | `MEDIUM` | 15 | 4 | `sum32_le@0x94` (unver), `sum32_le@0x1f4` (unver) | [Save map](Mario-Pinball-Land-Save-map) |
| [Mario Tennis - Power Tour](Mario-Tennis-Power-Tour-BTME) | `BTME` | `comm-046` | `HIGH` | 4 | 1 | `sum16_le@0x2` (OK) | [Save map](Mario-Tennis-Power-Tour-BTME-Save-map) |
| [Mario vs. Donkey Kong](Mario-vs-Donkey-Kong) | `BM5E` | `—` | `HIGH` | 5 | 1 | `sum16_le@0xffe` (unver) | [Save map](Mario-vs-Donkey-Kong-Save-map) |
| [Matantei Loki Ragnarok - Gensou no Labyrinth](Matantei-Loki-Ragnarok-Gensou-no-Labyrinth) | `BMRJ` | `comm-002` | `MEDIUM` | 10 | 5 | `custom@0x8e` (unver) | [Save map](Matantei-Loki-Ragnarok-Gensou-no-Labyrinth-Save-map) |
| [Meet the Robinsons](Meet-the-Robinsons) | `BRHP` | `comm-001` | `MEDIUM` | 14 | 5 | `custom@0x54` (OK) | [Save map](Meet-the-Robinsons-Save-map) |
| [Megaman - Battle Network 4 - Red Sun](Megaman-Battle-Network-4-Red-Sun) | `B4WE` | `comm-001` | `HIGH` | 6 | 1 | `sum32_offset16@0x34` (unver) | [Save map](Megaman-Battle-Network-4-Red-Sun-Save-map) |
| [Megaman - Battle Network 4 - Red Sun](Megaman-Battle-Network-4-Red-Sun-B4WE) | `B4WE` | `comm-001` | `HIGH` | 5 | 1 | `sum32_le@0x34` (unver) | [Save map](Megaman-Battle-Network-4-Red-Sun-B4WE-Save-map) |
| [Megaman Zero](Megaman-Zero) | `AZCE` | `comm-021` | `HIGH` | 5 | 1 | `sum32_le@0x4` (unver) | [Save map](Megaman-Zero-Save-map) |
| [Megaman Zero 2](Megaman-Zero-2) | `A62E` | `comm-021` | `HIGH` | 4 | 1 | `sum32_le@0x4` (unver) | [Save map](Megaman-Zero-2-Save-map) |
| [Megaman Zero 2](Megaman-Zero-2-A62E) | `A62E` | `comm-021` | `HIGH` | 4 | 1 | `sum32_le@0x4` (unver) | [Save map](Megaman-Zero-2-A62E-Save-map) |
| [Megaman Zero 3](Megaman-Zero-3) | `BZ3E` | `comm-021` | `HIGH` | 4 | 1 | `sum32_le@0x4` (unver) | [Save map](Megaman-Zero-3-Save-map) |
| [Megaman Zero 3](Megaman-Zero-3-BZ3E) | `BZ3E` | `comm-021` | `HIGH` | 5 | 1 | `sum32_le@0x4` (unver) | [Save map](Megaman-Zero-3-BZ3E-Save-map) |
| [Megaman Zero 4](Megaman-Zero-4) | `B4ZE` | `comm-021` | `HIGH` | 4 | 1 | `sum32_le@0x4` (unver) | [Save map](Megaman-Zero-4-Save-map) |
| [Metroid - Zero Mission](Metroid-Zero-Mission-BMXP) | `BMXP` | `comm-047` | `MEDIUM` | 15 | 3 | `sum32_le@0x0` (OK), `xor8@0x4` (OK) | [Save map](Metroid-Zero-Mission-BMXP-Save-map) |
| [Metroid - Zero Mission](Metroid-Zero-Mission-BMXE-2) | `BMXE` | `comm-047` | `HIGH` | 5 | 1 | `sum32_with_complement@0x10` (unver) | [Save map](Metroid-Zero-Mission-BMXE-2-Save-map) |
| [Metroid - Zero Mission](Metroid-Zero-Mission-BMXP-2) | `BMXP` | `comm-047` | `MEDIUM` | 18 | 3 | `custom@0x0` (OK), `custom@0x6d40` (OK) | [Save map](Metroid-Zero-Mission-BMXP-2-Save-map) |
| [Metroid Fusion](Metroid-Fusion) | `AMTE` | `comm-047` | `HIGH` | 6 | 1 | `sum32_with_complement@0x10` (unver) | [Save map](Metroid-Fusion-Save-map) |
| [Metroid Fusion](Metroid-Fusion-AMTP) | `AMTP` | `comm-047` | `LOW` | 8 | 2 | `sum32_le@0x7040` (unver) | [Save map](Metroid-Fusion-AMTP-Save-map) |
| [Metroid Fusion](Metroid-Fusion-METJ) | `METJ` | `comm-047` | `MEDIUM` | 14 | 2 | `sum32_le@0x0` (OK) | [Save map](Metroid-Fusion-METJ-Save-map) |
| [Mini Moni. - Mika no Happy Morning Chatty](Mini-Moni-Mika-no-Happy-Morning-Chatty) | `AHCJ` | `comm-011` | `MEDIUM` | 8 | 2 | — | [Save map](Mini-Moni-Mika-no-Happy-Morning-Chatty-Save-map) |
| [Minna de Puyo Puyo](Minna-de-Puyo-Puyo) | `APYJ` | `comm-002` | `MEDIUM` | 15 | 1 | `unknown@0xc` (unver), `unknown@0xe` (unver) | [Save map](Minna-de-Puyo-Puyo-Save-map) |
| [Minna no Shiiku Series 1 - Boku no Kabutomushi](Minna-no-Shiiku-Series-1-Boku-no-Kabutomushi) | `AB7J` | `comm-009` | `MEDIUM` | 5 | 2 | `sum8@0x3033` (OK) | [Save map](Minna-no-Shiiku-Series-1-Boku-no-Kabutomushi-Save-map) |
| [Monster Rancher Advance](Monster-Rancher-Advance) | `AMFE` | `comm-058` | `HIGH` | 5 | 1 | `sum32_le@0x10` (unver) | [Save map](Monster-Rancher-Advance-Save-map) |
| [Mother 1+2](Mother-1-2) | `A2UJ` | `—` | `MEDIUM` | 9 | 3 | `sum32_le@0x7f08` (OK), `sum32_le@0x7f18` (OK) | [Save map](Mother-1-2-Save-map) |
| [Mother 3](Mother-3) | `A3UJ` | `comm-009` | `HIGH` | 17 | 1 | `sum16_le@0x4ffe` (unver) | [Save map](Mother-3-Save-map) |
| [Next Generation Tennis](Next-Generation-Tennis) | `ATXP` | `comm-008` | `MEDIUM` | 25 | 3 | `custom@0x0` (OK), `custom@0x4` (OK) | [Save map](Next-Generation-Tennis-Save-map) |
| [Payback](Payback) | `BPKP` | `—` | `MEDIUM` | 14 | 6 | `custom@0x8` (OK) | [Save map](Payback-Save-map) |
| [Penny Racers](Penny-Racers) | `AQAP` | `comm-011` | `MEDIUM` | 15 | 5 | `unknown@0x0` (unver) | [Save map](Penny-Racers-Save-map) |
| [Phalanx](Phalanx) | `APXP` | `comm-035` | `MEDIUM` | 9 | 4 | `sum16_le@0x0` (unver), `sum16_le@0x0` (unver) | [Save map](Phalanx-Save-map) |
| [Pinball of the Dead, The](Pinball-of-the-Dead-The) | `APDP` | `comm-002` | `MEDIUM` | 12 | 2 | `custom@-0x1` (unver), `unknown@0xb` (unver) | [Save map](Pinball-of-the-Dead-The-Save-map) |
| [Pirates of the Caribbean - Dead Man's Chest](Pirates-of-the-Caribbean-Dead-Mans-Chest) | `B8QE` | `comm-006` | `MEDIUM` | 15 | 5 | `custom@0x16` (OK), `custom@0x106` (unver) | [Save map](Pirates-of-the-Caribbean-Dead-Mans-Chest-Save-map) |
| [Pokemon - Emerald Version](Pokemon-Emerald-Version) | `BPEE` | `—` | `HIGH` | 2 | 1 | `sum32_fold16@0xff6` (unver) | [Save map](Pokemon-Emerald-Version-Save-map) |
| [Pokemon - FireRed Version](Pokemon-FireRed-Version) | `BPRE` | `comm-016` | `HIGH` | 8 | 1 | `sum32_fold16@0xff6` (unver) | [Save map](Pokemon-FireRed-Version-Save-map) |
| [Pokemon - LeafGreen Version](Pokemon-LeafGreen-Version) | `BPGE` | `comm-016` | `HIGH` | 2 | 1 | `sum32_fold16@0xff6` (unver) | [Save map](Pokemon-LeafGreen-Version-Save-map) |
| [Pokemon - Ruby Version](Pokemon-Ruby-Version) | `AXVE` | `—` | `HIGH` | 2 | 1 | `sum32_fold16@0xff6` (unver) | [Save map](Pokemon-Ruby-Version-Save-map) |
| [Pokemon - Sapphire Version](Pokemon-Sapphire-Version) | `AXPE` | `—` | `HIGH` | 2 | 1 | `sum32_fold16@0xff6` (unver) | [Save map](Pokemon-Sapphire-Version-Save-map) |
| [Pokemon Mystery Dungeon - Red Rescue Team](Pokemon-Mystery-Dungeon-Red-Rescue-Team) | `B24E` | `comm-001` | `HIGH` | 15 | 1 | `sum32_le@0x3ffc` (unver) | [Save map](Pokemon-Mystery-Dungeon-Red-Rescue-Team-Save-map) |
| [Pokemon Pinball - Ruby & Sapphire](Pokemon-Pinball-Ruby-and-Sapphire-BPPE) | `BPPE` | `comm-011` | `HIGH` | 7 | 1 | `sum32_le@0x1ffc` (unver) | [Save map](Pokemon-Pinball-Ruby-and-Sapphire-BPPE-Save-map) |
| [Polarium Advance](Polarium-Advance) | `BIIE` | `comm-002` | `LOW` | 10 | 0 | — | [Save map](Polarium-Advance-Save-map) |
| [Premier Action Soccer](Premier-Action-Soccer) | `BAQP` | `comm-006` | `MEDIUM` | 6 | 2 | `unknown@0x1ffc` (unver) | [Save map](Premier-Action-Soccer-Save-map) |
| [Puyo Puyo Fever](Puyo-Puyo-Fever) | `BPFJ` | `comm-001` | `MEDIUM` | 7 | 1 | `sum16_be@0x190` (OK) | [Save map](Puyo-Puyo-Fever-Save-map) |
| [Racing Gears Advance](Racing-Gears-Advance) | `BRAP` | `comm-004` | `MEDIUM` | 7 | 5 | `unknown@0xc` (unver), `xor16_le@0x14` (unver) | [Save map](Racing-Gears-Advance-Save-map) |
| [Rayman - Hoodlums' Revenge](Rayman-Hoodlums-Revenge) | `BRYP` | `comm-004` | `MEDIUM` | 21 | 6 | `sum16_le@0x0` (OK), `sum16_le@0x68` (OK) | [Save map](Rayman-Hoodlums-Revenge-Save-map) |
| [Robopon 2 - Cross Version](Robopon-2-Cross-Version) | `ACVE` | `comm-010` | `MEDIUM` | 5 | 3 | `sum8@0x19` (OK) | [Save map](Robopon-2-Cross-Version-Save-map) |
| [Robots](Robots) | `BRTP` | `comm-006` | `MEDIUM` | 13 | 5 | `sum16_le@0x18` (OK), `sum16_le@0xb8` (unver) | [Save map](Robots-Save-map) |
| [Scooby-Doo](Scooby-Doo) | `AP8P` | `comm-004` | `MEDIUM` | 9 | 4 | `unknown@0x0` (unver) | [Save map](Scooby-Doo-Save-map) |
| [Shaman King - Master of Spirits](Shaman-King-Master-of-Spirits) | `BSOP` | `comm-014` | `MEDIUM` | 47 | 5 | `sum16_le@0x59c` (OK) | [Save map](Shaman-King-Master-of-Spirits-Save-map) |
| [Shaman King - Master of Spirits 2](Shaman-King-Master-of-Spirits-2) | `B2MP` | `comm-014` | `MEDIUM` | 32 | 6 | `sum16_le@0x388` (OK) | [Save map](Shaman-King-Master-of-Spirits-2-Save-map) |
| [Shaman King Card Game - Chou Senjiryakketsu 2](Shaman-King-Card-Game-Chou-Senjiryakketsu-2) | `AKAJ` | `comm-002` | `MEDIUM` | 40 | 7 | `custom@0x8` (OK), `custom@0xa` (OK) | [Save map](Shaman-King-Card-Game-Chou-Senjiryakketsu-2-Save-map) |
| [Shining Force - Resurrection of the Dark Dragon](Shining-Force-Resurrection-of-the-Dark-Dragon) | `AF5E` | `comm-001` | `HIGH` | 3 | 1 | `xor16_le@0x2` (unver) | [Save map](Shining-Force-Resurrection-of-the-Dark-Dragon-Save-map) |
| [Shiren Monsters - Netsal](Shiren-Monsters-Netsal) | `ANVJ` | `—` | `MEDIUM` | 12 | 3 | `custom@0x0` (OK), `custom@0x5000` (unver) | [Save map](Shiren-Monsters-Netsal-Save-map) |
| [Shrek - Hassle at the Castle](Shrek-Hassle-at-the-Castle) | `AH4P` | `comm-037` | `MEDIUM` | 18 | 2 | `custom@0xc` (unver) | [Save map](Shrek-Hassle-at-the-Castle-Save-map) |
| [Shrek the Third](Shrek-the-Third) | `B3HP` | `comm-005` | `LOW` | 13 | 2 | `unknown@0xc` (unver) | [Save map](Shrek-the-Third-Save-map) |
| [Sims 2, The - Pets](Sims-2-The-Pets) | `B4OX` | `comm-015` | `MEDIUM` | 20 | 6 | `sum16_le@0x0` (OK), `sum16_le@0x2` (OK) | [Save map](Sims-2-The-Pets-Save-map) |
| [Sims, The - Bustin' Out](Sims-The-Bustin-Out) | `ASIE` | `comm-006` | `MEDIUM` | 13 | 5 | `custom@0xe` (OK), `custom@0x806` (unver) | [Save map](Sims-The-Bustin-Out-Save-map) |
| [Snap Kid's](Snap-Kids) | `AEAJ` | `—` | `MEDIUM` | 17 | 4 | `sum8@0x7d58` (OK) | [Save map](Snap-Kids-Save-map) |
| [Sonic Advance](Sonic-Advance) | `ASOJ` | `comm-016` | `MEDIUM` | 14 | 3 | `unknown@0x0` (unver) | [Save map](Sonic-Advance-Save-map) |
| [Sonic Advance](Sonic-Advance-ASOP) | `ASOP` | `comm-016` | `MEDIUM` | 14 | 4 | `sum32_le@0x42c` (OK) | [Save map](Sonic-Advance-ASOP-Save-map) |
| [Sonic Advance 2](Sonic-Advance-2) | `AS2E` | `—` | `HIGH` | 5 | 1 | `sum32_le@0x42c` (unver) | [Save map](Sonic-Advance-2-Save-map) |
| [Sonic Advance 3](Sonic-Advance-3) | `B3SE` | `comm-016` | `HIGH` | 5 | 1 | `sum32_le@0x42c` (unver) | [Save map](Sonic-Advance-3-Save-map) |
| [Sonic Pinball Party](Sonic-Pinball-Party) | `A3VE` | `comm-016` | `MEDIUM` | 14 | 2 | `unknown@0xffe` (unver) | [Save map](Sonic-Pinball-Party-Save-map) |
| [Sonic Pinball Party](Sonic-Pinball-Party-A86J) | `A86J` | `comm-016` | `MEDIUM` | 31 | 5 | `sum16_le@0xffe` (OK) | [Save map](Sonic-Pinball-Party-A86J-Save-map) |
| [Sonic Pinball Party](Sonic-Pinball-Party-A3VP) | `A3VP` | `comm-016` | `MEDIUM` | 20 | 5 | `custom@0xffe` (OK) | [Save map](Sonic-Pinball-Party-A3VP-Save-map) |
| [SpongeBob SquarePants and Friends - Battle for Volcano Island](SpongeBob-SquarePants-and-Friends-Battle-for-Volcano-Island) | `BNVP` | `comm-003` | `MEDIUM` | 14 | 6 | `custom@0x1d0` (OK), `custom@0xc` (unver) | [Save map](SpongeBob-SquarePants-and-Friends-Battle-for-Volcano-Island-Save-map) |
| [Spyro Orange - The Cortex Conspiracy](Spyro-Orange-The-Cortex-Conspiracy) | `BSTE` | `comm-005` | `MEDIUM` | 20 | 4 | `crc16@0xa4` (OK) | [Save map](Spyro-Orange-The-Cortex-Conspiracy-Save-map) |
| [Super Bubble Pop](Super-Bubble-Pop) | `AVZP` | `comm-003` | `MEDIUM` | 8 | 3 | `unknown@0x0` (unver) | [Save map](Super-Bubble-Pop-Save-map) |
| [Super Mario Advance](Super-Mario-Advance) | `AMAE` | `comm-009` | `MEDIUM` | 18 | 4 | `custom@0x2` (OK), `custom@-0x1` (unver) | [Save map](Super-Mario-Advance-Save-map) |
| [Super Mario Advance 2 - Super Mario World](Super-Mario-Advance-2-Super-Mario-World) | `AA2E` | `comm-001` | `HIGH` | 6 | 1 | `sum16_le@0x8` (unver) | [Save map](Super-Mario-Advance-2-Super-Mario-World-Save-map) |
| [Super Mario Advance 3 - Yoshi's Island](Super-Mario-Advance-3-Yoshis-Island) | `A3AE` | `comm-001` | `HIGH` | 6 | 1 | `sum16_le@0x8` (unver) | [Save map](Super-Mario-Advance-3-Yoshis-Island-Save-map) |
| [Super Mario Advance 3 - Yoshi's Island](Super-Mario-Advance-3-Yoshis-Island-A3AP) | `A3AP` | `comm-001` | `MEDIUM` | 19 | 3 | `custom@0x10` (OK), `custom@0x20` (OK) | [Save map](Super-Mario-Advance-3-Yoshis-Island-A3AP-Save-map) |
| [Super Mario Advance 4 - Super Mario Bros. 3](Super-Mario-Advance-4-Super-Mario-Bros-3) | `AX4P` | `comm-001` | `MEDIUM` | 16 | 6 | `sum16_le@0x8` (OK), `sum16_le@0x4` (OK) | [Save map](Super-Mario-Advance-4-Super-Mario-Bros-3-Save-map) |
| [Super Mario Advance 4 - Super Mario Bros. 3](Super-Mario-Advance-4-Super-Mario-Bros-3-AX4E) | `AX4E` | `comm-001` | `HIGH` | 7 | 1 | `sum16_le@0x8` (unver) | [Save map](Super-Mario-Advance-4-Super-Mario-Bros-3-AX4E-Save-map) |
| [Super Monkey Ball Jr.](Super-Monkey-Ball-Jr) | `ALUP` | `comm-009` | `HIGH` | 24 | 4 | `crc16@0x38` (OK), `crc16@0x34` (OK) | [Save map](Super-Monkey-Ball-Jr-Save-map) |
| [Super Robot Taisen - Original Generation](Super-Robot-Taisen-Original-Generation) | `AOGE` | `comm-001` | `HIGH` | 5 | 1 | `sum32_le@0x20` (unver) | [Save map](Super-Robot-Taisen-Original-Generation-Save-map) |
| [Super Robot Taisen - Original Generation 2](Super-Robot-Taisen-Original-Generation-2) | `A2TE` | `comm-041` | `HIGH` | 5 | 1 | `sum32_le@0x1ffc` (unver) | [Save map](Super-Robot-Taisen-Original-Generation-2-Save-map) |
| [Sword of Mana](Sword-of-Mana) | `AVSE` | `comm-009` | `HIGH` | 2 | 1 | `sum16_le@0x4002` (unver) | [Save map](Sword-of-Mana-Save-map) |
| [Tactics Ogre - The Knight of Lodis](Tactics-Ogre-The-Knight-of-Lodis) | `ATOE` | `comm-002` | `LOW` | 1 | 0 | `sum32_le@0x0` (unver) | [Save map](Tactics-Ogre-The-Knight-of-Lodis-Save-map) |
| [Tales of Phantasia](Tales-of-Phantasia) | `BTEE` | `—` | `HIGH` | 6 | 1 | `sum32_le@0x10` (unver) | [Save map](Tales-of-Phantasia-Save-map) |
| [The Legend of Zelda - The Minish Cap](The-Legend-of-Zelda-The-Minish-Cap) | `AZCE` | `comm-021` | `HIGH` | 5 | 1 | `sum32_le@0x4` (unver) | [Save map](The-Legend-of-Zelda-The-Minish-Cap-Save-map) |
| [TMNT - Teenage Mutant Ninja Turtles](TMNT-Teenage-Mutant-Ninja-Turtles) | `BEXP` | `comm-019` | `MEDIUM` | 10 | 2 | — | [Save map](TMNT-Teenage-Mutant-Ninja-Turtles-Save-map) |
| [Tom Clancy's Rainbow Six - Rogue Spear](Tom-Clancys-Rainbow-Six-Rogue-Spear) | `AR6E` | `comm-007` | `HIGH` | 50 | 5 | `sum16_le@0x20` (OK), `sum16_le@0xaa` (OK) | [Save map](Tom-Clancys-Rainbow-Six-Rogue-Spear-Save-map) |
| [Tony Hawk's Pro Skater 2](Tony-Hawks-Pro-Skater-2) | `ATHE` | `—` | `HIGH` | 6 | 1 | `sum16_le@0x5e` (unver) | [Save map](Tony-Hawks-Pro-Skater-2-Save-map) |
| [Tony Hawk's Pro Skater 2](Tony-Hawks-Pro-Skater-2-ATHE) | `ATHE` | `—` | `HIGH` | 6 | 1 | `sum16_le@0x5e` (unver) | [Save map](Tony-Hawks-Pro-Skater-2-ATHE-Save-map) |
| [Tony Hawk's Pro Skater 3](Tony-Hawks-Pro-Skater-3) | `AT3F` | `comm-008` | `MEDIUM` | 7 | 6 | `sum32_le@0x0` (unver) | [Save map](Tony-Hawks-Pro-Skater-3-Save-map) |
| [Top Gear GT Championship](Top-Gear-GT-Championship) | `ATCE` | `comm-009` | `HIGH` | 6 | 1 | `sum32_le@0x0` (unver) | [Save map](Top-Gear-GT-Championship-Save-map) |
| [Urbz, The - Sims in the City](Urbz-The-Sims-in-the-City) | `BOCE` | `comm-006` | `MEDIUM` | 25 | 7 | `sum16_le@0xe` (OK), `sum16_le@0x0` (OK) | [Save map](Urbz-The-Sims-in-the-City-Save-map) |
| [Wario Land 4](Wario-Land-4) | `AWAE` | `comm-047` | `HIGH` | 9 | 1 | `sum16_le@0x8fe` (unver) | [Save map](Wario-Land-4-Save-map) |
| [WarioWare - Twisted!](WarioWare-Twisted) | `RZWE` | `—` | `HIGH` | 6 | 1 | `sum16_le@0xffe` (unver) | [Save map](WarioWare-Twisted-Save-map) |
| [WarioWare, Inc. - Minigame Mania](WarioWare-Inc-Minigame-Mania) | `AZWP` | `—` | `MEDIUM` | 19 | 6 | `sum32_le@0x8` (OK) | [Save map](WarioWare-Inc-Minigame-Mania-Save-map) |
| [Yu-Gi-Oh! - Destiny Board Traveler](Yu-Gi-Oh-Destiny-Board-Traveler) | `BYDP` | `comm-001` | `MEDIUM` | 13 | 4 | `custom@0x4006` (OK), `custom@0x7ffe` (OK) | [Save map](Yu-Gi-Oh-Destiny-Board-Traveler-Save-map) |
| [Yu-Gi-Oh! - Reshef of Destruction](Yu-Gi-Oh-Reshef-of-Destruction) | `AY8E` | `comm-002` | `MEDIUM` | 7 | 3 | `custom@0x401e` (OK), `custom@0x7ffe` (OK) | [Save map](Yu-Gi-Oh-Reshef-of-Destruction-Save-map) |
| [Yu-Gi-Oh! Duel Monsters 7 - Kettou Toshi Densetsu](Yu-Gi-Oh-Duel-Monsters-7-Kettou-Toshi-Densetsu) | `AY7J` | `comm-002` | `MEDIUM` | 16 | 4 | `sum16_le@0x401e` (OK), `sum16_le@0x7ffe` (OK) | [Save map](Yu-Gi-Oh-Duel-Monsters-7-Kettou-Toshi-Densetsu-Save-map) |
| [Yu-Gi-Oh! Duel Monsters GX - Mezase Duel King!](Yu-Gi-Oh-Duel-Monsters-GX-Mezase-Duel-King) | `BYGJ` | `comm-014` | `LOW` | 21 | 8 | `custom@0x0` (unver), `custom@0x0` (unver) | [Save map](Yu-Gi-Oh-Duel-Monsters-GX-Mezase-Duel-King-Save-map) |
| [Zoids - Legacy](Zoids-Legacy) | `AZ2E` | `comm-056` | `HIGH` | 2 | 1 | `sum16_le@0x8` (unver) | [Save map](Zoids-Legacy-Save-map) |

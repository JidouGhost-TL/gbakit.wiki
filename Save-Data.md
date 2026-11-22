# GBA Save Data (62 Mapped Formats)

Clean-room battery save (`.sav`) reverse-engineering index derived from real `.sav` binaries, paired emulator save states (`.ss`), and trace-guided Ghidra decompilation. Updated 2026-11-22 02:44 UTC.

> **Dynamic mGBA Counterfactual Fuzzing:** **0** independently verified checksum titles fuzzed (360f cold-boot 3-way counterfactual) — **0** enforced checksum rejection on unrepaired 1-bit corruption, **0** accepted & preserved the repaired 1-bit edit, **0** passed the strict 3-way counterfactual, and **0** produced an observable boot-screen visual delta.

| Game | Code | Community | Conf | Fields | Callers | Verified Checksum(s) | Save Map |
| --- | --- | --- | --- | ---: | ---: | --- | --- |
| [Aladdin](Aladdin-BADP) | `BADP` | `comm-076` | `MEDIUM` | 15 | 7 | `sum8@0x20` (OK) | [Save map](Aladdin-BADP-Save-map) |
| [All-Star Baseball 2004](All-Star-Baseball-2004) | `ASNB` | `comm-009` | `MEDIUM` | 71 | 3 | `sum8@0xa` (OK), `sum8@0x1a` (OK) | [Save map](All-Star-Baseball-2004-Save-map) |
| [All-Star Baseball 2004](All-Star-Baseball-2004-AA3E) | `AA3E` | `comm-009` | `MEDIUM` | 27 | 3 | `sum16_le@0xa` (OK), `sum16_le@0x1a` (OK) | [Save map](All-Star-Baseball-2004-AA3E-Save-map) |
| [Arthur and the Invisibles](Arthur-and-the-Invisibles) | `B2NE` | `comm-003` | `MEDIUM` | 16 | 4 | `sum8@0x7` (OK), `sum8@0xf` (OK) | [Save map](Arthur-and-the-Invisibles-Save-map) |
| [Barnyard](Barnyard) | `BBYX` | `comm-003` | `MEDIUM` | 12 | 5 | `custom@0x198c` (OK), `custom@0xc` (unver) | [Save map](Barnyard-Save-map) |
| [Bionicle - Matoran Adventures](Bionicle-Matoran-Adventures) | `A5AE` | `—` | `MEDIUM` | 22 | 2 | `sum16_le@0x116` (OK) | [Save map](Bionicle-Matoran-Adventures-Save-map) |
| [Bionicle Heroes](Bionicle-Heroes) | `BIHP` | `comm-006` | `MEDIUM` | 20 | 5 | `sum16_le@0x10` (OK), `sum16_le@0x9e` (unver) | [Save map](Bionicle-Heroes-Save-map) |
| [Blender Bros.](Blender-Bros) | `ABRE` | `comm-010` | `MEDIUM` | 12 | 3 | `custom@0x8` (OK) | [Save map](Blender-Bros-Save-map) |
| [Bratz](Bratz) | `A2RE` | `comm-020` | `MEDIUM` | 18 | 3 | `sum8@0x1c` (unver), `sum8@0x194` (unver) | [Save map](Bratz-Save-map) |
| [Bratz - Rock Angelz](Bratz-Rock-Angelz) | `BRRE` | `comm-001` | `LOW` | 7 | 2 | `sum8@0x121` (OK) | [Save map](Bratz-Rock-Angelz-Save-map) |
| [Brother Bear](Brother-Bear) | `BBRE` | `comm-005` | `LOW` | 14 | 5 | `unknown@0x4` (OK), `unknown@0x4` (unver) | [Save map](Brother-Bear-Save-map) |
| [Carrera Power Slide](Carrera-Power-Slide) | `AEDP` | `comm-004` | `HIGH` | 15 | 4 | `custom@0x1` (OK), `crc32@0x3` (OK) | [Save map](Carrera-Power-Slide-Save-map) |
| [Charlie and the Chocolate Factory](Charlie-and-the-Chocolate-Factory) | `BCFE` | `comm-029` | `MEDIUM` | 10 | 2 | `sum8@0x120` (OK) | [Save map](Charlie-and-the-Chocolate-Factory-Save-map) |
| [Cinderella - Magical Dreams](Cinderella-Magical-Dreams) | `BCDP` | `comm-020` | `MEDIUM` | 18 | 4 | `sum32_le@0x44` (OK) | [Save map](Cinderella-Magical-Dreams-Save-map) |
| [Crash Bandicoot Purple - Ripto's Rampage](Crash-Bandicoot-Purple-Riptos-Rampage) | `BD4E` | `comm-005` | `MEDIUM` | 23 | 6 | `crc16@0x7a` (OK) | [Save map](Crash-Bandicoot-Purple-Riptos-Rampage-Save-map) |
| [Crash of the Titans](Crash-of-the-Titans) | `BQCE` | `comm-006` | `MEDIUM` | 10 | 5 | `custom@0x16` (OK), `custom@0xb6` (unver) | [Save map](Crash-of-the-Titans-Save-map) |
| [Danny Phantom - The Ultimate Enemy](Danny-Phantom-The-Ultimate-Enemy) | `BUEE` | `comm-001` | `MEDIUM` | 15 | 3 | `sum8@0x172` (OK) | [Save map](Danny-Phantom-The-Ultimate-Enemy-Save-map) |
| [Digimon - Battle Spirit](Digimon-Battle-Spirit) | `A8SP` | `comm-011` | `MEDIUM` | 21 | 3 | `sum8@0xcf` (OK) | [Save map](Digimon-Battle-Spirit-Save-map) |
| [Digimon - Battle Spirit 2](Digimon-Battle-Spirit-2) | `BDSP` | `comm-011` | `MEDIUM` | 10 | 6 | `sum32_le@0x88` (OK) | [Save map](Digimon-Battle-Spirit-2-Save-map) |
| [Disney Sports - Basketball](Disney-Sports-Basketball) | `A2AE` | `comm-009` | `MEDIUM` | 17 | 3 | `unknown@0x10` (unver) | [Save map](Disney-Sports-Basketball-Save-map) |
| [Disney Sports - Snowboarding](Disney-Sports-Snowboarding) | `A5DE` | `comm-009` | `MEDIUM` | 13 | 1 | `unknown@0x0` (unver), `unknown@0x146` (unver) | [Save map](Disney-Sports-Snowboarding-Save-map) |
| [DK - King of Swing](DK-King-of-Swing) | `BBKP` | `comm-001` | `MEDIUM` | 11 | 3 | `sum32_le@0x341c` (OK) | [Save map](DK-King-of-Swing-Save-map) |
| [Driv3r](Driv3r) | `B3RE` | `comm-003` | `MEDIUM` | 8 | 2 | `sum8@0x0` (OK) | [Save map](Driv3r-Save-map) |
| [Duel Masters - Sempai Legends](Duel-Masters-Sempai-Legends) | `AA9E` | `comm-003` | `MEDIUM` | 25 | 3 | `custom@0x0` (OK) | [Save map](Duel-Masters-Sempai-Legends-Save-map) |
| [Eragon](Eragon) | `BENP` | `comm-006` | `MEDIUM` | 13 | 3 | `custom@0xe` (OK), `custom@-0x1` (unver) | [Save map](Eragon-Save-map) |
| [Final Fight One](Final-Fight-One) | `AFFE` | `—` | `MEDIUM` | 15 | 4 | `sum16_le@0xf8` (OK) | [Save map](Final-Fight-One-Save-map) |
| [Fire Emblem - Rekka no Ken](Fire-Emblem-Rekka-no-Ken) | `AFEJ` | `comm-009` | `MEDIUM` | 26 | 6 | `custom@0x60` (OK), `custom@0x7098` (OK) | [Save map](Fire-Emblem-Rekka-no-Ken-Save-map) |
| [Galidor - Defenders of the Outer Dimension](Galidor-Defenders-of-the-Outer-Dimension) | `AG8E` | `comm-004` | `MEDIUM` | 23 | 7 | `sum16_le@0x1` (OK) | [Save map](Galidor-Defenders-of-the-Outer-Dimension-Save-map) |
| [Game & Watch Gallery 4](Game-and-Watch-Gallery-4) | `AQWE` | `comm-011` | `MEDIUM` | 20 | 5 | `custom@0xe` (OK) | [Save map](Game-and-Watch-Gallery-4-Save-map) |
| [Hamtaro - Ham-Ham Games](Hamtaro-Ham-Ham-Games) | `B85A` | `comm-001` | `MEDIUM` | 15 | 4 | `sum16_le@0x208` (unver) | [Save map](Hamtaro-Ham-Ham-Games-Save-map) |
| [Hamtaro - Rainbow Rescue](Hamtaro-Rainbow-Rescue) | `A84E` | `comm-001` | `MEDIUM` | 21 | 3 | `sum32_le@0x3ffc` (OK) | [Save map](Hamtaro-Rainbow-Rescue-Save-map) |
| [Happy Feet](Happy-Feet) | `BH3P` | `comm-015` | `MEDIUM` | 16 | 4 | `sum16_le@0x6` (OK), `sum16_le@0x0` (OK) | [Save map](Happy-Feet-Save-map) |
| [Harry Potter and the Prisoner of Azkaban](Harry-Potter-and-the-Prisoner-of-Azkaban) | `BHTE` | `comm-006` | `MEDIUM` | 14 | 8 | `custom@0xe` (OK), `custom@0x36` (OK) | [Save map](Harry-Potter-and-the-Prisoner-of-Azkaban-Save-map) |
| [Harry Potter and the Sorcerer's Stone](Harry-Potter-and-the-Sorcerers-Stone) | `AHRE` | `comm-004` | `MEDIUM` | 5 | 4 | `sum8@0x8` (OK) | [Save map](Harry-Potter-and-the-Sorcerers-Stone-Save-map) |
| [Hatena Satena](Hatena-Satena) | `AHSJ` | `—` | `MEDIUM` | 19 | 7 | `custom@0x7dc6` (OK), `custom@0x7f7a` (OK) | [Save map](Hatena-Satena-Save-map) |
| [I Spy Challenger!](I-Spy-Challenger) | `A4CE` | `—` | `MEDIUM` | 16 | 8 | `sum8@0x1a6` (OK) | [Save map](I-Spy-Challenger-Save-map) |
| [Ice Age 2 - The Meltdown](Ice-Age-2-The-Meltdown) | `BIAP` | `comm-006` | `MEDIUM` | 12 | 6 | `custom@0x8` (OK), `custom@0x36` (unver) | [Save map](Ice-Age-2-The-Meltdown-Save-map) |
| [Legend of Spyro, The - A New Beginning](Legend-of-Spyro-The-A-New-Beginning) | `B3YP` | `comm-003` | `MEDIUM` | 36 | 7 | `custom@0x8` (OK), `custom@0x788` (OK) | [Save map](Legend-of-Spyro-The-A-New-Beginning-Save-map) |
| [Legend of Spyro, The - The Eternal Night](Legend-of-Spyro-The-The-Eternal-Night) | `BU7P` | `comm-006` | `MEDIUM` | 15 | 6 | `custom@0xe` (OK), `custom@0x4e` (OK) | [Save map](Legend-of-Spyro-The-The-Eternal-Night-Save-map) |
| [LEGO Star Wars - The Video Game](LEGO-Star-Wars-The-Video-Game) | `BLWE` | `comm-006` | `MEDIUM` | 18 | 5 | `sum16_le@0xe` (OK), `sum16_le@0xae` (unver) | [Save map](LEGO-Star-Wars-The-Video-Game-Save-map) |
| [Lemony Snicket's A Series of Unfortunate Events](Lemony-Snickets-A-Series-of-Unfortunate-Events) | `BLYX` | `comm-006` | `MEDIUM` | 14 | 4 | `sum16_le@0xe` (OK), `sum16_le@0x9e` (unver) | [Save map](Lemony-Snickets-A-Series-of-Unfortunate-Events-Save-map) |
| [Lord of the Rings, The - The Two Towers](Lord-of-the-Rings-The-The-Two-Towers) | `ALPE` | `comm-004` | `MEDIUM` | 13 | 3 | `sum16_le@0x18` (OK), `sum16_le@0x90` (OK) | [Save map](Lord-of-the-Rings-The-The-Two-Towers-Save-map) |
| [Matantei Loki Ragnarok - Gensou no Labyrinth](Matantei-Loki-Ragnarok-Gensou-no-Labyrinth) | `BMRJ` | `comm-002` | `MEDIUM` | 10 | 5 | `custom@0x8e` (unver) | [Save map](Matantei-Loki-Ragnarok-Gensou-no-Labyrinth-Save-map) |
| [Meet the Robinsons](Meet-the-Robinsons) | `BRHP` | `comm-001` | `MEDIUM` | 14 | 5 | `custom@0x54` (OK) | [Save map](Meet-the-Robinsons-Save-map) |
| [Mini Moni. - Mika no Happy Morning Chatty](Mini-Moni-Mika-no-Happy-Morning-Chatty) | `AHCJ` | `comm-011` | `MEDIUM` | 8 | 2 | — | [Save map](Mini-Moni-Mika-no-Happy-Morning-Chatty-Save-map) |
| [Next Generation Tennis](Next-Generation-Tennis) | `ATXP` | `comm-008` | `MEDIUM` | 25 | 3 | `custom@0x0` (OK), `custom@0x4` (OK) | [Save map](Next-Generation-Tennis-Save-map) |
| [Payback](Payback) | `BPKP` | `—` | `MEDIUM` | 14 | 6 | `custom@0x8` (OK) | [Save map](Payback-Save-map) |
| [Pirates of the Caribbean - Dead Man's Chest](Pirates-of-the-Caribbean-Dead-Mans-Chest) | `B8QE` | `comm-006` | `MEDIUM` | 15 | 5 | `custom@0x16` (OK), `custom@0x106` (unver) | [Save map](Pirates-of-the-Caribbean-Dead-Mans-Chest-Save-map) |
| [Rayman - Hoodlums' Revenge](Rayman-Hoodlums-Revenge) | `BRYP` | `comm-004` | `MEDIUM` | 21 | 6 | `sum16_le@0x0` (OK), `sum16_le@0x68` (OK) | [Save map](Rayman-Hoodlums-Revenge-Save-map) |
| [Robots](Robots) | `BRTP` | `comm-006` | `MEDIUM` | 13 | 5 | `sum16_le@0x18` (OK), `sum16_le@0xb8` (unver) | [Save map](Robots-Save-map) |
| [Shaman King Card Game - Chou Senjiryakketsu 2](Shaman-King-Card-Game-Chou-Senjiryakketsu-2) | `AKAJ` | `comm-002` | `MEDIUM` | 40 | 7 | `custom@0x8` (OK), `custom@0xa` (OK) | [Save map](Shaman-King-Card-Game-Chou-Senjiryakketsu-2-Save-map) |
| [Sims 2, The - Pets](Sims-2-The-Pets) | `B4OX` | `comm-015` | `MEDIUM` | 20 | 6 | `sum16_le@0x0` (OK), `sum16_le@0x2` (OK) | [Save map](Sims-2-The-Pets-Save-map) |
| [Sims, The - Bustin' Out](Sims-The-Bustin-Out) | `ASIE` | `comm-006` | `MEDIUM` | 13 | 5 | `custom@0xe` (OK), `custom@0x806` (unver) | [Save map](Sims-The-Bustin-Out-Save-map) |
| [Snap Kid's](Snap-Kids) | `AEAJ` | `—` | `MEDIUM` | 17 | 4 | `sum8@0x7d58` (OK) | [Save map](Snap-Kids-Save-map) |
| [SpongeBob SquarePants and Friends - Battle for Volcano Island](SpongeBob-SquarePants-and-Friends-Battle-for-Volcano-Island) | `BNVP` | `comm-003` | `MEDIUM` | 14 | 6 | `custom@0x1d0` (OK), `custom@0xc` (unver) | [Save map](SpongeBob-SquarePants-and-Friends-Battle-for-Volcano-Island-Save-map) |
| [Spyro Orange - The Cortex Conspiracy](Spyro-Orange-The-Cortex-Conspiracy) | `BSTE` | `comm-005` | `MEDIUM` | 20 | 4 | `crc16@0xa4` (OK) | [Save map](Spyro-Orange-The-Cortex-Conspiracy-Save-map) |
| [Super Mario Advance 4 - Super Mario Bros. 3](Super-Mario-Advance-4-Super-Mario-Bros-3) | `AX4P` | `comm-001` | `MEDIUM` | 16 | 6 | `sum16_le@0x8` (OK), `sum16_le@0x4` (OK) | [Save map](Super-Mario-Advance-4-Super-Mario-Bros-3-Save-map) |
| [Tom Clancy's Rainbow Six - Rogue Spear](Tom-Clancys-Rainbow-Six-Rogue-Spear) | `AR6E` | `comm-007` | `HIGH` | 50 | 5 | `sum16_le@0x20` (OK), `sum16_le@0xaa` (OK) | [Save map](Tom-Clancys-Rainbow-Six-Rogue-Spear-Save-map) |
| [Urbz, The - Sims in the City](Urbz-The-Sims-in-the-City) | `BOCE` | `comm-006` | `MEDIUM` | 25 | 7 | `sum16_le@0xe` (OK), `sum16_le@0x0` (OK) | [Save map](Urbz-The-Sims-in-the-City-Save-map) |
| [Yu-Gi-Oh! - Destiny Board Traveler](Yu-Gi-Oh-Destiny-Board-Traveler) | `BYDP` | `comm-001` | `MEDIUM` | 13 | 4 | `custom@0x4006` (OK), `custom@0x7ffe` (OK) | [Save map](Yu-Gi-Oh-Destiny-Board-Traveler-Save-map) |
| [Yu-Gi-Oh! - Reshef of Destruction](Yu-Gi-Oh-Reshef-of-Destruction) | `AY8E` | `comm-002` | `MEDIUM` | 7 | 3 | `custom@0x401e` (OK), `custom@0x7ffe` (OK) | [Save map](Yu-Gi-Oh-Reshef-of-Destruction-Save-map) |
| [Yu-Gi-Oh! Duel Monsters 7 - Kettou Toshi Densetsu](Yu-Gi-Oh-Duel-Monsters-7-Kettou-Toshi-Densetsu) | `AY7J` | `comm-002` | `MEDIUM` | 16 | 4 | `sum16_le@0x401e` (OK), `sum16_le@0x7ffe` (OK) | [Save map](Yu-Gi-Oh-Duel-Monsters-7-Kettou-Toshi-Densetsu-Save-map) |

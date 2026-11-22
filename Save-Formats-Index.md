# GBA Battery Save (`.sav`) Format Reverse-Engineering Index (62 Titles Mapped)

Clean-room save format analyses derived from real `.sav` binary snapshots, paired pre/post emulator save states (`.ss`), and trace-guided Ghidra decompilation + runtime direct-call graphs. Updated 2026-11-22 00:41 UTC.

> **Dynamic mGBA Counterfactual Fuzzing (`data/save-fuzz-results.json`):** **0** independently verified checksum titles fuzzed (360f cold-boot 3-way counterfactual) — **0** enforced checksum rejection on unrepaired 1-bit corruption, **0** accepted & preserved the repaired 1-bit edit, **0** passed the strict 3-way counterfactual, and **0** produced an observable boot-screen visual delta!

| Title | Release Key | Community | Conf | Fields | Callers | I/O Funcs | Verified Checksum(s) | Full Report |
| --- | --- | --- | --- | ---: | ---: | ---: | --- | --- |
| Aladdin (Europe) (En,Fr,De,Es) | `BADP-r0-f42b1216b27bc47f` | `comm-076` | `MEDIUM` | 15 | 7 | 13 | `sum8@0x20` (OK) | [Report](Save-Format-BADP-r0-f42b1216b27bc47f) |
| All-Star Baseball 2004 (USA) (Beta 1) | `ASNB-r0-a4a8ab7e5d7f0bd9` | `comm-009` | `MEDIUM` | 71 | 3 | 7 | `sum8@0xa` (OK), `sum8@0x1a` (OK) | [Report](Save-Format-ASNB-r0-a4a8ab7e5d7f0bd9) |
| All-Star Baseball 2004 (USA) (Beta 2) | `AA3E-r0-8f637c204f2aec1f` | `comm-009` | `MEDIUM` | 27 | 3 | 12 | `sum16_le@0xa` (OK), `sum16_le@0x1a` (OK) | [Report](Save-Format-AA3E-r0-8f637c204f2aec1f) |
| Arthur and the Invisibles (USA) (En,Fr,Es) | `B2NE-r0-c17e876e6caf7300` | `comm-003` | `MEDIUM` | 16 | 4 | 14 | `sum8@0x7` (OK), `sum8@0xf` (OK) | [Report](Save-Format-B2NE-r0-c17e876e6caf7300) |
| Barnyard (Europe) (En,Fr,De,Es,It,Nl) | `BBYX-r0-6ff7310164563ca8` | `comm-003` | `MEDIUM` | 12 | 5 | 18 | `custom@0x198c` (OK), `custom@0xc` (unver) | [Report](Save-Format-BBYX-r0-6ff7310164563ca8) |
| Bionicle - Matoran Adventures (USA, Europe) (En,Fr,De,Es,It,Nl,Sv,Da) | `A5AE-r0-a0df916402b36c0b` | `—` | `MEDIUM` | 22 | 2 | 11 | `sum16_le@0x116` (OK) | [Report](Save-Format-A5AE-r0-a0df916402b36c0b) |
| Bionicle Heroes (Europe) (En,Fr,De,Es,It,Da) | `BIHP-r0-a199b7d391f34608` | `comm-006` | `MEDIUM` | 20 | 5 | 20 | `sum16_le@0x10` (OK), `sum16_le@0x9e` (unver) | [Report](Save-Format-BIHP-r0-a199b7d391f34608) |
| Blender Bros. (USA) | `ABRE-r0-5d9a18f14392d823` | `comm-010` | `MEDIUM` | 12 | 3 | 14 | `custom@0x8` (OK) | [Report](Save-Format-ABRE-r0-5d9a18f14392d823) |
| Bratz (USA) (En,Fr,Es) | `A2RE-r0-fb4811eac43aa876` | `comm-020` | `MEDIUM` | 18 | 3 | 6 | `sum8@0x1c` (unver), `sum8@0x194` (unver) | [Report](Save-Format-A2RE-r0-fb4811eac43aa876) |
| Bratz - Rock Angelz (USA, Europe) | `BRRE-r0-08f5dc54324dd7e9` | `comm-001` | `LOW` | 7 | 2 | 10 | `sum8@0x121` (OK) | [Report](Save-Format-BRRE-r0-08f5dc54324dd7e9) |
| Brother Bear (USA) | `BBRE-r0-aebaac20a98b6ba8` | `comm-005` | `LOW` | 14 | 5 | 13 | `unknown@0x4` (OK), `unknown@0x4` (unver) | [Report](Save-Format-BBRE-r0-aebaac20a98b6ba8) |
| Carrera Power Slide (Europe) (En,Fr,De,Es,It,Nl) | `AEDP-r0-02fe39fba2efb64f` | `comm-004` | `HIGH` | 15 | 4 | 19 | `custom@0x1` (OK), `crc32@0x3` (OK) | [Report](Save-Format-AEDP-r0-02fe39fba2efb64f) |
| Charlie and the Chocolate Factory (USA) (En,Fr,Es,Nl) | `BCFE-r0-908aa26aa73dfd4e` | `comm-029` | `MEDIUM` | 10 | 2 | 7 | `sum8@0x120` (OK) | [Report](Save-Format-BCFE-r0-908aa26aa73dfd4e) |
| Cinderella - Magical Dreams (Europe) (En,Fr,De,Es,It) | `BCDP-r0-7d8f07b7b1ecec94` | `comm-020` | `MEDIUM` | 18 | 4 | 13 | `sum32_le@0x44` (OK) | [Report](Save-Format-BCDP-r0-7d8f07b7b1ecec94) |
| Crash Bandicoot Purple - Ripto's Rampage (USA) (Rev 1) | `BD4E-r1-9600098f85758fe3` | `comm-005` | `MEDIUM` | 23 | 6 | 14 | `crc16@0x7a` (OK) | [Report](Save-Format-BD4E-r1-9600098f85758fe3) |
| Crash of the Titans (USA) (En,Fr) | `BQCE-r0-8442dd6172714f20` | `comm-006` | `MEDIUM` | 10 | 5 | 18 | `custom@0x16` (OK), `custom@0xb6` (unver) | [Report](Save-Format-BQCE-r0-8442dd6172714f20) |
| DK - King of Swing (Europe) (En,Fr,De,Es,It) | `BBKP-r0-e19a05e73a548d7c` | `comm-001` | `MEDIUM` | 11 | 3 | 6 | `sum32_le@0x341c` (OK) | [Report](Save-Format-BBKP-r0-e19a05e73a548d7c) |
| Danny Phantom - The Ultimate Enemy (USA) | `BUEE-r0-a88c36755e56a773` | `comm-001` | `MEDIUM` | 15 | 3 | 9 | `sum8@0x172` (OK) | [Report](Save-Format-BUEE-r0-a88c36755e56a773) |
| Digimon - Battle Spirit (Europe) (En,Fr,De,Es,It) | `A8SP-r0-2bd62ed8e9a35a42` | `comm-011` | `MEDIUM` | 21 | 3 | 14 | `sum8@0xcf` (OK) | [Report](Save-Format-A8SP-r0-2bd62ed8e9a35a42) |
| Digimon - Battle Spirit 2 (Europe) (En,Fr,De,Es,It) | `BDSP-r0-6362b9ea3f4c9955` | `comm-011` | `MEDIUM` | 10 | 6 | 11 | `sum32_le@0x88` (OK) | [Report](Save-Format-BDSP-r0-6362b9ea3f4c9955) |
| Disney Sports - Basketball (USA) | `A2AE-r0-2257e2afd309b29a` | `comm-009` | `MEDIUM` | 17 | 3 | 6 | `unknown@0x10` (unver) | [Report](Save-Format-A2AE-r0-2257e2afd309b29a) |
| Disney Sports - Snowboarding (USA) | `A5DE-r0-919f99362d732528` | `comm-009` | `MEDIUM` | 13 | 1 | 2 | `unknown@0x0` (unver), `unknown@0x146` (unver) | [Report](Save-Format-A5DE-r0-919f99362d732528) |
| Driv3r (USA) | `B3RE-r0-86dbaa89aaaad0ae` | `comm-003` | `MEDIUM` | 8 | 2 | 5 | `sum8@0x0` (OK) | [Report](Save-Format-B3RE-r0-86dbaa89aaaad0ae) |
| Duel Masters - Sempai Legends (USA) | `AA9E-r0-b9e396aa5c7ab395` | `comm-003` | `MEDIUM` | 25 | 3 | 7 | `custom@0x0` (OK) | [Report](Save-Format-AA9E-r0-b9e396aa5c7ab395) |
| Eragon (Europe) (En,Fr,De,Es,It) | `BENP-r0-bc9657122bd0e6b6` | `comm-006` | `MEDIUM` | 13 | 3 | 20 | `custom@0xe` (OK), `custom@-0x1` (unver) | [Report](Save-Format-BENP-r0-bc9657122bd0e6b6) |
| Final Fight One (USA) | `AFFE-r0-c952ccc0bd0f6599` | `—` | `MEDIUM` | 15 | 4 | 8 | `sum16_le@0xf8` (OK) | [Report](Save-Format-AFFE-r0-c952ccc0bd0f6599) |
| Fire Emblem - Rekka no Ken (Japan) (Beta) (2003-02-19) | `AFEJ-r0-f08ba500343d0663` | `comm-009` | `MEDIUM` | 26 | 6 | 20 | `custom@0x60` (OK), `custom@0x7098` (OK) | [Report](Save-Format-AFEJ-r0-f08ba500343d0663) |
| Galidor - Defenders of the Outer Dimension (USA) (En,Fr,De,Es,It,Nl,Sv,Da) | `AG8E-r0-f78f2dee2a7af91c` | `comm-004` | `MEDIUM` | 23 | 7 | 18 | `sum16_le@0x1` (OK) | [Report](Save-Format-AG8E-r0-f78f2dee2a7af91c) |
| Game & Watch Gallery 4 (USA) | `AQWE-r0-8166a4d8a307999d` | `comm-011` | `MEDIUM` | 20 | 5 | 11 | `custom@0xe` (OK) | [Report](Save-Format-AQWE-r0-8166a4d8a307999d) |
| Hamtaro - Ham-Ham Games (Japan, USA) (En,Ja) | `B85A-r0-2b20acddd425242b` | `comm-001` | `MEDIUM` | 15 | 4 | 13 | `sum16_le@0x208` (unver) | [Report](Save-Format-B85A-r0-2b20acddd425242b) |
| Hamtaro - Rainbow Rescue (USA) (Proto) (2003-07-29) | `A84E-r0-2e3a8e3962c9d5fb` | `comm-001` | `MEDIUM` | 21 | 3 | 6 | `sum32_le@0x3ffc` (OK) | [Report](Save-Format-A84E-r0-2e3a8e3962c9d5fb) |
| Happy Feet (Europe) (En,Fr,De,Es,It) | `BH3P-r0-486e6f7427252adc` | `comm-015` | `MEDIUM` | 16 | 4 | 18 | `sum16_le@0x6` (OK), `sum16_le@0x0` (OK) | [Report](Save-Format-BH3P-r0-486e6f7427252adc) |
| Harry Potter and the Prisoner of Azkaban (USA, Europe) (En,Fr,De,Es,It,Nl,Da) | `BHTE-r0-f596a7b90af7504c` | `comm-006` | `MEDIUM` | 14 | 8 | 19 | `custom@0xe` (OK), `custom@0x36` (OK) | [Report](Save-Format-BHTE-r0-f596a7b90af7504c) |
| Harry Potter and the Sorcerer's Stone (USA, Europe) (En,Fr,De,Es,It,Nl,Pt,Sv,No,Da) | `AHRE-r0-9532eeccbeeb09e3` | `comm-004` | `MEDIUM` | 5 | 4 | 5 | `sum8@0x8` (OK) | [Report](Save-Format-AHRE-r0-9532eeccbeeb09e3) |
| Hatena Satena (Japan) | `AHSJ-r0-88b5a70aa7357bc8` | `—` | `MEDIUM` | 19 | 7 | 15 | `custom@0x7dc6` (OK), `custom@0x7f7a` (OK) | [Report](Save-Format-AHSJ-r0-88b5a70aa7357bc8) |
| I Spy Challenger! (USA) | `A4CE-r0-24c222bb1813f24e` | `—` | `MEDIUM` | 16 | 8 | 10 | `sum8@0x1a6` (OK) | [Report](Save-Format-A4CE-r0-24c222bb1813f24e) |
| Ice Age 2 - The Meltdown (Europe) (En,Fr,De,Es,It,Nl) | `BIAP-r0-d45e90e663b787b5` | `comm-006` | `MEDIUM` | 12 | 6 | 21 | `custom@0x8` (OK), `custom@0x36` (unver) | [Report](Save-Format-BIAP-r0-d45e90e663b787b5) |
| LEGO Star Wars - The Video Game (USA, Europe) (En,Fr,De,Es,It,Nl,Da) | `BLWE-r0-15f383f118a142fa` | `comm-006` | `MEDIUM` | 18 | 5 | 21 | `sum16_le@0xe` (OK), `sum16_le@0xae` (unver) | [Report](Save-Format-BLWE-r0-15f383f118a142fa) |
| Legend of Spyro, The - A New Beginning (Europe) (En,Fr,De,Es,It,Nl) | `B3YP-r0-0dc54e9f679d2dd6` | `comm-003` | `MEDIUM` | 36 | 7 | 23 | `custom@0x8` (OK), `custom@0x788` (OK) | [Report](Save-Format-B3YP-r0-0dc54e9f679d2dd6) |
| Legend of Spyro, The - The Eternal Night (Europe) (En,Fr,De,Es,It,Nl) | `BU7P-r0-85dbd52c64339fa2` | `comm-006` | `MEDIUM` | 15 | 6 | 25 | `custom@0xe` (OK), `custom@0x4e` (OK) | [Report](Save-Format-BU7P-r0-85dbd52c64339fa2) |
| Lemony Snicket's A Series of Unfortunate Events (Europe) (Fr,Es) | `BLYX-r0-135e13f36b883066` | `comm-006` | `MEDIUM` | 14 | 4 | 14 | `sum16_le@0xe` (OK), `sum16_le@0x9e` (unver) | [Report](Save-Format-BLYX-r0-135e13f36b883066) |
| Lord of the Rings, The - The Two Towers (USA, Europe) (En,Fr,De,Es,It,Nl) | `ALPE-r0-0c74d49252fce1e7` | `comm-004` | `MEDIUM` | 13 | 3 | 19 | `sum16_le@0x18` (OK), `sum16_le@0x90` (OK) | [Report](Save-Format-ALPE-r0-0c74d49252fce1e7) |
| Matantei Loki Ragnarok - Gensou no Labyrinth (Japan) | `BMRJ-r0-b2aa51f3f655eb48` | `comm-002` | `MEDIUM` | 10 | 5 | 13 | `custom@0x8e` (unver) | [Report](Save-Format-BMRJ-r0-b2aa51f3f655eb48) |
| Meet the Robinsons (Europe) (En,Fr,De,Es,It,Nl) | `BRHP-r0-c259a7dc6c47be37` | `comm-001` | `MEDIUM` | 14 | 5 | 17 | `custom@0x54` (OK) | [Report](Save-Format-BRHP-r0-c259a7dc6c47be37) |
| Mini Moni. - Mika no Happy Morning Chatty (Japan) | `AHCJ-r0-07686d054252b4e2` | `comm-011` | `MEDIUM` | 8 | 2 | 6 | — | [Report](Save-Format-AHCJ-r0-07686d054252b4e2) |
| Next Generation Tennis (Europe) (En,Fr,De,Es,It,Pt) | `ATXP-r0-1780c4b6b73ce6e8` | `comm-008` | `MEDIUM` | 25 | 3 | 13 | `custom@0x0` (OK), `custom@0x4` (OK) | [Report](Save-Format-ATXP-r0-1780c4b6b73ce6e8) |
| Payback (Europe) (En,Fr,De,Es,It) | `BPKP-r0-c2705bbcc193dc87` | `—` | `MEDIUM` | 14 | 6 | 14 | `custom@0x8` (OK) | [Report](Save-Format-BPKP-r0-c2705bbcc193dc87) |
| Pirates of the Caribbean - Dead Man's Chest (USA, Europe) (En,Fr,De,Es,It) | `B8QE-r0-55c61cd0ab12c4c8` | `comm-006` | `MEDIUM` | 15 | 5 | 17 | `custom@0x16` (OK), `custom@0x106` (unver) | [Report](Save-Format-B8QE-r0-55c61cd0ab12c4c8) |
| Rayman - Hoodlums' Revenge (Europe) (En,Fr,De,Es,It,Nl) | `BRYP-r0-7669b9f2630d5eca` | `comm-004` | `MEDIUM` | 21 | 6 | 20 | `sum16_le@0x0` (OK), `sum16_le@0x68` (OK) | [Report](Save-Format-BRYP-r0-7669b9f2630d5eca) |
| Robots (Europe) (En,Fr,De,Es,It) | `BRTP-r0-4ecd011cf0d9174c` | `comm-006` | `MEDIUM` | 13 | 5 | 17 | `sum16_le@0x18` (OK), `sum16_le@0xb8` (unver) | [Report](Save-Format-BRTP-r0-4ecd011cf0d9174c) |
| Shaman King Card Game - Chou Senjiryakketsu 2 (Japan) | `AKAJ-r0-be5421eda8eac576` | `comm-002` | `MEDIUM` | 40 | 7 | 14 | `custom@0x8` (OK), `custom@0xa` (OK) | [Report](Save-Format-AKAJ-r0-be5421eda8eac576) |
| Sims 2, The - Pets (Europe) (En,Fr,De,Es,It,Nl) | `B4OX-r0-ff7ba5c9a372373c` | `comm-015` | `MEDIUM` | 20 | 6 | 27 | `sum16_le@0x0` (OK), `sum16_le@0x2` (OK) | [Report](Save-Format-B4OX-r0-ff7ba5c9a372373c) |
| Sims, The - Bustin' Out (USA) (En,Fr,De,Es,It,Nl) (Rev 1) | `ASIE-r1-c1fc9976b968336f` | `comm-006` | `MEDIUM` | 13 | 5 | 21 | `custom@0xe` (OK), `custom@0x806` (unver) | [Report](Save-Format-ASIE-r1-c1fc9976b968336f) |
| Snap Kid's (Japan) | `AEAJ-r0-2147033af285ca33` | `—` | `MEDIUM` | 17 | 4 | 9 | `sum8@0x7d58` (OK) | [Report](Save-Format-AEAJ-r0-2147033af285ca33) |
| SpongeBob SquarePants and Friends - Battle for Volcano Island (Europe) (En,Fr,De,Es,It,Nl) | `BNVP-r0-6e37f1cb4eaf5067` | `comm-003` | `MEDIUM` | 14 | 6 | 12 | `custom@0x1d0` (OK), `custom@0xc` (unver) | [Report](Save-Format-BNVP-r0-6e37f1cb4eaf5067) |
| Spyro Orange - The Cortex Conspiracy (USA) (Rev 1) | `BSTE-r1-974ff2bab4e5d7d2` | `comm-005` | `MEDIUM` | 20 | 4 | 13 | `crc16@0xa4` (OK) | [Report](Save-Format-BSTE-r1-974ff2bab4e5d7d2) |
| Super Mario Advance 4 - Super Mario Bros. 3 (Europe) (En,Fr,De,Es,It) | `AX4P-r0-8f5f0f3dc8dc2cc5` | `comm-001` | `MEDIUM` | 16 | 6 | 19 | `sum16_le@0x8` (OK), `sum16_le@0x4` (OK) | [Report](Save-Format-AX4P-r0-8f5f0f3dc8dc2cc5) |
| Tom Clancy's Rainbow Six - Rogue Spear (USA) (En,Fr,De,Es,It) | `AR6E-r0-4bc38c2edb9cae07` | `comm-007` | `HIGH` | 50 | 5 | 21 | `sum16_le@0x20` (OK), `sum16_le@0xaa` (OK) | [Report](Save-Format-AR6E-r0-4bc38c2edb9cae07) |
| Urbz, The - Sims in the City (USA, Europe) (En,Fr,De,Es,It,Nl) | `BOCE-r0-60ee5a1720b5a61f` | `comm-006` | `MEDIUM` | 25 | 7 | 19 | `sum16_le@0xe` (OK), `sum16_le@0x0` (OK) | [Report](Save-Format-BOCE-r0-60ee5a1720b5a61f) |
| Yu-Gi-Oh! - Destiny Board Traveler (Europe) (En,Fr,De,Es,It) | `BYDP-r0-c21b68917037ee1d` | `comm-001` | `MEDIUM` | 13 | 4 | 14 | `custom@0x4006` (OK), `custom@0x7ffe` (OK) | [Report](Save-Format-BYDP-r0-c21b68917037ee1d) |
| Yu-Gi-Oh! - Reshef of Destruction (USA) | `AY8E-r0-b64014de39862621` | `comm-002` | `MEDIUM` | 7 | 3 | 11 | `custom@0x401e` (OK), `custom@0x7ffe` (OK) | [Report](Save-Format-AY8E-r0-b64014de39862621) |
| Yu-Gi-Oh! Duel Monsters 7 - Kettou Toshi Densetsu (Japan) | `AY7J-r0-a60ea170e5daaee6` | `comm-002` | `MEDIUM` | 16 | 4 | 24 | `sum16_le@0x401e` (OK), `sum16_le@0x7ffe` (OK) | [Report](Save-Format-AY7J-r0-a60ea170e5daaee6) |

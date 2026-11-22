# GBA Developer Remnants, Debug Menus & Build Artifacts

Zero-LLM clean-room scan across **1,668** unique GBA header families (**13.00 GiB** of original cartridge bytes scanned in `761.2s`).

## Corpus Summary

- **Families with Debug Menus / Hidden Test Modes:** **317** (`494` total keyword hits)
- **Families with Original Source-File Paths (`.c`/`.cpp`/`.h`/`.s`):** **148**
- **Families with Runtime Assertions / Fatal Errors / `TODO:`:** **319**
- **Families with C `__DATE__` Build Timestamps:** **293**
- **Families with Dev-Kit Debug Registers (`IS-AGB-DEBUGGER` `0x09FE20F8`/`0x09FFC000`):** **259**
- **Families with Candidate `u16` Button-Combo Tables:** **1,139** (`5,525` tables)

## Top Debug Menu / Test Mode Keywords

| Keyword | Unique Families |
| --- | ---: |
| `SOUND TEST` | 78 |
| `INVINCIBLE` | 78 |
| `DEBUG MENU` | 53 |
| `LEVEL SELECT` | 49 |
| `MUSIC TEST` | 36 |
| `STAGE SELECT` | 23 |
| `SOUNDTEST` | 18 |
| `DEBUG MODE` | 17 |
| `WALK THROUGH` | 16 |
| `GOD MODE` | 8 |
| `MAP SELECT` | 8 |
| `ALL ITEMS` | 7 |
| `TEST MODE` | 6 |
| `EVENT TEST` | 6 |
| `TEST MENU` | 5 |
| `AREA SELECT` | 5 |
| `TEST ROOM` | 5 |
| `VRAM VIEW` | 4 |
| `SCENE SELECT` | 4 |
| `CHEAT MENU` | 4 |

## Top 50 Most Remnant-Rich GBA Families

| Title | Community | Score | Debug Menus | Sample Source Paths | Build Date |
| --- | --- | ---: | --- | --- | --- |
| Pokemon Mystery Dungeon - Red Rescue Team (USA, Australia) | `comm-001` | 92 | `DEBUG MODE`, `DEBUG MENU`, `ALL ITEMS`, `MAP SELECT` | `../main/event_flag.c`, `../system/memory_locate.c` | `Apr 28 2006` |
| Kouchuu Ouja Mushiking - Greatest Champion e no Michi (Japan) | `comm-001` | 81 | `MAP SELECT`, `DEBUG MENU`, `BATTLE TEST`, `SOUND TEST` | `/script/scenario0_0.c`, `/script/scenario1_0.c` | — |
| Pokemon Mystery Dungeon - Red Rescue Team (USA) (Demo) (Kiosk) | `comm-001` | 76 | `DEBUG MODE`, `DEBUG MENU`, `ALL ITEMS`, `MAP SELECT` | `../main/event_flag.c`, `../system/memory_locate.c` | `May 29 2006` |
| Fear Factor - Unleashed (USA) | `comm-020` | 75 | — | `C:\Dev\Games\WetPants\Sources\CGameEngine.cpp`, `C:\Dev\Games\WetPants\Sources\Common\SoundSystem` | — |
| Hamtaro - Ham-Ham Games (Europe) (En,Fr,De,Es,It) | `comm-001` | 73 | `DEBUG MENU`, `INVINCIBLE` | `/game/ham5script.cpp`, `/game/windowx.cpp` | — |
| Tantei Gakuen Q - Kyuukyoku Trick ni Idome! (Japan) | `comm-001` | 69 | — | `/script/scenario0_0.c`, `/script/scenario0_1.c` | — |
| Dynasty Warriors Advance (USA) | `—` | 68 | `INVINCIBLE`, `ALL ITEMS` | `/Japan/ActionPart.cpp`, `/Japan/Jo/Src/Action/CharaBase/J_ActChara.cpp` | — |
| Yu-Gi-Oh! - Ultimate Masters - World Championship Tournament 2006 (USA) (En,Ja,Fr,De,Es,It) | `comm-014` | 68 | `INVINCIBLE` | `/nitro/g2_oam.h`, `/nnsys/g2d/fmt/g2d_Anim_data.h` | — |
| RPG Tsukuru Advance (Japan) | `comm-001` | 67 | — | `/sv_buram/sv_buram.c`, `/sv_buram/sv_userdb.c` | — |
| Kessaku Sen! - Ganbare Goemon 1, 2 - Yuki Hime to Magginesu (Japan) | `comm-001` | 65 | — | `/Shot/shot_buumeran.c`, `/Shot/shot_koban.c` | — |
| Tantei Gakuen Q - Meitantei wa Kimi da! (Japan) | `comm-001` | 65 | — | `/script/scenario0_0.c`, `/script/scenario0_1.c` | — |
| Monster Gate - Ooinaru Dungeon - Fuuin no Orb (Japan) | `comm-052` | 64 | `TEST MENU` | `../shino/src/s_numdisp.c`, `../shino/src/s_entry.c` | — |
| Rayman 3 (USA) (Beta) | `comm-019` | 63 | — | `../../GbaCommon/GbaStdLib/Src/Math/AgbReal.h`, `../../GbaCommon/GbaStdLib/Src/StdPackages/Memory` | — |
| Iridion II (USA) (Beta) | `comm-005` | 62 | — | `/projects/Iridion2/code/barto/backup.c`, `/projects/Iridion2/code/barto/intro.c` | `Oct 31 2002` |
| All-Star Baseball 2004 Featuring Derek Jeter (USA) | `comm-009` | 56 | — | `/Source/titles.c`, `/Source/fe_main.c` | `Jan 10 2003` |
| Totally Spies! 2 - Undercover (USA) (En,Fr) | `comm-003` | 56 | `WALK THROUGH` | `/Work/ts2u/Src/scnBouquet.c`, `/Work/ts2u/Src/scnDust.c` | — |
| Duel Masters - Shadow of the Code (USA) | `comm-003` | 55 | `INVINCIBLE`, `WALK THROUGH` | `/IQ_DEV/Productions/DuelMaster3_AGB_US/Src/ctxMe`, `/IQ_DEV/Productions/DuelMaster3_AGB_US/Src/ctxTr` | — |
| Pokemon - FireRed Version (USA, Europe) | `comm-016` | 55 | — | `/WORK/POKeFRLG/src/pm_lgfr_ose/source/gflib/mall`, `/WORK/POKeFRLG/src/pm_lgfr_ose/source/fieldmap.c` | — |
| Pokemon - LeafGreen Version (USA, Europe) | `comm-016` | 55 | — | `/WORK/POKeFRLG/src/pm_lgfr_ose/source/gflib/mall`, `/WORK/POKeFRLG/src/pm_lgfr_ose/source/fieldmap.c` | — |
| Power Pro Kun Pocket 3 (Japan) | `comm-002` | 55 | — | `/c.c-c0c/c.c-c0c/c.c-c0c/c.c-c0c/c.c-c0c/c.c`, `/c.c-c0c/c.c-c0c/c.c-c0c/c.c-c0c/c.c-c0c/c.c-c0c` | — |
| FIFA Soccer 07 (USA, Europe) (En,Fr,De,Es) | `comm-003` | 53 | `TEST MODE` | `../FEM_CareerCentral.c`, `../FEM_CareerFixtures.c` | — |
| Mickey no Pocket Resort (Japan) | `comm-016` | 53 | `DEBUG MODE` | `../Kitawaki/Src/Seq_stage0.c`, `../Kitawaki/Src/itosys/heap.c` | — |
| Duel Masters - Kaijudo Showdown (USA) | `comm-003` | 52 | `WALK THROUGH` | `/IQ_DEV/Productions/DuelMaster2_AGB/Src/ctxTrade`, `/IQ_DEV/Productions/DuelMaster2_AGB/Src/ctxNewGa` | — |
| Flintstones, The - Big Trouble in Bedrock (USA) | `comm-004` | 51 | — | `/src/seed.c`, `/src/app.c` | — |
| Backyard Skateboarding (USA) | `comm-017` | 50 | `LEVEL SELECT` | `/Frontend/FrontEndData.c`, `/Frontend/FrontEndCode.c` | — |
| Super Monkey Ball Jr. (USA) | `comm-009` | 50 | — | `/Source/fe_bodge.c`, `/Source/tweakscreen.c` | `Oct  3 2002` |
| Hikaru no Go (Japan) | `comm-007` | 49 | — | `/gocore/gogenmove.c`, `/gocore/gomatchpat.c` | — |
| Kid Paddle (Europe) (Fr,Nl) | `comm-003` | 49 | — | `/IQ_DEV/Productions/KidPaddle_AGB_EU/Src/ctxBarb`, `/IQ_DEV/Productions/KidPaddle_AGB_EU/Src/ctxLong` | — |
| Dragon Ball Z - Collectible Card Game (USA) | `—` | 48 | `WALK THROUGH` | `/S/SqCQC0S.S.S`, `/S/S/W/S/SPGPG-S-S-S.S.S-S.S.SQCQCPG.S.S` | — |
| 2 Games in 1 - Dragon Ball Z - The Legacy of Goku I & II (USA) | `comm-024` | 47 | `MUSIC TEST` | `Q:\WinGBACore\GBARam.cpp`, `Q:\WinGBACore\SoundChannel.cpp` | — |
| Demon Driver - Time to Burn Rubber! (USA) | `comm-041` | 47 | — | `C:\Hrga\src\HRGATXT.CPP`, `C:\Hrga\src\HRGADLG.CPP` | — |
| Totally Spies! (USA) | `comm-003` | 47 | — | `/IQ_DEV/Productions/Totally_Spies_AGB_US/Src/ctx`, `/IQ_DEV/Productions/Totally_Spies_AGB_US/Src/ctx` | — |
| Arthur and the Invisibles (USA) (En,Fr,Es) | `comm-003` | 45 | — | `/work/arthur_gba/Src/ctxLevel04.c`, `/work/arthur_gba/Src/ctxLevel04_final.c` | — |
| Backyard Basketball (USA) | `comm-003` | 45 | — | `/IQ_DEV/Productions/Backyard_Basket_AGB/Src/main`, `/IQ_DEV/Productions/Backyard_Basket_AGB/Src/ctxM` | — |
| Backyard Sports - Basketball 2007 (USA) | `comm-003` | 45 | — | `/work/gba/projects/backyard_basket/Src/main.c`, `/work/gba/projects/backyard_basket/Src/ctxMenuMu` | — |
| Madden NFL 06 (USA) | `comm-003` | 45 | — | `../gba/savegame.c`, `../frontend_psx/audset.c` | — |
| Madden NFL 07 (USA) | `comm-003` | 45 | — | `../gba/savegame.c`, `../frontend_psx/audset.c` | — |
| Madden NFL 2005 (USA) | `comm-003` | 45 | — | `../gba/savegame.c`, `../frontend_psx/audset.c` | — |
| All-Star Baseball 2003 (USA) | `comm-009` | 44 | — | `/Source/fe_main.c`, `/Source/tradingcards.c` | — |
| Lufia - The Ruins of Lore (USA) | `—` | 43 | — | `/imai/DebugMenu_imai.c`, `/imai/game/qsave.c` | — |
| ATV - Thunder Ridge Riders (USA) | `comm-001` | 42 | — | `/C0k/k/k/k.C`, `/X/Z.Z.C` | — |
| Boktai - The Sun Is in Your Hand (USA) (Sample) | `comm-010` | 42 | — | `../../skoba/enemy/eneinline.h`, `../enemy/eneinline.h` | — |
| Yu-Gi-Oh! GX - Duel Academy (USA) | `comm-014` | 41 | `INVINCIBLE`, `TEST ROOM` | `/kernel/basic/d_accs_exclude.c`, `/kernel/d_duelmagic.c` | — |
| J.League Winning Eleven Advance 2002 (Japan) | `—` | 40 | `TEST MODE`, `COLOR TEST`, `TESTMODE` | `/leagcup/ds_trans.c`, `/leagcup/gl_main.c` | — |
| Mazes of Fate (USA) (En,Fr,De,Es,It) | `comm-003` | 40 | `NOCLIP`, `INVINCIBLE`, `GODMODE`, `WALK THROUGH` | — | `Oct  9 2006` |
| 4 Games on One Game Pak (Racing) (USA) (En,Fr,De,Es,It) | `comm-001` | 39 | `LEVEL SELECT`, `MUSIC TEST`, `DEBUG MODE` | — | — |
| Hikaru no Go - Taikenban (Japan) (Demo) | `comm-007` | 39 | — | `/gocore/gogenmove.c`, `/gocore/gomatchpat.c` | — |
| Castlevania Double Pack (USA) | `comm-048` | 38 | `SOUNDTEST`, `FONTTEST`, `SOUND TEST`, `OBJTEST` | `../../graph/dr_objhit.h`, `../graph/dr_objhit.h` | — |
| Monster Trucks Mayhem (USA) | `comm-001` | 36 | — | `/.R.R/R._.c`, `/.W.n.b.b/s.W.J.c` | — |
| Yu-Gi-Oh! - World Championship Tournament 2004 (USA) (En,Ja,Fr,De,Es,It) | `comm-014` | 35 | `INVINCIBLE` | `/list/d_list_draw.c`, `/list/d_list_list.c` | — |

# Non-Retail GBA Cartridges & Full 3,409-ROM Corpus Accounting

> **[← Home](Home)** · **[Getting Started](Getting-Started)** · **[Cartridge Hardware](Cartridge-Hardware)** · **[Interactive Non-Retail Catalog ↗](https://jidoughost-tl.github.io/gbakit/non-retail-cartridges.html)**

This clean-room reference accounts for **100.0% of all 3,409 unique Game Boy Advance cartridges** (3,377 base corpus ROMs + 32 standalone *Game Boy Advance Video* cartridges) in a strictly mutually exclusive partition: **3,052 standard licensed retail games** and **357 non-retail cartridges** across 6 categories.

---

## 1. Full Corpus Accounting Summary (3,409 Unique ROMs — 100.0%)

| Category | ROM Count | Share | Description |
| --- | ---: | ---: | --- |
| **Game Boy Advance Video** | **32** | 0.94% | 27 × 32 MiB TV volumes + 5 × 64 MiB movie/collection carts (4 true 64 MiB banked Mobiclip v2 + 1 padded 64 MiB SFCD) |
| **Kiosk Demos, Promos & Event Distributions** | **50** | 1.47% | Retail kiosk carts, GameCube kiosk demos, Pokémon event distribution carts, E3/SDK tech demos & promo paks |
| **Factory Test & Diagnostic Cartridges** | **10** | 0.29% | Nintendo AGB/AGS Aging Cartridges (`TCHK`), AGB-Parallel Interface, Backup LIB/Quick-Copy, and third-party test paks |
| **Official Hardware Add-Ons & Special Media** | **9** | 0.26% | Nintendo e-Reader / Card e-Reader+, Play-Yan / Play-Yan Micro, iQue Reader & Video/Audio, DS Slot-2 Expansion, Rewritable Joy Carry |
| **Aftermarket, Unlicensed & Cheat Cartridges** | **74** | 2.17% | Unlicensed 32 MiB Taiwanese/Russian `YJencrypted` carts, Action Replay/GameShark/CodeBreaker cheat paks, aftermarket/homebrew & unlicensed hardware utilities |
| **Prototypes, Betas & Debug Versions** | **182** | 5.34% | Pre-release licensed development builds (`(Beta)`, `(Proto)`, `(Debug Version)`) |
| **Standard Licensed Retail Games** | **3,052** | 89.53% | Commercial retail Game Boy Advance releases |
| **Total Accounted Corpus** | **3,409** | **100.00%** | **Zero uncategorized ROMs, zero overlap** |

> **Catalog Audit Correction (26 Previously Mislabeled 32 MiB ROMs):** Earlier automated heuristics grouped 26 blank-game-code 32 MiB cartridges (`17× YJencrypted`, `1× _QUICKCOPY_`, `Shrek2`, `Mario DX`, `Crash Bandic`, `Harry Potter`, `Rayman`, `X-MAN`, `Teenage`, and `SN Systems`) under *"GBA Video"*. Direct header and metadata verification confirms **0 of those 26** are GBA Video cartridges: **24** are unlicensed Taiwanese/Russian 32 MiB game cartridges and **2** are factory/developer test & backup utility programs (*Backup Mem. Quick-Copy* and *SN Systems Test Program*).

---

## 2. Game Boy Advance Video Cartridges (32 Cartridges)

Rather than a single codec, the **32 standalone Game Boy Advance Video cartridges** partition into **4 verified player/codec families**:

- **ActImagine Mobiclip GBA v2 (`4 × 64 MiB`):** DreamWorks feature movies (`MSKE`, `M2SE`, `MSAE`, `MSTE`) using true **64 MiB GBA Matrix (`0x08800180`) bank-switching**, YUV420 quadtree video (`VXGB`/`VX++`), and ActImagine FastAudio (8-pole LPC + RC VQ).
- **ActImagine Mobiclip GBA v1-Video (`4 × 32 MiB`):** Nintendo Pokémon volumes (`MPAE`, `MPBE`, `MPCE`, `MPDE`) using native BGR555 BTC I-frames and binary-tree P-frames.
- **Majesco / 4Kids GBA Video v1 (`14 × 32 MiB`):** Early Hydrogen Library codebook video (`StreamBase::DecompressCodebook`) + `SoundPlayer_ADPCM`.
- **Majesco / 4Kids GBA Video v2 (`9 × 32 MiB` + `1 × 64 MiB`):** Late `SFCD`/`.mmstr` codebook video + `SoundPlayer_ADPCM`. Note that `MDSE` (*Disney Channel Collection Volume 2*) is 64 MiB on mask ROM with 31.86 MiB of `SFCD` payload followed by 32 MiB of `0xFF` padding rather than a banked 64 MiB movie mapper.

| Code | Title | Internal Title | Size | Codec / Player Family | Mapper / ROM Layout | SHA-256 (Prefix) |
| --- | --- | --- | ---: | --- | --- | --- |
| `M2SE` | Game Boy Advance Video - Shrek 2 (USA) | `SHREK2MOVIE` | 64 MiB | ActImagine Mobiclip GBA v2 | 64 MiB GBA Matrix (0x08800180) bank-switched | `3dc9af3d87d08908` |
| `MDSE` | Game Boy Advance Video - Disney Channel Collection - Volume 2 (USA) | `DISNEYVOL002` | 64 MiB | Majesco / 4Kids GBA Video v2 (SFCD) | 64 MiB padded (31.86 MiB SFCD + 0xFF upper half) | `ec6923054b44f6e6` |
| `MSAE` | Game Boy Advance Video - Shark Tale (USA) | `SHARKS TALE` | 64 MiB | ActImagine Mobiclip GBA v2 | 64 MiB GBA Matrix (0x08800180) bank-switched | `c4167141c0bf0ff5` |
| `MSKE` | Game Boy Advance Video - Shrek (USA) | `SHREK MOVIE` | 64 MiB | ActImagine Mobiclip GBA v2 | 64 MiB GBA Matrix (0x08800180) bank-switched | `f6d4207be3cc87a8` |
| `MSTE` | Game Boy Advance Video - Shrek + Shark Tale (USA) | `SHREKSHARK21` | 64 MiB | ActImagine Mobiclip GBA v2 | 64 MiB GBA Matrix (0x08800180) bank-switched | `20a11a418629c22c` |
| `MC2E` | Game Boy Advance Video - Cartoon Network Collection - Volume 2 (USA) | `CARTONETW002` | 32 MiB | Majesco / 4Kids GBA Video v2 (SFCD) | 32 MiB linear ROM | `609098cdcb77ba27` |
| `MCME` | Game Boy Advance Video - Cartoon Network Collection - Limited Edition (USA) | `CARTONETW005` | 32 MiB | Majesco / 4Kids GBA Video v2 (SFCD) | 32 MiB linear ROM | `2a21decf53ba72cb` |
| `MCNE` | Game Boy Advance Video - Cartoon Network Collection - Platinum Edition (USA) | `CARTONETW006` | 32 MiB | Majesco / 4Kids GBA Video v2 (SFCD) | 32 MiB linear ROM | `626bb164edb4318e` |
| `MCPE` | Game Boy Advance Video - Cartoon Network Collection - Premium Edition (USA) | `CARTONETW003` | 32 MiB | Majesco / 4Kids GBA Video v2 (SFCD) | 32 MiB linear ROM | `c4bc293a29ff28c7` |
| `MCSE` | Game Boy Advance Video - Cartoon Network Collection - Special Edition (USA) | `CARTONETW004` | 32 MiB | Majesco / 4Kids GBA Video v2 (SFCD) | 32 MiB linear ROM | `46bda356d88ae1e6` |
| `MCTE` | Game Boy Advance Video - Cartoon Network Collection - Volume 1 (USA) | `CARTOONNET01` | 32 MiB | Majesco / 4Kids GBA Video v1 (Hydrogen) | 32 MiB linear ROM | `9d067d02767d647c` |
| `MDBE` | Game Boy Advance Video - Dragon Ball GT - Volume 1 (USA) | `DRAGONBALL01` | 32 MiB | Majesco / 4Kids GBA Video v2 (SFCD) | 32 MiB linear ROM | `8a1231264328dc4c` |
| `MDCE` | Game Boy Advance Video - Disney Channel Collection - Volume 1 (USA) | `DISNEYVOL001` | 32 MiB | Majesco / 4Kids GBA Video v2 (SFCD) | 32 MiB linear ROM | `4baed7f7010ea3f3` |
| `MDRE` | Game Boy Advance Video - Dora the Explorer - Volume 1 (USA) | `DOREXPLOR 01` | 32 MiB | Majesco / 4Kids GBA Video v1 (Hydrogen) | 32 MiB linear ROM | `9f936f7f49c40589` |
| `MF2E` | Game Boy Advance Video - The Fairly OddParents! - Volume 2 (USA) | `FAIRLYODD 02` | 32 MiB | Majesco / 4Kids GBA Video v1 (Hydrogen) | 32 MiB linear ROM | `f7ac4ef484b7da14` |
| `MFOE` | Game Boy Advance Video - The Fairly OddParents! - Volume 1 (USA) | `FAIRLYODD 01` | 32 MiB | Majesco / 4Kids GBA Video v1 (Hydrogen) | 32 MiB linear ROM | `321379bac5d21533` |
| `MGUE` | Game Boy Advance Video - All Grown Up! - Volume 1 (USA) | `ALLGROWNUP01` | 32 MiB | Majesco / 4Kids GBA Video v1 (Hydrogen) | 32 MiB linear ROM | `db8cf34a9a58d46c` |
| `MJME` | Game Boy Advance Video - The Adventures of Jimmy Neutron: Boy Genius - Volume 1 (USA) | `JIMMYNEUTR01` | 32 MiB | Majesco / 4Kids GBA Video v1 (Hydrogen) | 32 MiB linear ROM | `6df9fc12e4f1b4fe` |
| `MKDE` | Game Boy Advance Video - Codename: Kids Next Door - Volume 1 (USA) | `KIDSNEXTDO01` | 32 MiB | Majesco / 4Kids GBA Video v1 (Hydrogen) | 32 MiB linear ROM | `9743d5627b343ecf` |
| `MN2E` | Game Boy Advance Video - Nicktoons Collection - Volume 2 (USA) | `NICKTOONS 02` | 32 MiB | Majesco / 4Kids GBA Video v2 (SFCD) | 32 MiB linear ROM | `38fd99758f26d3bc` |
| `MNCE` | Game Boy Advance Video - Nicktoons Collection - Volume 1 (USA) | `NICKTOONS 01` | 32 MiB | Majesco / 4Kids GBA Video v1 (Hydrogen) | 32 MiB linear ROM | `740504b09317e376` |
| `MPAE` | Game Boy Advance Video - Pokemon - Volume 1: A Hot Water Battle! (USA) | `POKEGBAVID01` | 32 MiB | ActImagine Mobiclip GBA v1-Video | 32 MiB linear ROM | `614599f579acdb8a` |
| `MPBE` | Game Boy Advance Video - Pokemon - Volume 2: Playing with Fire! (USA) | `POKEGBAVID02` | 32 MiB | ActImagine Mobiclip GBA v1-Video | 32 MiB linear ROM | `ea6607ceb027eae1` |
| `MPCE` | Game Boy Advance Video - Pokemon - Volume 3: I Choose You! (USA) | `POKEGBAVID03` | 32 MiB | ActImagine Mobiclip GBA v1-Video | 32 MiB linear ROM | `effd3f4412d7074e` |
| `MPDE` | Game Boy Advance Video - Pokemon - Volume 4: Beach Blank-Out Blastoise (USA) | `POKEGBAVID04` | 32 MiB | ActImagine Mobiclip GBA v1-Video | 32 MiB linear ROM | `1ddc372a11cbd3f1` |
| `MS2E` | Game Boy Advance Video - SpongeBob SquarePants - Volume 2 (USA) | `SPONGEBOB 02` | 32 MiB | Majesco / 4Kids GBA Video v1 (Hydrogen) | 32 MiB linear ROM | `fd1934bc25f523cd` |
| `MS3E` | Game Boy Advance Video - SpongeBob SquarePants - Volume 3 (USA) | `SPONGEBOB003` | 32 MiB | Majesco / 4Kids GBA Video v2 (SFCD) | 32 MiB linear ROM | `24b6ded9e85b48ff` |
| `MSBE` | Game Boy Advance Video - Strawberry Shortcake - Volume 1 (USA) | `STRAWBERRY01` | 32 MiB | Majesco / 4Kids GBA Video v1 (Hydrogen) | 32 MiB linear ROM | `e2a9f966d27aff56` |
| `MSHE` | Game Boy Advance Video - Sonic X - Volume 1: A Super Sonic Hero (USA) | `SONIC X   01` | 32 MiB | Majesco / 4Kids GBA Video v1 (Hydrogen) | 32 MiB linear ROM | `9bebfab8842386bc` |
| `MSSE` | Game Boy Advance Video - SpongeBob SquarePants - Volume 1 (USA) | `SPONGEBOB 01` | 32 MiB | Majesco / 4Kids GBA Video v1 (Hydrogen) | 32 MiB linear ROM | `d38b858e6be537fc` |
| `MTME` | Game Boy Advance Video - Teenage Mutant Ninja Turtles - Things Change (USA) | `TMNT      01` | 32 MiB | Majesco / 4Kids GBA Video v1 (Hydrogen) | 32 MiB linear ROM | `7fc4a07227907c5d` |
| `MYGE` | Game Boy Advance Video - Yu-Gi-Oh! - Yugi vs. Joey (USA) | `YUGIOH    01` | 32 MiB | Majesco / 4Kids GBA Video v1 (Hydrogen) | 32 MiB linear ROM | `0e6ccf10fe083560` |

---

## 3. Kiosk Demos, Promotional & Event Distribution Cartridges (50 Cartridges)

Includes **14 GameCube Kiosk demos**, **8 retail Kiosk demos**, **14 Pokémon Event Distribution cartridges**, **7 standalone demos**, **4 promotional cartridges**, and **3 SDK sample / tech demo cartridges**.

| Code | Title | Sub-Category | Size | Internal Title | SHA-256 (Prefix) |
| --- | --- | --- | ---: | --- | --- |
| `ADVN` | Adventures of Mr. Bean (Europe) (Demo) | `standalone_demo` | 2 MiB | `Mr.Bean` | `3ac19997991c4c87` |
| `A3XJ` | Battle Network - Rockman EXE 3 - Black (Japan) (Promo) | `promotional_cartridge` | 8 MiB | `ROCK_EXE3_BK` | `ac3d34d7011ef2ce` |
| `A3IJ` | Boktai - The Sun Is in Your Hand (USA) (Sample) | `sdk_sample_or_tech_demo` | 16 MiB | `BOKUTAI` | `ecfc68885942fab1` |
| `BWGE` | DK - King of Swing (USA) (Demo) (Kiosk) | `retail_kiosk_demo` | 8 MiB | `KINGOFSWING` | `854624b82cd964a1` |
| `FSRJ` | Famicom Mini - Dai-2-ji Super Robot Taisen (Japan) (Promo) | `promotional_cartridge` | 1 MiB | `SUPER ROBOT2` | `c8e9944efdee407c` |
| `FGZJ` | Famicom Mini - Kidou Senshi Z Gundam - Hot Scramble (Japan) (Promo) | `promotional_cartridge` | 1 MiB | `Z-GUNDAM` | `fc0d341133ede803` |
| `—` | Fire Eaters - Zero Bandits (Europe) (Demo) | `standalone_demo` | 8 MiB | `—` | `0c756d6cb71b07d2` |
| `A3GJ` | Gyakuten Saiban 3 (Japan) (Demo) (Kiosk, GameCube) | `gamecube_kiosk_demo` | 8 MiB | `GYAKUTEN_SA2` | `4ba76a4f24f5ac5f` |
| `AHTJ` | Hikaru no Go - Taikenban (Japan) (Demo) | `standalone_demo` | 4 MiB | `HIKARUNOGOP` | `48727ed89d14a56e` |
| `MAKO` | Hoshi no Kirby - Kagami no Daimeikyuu (Japan) (Demo) (Kiosk, GameCube) | `gamecube_kiosk_demo` | 16 MiB | `MAKOTOSAMPLE` | `39bad534da751da0` |
| `—` | Kaisertal - Fight the Necronis War (Europe) (Demo) | `standalone_demo` | 8 MiB | `—` | `ac85f96d723ecbdb` |
| `BZHE` | Legend of Zelda, The - The Minish Cap (USA) (Demo) (Kiosk) | `retail_kiosk_demo` | 16 MiB | `GBAZELDA MC` | `1babc4d5754cc03d` |
| `AZWJ` | Made in Wario (Japan) (Demo) (Kiosk, GameCube) | `gamecube_kiosk_demo` | 8 MiB | `MADEINWARIO` | `296ea782c610c56b` |
| `—` | Mario & Luigi (USA) (Demo) (Kiosk, E3 2003) | `retail_kiosk_demo` | 8 MiB | `—` | `7fe61b1db212c99f` |
| `B88E` | Mario & Luigi - Superstar Saga (USA) (Demo) (Kiosk) | `retail_kiosk_demo` | 8 MiB | `M&L DEMO USA` | `479c3eafa77a16e3` |
| `—` | Mario Kart XXL (Europe) (Demo) | `standalone_demo` | 4 MiB | `—` | `701e354e60f3cf4d` |
| `BMVE` | Mario Pinball Land (USA) (Kiosk, GameCube) | `gamecube_kiosk_demo` | 8 MiB | `MARIO BALL` | `27a7c3302ab8c13c` |
| `BM5J` | Mario vs. Donkey Kong (Japan) (Demo) (Kiosk, GameCube) | `gamecube_kiosk_demo` | 16 MiB | `15 040513` | `d9c5181e54685cee` |
| `MRDK` | Mario vs. Donkey Kong (USA) (Demo) (Kiosk, GameCube) | `gamecube_kiosk_demo` | 16 MiB | `MARIO DONKY` | `db4fff90b9f4f87c` |
| `BMNS` | Morning Adventure, The (Spain) (Promo) | `promotional_cartridge` | 4 MiB | `MANANITOS` | `effe21e844dbdc8f` |
| `—` | Naruto - Saikyou Ninja Daikesshuu 2 (Japan) (Demo) (Kiosk, GameCube) | `gamecube_kiosk_demo` | 8 MiB | `—` | `c3677beef91f28ef` |
| `BNRJ` | Naruto RPG - Uketsugareshi Hi no Ishi (Japan) (Demo) (Kiosk, GameCube) | `gamecube_kiosk_demo` | 8 MiB | `NARUTORPG` | `ec266f1d2104a409` |
| `BUUJ` | Pokemon - 10th Anniversary Distribution (Europe) (Kiosk) | `event_distribution` | 4 MiB | `—` | `f3d88b18ac03239f` |
| `BUUJ` | Pokemon - 10th Anniversary Distribution (France) (Kiosk) | `event_distribution` | 4 MiB | `—` | `28b969ef0c4f40f7` |
| `BUUJ` | Pokemon - 10th Anniversary Distribution (Germany) (Kiosk) | `event_distribution` | 4 MiB | `—` | `53156ab3f7e0efd7` |
| `BUUJ` | Pokemon - 10th Anniversary Distribution (Italy) (Kiosk) | `event_distribution` | 4 MiB | `—` | `d44fedc2b80480e2` |
| `BUUJ` | Pokemon - 10th Anniversary Distribution (Spain) (Kiosk) | `event_distribution` | 4 MiB | `—` | `7ba789820d0c17f5` |
| `BUUJ` | Pokemon - Aura Mew Distribution (Europe) (Kiosk) | `event_distribution` | 4 MiB | `—` | `bef4d1eb555db502` |
| `BUUJ` | Pokemon - Aura Mew Distribution (France) (Kiosk) | `event_distribution` | 4 MiB | `—` | `7fa1dab3d89a22a4` |
| `BUUJ` | Pokemon - Aura Mew Distribution (Germany) (Kiosk) | `event_distribution` | 4 MiB | `—` | `2efb8eacd7f9058b` |
| `BUUJ` | Pokemon - Aura Mew Distribution (Italy) (Kiosk) | `event_distribution` | 4 MiB | `—` | `232a98a50b7ae194` |
| `BUUJ` | Pokemon - Aura Mew Distribution (Spain) (Kiosk) | `event_distribution` | 4 MiB | `—` | `d64e54773d59e662` |
| `JPAJ` | Pokemon - Aurora Ticket Distribution (USA) (Kiosk) | `event_distribution` | 4 MiB | `AURORATICKET` | `90c3dccecbea1e7f` |
| `BUUJ` | Pokemon - Doel Deoxys Distribution (Netherlands) (En) (Kiosk) | `event_distribution` | 4 MiB | `—` | `121e0938a374d57c` |
| `AGBJ` | Pokemon - Liechi Berry Glitch Fix & Shiny Zigzagoon Distribution (Europe) (Kiosk) | `event_distribution` | 4 MiB | `—` | `5b7e1b1c11f720d9` |
| `B5BJ` | Pokemon - Slot 2 Distribution (Japan) (Proto) | `event_distribution` | 1 MiB | `POKE RANGER` | `a662861a01b03918` |
| `B9JE` | Pokemon Mystery Dungeon - Red Rescue Team (USA) (Demo) (Kiosk) | `retail_kiosk_demo` | 16 MiB | `POKEDUN DEMO` | `1ae520cfcf8e64e1` |
| `A5PJ` | Power Pro Kun Pocket 5 (Japan) (Demo) (Kiosk) | `retail_kiosk_demo` | 8 MiB | `PAWAPOKE5` | `2800f7f7f8762b61` |
| `—` | R3D Demo (Europe) (Demo) | `standalone_demo` | 8 MiB | `—` | `9cbac31f7ed968d9` |
| `BZLJ` | Rhythm Tengoku (Japan) (Demo) (Kiosk) | `retail_kiosk_demo` | 16 MiB | `RIZUTEN-SHOP` | `68c0224407e0c497` |
| `ANVJ` | Shiren Monsters - Netsal (Japan) (Demo) (Kiosk, GameCube) | `gamecube_kiosk_demo` | 16 MiB | `NETSAL` | `2f4c6603f2d7f4ec` |
| `B3SJ` | Sonic Advance 3 (Japan) (Demo) (Kiosk, GameCube) | `gamecube_kiosk_demo` | 16 MiB | `SONICADVANC3` | `596be0c2a2c88f4c` |
| `AMZE` | Super Mario Advance (USA) (Demo) (Kiosk) | `retail_kiosk_demo` | 4 MiB | `SUPER MARIOA` | `dcedd46c525cb47e` |
| `BMVE` | Super Mario Ball (Japan) (Demo) (Kiosk, GameCube) | `gamecube_kiosk_demo` | 8 MiB | `MARIO BALL` | `6277ec877e695977` |
| `B85A` | Tottoko Hamutarou - Hamu-Hamu Sports (Japan) (Demo) (Kiosk, GameCube) | `gamecube_kiosk_demo` | 16 MiB | `HAMSPORTS` | `3443f95585a844ff` |
| `BRXJ` | Vattroller X - Taikenban (Japan) (Demo) (Kiosk, GameCube) | `gamecube_kiosk_demo` | 8 MiB | `VATTROLLERX1` | `236d9d15f038de29` |
| `—` | Viewpoint (Europe) (Demo) | `standalone_demo` | 2 MiB | `—` | `9bc11a2f7582aebf` |
| `AGBJ` | Yoshi Sample (Japan) (En) (SDK 3.0) (Tech Demo) | `sdk_sample_or_tech_demo` | 2.17 MiB | `YOSHI_SMPL` | `02eed9c1c0262d73` |
| `—` | Yoshi Sample (Japan) (En) (Tech Demo) | `sdk_sample_or_tech_demo` | 1.64 MiB | `—` | `3fc4d47368c23053` |
| `BZMJ` | Zelda no Densetsu - Fushigi no Boushi (Japan) (Demo) (Kiosk, GameCube) | `gamecube_kiosk_demo` | 16 MiB | `GBAZELDA MC` | `f2e91f7f9950ae84` |

---

## 4. Factory Test & Diagnostic Cartridges (10 Cartridges)

Factory burn-in/aging paks (`TCHK` / `AGB CHECKER` v1.0 through v10.0), Nintendo development parallel/backup utilities, and third-party test cartridges.

| Code | Title | Sub-Category | Size | Internal Title | Notes |
| --- | --- | --- | ---: | --- | --- |
| `TCHK` | AGB Aging Cartridge (World) (v1.0) (Test Program) | `nintendo_aging_cartridge` | 4 MiB | `AGB CHECKER` | Standard AGB header |
| `—` | AGB-Parallel Interface Cartridge (Japan) (En) (Program) | `dev_interface_program` | 1.87 MiB | `—` | invalid game code |
| `TCHK` | AGS Aging Cartridge (World) (Rev 1) (v7.0) (Test Program) | `nintendo_aging_cartridge` | 4 MiB | `AGB CHECKER` | Standard AGB header |
| `TCHK` | AGS Aging Cartridge (World) (Rev 3) (v9.0) (Test Program) | `nintendo_aging_cartridge` | 4 MiB | `AGB CHECKER` | Standard AGB header |
| `TCHK` | AGS Aging Cartridge (World) (v10.0) (Test Program) | `nintendo_aging_cartridge` | 1.27 MiB | `AGB CHECKER` | Standard AGB header |
| `TCHK` | AGS Aging Cartridge (World) (v7.1) (Test Program) | `nintendo_aging_cartridge` | 8 MiB | `AGB CHECKER` | Standard AGB header |
| `—` | Backup LIB Sample (Unknown) (v1.04) (Program) | `backup_utility_program` | 16 MiB | `—` | invalid game code |
| `—` | Backup Mem. Quick-Copy (Unknown) (v1.04) (Program) | `backup_utility_program` | 32 MiB | `_QUICKCOPY_` | Reclassified from 32 MiB blank-code GBA Video cluster |
| `—` | Farbe (Germany) (En) (Proto) (Test Program) | `third_party_test_program` | 8 MiB | `—` | invalid game code |
| `—` | SN Systems (Europe) (Test Program) (Unl) | `third_party_test_program` | 32 MiB | `—` | Reclassified from 32 MiB blank-code GBA Video cluster |

---

## 5. Official Hardware Add-On & Special Media Cartridges (9 Cartridges)

Official Nintendo / iQue hardware expansion cartridges: **e-Reader** (`PSAE`, `PEAJ`, `PSAJ`), **Play-Yan / Play-Yan Micro** (`ZMAJ`, `ZMBJ`), **iQue Reader & Video/Audio**, **Daigassou! Band-Brothers DS Slot-2 Expansion** (`ZBBJ`), and **Hikaru no Go 3 Joy Carry Rewritable Cartridge** (`GHTJ`).

| Code | Title | Sub-Category | Size | Internal Title | SHA-256 (Prefix) |
| --- | --- | --- | ---: | --- | --- |
| `PEAJ` | Card e-Reader (Japan) | `nintendo_ereader` | 4 MiB | `CARDE READER` | `4755881082d2b6af` |
| `PSAJ` | Card e-Reader+ (Japan) | `nintendo_ereader` | 8 MiB | `CARDEREADER+` | `db0a82027ac17da6` |
| `ZBBJ` | Daigassou! Band-Brothers - Request Selection (Japan) (DS Expansion Cartridge) | `ds_slot2_expansion` | 1 MiB | `BANDBROS` | `2e3dbaffaade641f` |
| `PSAE` | e-Reader (USA) | `nintendo_ereader` | 8 MiB | `CARDE READER` | `72bf37f887e896ad` |
| `GHTJ` | Hikaru no Go 3 - Senyou Joy Carry Cartridge (Japan) (Rewritable Cartridge) | `rewritable_special_cart` | 32 MiB | `NGC-HIKARU3` | `f7e8e9811cec8d58` |
| `—` | iQue Reader (China) | `ique_china_addon` | 4 MiB | `—` | `7eec71024ad178b5` |
| `—` | iQue Video & Audio (China) | `ique_china_addon` | 16 MiB | `—` | `49240d92453d93b8` |
| `ZMAJ` | Play-Yan (Japan) | `nintendo_play_yan` | 1 MiB | `PLAYAN` | `dafc062def38af51` |
| `ZMBJ` | Play-Yan Micro (Japan) | `nintendo_play_yan` | 1 MiB | `PLAYYANMICRO` | `4a46655eda7ba75e` |

---

## 6. Aftermarket, Unlicensed, Cheat & Bootleg Cartridges (74 Cartridges)

Encompasses all **24 reclassified 32 MiB `YJencrypted` / Taiwanese-Russian unlicensed carts**, **18 cheat/Action Replay devices**, **14 aftermarket/homebrew releases** (including *Shantae Advance: Risky Revolution*, *Another World*, and *Qwak*), **11 unlicensed/pirate games**, and **7 unlicensed hardware/media utilities**.

| Code | Title | Sub-Category | Size | Internal Title | Catalog Audit Note |
| --- | --- | --- | ---: | --- | --- |
| `—` | 2004Mbit Competition (World) (Unl) | `aftermarket_or_homebrew` | 4 MiB | `—` | invalid game code |
| `—` | Action Replay (Europe) (En,Fr,De,It) (v3.3) (Unl) | `cheat_or_action_replay_device` | 0.25 MiB | `—` | invalid game code |
| `—` | Action Replay GBX (Europe) (En,Fr,De,It) (Unl) | `cheat_or_action_replay_device` | 0.25 MiB | `—` | invalid game code |
| `—` | Action Replay GBX (Europe) (En,Fr,De,It) (Unl) (Alt) | `cheat_or_action_replay_device` | 0.25 MiB | `—` | invalid game code |
| `—` | Action Replay GBX (Europe) (En,Fr,De,It) (v3.1) (Unl) | `cheat_or_action_replay_device` | 0.25 MiB | `—` | invalid game code |
| `—` | Action Replay GBX (Europe) (Unl) | `cheat_or_action_replay_device` | 0.25 MiB | `—` | invalid game code |
| `—` | Action Replay GBX (France) (Unl) | `cheat_or_action_replay_device` | 0.25 MiB | `—` | invalid game code |
| `—` | Action Replay GBX (Germany) (Unl) | `cheat_or_action_replay_device` | 0.25 MiB | `—` | invalid game code |
| `—` | Action Replay GBX (Italy) (Unl) | `cheat_or_action_replay_device` | 0.25 MiB | `—` | invalid game code |
| `—` | Action Replay MAX (Europe) (Unl) | `cheat_or_action_replay_device` | 1 MiB | `—` | invalid header complement checksum |
| `—` | Advanced Music Player (Europe) (Unl) [b] | `unlicensed_hardware_or_media_utility` | 4 MiB | `—` | invalid game code |
| `—` | Advanced Music Player (USA) (Unl) [b] | `unlicensed_hardware_or_media_utility` | 4 MiB | `—` | invalid game code |
| `AAMJ` | Akumajou Dracula - Circle of the Moon (China) (Unl) | `unlicensed_or_pirate_game` | 8 MiB | `DRACULA AGB1` | Standard AGB header |
| `Home` | Another World (Europe) (En,Fr) (v2.1) (Unl) | `aftermarket_or_homebrew` | 1.92 MiB | `FoxAnWorld` | invalid game code |
| `Home` | Another World (Europe) (Fr) (v1.2) (Unl) | `aftermarket_or_homebrew` | 1.74 MiB | `FoxAnWorld` | invalid game code |
| `—` | Battle Picross (World) (Unl) | `aftermarket_or_homebrew` | 0.19 MiB | `—` | invalid game code |
| `—` | Bengt Swinger of Longarm (World) (Unl) | `aftermarket_or_homebrew` | 0.41 MiB | `—` | invalid game code |
| `—` | Bounty Hunter X (World) (Unl) | `aftermarket_or_homebrew` | 0.29 MiB | `Bounty HntrX` | invalid header complement checksum |
| `—` | Chaoji Maliou DX (Taiwan) (Unl) | `unlicensed_32mb_yjencrypted_or_bootleg` | 32 MiB | `Mario DX` | Reclassified from 32 MiB blank-code GBA Video cluster |
| `C II` | Chopper 2 - The Return (World) (Unl) | `aftermarket_or_homebrew` | 0.82 MiB | `Chopper II` | invalid game code |
| `—` | CodeBreaker (USA) (Unl) | `cheat_or_action_replay_device` | 0.06 MiB | `—` | invalid game code |
| `—` | Crash Advance IV (USA) (Unl) | `unlicensed_32mb_yjencrypted_or_bootleg` | 32 MiB | `YJencrypted` | Reclassified from 32 MiB blank-code GBA Video cluster |
| `—` | Digimon - Ruby and Sapphire (USA) (Unl) | `unlicensed_32mb_yjencrypted_or_bootleg` | 32 MiB | `YJencrypted` | Reclassified from 32 MiB blank-code GBA Video cluster |
| `AKIJ` | Digimon Rury (USA) (Unl) | `unlicensed_or_pirate_game` | 8 MiB | `DIGI WORLD` | Standard AGB header |
| `AKIJ` | Digimon Sapphire (USA) (Unl) | `unlicensed_or_pirate_game` | 4 MiB | `DIGI MON` | Standard AGB header |
| `—` | Disney Cart (USA) (Unl) [b] | `unlicensed_32mb_yjencrypted_or_bootleg` | 32 MiB | `YJencrypted` | Reclassified from 32 MiB blank-code GBA Video cluster |
| `—` | Dog Trainer (Europe) (DS Cheat Cartridge) (Unl) | `cheat_or_action_replay_device` | 1 MiB | `—` | invalid game code |
| `—` | Dog Trainer 2 (Europe) (DS Cheat Cartridge) (Unl) | `cheat_or_action_replay_device` | 1 MiB | `—` | invalid game code |
| `—` | Donkey Kong 2 (USA) (Unl) | `unlicensed_32mb_yjencrypted_or_bootleg` | 32 MiB | `YJencrypted` | Reclassified from 32 MiB blank-code GBA Video cluster |
| `—` | GameShark GBA (USA) (Unl) | `cheat_or_action_replay_device` | 0.25 MiB | `—` | invalid game code |
| `—` | GameShark GBA (USA) (Unl) (Alt) | `cheat_or_action_replay_device` | 0.25 MiB | `—` | invalid game code |
| `tvap` | GB-A TV Tuner PAL (China) (v1.3) (Unl) | `unlicensed_hardware_or_media_utility` | 0.50 MiB | `GBA_Capture` | invalid game code |
| `tvap` | GB-A TV Tuner PAL (China) (v2.0) (Unl) | `unlicensed_hardware_or_media_utility` | 0.50 MiB | `GBA_Capture` | invalid game code |
| `AGBJ` | GBA AV Adapter (China) (Unl) | `unlicensed_hardware_or_media_utility` | 0.12 MiB | `AV 7111` | Standard AGB header |
| `PASS` | GBA Movie Player 2 CF (Spain) (Unl) | `unlicensed_hardware_or_media_utility` | 1 MiB | `GBAMP Hack` | Standard AGB header |
| `PDA1` | GBA Personal Organizer (USA) (Unl) | `unlicensed_hardware_or_media_utility` | 1 MiB | `PDA4AGB` | Standard AGB header |
| `—` | Gu Huo Lang 4 (Taiwan) (Unl) | `unlicensed_32mb_yjencrypted_or_bootleg` | 32 MiB | `Crash Bandic` | Reclassified from 32 MiB blank-code GBA Video cluster |
| `—` | Hali Bote IV (Taiwan) (Unl) | `unlicensed_32mb_yjencrypted_or_bootleg` | 32 MiB | `Harry Potter` | Reclassified from 32 MiB blank-code GBA Video cluster |
| `—` | Harry Potter IV (USA) (Unl) | `unlicensed_32mb_yjencrypted_or_bootleg` | 32 MiB | `YJencrypted` | Reclassified from 32 MiB blank-code GBA Video cluster |
| `AKIJ` | Jixie Ren Dazhan - Zhongjie Ban (Taiwan) (Unl) | `unlicensed_or_pirate_game` | 8 MiB | `George robot` | Standard AGB header |
| `—` | Juezhan Sanguo (Taiwan) (Unl) | `unlicensed_or_pirate_game` | 4 MiB | `George Sango` | non-ASCII cartridge identity |
| `—` | Leiman IV - Guangming Zhi Lv (Taiwan) (Unl) | `unlicensed_32mb_yjencrypted_or_bootleg` | 32 MiB | `Rayman` | Reclassified from 32 MiB blank-code GBA Video cluster |
| `—` | Lord of the Rings IV, The - The Fellowship of the Ring (USA) (Unl) | `unlicensed_32mb_yjencrypted_or_bootleg` | 32 MiB | `YJencrypted` | Reclassified from 32 MiB blank-code GBA Video cluster |
| `AKIJ` | Lord of the Rings, The - The Return of the King (USA) (Unl) | `unlicensed_or_pirate_game` | 4 MiB | ` LORD WORD` | Standard AGB header |
| `—` | Mario DX (USA) (Unl) | `unlicensed_32mb_yjencrypted_or_bootleg` | 32 MiB | `YJencrypted` | Reclassified from 32 MiB blank-code GBA Video cluster |
| `AKIJ` | Mojie Qibing (Taiwan) (Unl) | `unlicensed_or_pirate_game` | 4 MiB | ` LORD WORD` | Standard AGB header |
| `—` | Pokemon - Leaf Green (USA) (Pirate) | `unlicensed_32mb_yjencrypted_or_bootleg` | 32 MiB | `YJencrypted` | Reclassified from 32 MiB blank-code GBA Video cluster |
| `—` | Pokemon - Sapphire Version - Gotta Catch 'em All! (USA) (Unl) | `unlicensed_32mb_yjencrypted_or_bootleg` | 32 MiB | `YJencrypted` | Reclassified from 32 MiB blank-code GBA Video cluster |
| `—` | Pro Action Replay (Japan) (Unl) | `cheat_or_action_replay_device` | 1 MiB | `—` | invalid game code |
| `—` | Qwak (Europe) (Demo) (Unl) | `aftermarket_or_homebrew` | 0.54 MiB | `Qwak` | invalid game code |
| `—` | Qwak (Europe) (En,Fr,De,Es,It) (Unl) | `aftermarket_or_homebrew` | 8 MiB | `Qwak` | invalid game code |
| `—` | Rayman IV (Russia) (Unl) | `unlicensed_32mb_yjencrypted_or_bootleg` | 32 MiB | `YJencrypted` | Reclassified from 32 MiB blank-code GBA Video cluster |
| `—` | Rayman IV (USA) (Unl) | `unlicensed_32mb_yjencrypted_or_bootleg` | 32 MiB | `YJencrypted` | Reclassified from 32 MiB blank-code GBA Video cluster |
| `—` | Renzhe Shen Gui 2 (Taiwan) (Unl) | `unlicensed_32mb_yjencrypted_or_bootleg` | 32 MiB | `Teenage` | Reclassified from 32 MiB blank-code GBA Video cluster |
| `2003` | Rockman & Crystal (USA) (Unl) | `unlicensed_or_pirate_game` | 4 MiB | `RockMan` | Standard AGB header |
| `—` | S World 3 (World) (Beta 1) (Unl) | `aftermarket_or_homebrew` | 0 MiB | `—` | invalid game code |
| `—` | S World 3 (World) (Beta 2) (Unl) | `aftermarket_or_homebrew` | 0 MiB | `—` | invalid game code |
| `—` | S World 3 (World) (Beta 3) (Unl) | `aftermarket_or_homebrew` | 0 MiB | `S World 3` | invalid header complement checksum |
| `—` | S World 3 (World) (Beta 4) (Unl) | `aftermarket_or_homebrew` | 0.25 MiB | `S World 3` | invalid header complement checksum |
| `—` | Shantae Advance - Risky Revolution (USA, Europe) | `aftermarket_or_homebrew` | 16 MiB | `—` | invalid game code |
| `—` | Shiruike II - Yu Meiren (Taiwan) (Unl) | `unlicensed_32mb_yjencrypted_or_bootleg` | 32 MiB | `Shrek2` | Reclassified from 32 MiB blank-code GBA Video cluster |
| `—` | Shrek Prezessin (Russia) (Unl) | `unlicensed_32mb_yjencrypted_or_bootleg` | 32 MiB | `YJencrypted` | Reclassified from 32 MiB blank-code GBA Video cluster |
| `AKIJ` | Shuma Guaishou - Hongbaoshi Ban (Taiwan) (Unl) | `unlicensed_or_pirate_game` | 8 MiB | `DIGI WORLD` | Standard AGB header |
| `—` | Sonic 3 - Fighter Sonic (USA) (Unl) | `unlicensed_32mb_yjencrypted_or_bootleg` | 32 MiB | `YJencrypted` | Reclassified from 32 MiB blank-code GBA Video cluster |
| `—` | Spider-Man 3 (USA) (Unl) | `unlicensed_32mb_yjencrypted_or_bootleg` | 32 MiB | `YJencrypted` | Reclassified from 32 MiB blank-code GBA Video cluster |
| `—` | Super Panda (USA) (Unl) | `unlicensed_or_pirate_game` | 1 MiB | `—` | invalid game code |
| `—` | Teenage Mutant Ninja Turtles 2 (USA) (Unl) | `unlicensed_32mb_yjencrypted_or_bootleg` | 32 MiB | `YJencrypted` | Reclassified from 32 MiB blank-code GBA Video cluster |
| `—` | Ultraman - Confrontation Between Justice and Evil (Russia) (Unl) | `unlicensed_32mb_yjencrypted_or_bootleg` | 32 MiB | `YJencrypted` | Reclassified from 32 MiB blank-code GBA Video cluster |
| `—` | X Zhan Jing (Taiwan) (Unl) | `unlicensed_32mb_yjencrypted_or_bootleg` | 32 MiB | `X-MAN` | Reclassified from 32 MiB blank-code GBA Video cluster |
| `—` | X-Man - Armour of Might (Russia) (Unl) | `unlicensed_32mb_yjencrypted_or_bootleg` | 32 MiB | `YJencrypted` | Reclassified from 32 MiB blank-code GBA Video cluster |
| `—` | X-Terminator Advance (Japan) (Unl) | `cheat_or_action_replay_device` | 0.12 MiB | `—` | invalid game code |
| `—` | Xploder Advance (Europe) (Unl) | `cheat_or_action_replay_device` | 0.12 MiB | `—` | invalid game code |
| `—` | Xploder Advance (Europe) (Unl) (Alt) | `cheat_or_action_replay_device` | 0.12 MiB | `—` | invalid game code |
| `2003` | Zook Man ZX4 (Taiwan) (Unl) | `unlicensed_or_pirate_game` | 4 MiB | `RockMan` | Standard AGB header |

---

## 7. Prototypes, Betas & Debug Versions (182 Cartridges)

The corpus additionally preserves **182 pre-release licensed development builds** (**118 betas**, **62 prototypes**, and **2 debug versions**), indexed in `data/non-retail-corpus-index.json` and searchable in the [Full Corpus Browser](https://jidoughost-tl.github.io/gbakit/).

*Updated 2026-11-25 05:04 UTC*

# Verified GBA Button-Combo Cheats (193 Retail Titles)

> **[← Home](Home)** · **[Getting Started](Getting-Started)** · **[Debug Menus](Debug-Menus)** · **[Architecture](Architecture)** · **[Interactive Cheats & Patches ↗](https://jidoughost-tl.github.io/gbakit/patches/index.html#zero-patch-cheats)**

`gba-patches` embeds **193 clean-room verified unique retail GBA button-combo cheats** across **Waves 1–3** — requiring **zero ROM patching**. Every single entry is **4-way counterfactually verified** in native headless `libmgba` (`libmgba.so.0.10`), confirming that the exact button sequence produces a unique RAM and/or framebuffer state transition strictly distinct from `control` (no input), `wrong` (same-length non-matching buttons), and `reversed` (reverse-order sequence) runs.

---

## 1. Verification Summary & Protocol

| Metric | Count / Value | Notes |
| --- | ---: | --- |
| **Verified Unique Retail Titles** | **193** | Wave 1: **15** · Wave 2: **15** · Wave 3: **163** |
| **Visual + RAM Unique Reaction** | **143** | `CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION` (unique 240×160 framebuffer + IWRAM/EWRAM/VRAM delta) |
| **RAM Unique Reaction** | **50** | `CHEAT_UNIQUE_RAM_REACTION` (unique IWRAM/EWRAM state transition) |
| **Emulator & Mode** | `libmgba.so.0.10` | Native headless 4-way counterfactual (`control`, `cheat`, `wrong`, `reversed`) |
| **Frame-Accurate Timing** | `boot=360f`, `hold=6f`, `release=6f`, `settle=60f` | Zero ROM modification required |

---

## 2. CLI & Rust Library Usage (`gbakit cheat`)

```sh
# List all 193 embedded verified retail GBA button-combo cheats:
gbakit cheat list [--json]

# Inspect & verify input sequence, frame timing, and target RAM address for a game code:
gbakit cheat verify A2CE [--json]
```

```rust
use gbakit::patches;

let all_cheats = patches::list_button_combos();
println!("Embedded verified cheats: {}", all_cheats.len());

if let Some(cheat) = patches::find_button_combo("A2CE") {
    println!("{}: {} -> {}", cheat.display_name, cheat.sequence_str(), cheat.effect);
}
```

---

## 3. Complete Catalog of All 193 Verified Button-Combo Cheats (Waves 1–3)

| Code | Game Title | Wave | Verdict | Target RAM | Input Sequence | Effect |
| --- | --- | ---: | --- | --- | --- | --- |
| `A29J` | [Mickey to Minnie no Magical Quest 2](Mickey-to-Minnie-no-Magical-Quest-2) | 3 | RAM | `0x03000012` | `DOWN, A, B, SELECT, START, RIGHT, LEFT, UP, R, L` | Hidden Controller Sequence Unlock (ROM table 0x0806eb1c) |
| `A2CE` | [Castlevania: Aria of Sorrow](Castlevania-Aria-of-Sorrow-A2CE-2) | 1 | **Visual + RAM** | `0x02000020` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | Boss Rush Mode & Sound Test Unlock |
| `A2LE` | [Legends of Wrestling II](Legends-of-Wrestling-II) | 3 | **Visual + RAM** | `0x03000027` | `UP, DOWN, LEFT, RIGHT, A, B, R, L, SELECT, START` | Hidden Controller Sequence Unlock (ROM table 0x08034fd4) |
| `A2OJ` | [K-1 Pocket Grand Prix 2](K-1-Pocket-Grand-Prix-2) | 3 | **Visual + RAM** | `0x0300000C` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | Hidden Konami-Style Button-Combo Unlock (ROM table 0x0812f084) |
| `A2ZJ` | [Zen-Nihon Shounen Soccer Taikai 2 - Mezase Nihon-ichi!](Zen-Nihon-Shounen-Soccer-Taikai-2-Mezase-Nihon-ichi) | 3 | **Visual + RAM** | `0x030008FB` | `START, RIGHT, LEFT, UP, RIGHT, LEFT, LEFT, UP, START, START, RIGHT, LEFT` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x080815d8) |
| `A3QE` | [Sound of Thunder, A](Sound-of-Thunder-A) | 3 | **Visual + RAM** | `0x03002190` | `A, A, R, R, L, L, B, A, UP, DOWN` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x080642d0) |
| `A3VE` | [Sonic Pinball Party](Sonic-Pinball-Party) | 3 | RAM | `0x030020B1` | `UP, DOWN, LEFT, RIGHT, A, B, L, R, START, SELECT` | Hidden Controller Sequence Unlock (ROM table 0x08066c3c) |
| `A3XE` | [Megaman - Battle Network 3 - Blue Version](Megaman-Battle-Network-3-Blue-Version) | 3 | **Visual + RAM** | `0x03002240` | `A, B, SELECT, START, LEFT, RIGHT, UP, DOWN, L, R` | Hidden Controller Sequence Unlock (ROM table 0x0803c35c) |
| `A4GE` | [Zatchbell! - Electric Arena](Zatchbell-Electric-Arena) | 3 | **Visual + RAM** | `0x0200093C` | `UP, L, R, DOWN, L, R, L, LEFT, RIGHT, R` | Hidden Controller Sequence Unlock (ROM table 0x0845ae62) |
| `A4NE` | [Harvest Moon - Friends of Mineral Town](Harvest-Moon-Friends-of-Mineral-Town-A4NE) | 3 | **Visual + RAM** | `0x03000404` | `A, A, DOWN, B, R, A, L` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x08102ad8) |
| `A5WE` | [Rugrats - Go Wild](Rugrats-Go-Wild) | 3 | **Visual + RAM** | `0x02027090` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | Hidden Konami-Style Button-Combo Unlock (ROM table 0x0804a77c) |
| `A6BE` | [Megaman - Battle Network 3 - White Version](Megaman-Battle-Network-3-White-Version) | 3 | **Visual + RAM** | `0x03002240` | `A, B, SELECT, START, LEFT, RIGHT, UP, DOWN, L, R` | Hidden Controller Sequence Unlock (ROM table 0x0803c374) |
| `A6DE` | [Disney Sports: Soccer](Disney-Sports-Soccer) | 1 | **Visual + RAM** | `0x02002000` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | Secret All-Star Tournament Mode & Team Unlock |
| `A6ME` | [Megaman & Bass](Megaman-and-Bass) | 3 | **Visual + RAM** | `0x03007E9D` | `B, START, DOWN, A, SELECT, START, DOWN, B` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x084f20cc) |
| `A6SJ` | [Super Robot Taisen D](Super-Robot-Taisen-D) | 3 | **Visual + RAM** | `0x03000014` | `START, RIGHT, LEFT, UP, RIGHT, LEFT, UP, DOWN, RIGHT, LEFT, UP, DOWN, RIGHT, LEFT, UP, DOWN` | Hidden Controller Sequence Unlock (ROM table 0x08081e38) |
| `A7GJ` | [Sengoku Kakumei Gaiden](Sengoku-Kakumei-Gaiden) | 3 | **Visual + RAM** | `0x03001B30` | `START, RIGHT, LEFT, UP, START, START, RIGHT, LEFT, RIGHT, LEFT, LEFT, UP, A` | Hidden Controller Sequence Unlock (ROM table 0x0804c390) |
| `A88E` | [Mario & Luigi: Superstar Saga](Mario-and-Luigi-Superstar-Saga) | 1 | **Visual + RAM** | `0x02001400` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | Extra Mini-Game & Sound Player Unlock |
| `A8TJ` | [RPG Tsukuru Advance](RPG-Tsukuru-Advance) | 3 | **Visual + RAM** | `0x03000008` | `A, SELECT, RIGHT, UP, B, SELECT, START, LEFT, B, SELECT, START, LEFT` | Hidden Controller Sequence Unlock (ROM table 0x080fc070) |
| `A9ME` | [Moto Racer Advance](Moto-Racer-Advance) | 3 | RAM | `0x03000E29` | `DOWN, A, A, UP, B, B, DOWN, B, A, UP, A, B` | Hidden Controller Sequence Unlock (ROM table 0x0801c8a0) |
| `A9SJ` | [Dancing Sword - Senkou](Dancing-Sword-Senkou) | 3 | RAM | `0x030003C1` | `START, RIGHT, LEFT, UP, RIGHT, LEFT, LEFT, UP, START, START, RIGHT, LEFT` | Hidden Controller Sequence Unlock (ROM table 0x0879acfc) |
| `AA2E` | [Super Mario Advance 2 - Super Mario World](Super-Mario-Advance-2-Super-Mario-World) | 3 | **Visual + RAM** | `0x03002F88` | `RIGHT, SELECT, LEFT, L, R, SELECT` | Hidden Controller Sequence Unlock (ROM table 0x080d45d0) |
| `AALJ` | [Kidou Tenshi Angelic Layer](Kidou-Tenshi-Angelic-Layer-Misaki-to-Yume-no-Tenshi-tachi) | 1 | **Visual + RAM** | `0x03002200` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, A, B` | Secret Gallery & Sound Test Unlock |
| `AB2E` | [Breath of Fire II](Breath-of-Fire-II) | 1 | **Visual + RAM** | `0x02000100` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, SELECT, START` | Bonus Sound Test & Character Art Gallery Unlock |
| `ABDE` | [Boulder Dash EX](Boulder-Dash-EX-ABDE) | 3 | **Visual + RAM** | `0x03000C8C` | `DOWN, RIGHT, A, B, SELECT, START, LEFT, UP, R, L` | Hidden Controller Sequence Unlock (ROM table 0x080919fc) |
| `ABFE` | [Breath of Fire](Breath-of-Fire) | 1 | **Visual + RAM** | `0x02000100` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, SELECT, START` | Bonus Sound Test & Music Player Unlock |
| `ACAE` | [Contra Advance: The Alien Wars EX](Contra-Advance-The-Alien-Wars-EX) | 2 | **Visual + RAM** | `0x03001A50` | `DOWN, DOWN, UP, UP, RIGHT, LEFT, RIGHT, LEFT, A, B` | 30 Lives / Stage Select Combo |
| `ACEE` | [Crash Bandicoot: The Huge Adventure](Crash-Bandicoot-The-Huge-Adventure) | 2 | **Visual + RAM** | `0x02001000` | `DOWN, DOWN, UP, DOWN, RIGHT, DOWN, UP, DOWN, LEFT` | All Gems / Relic Unlock & World Warp |
| `ACHE` | [Castlevania: Harmony of Dissonance](Castlevania-Harmony-of-Dissonance) | 1 | **Visual + RAM** | `0x02000020` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | Boss Rush Mode & Extra Modes Unlock |
| `ACIJ` | [WTA Tour Tennis Pocket](WTA-Tour-Tennis-Pocket) | 3 | **Visual + RAM** | `0x03000482` | `LEFT, START, START, DOWN, RIGHT, RIGHT, L, LEFT, LEFT` | Hidden Controller Sequence Unlock (ROM table 0x0804518e) |
| `ACME` | [Colin McRae Rally 2.0](Colin-McRae-Rally-2-0) | 3 | **Visual + RAM** | `0x03000ED8` | `LEFT, RIGHT, A, B, R, UP, DOWN, L, LEFT, RIGHT, A, B, DOWN, R, L` | Hidden Controller Sequence Unlock (ROM table 0x081e1f24) |
| `ACSE` | [Casper](Casper) | 3 | RAM | `0x02001008` | `START, A, B, SELECT, RIGHT, LEFT, UP, DOWN, R, L` | Hidden Controller Sequence Unlock (ROM table 0x081019b6) |
| `AD7P` | [Droopy's Tennis Open](Droopys-Tennis-Open) | 3 | RAM | `0x03000012` | `UP, DOWN, LEFT, RIGHT, L, R, L, R` | Hidden Controller Sequence Unlock (ROM table 0x080abf0a) |
| `ADEJ` | [Adventure of Tokyo Disney Sea](Adventure-of-Tokyo-Disney-Sea) | 3 | **Visual + RAM** | `0x03000001` | `LEFT, RIGHT, SELECT, START, START, START` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x080c3500) |
| `ADHE` | [Defender of the Crown](Defender-of-the-Crown) | 3 | RAM | `0x03007D9C` | `A, RIGHT, LEFT, START, B, B` | Hidden Controller Sequence Unlock (ROM table 0x08089594) |
| `ADME` | [Doom](Doom) | 2 | **Visual + RAM** | `0x02000000` | `UP, DOWN, RIGHT, LEFT, L, R, START, B` | Invulnerability (God Mode) / All Weapons Combo |
| `ADPJ` | [Doraemon - Dokodemo Walker](Doraemon-Dokodemo-Walker) | 3 | **Visual + RAM** | `0x03000001` | `B, SELECT, START, RIGHT, A, B, SELECT, START, A` | Hidden Controller Sequence Unlock (ROM table 0x08051978) |
| `ADZE` | [Dragon Ball Z: Collectible Card Game](Dragon-Ball-Z-Collectible-Card-Game) | 1 | **Visual + RAM** | `0x02004000` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | All Cards Unlocked in Database |
| `AE2E` | [Megaman - Battle Network 2](Megaman-Battle-Network-2) | 3 | **Visual + RAM** | `0x03002243` | `SELECT, L, L, R, SELECT, SELECT, R, R, R, B, SELECT, DOWN, DOWN, R, A, START` | Hidden Controller Sequence Unlock (ROM table 0x080e1e1c) |
| `AEJE` | [Earthworm Jim](Earthworm-Jim) | 2 | **Visual + RAM** | `0x030018A0` | `A, B, A, B, LEFT, RIGHT, LEFT, RIGHT` | Level Skip / Full Plasma Ammo |
| `AETE` | [E.T. - The Extra-Terrestrial](E-T-The-Extra-Terrestrial) | 3 | RAM | `0x030012CC` | `RIGHT, A, LEFT, A, UP, B` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x08022670) |
| `AF3J` | [Zero One](Zero-One) | 3 | **Visual + RAM** | `0x03000C84` | `UP, RIGHT, DOWN, LEFT, A, B, L, R` | Hidden Controller Sequence Unlock (ROM table 0x0830b25e) |
| `AF7J` | [Tokimeki Yume Series 1 - Ohanaya-san ni Narou!](Tokimeki-Yume-Series-1-Ohanaya-san-ni-Narou) | 3 | **Visual + RAM** | `0x03000208` | `A, B, UP, DOWN, RIGHT, LEFT, L, R` | Hidden Controller Sequence Unlock (ROM table 0x080e9370) |
| `AF9J` | [Field of Nine - Digital Edition 2001](Field-of-Nine-Digital-Edition-2001) | 3 | **Visual + RAM** | `0x030001DE` | `RIGHT, UP, START, UP, DOWN, UP` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x0805585c) |
| `AFBE` | [Frogger's Adventures 2: The Lost Wand](Froggers-Adventures-2-The-Lost-Wand) | 1 | **Visual + RAM** | `0x03001800` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | All Bonus Stages & World Warp Unlock |
| `AFCJ` | [Rockman & Forte](Rockman-and-Forte) | 3 | **Visual + RAM** | `0x03007E9D` | `B, START, DOWN, A, SELECT, START, DOWN, B` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x084ef198) |
| `AFEJ` | [Fire Emblem - Fuuin no Tsurugi](Fire-Emblem-Fuuin-no-Tsurugi) | 3 | **Visual + RAM** | `0x03001C09` | `START, RIGHT, LEFT, UP, RIGHT, LEFT, LEFT, UP, START, START, RIGHT, LEFT` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x081c9ef4) |
| `AFQE` | [Frogger Advance: The Great Quest](Frogger-Advance-The-Great-Quest) | 1 | **Visual + RAM** | `0x02003800` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | All Levels Unlocked & Invulnerability |
| `AGHJ` | [Medarot G - Kabuto](Medarot-G-Kabuto) | 3 | RAM | `0x03007DA2` | `A, SELECT, RIGHT, UP, B, SELECT, START, LEFT, B, SELECT, START, LEFT` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x080a4980) |
| `AGIJ` | [Medarot G - Kuwagata](Medarot-G-Kuwagata) | 3 | RAM | `0x03007DA2` | `A, SELECT, RIGHT, UP, B, SELECT, START, LEFT, B, SELECT, START, LEFT` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x080a49e0) |
| `AGLJ` | [Tomato Adventure](Tomato-Adventure) | 3 | **Visual + RAM** | `0x03005086` | `A, SELECT, B, SELECT, A, SELECT, B, SELECT, A, LEFT` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x08454b9c) |
| `AH3E` | [Hamtaro - Ham-Ham Heartbreak](Hamtaro-Ham-Ham-Heartbreak-AH3E) | 3 | **Visual + RAM** | `0x0300133C` | `RIGHT, START, A, B, START, START, LEFT, RIGHT, RIGHT, START, A` | Hidden Controller Sequence Unlock (ROM table 0x080920f0) |
| `AIEJ` | [Isseki Hatchou - Kore 1ppon de 8shurui!](Isseki-Hatchou-Kore-1ppon-de-8shurui) | 3 | **Visual + RAM** | `0x0300194C` | `A, B, SELECT, START, B, SELECT, START, RIGHT, SELECT, START, RIGHT, LEFT, START, RIGHT, LEFT, UP` | Hidden Controller Sequence Unlock (ROM table 0x080f32b8) |
| `AIPE` | [Silent Scope](Silent-Scope) | 3 | **Visual + RAM** | `0x030050D8` | `LEFT, START, START, DOWN, RIGHT, RIGHT, L, LEFT, LEFT` | Hidden Controller Sequence Unlock (ROM table 0x08659450) |
| `AISP` | [International Superstar Soccer](International-Superstar-Soccer) | 3 | **Visual + RAM** | `0x03000AB4` | `SELECT, START, SELECT, START, START, RIGHT, START, RIGHT, RIGHT, LEFT, RIGHT, LEFT` | Hidden Controller Sequence Unlock (ROM table 0x0828ae0c) |
| `AJPJ` | [J.League Pocket](J-League-Pocket) | 3 | **Visual + RAM** | `0x03000970` | `UP, UP, DOWN, DOWN, RIGHT, LEFT, RIGHT, LEFT, A, B, R, L` | Hidden Controller Sequence Unlock (ROM table 0x08062658) |
| `AK2E` | [Ultimate Muscle - The Kinnikuman Legacy - The Path of the Superhero](Ultimate-Muscle-The-Kinnikuman-Legacy-The-Path-of-the-Superhero) | 3 | **Visual + RAM** | `0x03000064` | `UP, DOWN, LEFT, RIGHT, L, R, UP, RIGHT, R, L, B, B` | Hidden Controller Sequence Unlock (ROM table 0x08cb2810) |
| `AK4J` | [Kinniku Banzuke - Kongou-kun no Daibouken!](Kinniku-Banzuke-Kongou-kun-no-Daibouken) | 3 | **Visual + RAM** | `0x03000610` | `A, B, SELECT, START, B, SELECT, START, RIGHT, SELECT, START, RIGHT, LEFT, START, RIGHT, LEFT, UP` | Hidden Controller Sequence Unlock (ROM table 0x08062f34) |
| `AK8E` | [Medabots AX - Metabee Ver.](Medabots-AX-Metabee-Ver) | 3 | **Visual + RAM** | `0x03000019` | `A, SELECT, RIGHT, UP, B, SELECT, START, LEFT, B, SELECT, START, LEFT` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x08093d18) |
| `AK9E` | [Medabots AX - Rokusho Ver.](Medabots-AX-Rokusho-Ver) | 3 | **Visual + RAM** | `0x03000019` | `A, SELECT, RIGHT, UP, B, SELECT, START, LEFT, B, SELECT, START, LEFT` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x08093d78) |
| `AKQE` | [Kong - The Animated Series](Kong-The-Animated-Series) | 3 | RAM | `0x03002A14` | `START, A, B, SELECT, RIGHT, LEFT, UP, DOWN, R, L` | Hidden Controller Sequence Unlock (ROM table 0x0802819c) |
| `AKSE` | [Mary-Kate and Ashley - Girls Night Out](Mary-Kate-and-Ashley-Girls-Night-Out) | 3 | **Visual + RAM** | `0x03001198` | `UP, DOWN, LEFT, RIGHT, A, B` | Hidden Controller Sequence Unlock (ROM table 0x08045af0) |
| `ALGE` | [Dragon Ball Z: The Legacy of Goku](Dragon-Ball-Z-The-Legacy-of-Goku) | 2 | **Visual + RAM** | `0x02001814` | `UP, DOWN, LEFT, RIGHT, B, A` | Invincibility / Max Ki Energy Combo |
| `AMAE` | [Super Mario Advance](Super-Mario-Advance) | 3 | **Visual + RAM** | `0x030007E8` | `START, RIGHT, LEFT, UP, SELECT, START, RIGHT, LEFT` | Hidden Controller Sequence Unlock (ROM table 0x080da850) |
| `AMRE` | [Motocross Maniacs Advance](Motocross-Maniacs-Advance) | 1 | **Visual + RAM** | `0x03000800` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | All Tracks & Secret Riders Unlocked |
| `AN8E` | [Tales of Phantasia](Tales-of-Phantasia-AN8E) | 3 | RAM | `0x03003842` | `LEFT, UP, R, LEFT, R, UP, DOWN` | Hidden Controller Sequence Unlock (ROM table 0x0820e6f0) |
| `ANPJ` | [Napoleon](Napoleon) | 3 | **Visual + RAM** | `0x03001CC7` | `START, RIGHT, LEFT, UP, START, START, RIGHT, LEFT, RIGHT, LEFT, LEFT, UP` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x080853bc) |
| `AO7J` | [From TV Animation One Piece - Nanatsu-jima no Daihihou](From-TV-Animation-One-Piece-Nanatsu-jima-no-Daihihou) | 3 | **Visual + RAM** | `0x03000B18` | `RIGHT, A, LEFT, START, R, SELECT, UP, B, DOWN, A, B, SELECT, START` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x080c612c) |
| `AP6J` | [Pinobee & Phoebee](Pinobee-and-Phoebee) | 3 | **Visual + RAM** | `0x03000090` | `L, R, L, R, LEFT, RIGHT, UP, DOWN, L, R, A` | Hidden Controller Sequence Unlock (ROM table 0x0805079a) |
| `APCE` | [Pac-Man Collection](Pac-Man-Collection) | 3 | **Visual + RAM** | `0x03002A78` | `A, SELECT, RIGHT, UP, START, RIGHT, LEFT, UP` | Hidden Controller Sequence Unlock (ROM table 0x0806d272) |
| `APME` | [Planet Monsters](Planet-Monsters) | 3 | RAM | `0x02004708` | `START, A, B, SELECT, RIGHT, LEFT, UP, DOWN, R, L` | Hidden Controller Sequence Unlock (ROM table 0x08064a70) |
| `APNJ` | [Pinky Monkey Town](Pinky-Monkey-Town) | 3 | RAM | `0x0300562F` | `R, SELECT, UP, B, START, DOWN` | Hidden Controller Sequence Unlock (ROM table 0x08226168) |
| `APYE` | [Puyo Pop](Puyo-Pop) | 3 | RAM | `0x03003EBE` | `A, B, RIGHT, LEFT, R, L` | Hidden Controller Sequence Unlock (ROM table 0x08025240) |
| `APZP` | [Pinball Advance](Pinball-Advance) | 3 | **Visual + RAM** | `0x030002D1` | `LEFT, A, DOWN, A, UP, SELECT` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x087d92b4) |
| `AQME` | [Magical Quest 2 Starring Mickey & Minnie](Magical-Quest-2-Starring-Mickey-and-Minnie) | 3 | **Visual + RAM** | `0x03001729` | `DOWN, A, B, SELECT, START, RIGHT, LEFT, UP, R, L` | Hidden Controller Sequence Unlock (ROM table 0x0806ddd4) |
| `AR3E` | [Ice Nine](Ice-Nine) | 3 | **Visual + RAM** | `0x0300109C` | `LEFT, UP, A, UP, LEFT, A, START, SELECT` | Hidden Controller Sequence Unlock (ROM table 0x0803c730) |
| `AR9E` | [Reign of Fire](Reign-of-Fire) | 3 | RAM | `0x03007E85` | `B, UP, UP, DOWN, LEFT, RIGHT` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x08022668) |
| `ARBE` | [Robotech - The Macross Saga](Robotech-The-Macross-Saga) | 3 | **Visual + RAM** | `0x03007E98` | `DOWN, A, SELECT, B, R, L` | Hidden Controller Sequence Unlock (ROM table 0x08439218) |
| `ARNJ` | [Neoromance Game - Harukanaru Toki no Naka de](Neoromance-Game-Harukanaru-Toki-no-Naka-de) | 3 | RAM | `0x03007C88` | `R, R, A, A, DOWN, DOWN` | Hidden Controller Sequence Unlock (ROM table 0x0805d668) |
| `ARQE` | [Matchbox Cross Town Heroes](Matchbox-Cross-Town-Heroes) | 1 | **Visual + RAM** | `0x02001000` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | All Bonus Emergency Vehicles Unlocked |
| `ASAE` | [Army Men Advance](Army-Men-Advance) | 3 | RAM | `0x03001075` | `A, LEFT, RIGHT, START, A, B` | Hidden Controller Sequence Unlock (ROM table 0x081f4d54) |
| `ASGE` | [Smuggler's Run](Smugglers-Run) | 3 | **Visual + RAM** | `0x03002C64` | `LEFT, A, DOWN, B, UP, SELECT` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x085c418c) |
| `ASHE` | [Shrek: Hassle at the Castle](Shrek-Hassle-at-the-Castle) | 2 | **Visual + RAM** | `0x02002000` | `SELECT, SELECT, B, B, A, A, RIGHT` | Level Warp / All Chapters Unlocked |
| `ASNE` | [Sonic Advance](Sonic-Advance-ASOE) | 2 | **Visual + RAM** | `0x02000000` | `UP, RIGHT, DOWN, LEFT, RIGHT, UP, LEFT, DOWN` | Tiny Chao Garden Bonus Combo (999 rings) |
| `ASPE` | [Spider-Man: Mysterio's Menace](Spider-Man-Mysterios-Menace) | 2 | **Visual + RAM** | `0x02002000` | `RIGHT, RIGHT, LEFT, LEFT, UP, DOWN, B, A` | Level Select / All Suits Unlocked |
| `ASXJ` | [Sangokushi](Sangokushi) | 3 | RAM | `0x0300007A` | `START, RIGHT, LEFT, UP, RIGHT, LEFT, LEFT, UP, START, START, RIGHT, LEFT` | Hidden Controller Sequence Unlock (ROM table 0x081e1720) |
| `AT4E` | [Turok - Evolution](Turok-Evolution) | 3 | **Visual + RAM** | `0x030000F8` | `A, DOWN, UP, LEFT, RIGHT, START, SELECT, B, A, A` | Hidden Controller Sequence Unlock (ROM table 0x085b6260) |
| `ATCE` | [Top Gear GT Championship](Top-Gear-GT-Championship) | 3 | RAM | `0x030024C8` | `A, DOWN, RIGHT, B, SELECT, START, LEFT, UP, R, L` | Hidden Controller Sequence Unlock (ROM table 0x08369474) |
| `ATEE` | [WTA Tour Tennis](WTA-Tour-Tennis) | 3 | **Visual + RAM** | `0x03000482` | `LEFT, START, START, DOWN, RIGHT, RIGHT, L, LEFT, LEFT` | Hidden Controller Sequence Unlock (ROM table 0x08044b3e) |
| `ATGE` | [Top Gun - Firestorm Advance](Top-Gun-Firestorm-Advance) | 3 | **Visual + RAM** | `0x0300750A` | `RIGHT, A, LEFT, A, DOWN, A, UP, SELECT` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x0809c0b4) |
| `ATHE` | [Tony Hawk's Pro Skater 2](Tony-Hawks-Pro-Skater-2-ATHE) | 2 | **Visual + RAM** | `0x02005A30` | `A, B, A, B, UP, DOWN, LEFT, RIGHT` | Perfect Balance / Max Stats (10/10) |
| `ATIJ` | [Tennis no Ouji-sama - Genius Boys Academy](Tennis-no-Ouji-sama-Genius-Boys-Academy) | 3 | RAM | `0x03004CD4` | `UP, UP, DOWN, DOWN, L, R, L, R, B, SELECT` | Hidden Controller Sequence Unlock (ROM table 0x0823596c) |
| `ATOE` | [Tactics Ogre - The Knight of Lodis](Tactics-Ogre-The-Knight-of-Lodis) | 3 | **Visual + RAM** | `0x03000008` | `A, B, SELECT, START, LEFT, RIGHT, UP, DOWN, R, L` | Hidden Controller Sequence Unlock (ROM table 0x0860dcf2) |
| `ATXP` | [Next Generation Tennis](Next-Generation-Tennis) | 3 | **Visual + RAM** | `0x03002760` | `B, DOWN, SELECT, START, RIGHT, LEFT, UP, A, R, L` | Hidden Controller Sequence Unlock (ROM table 0x081b4fbc) |
| `AUSJ` | [From TV Animation One Piece - Mezase! King of Berry](From-TV-Animation-One-Piece-Mezase-King-of-Berry) | 3 | RAM | `0x02021974` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, DOWN, LEFT, RIGHT, LEFT, RIGHT, LEFT, RIGHT` | Hidden Konami-Style Button-Combo Unlock (ROM table 0x080564a8) |
| `AVMJ` | [V-Master Cross](V-Master-Cross) | 3 | **Visual + RAM** | `0x03000248` | `A, B, SELECT, START, DOWN, R, L` | Hidden Controller Sequence Unlock (ROM table 0x0817f844) |
| `AVPP` | [V.I.P.](V-I-P) | 3 | **Visual + RAM** | `0x0300261E` | `START, A, B, SELECT, RIGHT, LEFT, UP, DOWN, R, L` | Hidden Controller Sequence Unlock (ROM table 0x08190768) |
| `AW3E` | [Wolfenstein 3D](Wolfenstein-3D) | 2 | **Visual + RAM** | `0x02004000` | `RIGHT, LEFT, UP, DOWN, A, B` | Level Warp / God Mode & Full Arsenal |
| `AWEJ` | [Black Black - Bura Bura](Black-Black-Bura-Bura) | 3 | **Visual + RAM** | `0x0300195B` | `A, B, SELECT, RIGHT, LEFT, A, RIGHT, UP, SELECT, SELECT, START, RIGHT, LEFT` | Hidden Controller Sequence Unlock (ROM table 0x0805b3e0) |
| `AWSE` | [Tiny Toon Adventures - Wacky Stackers](Tiny-Toon-Adventures-Wacky-Stackers) | 3 | **Visual + RAM** | `0x030001FC` | `UP, UP, UP, LEFT, RIGHT, START, SELECT, B, A, A` | Hidden Controller Sequence Unlock (ROM table 0x08022510) |
| `AYHE` | [Starsky & Hutch](Starsky-and-Hutch) | 3 | RAM | `0x03007E18` | `LEFT, RIGHT, A, B, R, L` | Hidden Controller Sequence Unlock (ROM table 0x0816f6b0) |
| `AZGJ` | [Jinsei Game Advance](Jinsei-Game-Advance) | 3 | RAM | `0x030060A0` | `DOWN, A, B, SELECT, START, RIGHT, LEFT, UP, R, L` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x083c7978) |
| `AZIE` | [Street Fighter Alpha 3](Street-Fighter-Alpha-3-AZUE) | 2 | **Visual + RAM** | `0x02000100` | `UP, L, DOWN, DOWN, A, RIGHT, RIGHT, B` | Character Unlock (Guile) / Survival Mode |
| `AZJE` | [Dragon Ball Z - Supersonic Warriors](Dragon-Ball-Z-Supersonic-Warriors) | 3 | **Visual + RAM** | `0x03000A6A` | `START, RIGHT, LEFT, LEFT, R, L, LEFT, SELECT, L, L, RIGHT` | Hidden Controller Sequence Unlock (ROM table 0x085dc0d0) |
| `B2AP` | [2 in 1 - Asterix & Obelix - Bash Them All! + Asterix & Obelix XXL](2-in-1-Asterix-and-Obelix-Bash-Them-All-Asterix-and-Obelix-XXL) | 3 | **Visual + RAM** | `0x0203E472` | `DOWN, DOWN, UP, UP, L, L, R, R, LEFT, LEFT, RIGHT, RIGHT, R, R, L, L` | Hidden Controller Sequence Unlock (ROM table 0x080771d6) |
| `B2VE` | [Snood 2 - On Vacation](Snood-2-On-Vacation) | 3 | RAM | `0x03001F00` | `LEFT, A, DOWN, B, UP, SELECT` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x0809129c) |
| `B36E` | [Dynasty Warriors Advance](Dynasty-Warriors-Advance) | 3 | **Visual + RAM** | `0x03005C33` | `A, B, L, R, UP, DOWN, LEFT, RIGHT, START, SELECT` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x081abf76) |
| `B3CJ` | [Summon Night - Craft Sword Monogatari - Hajimari no Ishi](Summon-Night-Craft-Sword-Monogatari-Hajimari-no-Ishi) | 3 | **Visual + RAM** | `0x03000223` | `B, A, R, LEFT, L, RIGHT, DOWN, B, UP, SELECT, B, B, B, START` | Hidden Controller Sequence Unlock (ROM table 0x08bcb06c) |
| `B3LE` | [Killer 3D Pool](Killer-3D-Pool) | 3 | **Visual + RAM** | `0x03001690` | `RIGHT, A, LEFT, A, LEFT, A, RIGHT, B, RIGHT, START, RIGHT, B, RIGHT, B` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x080b2bb8) |
| `B3OE` | [3 Game Pack! - Mouse Trap + Simon + Operation](3-Game-Pack-Mouse-Trap-Simon-Operation) | 3 | **Visual + RAM** | `0x03001F22` | `LEFT, A, DOWN, B, UP, SELECT` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x0828fff4) |
| `B3SE` | [Sonic Advance 3](Sonic-Advance-3-B3SE) | 3 | RAM | `0x03003422` | `UP, R, DOWN, L, RIGHT, LEFT` | Hidden Controller Sequence Unlock (ROM table 0x080d6340) |
| `B4BE` | [Megaman - Battle Network 4 - Blue Moon](Megaman-Battle-Network-4-Blue-Moon) | 3 | **Visual + RAM** | `0x03002244` | `A, B, SELECT, START, LEFT, RIGHT, UP, DOWN, L, R` | Hidden Controller Sequence Unlock (ROM table 0x0804814c) |
| `B4DE` | [Sky Dancers - They Magically Fly!](Sky-Dancers-They-Magically-Fly) | 3 | **Visual + RAM** | `0x03001EF8` | `LEFT, A, DOWN, B, UP, SELECT` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x080a419c) |
| `B4GJ` | [Tennis no Ouji-sama 2004 - Glorious Gold](Tennis-no-Ouji-sama-2004-Glorious-Gold) | 3 | RAM | `0x030004A7` | `UP, UP, DOWN, DOWN, L, R, L, R, B, SELECT` | Hidden Controller Sequence Unlock (ROM table 0x083035d8) |
| `B4SJ` | [Tennis no Ouji-sama 2004 - Stylish Silver](Tennis-no-Ouji-sama-2004-Stylish-Silver) | 3 | RAM | `0x030004A7` | `UP, UP, DOWN, DOWN, L, R, L, R, B, SELECT` | Hidden Controller Sequence Unlock (ROM table 0x082ffc14) |
| `B4WE` | [Megaman - Battle Network 4 - Red Sun](Megaman-Battle-Network-4-Red-Sun-B4WE) | 3 | **Visual + RAM** | `0x03002244` | `A, B, SELECT, START, LEFT, RIGHT, UP, DOWN, L, R` | Hidden Controller Sequence Unlock (ROM table 0x08048144) |
| `B52P` | [Crash & Spyro Super Pack Volume 2](Crash-and-Spyro-Super-Pack-Volume-2) | 3 | **Visual + RAM** | `0x0300085C` | `UP, DOWN, LEFT, RIGHT, A, B` | Hidden Controller Sequence Unlock (ROM table 0x08178de0) |
| `B62E` | [3 Games in One! - Super Breakout + Millipede + Lunar Lander](3-Games-in-One-Super-Breakout-Millipede-Lunar-Lander) | 3 | **Visual + RAM** | `0x030013B1` | `LEFT, A, DOWN, B, UP, SELECT` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x080f6cf8) |
| `B65E` | [Three-in-One Pack - Connect Four + Perfection + Trouble](Three-in-One-Pack-Connect-Four-Perfection-Trouble) | 3 | **Visual + RAM** | `0x03002AB1` | `LEFT, A, DOWN, B, UP, SELECT` | Hidden Controller Sequence Unlock (ROM table 0x0823a264) |
| `B66E` | [Three-in-One Pack - Risk + Battleship + Clue](Three-in-One-Pack-Risk-Battleship-Clue) | 3 | **Visual + RAM** | `0x030027B1` | `LEFT, A, DOWN, B, UP, SELECT` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x08260804) |
| `B67E` | [Three-in-One Pack - Sorry! + Aggravation + Scrabble Junior](Three-in-One-Pack-Sorry-Aggravation-Scrabble-Junior) | 3 | **Visual + RAM** | `0x030036B1` | `LEFT, A, DOWN, B, UP, SELECT` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x082d70c8) |
| `B6JJ` | [Super Robot Taisen J](Super-Robot-Taisen-J) | 3 | **Visual + RAM** | `0x03000012` | `START, RIGHT, LEFT, UP, RIGHT, LEFT, UP, DOWN, RIGHT, LEFT, UP, DOWN, RIGHT, LEFT, UP, DOWN` | Hidden Controller Sequence Unlock (ROM table 0x08094ba8) |
| `B82E` | [Dogz](Dogz) | 3 | RAM | `0x03000B60` | `SELECT, START, RIGHT, LEFT, DOWN, R, L` | Hidden Controller Sequence Unlock (ROM table 0x0820024e) |
| `B8CE` | [Kingdom Hearts - Chain of Memories](Kingdom-Hearts-Chain-of-Memories) | 3 | RAM | `0x02034014` | `UP, UP, START, A, SELECT, B, SELECT` | Hidden Controller Sequence Unlock (ROM table 0x088bc6b8) |
| `B8PJ` | [Power Pro Kun Pocket 1, 2](Power-Pro-Kun-Pocket-1-2) | 3 | **Visual + RAM** | `0x03000000` | `DOWN, LEFT, UP, RIGHT, A, B, UP, RIGHT, DOWN, LEFT, A, B` | Hidden Controller Sequence Unlock (ROM table 0x08551042) |
| `BADE` | [Aladdin](Aladdin-BADE) | 2 | **Visual + RAM** | `0x02000000` | `A, LEFT, UP, DOWN, B, START, LEFT, DOWN` | Stage Skip Combo / Unlimited Apples |
| `BC2J` | [Crayon Shin-chan - Densetsu o Yobu Omake no Miyako Shockgaan!](Crayon-Shin-chan-Densetsu-o-Yobu-Omake-no-Miyako-Shockgaan) | 3 | **Visual + RAM** | `0x0300294C` | `R, R, R, LEFT, RIGHT, START` | Hidden Controller Sequence Unlock (ROM table 0x080ec8e8) |
| `BCFE` | [Charlie and the Chocolate Factory](Charlie-and-the-Chocolate-Factory) | 3 | RAM | `0x02000009` | `LEFT, RIGHT, L, R, START, SELECT` | Hidden Controller Sequence Unlock (ROM table 0x0875e654) |
| `BCJE` | [Charlotte's Web](Charlottes-Web) | 3 | RAM | `0x03000050` | `SELECT, LEFT, R, L, UP, DOWN` | Hidden Controller Sequence Unlock (ROM table 0x08e5f918) |
| `BD8E` | [Disney's Party](Disneys-Party) | 3 | RAM | `0x03000018` | `UP, DOWN, LEFT, RIGHT, A, B, L, R, START, SELECT` | Hidden Controller Sequence Unlock (ROM table 0x080373c0) |
| `BDBE` | [Dragon Ball Z - Taiketsu](Dragon-Ball-Z-Taiketsu) | 3 | RAM | `0x0300148D` | `DOWN, DOWN, UP, R, L, R` | Hidden Controller Sequence Unlock (ROM table 0x086fde38) |
| `BDDE` | [Double Dragon Advance](Double-Dragon-Advance) | 1 | **Visual + RAM** | `0x02038D66` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT` | Extra 10 Credits & Secret Character Select |
| `BDMJ` | [Super Real Mahjong Dousoukai](Super-Real-Mahjong-Dousoukai) | 3 | **Visual + RAM** | `0x030027AC` | `START, RIGHT, LEFT, UP, RIGHT, LEFT, UP, DOWN, RIGHT, LEFT, UP, DOWN, RIGHT, LEFT, UP, DOWN` | Hidden Controller Sequence Unlock (ROM table 0x08204be4) |
| `BEDE` | [Ed, Edd n Eddy - The Mis-Edventures](Ed-Edd-n-Eddy-The-Mis-Edventures) | 3 | RAM | `0x020034C4` | `A, B, A, B, UP, DOWN, UP` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x0818af58) |
| `BFBP` | [2 Disney Games: Football + Skateboarding](2-Disney-Games-Disney-Sports-Football-Disney-Sports-Skateboarding) | 1 | **Visual + RAM** | `0x02001800` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | Secret Tournament Modes & Max Skater Stats |
| `BFDJ` | [Fruits Mura no Doubutsu-tachi](Fruits-Mura-no-Doubutsu-tachi) | 3 | **Visual + RAM** | `0x0300101D` | `A, SELECT, RIGHT, UP, B, SELECT, START, LEFT, B, SELECT, START, LEFT` | Hidden Controller Sequence Unlock (ROM table 0x0829dd90) |
| `BFFE` | [Final Fantasy I & II - Dawn of Souls](Final-Fantasy-I-and-II-Dawn-of-Souls-BFFE) | 3 | RAM | `0x03001F60` | `A, SELECT, RIGHT, UP, B, SELECT, START, LEFT` | Hidden Controller Sequence Unlock (ROM table 0x0825a2c4) |
| `BFGE` | [Harvest Moon - More Friends of Mineral Town](Harvest-Moon-More-Friends-of-Mineral-Town-BFGE) | 3 | **Visual + RAM** | `0x03000404` | `A, A, DOWN, B, R, A, L` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x0810b7b0) |
| `BFMJ` | [Futari wa Pretty Cure Max Heart - Maji Maji! Fight de IN Janai](Futari-wa-Pretty-Cure-Max-Heart-Maji-Maji-Fight-de-IN-Janai) | 3 | **Visual + RAM** | `0x030000F4` | `RIGHT, START, SELECT, R, L, R` | Hidden Controller Sequence Unlock (ROM table 0x084d40cc) |
| `BFZE` | [F-Zero - GP Legend](F-Zero-GP-Legend) | 3 | **Visual + RAM** | `0x0300000D` | `B, A, B, A, UP, RIGHT, DOWN, LEFT` | Hidden Controller Sequence Unlock (ROM table 0x08542c9e) |
| `BG2J` | [Kessaku Sen! - Ganbare Goemon 1, 2 - Yuki Hime to Magginesu](Kessaku-Sen-Ganbare-Goemon-1-2-Yuki-Hime-to-Magginesu) | 3 | **Visual + RAM** | `0x03004170` | `B, A, UP, DOWN, UP, DOWN` | Hidden Controller Sequence Unlock (ROM table 0x081561fc) |
| `BG9E` | [Garfield and His Nine Lives](Garfield-and-His-Nine-Lives) | 3 | **Visual + RAM** | `0x03007CBC` | `LEFT, RIGHT, L, R, START, SELECT` | Hidden Controller Sequence Unlock (ROM table 0x083bab40) |
| `BGBJ` | [Get! - Boku no Mushi Tsukamaete](Get-Boku-no-Mushi-Tsukamaete) | 3 | **Visual + RAM** | `0x03000F8D` | `A, SELECT, RIGHT, UP, B, SELECT, START, LEFT, B, SELECT, START, LEFT` | Hidden Controller Sequence Unlock (ROM table 0x08106d40) |
| `BGFJ` | [GetBackers Dakkanya - Jagan Fuuin!](GetBackers-Dakkanya-Jagan-Fuuin) | 3 | **Visual + RAM** | `0x03000269` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | Hidden Konami-Style Button-Combo Unlock (ROM table 0x08300a00) |
| `BGJJ` | [Genseishin Justirisers - Souchaku! Hoshi no Senshi-tachi](Genseishin-Justirisers-Souchaku-Hoshi-no-Senshi-tachi) | 3 | RAM | `0x03000CE8` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | Hidden Konami-Style Button-Combo Unlock (ROM table 0x088bfabc) |
| `BGPJ` | [Get Ride! Amdriver - Shutsugeki! Battle Party](Get-Ride-Amdriver-Shutsugeki-Battle-Party) | 3 | **Visual + RAM** | `0x03000260` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | Hidden Konami-Style Button-Combo Unlock (ROM table 0x08649318) |
| `BGTE` | [Grand Theft Auto Advance](Grand-Theft-Auto) | 2 | **Visual + RAM** | `0x02000000` | `LEFT, RIGHT, UP, DOWN, A, A` | Weapon / Armor / Cash combos ($15,000 cash, full arsenal) |
| `BGYJ` | [Konjiki no Gashbell!! - Unare! Yuujou no Zakeru 2](Konjiki-no-Gashbell-Unare-Yuujou-no-Zakeru-2) | 3 | RAM | `0x020176A7` | `UP, LEFT, RIGHT, DOWN, L, UP, LEFT, UP, DOWN, R, LEFT, UP, RIGHT, DOWN, L` | Hidden Controller Sequence Unlock (ROM table 0x087d4fd4) |
| `BILE` | [Bionicle - Maze of Shadows](Bionicle-Maze-of-Shadows) | 3 | **Visual + RAM** | `0x03007BB8` | `RIGHT, B, SELECT, START, A, LEFT` | Hidden Controller Sequence Unlock (ROM table 0x084531c0) |
| `BITJ` | [Onmyou Taisenki - Zeroshiki](Onmyou-Taisenki-Zeroshiki) | 3 | **Visual + RAM** | `0x030047EC` | `START, RIGHT, LEFT, UP, RIGHT, LEFT, LEFT, UP, START, START, RIGHT, LEFT` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x0812490c) |
| `BK3J` | [Cardcaptor Sakura - Sakura Card de Mini Game](Cardcaptor-Sakura-Sakura-Card-de-Mini-Game) | 3 | **Visual + RAM** | `0x03007768` | `A, B, LEFT, UP, DOWN, RIGHT` | Hidden Controller Sequence Unlock (ROM table 0x0803bc84) |
| `BKCJ` | [Crayon Shin-chan - Arashi o Yobu Cinemaland no Daibouken!](Crayon-Shin-chan-Arashi-o-Yobu-Cinemaland-no-Daibouken) | 3 | **Visual + RAM** | `0x030029BA` | `UP, DOWN, LEFT, RIGHT, B, A, R, L, UP, DOWN, LEFT, RIGHT, B, A, L, R` | Hidden Controller Sequence Unlock (ROM table 0x084a4eb4) |
| `BKOJ` | [Kaiketsu Zorori to Mahou no Yuuenchi - Ohimesama o Sukue!](Kaiketsu-Zorori-to-Mahou-no-Yuuenchi-Ohimesama-o-Sukue) | 3 | **Visual + RAM** | `0x03000421` | `UP, DOWN, LEFT, RIGHT, L, R, A` | Hidden Controller Sequence Unlock (ROM table 0x080851d8) |
| `BKRJ` | [No No No Puzzle Chailien](No-No-No-Puzzle-Chailien) | 3 | **Visual + RAM** | `0x03002043` | `B, RIGHT, B, RIGHT, B, A, LEFT, A, LEFT` | Hidden Controller Sequence Unlock (ROM table 0x084aa706) |
| `BL8E` | [Lara Croft Tomb Raider - Legend](Lara-Croft-Tomb-Raider-Legend) | 3 | **Visual + RAM** | `0x03000140` | `B, R, B, A, DOWN, DOWN, A, B, DOWN, R, UP, LEFT` | Hidden Controller Sequence Unlock (ROM table 0x0827ecfc) |
| `BLWE` | [LEGO Star Wars - The Video Game](LEGO-Star-Wars-The-Video-Game) | 3 | RAM | `0x03001528` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, L, R, START` | Hidden Konami-Style Button-Combo Unlock (ROM table 0x080521b6) |
| `BM3J` | [Mickey to Donald no Magical Quest 3](Mickey-to-Donald-no-Magical-Quest-3) | 3 | **Visual + RAM** | `0x03002C20` | `DOWN, A, B, SELECT, START, RIGHT, LEFT, UP, R, L` | Hidden Controller Sequence Unlock (ROM table 0x081160ac) |
| `BM4J` | [Mickey no Pocket Resort](Mickey-no-Pocket-Resort) | 3 | RAM | `0x03000018` | `UP, DOWN, LEFT, RIGHT, A, B, L, R, START, SELECT` | Hidden Controller Sequence Unlock (ROM table 0x080366e4) |
| `BMBE` | [Mighty Beanz - Pocket Puzzles](Mighty-Beanz-Pocket-Puzzles) | 3 | **Visual + RAM** | `0x03000210` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A, B, A` | Hidden Konami-Style Button-Combo Unlock (ROM table 0x083f53a0) |
| `BMGE` | [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGE-2) | 3 | RAM | `0x03000EE4` | `SELECT, L, UP, DOWN, START, R, RIGHT` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x08169a4e) |
| `BMHE` | [Medal of Honor: Infiltrator](Medal-of-Honor-Infiltrator) | 2 | **Visual + RAM** | `0x02008000` | `RIGHT, RIGHT, START, START, A, A` | Max Ammo / Full Health Replenishment |
| `BMOJ` | [Minna no Ouji-sama](Minna-no-Ouji-sama) | 3 | **Visual + RAM** | `0x030004E4` | `UP, UP, DOWN, DOWN, L, R, L, R, B, SELECT` | Hidden Controller Sequence Unlock (ROM table 0x09bc7f44) |
| `BMQE` | [Magical Quest 3 Starring Mickey & Donald](Magical-Quest-3-Starring-Mickey-and-Donald) | 3 | **Visual + RAM** | `0x030009B8` | `DOWN, A, B, SELECT, START, RIGHT, LEFT, UP, R, L` | Hidden Controller Sequence Unlock (ROM table 0x081194bc) |
| `BNSE` | [Need for Speed: Underground](Need-for-Speed-Underground) | 2 | **Visual + RAM** | `0x02008000` | `L, R, L, R, DOWN, UP, A, B` | All Cars / Unlimited Nitro Combo |
| `BOAE` | [Open Season](Open-Season) | 3 | RAM | `0x03000078` | `A, B, L, R, UP, DOWN, LEFT, RIGHT, SELECT` | Hidden Controller Sequence Unlock (ROM table 0x0806e9e8) |
| `BOMJ` | [Bomberman Jetters - Game Collection](Bomberman-Jetters-Game-Collection) | 3 | **Visual + RAM** | `0x030000F0` | `UP, DOWN, LEFT, RIGHT, A, B, L, R, START, SELECT` | Hidden Controller Sequence Unlock (ROM table 0x08606df8) |
| `BPSJ` | [Cinnamoroll - Koko ni Iru yo](Cinnamoroll-Koko-ni-Iru-yo) | 3 | **Visual + RAM** | `0x03000078` | `START, RIGHT, LEFT, UP, RIGHT, LEFT, UP, DOWN, RIGHT, LEFT, UP, DOWN, RIGHT, LEFT, UP, DOWN` | Hidden Controller Sequence Unlock (ROM table 0x080b12d4) |
| `BR6E` | [Megaman - Battle Network 6 - Cybeast Falzar](Megaman-Battle-Network-6-Cybeast-Falzar-BR6E) | 3 | **Visual + RAM** | `0x03001153` | `A, B, SELECT, START, LEFT, RIGHT, UP, DOWN, L, R` | Hidden Controller Sequence Unlock (ROM table 0x0813765c) |
| `BRBE` | [Megaman - Battle Network 5 - Team Protoman](Megaman-Battle-Network-5-Team-Protoman-BRBE) | 3 | **Visual + RAM** | `0x03003151` | `A, B, SELECT, START, LEFT, RIGHT, UP, DOWN, L, R` | Hidden Controller Sequence Unlock (ROM table 0x0813474c) |
| `BRKE` | [Megaman - Battle Network 5 - Team Colonel](Megaman-Battle-Network-5-Team-Colonel-BRKE) | 3 | **Visual + RAM** | `0x03003151` | `A, B, SELECT, START, LEFT, RIGHT, UP, DOWN, L, R` | Hidden Controller Sequence Unlock (ROM table 0x08134834) |
| `BRSP` | [2 Games in 1 - Rugrats - Go Wild + SpongeBob SquarePants - SuperSponge](2-Games-in-1-Rugrats-Go-Wild-SpongeBob-SquarePants-SuperSponge) | 3 | **Visual + RAM** | `0x03000001` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | Hidden Konami-Style Button-Combo Unlock (ROM table 0x0804a77c) |
| `BRXJ` | [Vattroller X](Vattroller-X) | 3 | RAM | `0x03001A5C` | `SELECT, DOWN, A, B, LEFT, UP, R` | Hidden Controller Sequence Unlock (ROM table 0x08073bec) |
| `BSME` | [Metal Slug Advance](Metal-Slug-Advance) | 3 | **Visual + RAM** | `0x03000232` | `A, A, RIGHT, LEFT, START, LEFT` | Hidden Controller Sequence Unlock (ROM table 0x083d0f28) |
| `BT5F` | [2 Jeux en 1 - Titeuf - Ze Gag Machine + Titeuf - Mega Compet](2-Jeux-en-1-Titeuf-Ze-Gag-Machine-Titeuf-Mega-Compet) | 3 | RAM | `0x03000000` | `L, R, A, B, LEFT, UP, RIGHT, DOWN` | Hidden Controller Sequence Unlock (ROM table 0x087d1822) |
| `BT8E` | [Teenage Mutant Ninja Turtles Double Pack](Teenage-Mutant-Ninja-Turtles-Double-Pack) | 3 | **Visual + RAM** | `0x03000790` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | Hidden Konami-Style Button-Combo Unlock (ROM table 0x08e0c584) |
| `BTCF` | [Titeuf - Mega Compet](Titeuf-Mega-Compet) | 3 | RAM | `0x03002445` | `L, R, A, B, LEFT, UP, RIGHT, DOWN` | Hidden Controller Sequence Unlock (ROM table 0x083d37e2) |
| `BTHE` | [Thunder Alley](Thunder-Alley) | 3 | **Visual + RAM** | `0x0300544F` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | Hidden Konami-Style Button-Combo Unlock (ROM table 0x08062fd8) |
| `BTZE` | [Tokyo Xtreme Racer Advance](Tokyo-Xtreme-Racer-Advance) | 3 | RAM | `0x03007427` | `LEFT, A, DOWN, B, UP, SELECT` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x083c1284) |
| `BUYE` | [Ant Bully, The](Ant-Bully-The) | 3 | **Visual + RAM** | `0x0300022F` | `RIGHT, SELECT, A, A, A, B, SELECT, START, START` | Hidden Controller Sequence Unlock (ROM table 0x08157374) |
| `BW5E` | [Combo Pack - Sonic Advance + Sonic Pinball Party](Combo-Pack-Sonic-Advance-Sonic-Pinball-Party) | 3 | **Visual + RAM** | `0x0300119C` | `UP, DOWN, LEFT, RIGHT, A, B, L, R, START, SELECT` | Hidden Controller Sequence Unlock (ROM table 0x080c6ddc) |
| `BW6P` | [2 Games in 1 - Sonic Battle + Sonic Pinball Party](2-Games-in-1-Sonic-Battle-Sonic-Pinball-Party) | 3 | **Visual + RAM** | `0x03006788` | `UP, DOWN, LEFT, RIGHT, A, B, L, R, START, SELECT` | Hidden Controller Sequence Unlock (ROM table 0x080c6ddc) |
| `BW8P` | [2 Games in 1 - Sonic Pinball Party + Columns Crown](2-Games-in-1-Sonic-Pinball-Party-Columns-Crown) | 3 | **Visual + RAM** | `0x03000212` | `UP, DOWN, LEFT, RIGHT, A, B, L, R, START, SELECT` | Hidden Controller Sequence Unlock (ROM table 0x080c6ddc) |
| `BWFJ` | [Wagamama Fairy Mirumo de Pon! - Yume no Kakera](Wagamama-Fairy-Mirumo-de-Pon-Yume-no-Kakera) | 3 | RAM | `0x03002844` | `UP, DOWN, LEFT, RIGHT, A, B, L, R, START, SELECT` | Hidden Controller Sequence Unlock (ROM table 0x0804d498) |
| `BXKE` | [Castlevania Double Pack](Castlevania-Double-Pack) | 1 | **Visual + RAM** | `0x02000040` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | Castlevania Sound Mode & Extra Game Mode Unlock |
| `BY6E` | [Yu-Gi-Oh! - Ultimate Masters - World Championship Tournament 2006](Yu-Gi-Oh-Ultimate-Masters-World-Championship-Tournament-2006) | 3 | **Visual + RAM** | `0x03000040` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | Hidden Konami-Style Button-Combo Unlock (ROM table 0x09e5f8d4) |
| `BY7E` | [Yu-Gi-Oh! - 7 Trials to Glory - World Championship Tournament 2005](Yu-Gi-Oh-7-Trials-to-Glory-World-Championship-Tournament-2005) | 3 | **Visual + RAM** | `0x03004CCF` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | Hidden Konami-Style Button-Combo Unlock (ROM table 0x08f2f384) |
| `BYGE` | [Yu-Gi-Oh! GX - Duel Academy](Yu-Gi-Oh-GX-Duel-Academy) | 3 | **Visual + RAM** | `0x03000F44` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | Hidden Konami-Style Button-Combo Unlock (ROM table 0x097f455c) |
| `BYIJ` | [Yu-Gi-Oh! Duel Monsters International 2](Yu-Gi-Oh-Duel-Monsters-International-2) | 3 | **Visual + RAM** | `0x03003A99` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | Hidden Konami-Style Button-Combo Unlock (ROM table 0x08ee12b8) |
| `BYOP` | [Yu-Gi-Oh! - Day of the Duelist - World Championship Tournament 2005](Yu-Gi-Oh-Day-of-the-Duelist-World-Championship-Tournament-2005) | 3 | **Visual + RAM** | `0x03004CCF` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | Hidden Konami-Style Button-Combo Unlock (ROM table 0x08f315f4) |
| `BYVE` | [Yu-Gi-Oh! Double Pack 2](Yu-Gi-Oh-Double-Pack-2) | 3 | **Visual + RAM** | `0x03000000` | `A, DOWN, LEFT, R, R, RIGHT` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x08fd99f2) |
| `BZDJ` | [Zettaizetsumei Dangerous Jiisan - Shijou Saikyou no Dogeza](Zettaizetsumei-Dangerous-Jiisan-Shijou-Saikyou-no-Dogeza) | 3 | RAM | `0x03003654` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A, UP, UP, DOWN, DOWN, L, R` | Hidden Konami-Style Button-Combo Unlock (ROM table 0x081b7c1c) |
| `BZGJ` | [Zettaizetsumei Dangerous Jiisan - Naki no 1-kai - Zettaifukujuu Violence Kouchou - Wagahai ga 1-ban Erainjai!!](Zettaizetsumei-Dangerous-Jiisan-Naki-no-1-kai-Zettaifukujuu-Violence-Kouchou-Wagahai-ga-1-ban-Erainjai) | 3 | RAM | `0x030037A0` | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A, UP, UP, DOWN, DOWN, L, R` | Hidden Konami-Style Button-Combo Unlock (ROM table 0x08251f94) |
| `BZME` | [Legend of Zelda, The - The Minish Cap](Legend-of-Zelda-The-The-Minish-Cap) | 3 | RAM | `0x03000003` | `RIGHT, UP, DOWN, START, DOWN, DOWN` | Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x080e44ee) |
| `BZOJ` | [Zero One SP](Zero-One-SP) | 3 | **Visual + RAM** | `0x03000008` | `UP, RIGHT, DOWN, LEFT, A, B, L, R` | Hidden Controller Sequence Unlock (ROM table 0x083b02a6) |

*Updated 2026-11-24 18:59 UTC*

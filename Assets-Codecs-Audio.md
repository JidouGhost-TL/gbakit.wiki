# GBA Asset Formats, BIOS Codecs, Live VRAM & DirectSound Audio

Clean-room corpus scan across **1,393** header families (**91** Engine/SDK communities, **11.28 GiB** ROM bytes scanned).

## 1. BIOS Compression & Pointer-Table Totals

- **BIOS LZ77 (`0x10`) streams:** 611,240 across 858 families
- **Canonical RLE (`0x30`) streams:** 218,507 across 351 families
- **ROM pointer tables (`>=8` entries):** 103,802 (**11,564** pointing to BIOS-compressed assets)

## 2. SDK Save-Media Tag Cross-Check

Cross-checked **1,064** embedded SDK ASCII tags against observed mGBA battery-save media: **559 exact matches**, **0 mismatches**, **505 tag-only** (blank/unwritten save candidates), 4 media-only.

| SDK Save Tag Prefix | Families |
| --- | ---: |
| `EEPROM_V` | 716 |
| `SRAM_V` | 200 |
| `SRAM_F_V` | 77 |
| `FLASH_V` | 45 |
| `FLASH512_V` | 44 |
| `FLASH1M_V` | 8 |

## 3. Top Asset-Rich Engine / SDK Communities

| Community | Dominant Maker | Families | LZ77 | RLE | Cmp Ptr Tables | Sample Titles |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| `comm-001` | — | 196 | 139,720 | 33,020 | 2,984 | 2 Games in 1 - Finding Nemo - Th, 2 Games in 1 - Quad Desert Fury , 2K Sports - Major League Basebal |
| `comm-009` | — | 51 | 37,880 | 53,664 | 4,433 | 2 Disney Games - Disney Sports -, Advance Wars (USA), Advance Wars 2 - Black Hole Risi |
| `comm-018` | MTO | 17 | 87,307 | 1 | 0 | Angel Collection - Mezase! Gakue, Angel Collection 2 - Pichimo ni , Ao-Zora to Nakama-tachi - Yume n |
| `comm-002` | — | 145 | 56,633 | 23,396 | 1,146 | 2 Games in 1 - Columns Crown + C, 2 Games in One! - Marble Madness, Advance GTA (Japan) (En) |
| `comm-028` | — | 7 | 109 | 38,256 | 27 | Glucoboy (Australia), Pinobee & Phoebee (Japan), Pinobee - Wings of Adventure (US |
| `comm-003` | — | 128 | 25,357 | 8,859 | 216 | 2 Game Pack! - Hot Wheels - Stun, 2 Games in 1 - Cartoon Network B, 2 Games in One! - Gauntlet + Ram |
| `comm-004` | — | 98 | 27,067 | 6,604 | 145 | 2 Games in 1 - Scooby-Doo + Scoo, 2 in 1 Game Pack - Spider-Man + , Ace Lightning (Europe) |
| `comm-077` | Sega | 2 | 32,175 | 0 | 10 | Mahjong Keiji (Japan), Pro Yakyuu Team o Tsukurou! Adva |
| `comm-084` | Midway | 2 | 31,032 | 748 | 86 | Mortal Kombat - Deadly Alliance , Mortal Kombat - Tournament Editi |
| `comm-013` | — | 29 | 21,742 | 1,980 | 378 | 2 Games in 1 - Power Rangers - N, Angelique (Japan), Buffy the Vampire Slayer - Wrath |
| `comm-006` | — | 66 | 14,169 | 9,537 | 172 | 007 - Everything or Nothing (USA, 2 Game Pack! - Uno + Skip-Bo (US, 2 Games in One! - Spy Hunter + S |
| `comm-029` | — | 6 | 17,384 | 1,499 | 6 | Altered Beast - Guardian of the , Charlie and the Chocolate Factor, Charlotte's Web (USA) (En,Fr,De, |
| `comm-011` | — | 32 | 8,114 | 9,140 | 78 | Atlantis - The Lost Empire (USA,, Dan Doh!! Tobase Shouri no Smile, Dan Doh!! Xi (Japan) |
| `comm-005` | — | 81 | 15,827 | 1,021 | 323 | 2 Disney Games - Lilo & Stitch 2, 2 Games in 1 - Bionicle + Knight, 2 Games in 1 - Brother Bear + Th |
| `comm-016` | Sega | 22 | 12,136 | 989 | 184 | 2 Games in 1 - Sonic Advance + C, 2 Games in 1 - Sonic Advance + S, 2 Games in 1 - Sonic Battle + Ch |

## 4. Live mGBA VRAM & PRAM Ground-Truth Probes (25 / 25 Families)

- Families with exact 256B ROM-to-VRAM block matches: **11** (213,504 bytes)
- Families with exact 256B ROM-to-PRAM palette block matches: **19** (6,656 bytes)

| Title | Community | Non-Zero Tiles | Active Palettes | VRAM ROM Matches | PRAM ROM Matches |
| --- | --- | ---: | ---: | ---: | ---: |
| Magi Nation (Japan) | `comm-007` | 1,500 | 13 | 186 / 189 | 1 / 2 |
| EZ-Talk - Shokyuu Hen 1 (Japan) | `comm-011` | 1,395 | 18 | 168 / 178 | 2 / 3 |
| ATV - Quad Power Racing (USA, Europe) | `comm-023` | 1,318 | 18 | 153 / 155 | 1 / 3 |
| Metal Max 2 Kai (Japan) | `comm-022` | 1,060 | 14 | 111 / 121 | 1 / 2 |
| Hamster Monogatari 3 GBA (Japan) | `comm-012` | 987 | 15 | 101 / 121 | 0 / 2 |
| Bubble Bobble - Old & New (Japan) | `comm-002` | 753 | 32 | 81 / 94 | 1 / 4 |
| Megaman Zero 2 (USA) (Virtual Console) | `comm-021` | 1,837 | 26 | 17 / 46 | 1 / 4 |
| Bouken Yuuki Pluster World - Pluston GP (Japan) | `comm-010` | 1,353 | 23 | 11 / 166 | 1 / 3 |
| NFL Blitz 2002 (USA) | `comm-006` | 759 | 16 | 3 / 3 | 1 / 1 |
| Drake & Josh (USA) (En,Fr) | `comm-015` | 218 | 31 | 2 / 28 | 2 / 3 |
| Sonic Advance 2 (USA) (En,Ja,Fr,De,Es,It) | `comm-016` | 49 | 8 | 1 / 6 | 0 / 1 |
| Bratz (USA) (En,Fr,Es) | `comm-020` | 2,048 | 1 | 0 / 255 | 0 / 0 |
| Cubix - Robots for Everyone - Clash 'N Bash (USA) | `comm-025` | 1,218 | 16 | 0 / 153 | 0 / 2 |
| Disney Sports - Basketball (USA) | `comm-009` | 1,246 | 31 | 0 / 152 | 2 / 4 |
| Doom II (USA) | `comm-008` | 456 | 7 | 0 / 44 | 0 / 1 |
| Dragon Ball Z - The Legacy of Goku II (USA) | `comm-024` | 1,388 | 16 | 0 / 77 | 2 / 2 |
| Hajime no Ippo - The Fighting! (Japan) | `comm-001` | 1,236 | 18 | 0 / 155 | 2 / 3 |
| Hunter X Hunter - Minna Tomodachi Daisakusen!! (Japan) | `comm-014` | 1,342 | 16 | 0 / 173 | 1 / 2 |
| Iridion II (USA) (Beta) | `comm-005` | 1,599 | 28 | 0 / 171 | 1 / 4 |
| Legends of Wrestling II (USA, Europe) | `comm-004` | 683 | 32 | 0 / 83 | 1 / 3 |
| Medarot Ni Core - Kabuto (Japan) | `comm-013` | 1,099 | 21 | 0 / 141 | 1 / 3 |
| Oshare Wanko (Japan) | `comm-018` | 903 | 31 | 0 / 116 | 2 / 4 |
| Sabrina the Teenage Witch - Potion Commotion (USA) (En,Fr,Es) | `comm-019` | 211 | 18 | 0 / 43 | 2 / 2 |
| SimCity 2000 (USA) | `comm-017` | 298 | 5 | 0 / 39 | 1 / 1 |
| Spyro 2 - Season of Flame (USA) | `comm-003` | 1,370 | 17 | 0 / 174 | 0 / 2 |

## 5. DirectSound WaveData PCM Samples by Community (53 / 70 Audio ROMs)

| Community | Maker | ROMs Matched | PCM Samples | Looped | Total PCM | Top Titles |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| `comm-047` | Nintendo | 11 / 11 | 915 | 426 | 4,769.0 KB | Metroid Fusion (Europe) (En, (111), Metroid Fusion (Europe) (En, (111), Miteluode - Lingdian Renwu ( (77) |
| `comm-008` | — | 21 / 31 | 92 | 4 | 3,364.7 KB | Fantastic 4 (USA) (9), Fantastici 4, I (Italy) (9), Fantastic 4 (Europe) (9) |
| `unclustered` | — | 5 / 9 | 47 | 0 | 1,876.1 KB | I Spy Challenger! (USA) (31), Spider-Man - Battle for New  (6), Pferd & Pony - Mein Pferdeho (4) |
| `comm-004` | — | 6 / 6 | 40 | 0 | 2,210.2 KB | Spider-Man 2 (USA, Europe) (12), Spider-Man 2 (Italy) (12), Let's Ride! - Sunshine Stabl (4) |
| `comm-015` | Disney Interactive | 2 / 2 | 10 | 0 | 130.7 KB | Kim Possible 2 - Drakken's D (5), Kim Possible 2 - Drakken's D (5) |
| `comm-087` | Zoo Digital | 4 / 4 | 8 | 0 | 243.1 KB | Chicken Shoot (USA) (2), Chicken Shoot (Europe) (En,F (2), Chicken Shoot 2 (USA) (2) |
| `comm-003` | — | 1 / 2 | 6 | 0 | 164.2 KB | Bookworm (USA) (6), GT Racers (Europe) (En,Fr,De (0) |
| `comm-006` | — | 2 / 2 | 2 | 0 | 308.0 KB | Babar to the Rescue (USA) (E (1), Land Before Time, The - Into (1) |
| `comm-071` | BAM! Entertainment | 1 / 1 | 2 | 0 | 310.8 KB | Adventures of Mr. Bean (Euro (2) |
| `comm-020` | — | 0 / 2 | 0 | 0 | 0.0 KB | Bratz (USA) (En,Fr,Es) (0), Bratz (Europe) (En,Fr,De,Es, (0) |

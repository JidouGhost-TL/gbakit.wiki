# Common GBA Data Formats (BIOS Codecs, VRAM/PRAM & DirectSound Audio)

Clean-room corpus scan across **1,393** header families (**91** Engine/SDK communities, **11.28 GiB** ROM bytes scanned).

## 1. BIOS Compression & Pointer-Table Totals

- **BIOS LZ77 (`0x10`) streams:** 611,240 across 858 families
- **Canonical RLE (`0x30`) streams:** 218,507 across 351 families
- **ROM pointer tables (`>=8` entries):** 103,802 (**11,564** pointing to BIOS-compressed assets)

## 2. SDK Save-Media Tag Cross-Check

Cross-checked **1,064** embedded SDK ASCII tags against observed mGBA battery-save media: **559 exact matches**, **0 mismatches**, **505 tag-only**, 4 media-only.

| SDK Save Tag Prefix | Families |
| --- | ---: |
| `EEPROM_V` | 716 |
| `SRAM_V` | 200 |
| `SRAM_F_V` | 77 |
| `FLASH_V` | 45 |
| `FLASH512_V` | 44 |
| `FLASH1M_V` | 8 |

## 3. Live mGBA VRAM & PRAM Ground-Truth Probes (91 / 91 Communities)

- Communities with exact 256B ROM-to-VRAM block matches: **40** (666,880 bytes)
- Communities with exact 256B ROM-to-PRAM palette block matches: **55** (25,344 bytes)

## 4. DirectSound WaveData PCM Samples by Community (53 / 70 Audio ROMs)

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

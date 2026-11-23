# MultiBoot Museum & Standalone Payload Gallery

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/multiboot-museum.html)** · Clean-room GBA Single-Cartridge MultiBoot (BIOS SWI 0x25) protocol, 256 KiB EWRAM bootstrap architecture, corpus-wide extraction catalog, and franchise showcase.

| MultiBoot Metric | Value | Architectural Notes |
| --- | --- | --- |
| **Scanned Commercial ROMs** | 3,377 | Full corpus scan across No-Intro retail archive |
| **Titles Embedding MultiBoot Binaries** | 429 | Retail cartridges containing standalone download-play guest binaries |
| **Total Extracted Payload Instances** | 936 | Individual MultiBoot binaries located at 4-byte aligned boundaries |
| **Unique SHA-256 Payloads** | 642 | Distinct cryptographic binaries across all releases and revisions |
| **Cross-Game / Multi-Region Clusters** | 177 | Binaries shared identically across multi-region or cross-franchise cartridges |
| **Host Memory Destination** | `0x02000000` | 256 KiB External Work RAM (EWRAM) on client GBA slave consoles |
| **Standard Entry Point Offset** | `0x10C` / `0x110` | Executed via unconditional ARM branch `B` opcode at header offset `0xC0` |
| **Header Checksum Formula** | `-(sum(0xA0..0xBC) + 0x19)` | Verified by GBA BIOS SWI 0x25 before client handover |

---

## 1. Overview & BIOS SWI 0x25 Architecture

The Game Boy Advance Single-Cartridge MultiBoot ("NetBoot" or "Download Play") architecture enables a single game cartridge inserted into a Master console to boot up to three unloaded Slave consoles over a standard AGB-005 link cable. Slave consoles require no cartridge; upon power-on with no game inserted while holding `Start + Select`, the GBA BIOS enters slave listening mode on the external serial port (`EXT.`).

```
+-----------------------------------------------------------------------------------+
|                            Master GBA (With Cartridge)                            |
|                                                                                   |
|  1. Locates embedded .mb.gba payload in ROM                                       |
|  2. Initializes MultiBootParam structure in WRAM                                  |
|  3. Invokes BIOS SWI 0x25 (MultiBoot)                                             |
|  4. Transmits 192-byte header + payload data over 115,200 baud SIO Multi-Play     |
+-----------------------------------------------------------------------------------+
                                        |
                          Standard AGB-005 Link Cable
                                        v
+-----------------------------------------------------------------------------------+
|                        Slave GBA 1..3 (No Cartridge Inserted)                     |
|                                                                                   |
|  1. BIOS boot ROM listens on SIO port (Start + Select)                            |
|  2. Receives byte stream directly into EWRAM (0x02000000..0x0203FFFF)             |
|  3. Validates fixed value 0x96 at +0xB2 & complement checksum at +0xBD            |
|  4. BIOS jumps to ARM branch at 0x020000C0 -> Enters payload at 0x0200010C        |
+-----------------------------------------------------------------------------------+
```

### EWRAM Memory Layout (`0x02000000..0x02040000`)

The client console runs entirely within the 256 KiB EWRAM chip (CPU bus `0x02000000..0x0203FFFF`). MultiBoot payloads cannot perform cartridge ROM reads (`0x08000000..0x09FFFFFF`), meaning all code, graphical tile sheets, palettes, audio samples, and state variables must fit inside the 256 KiB footprint.

| Memory Range | Size | Component | Function & Architecture |
| --- | --- | --- | --- |
| `0x02000000..0x0200009F` | 160 B | BIOS Scratch & Handshake | Retained BIOS communication parameters and client identification. |
| `0x020000A0..0x020000AB` | 12 B | Header Title | Upper-case ASCII title displayed during boot (e.g. `SUPER MARIOA`). |
| `0x020000AC..0x020000AF` | 4 B | Game Code | 4-character identifier code (e.g. `AMAE`, `AX4J`, `AGBJ`). |
| `0x020000B0..0x020000B1` | 2 B | Maker Code | 2-character licensee code (e.g. `01` for Nintendo, `8P` for Sega). |
| `0x020000B2` | 1 B | Fixed Identifier | Must equal `0x96`; checked by BIOS SWI 0x25. |
| `0x020000B3..0x020000BB` | 9 B | Reserved / Handshake | Boot keys, CRC seed parameters, and client slot assignments. |
| `0x020000BC` | 1 B | Software Version | Software revision index (typically `0x00`). |
| `0x020000BD` | 1 B | Header Checksum | One's complement checksum over bytes `0xA0..0xBC`. |
| `0x020000BE..0x020000BF` | 2 B | Reserved | Zero padding. |
| `0x020000C0..0x020000C3` | 4 B | Entry Point Branch | ARM unconditional branch opcode `0xEA` jumping to main entry point. |
| `0x020000C4..0x0200010B` | 72 B | Extended Handshake | Joybus / Multi-Play master handshake table and interrupt vectors. |
| `0x0200010C..End` | Up to ~261.7 KB | Executable Program | ARM/Thumb game code, PPU graphics, DirectSound PCM, and engine loops. |

---

## 2. Flagship Franchise Showcase

Across 3,377 retail titles, 8 prominent franchises leverage the MultiBoot subsystem to deliver standalone multiplayer experiences:

### 1. Mario Bros. (Classic Battle Mode)
- **Parent Releases:** *Super Mario Advance 1-4*, *Mario Kart: Super Circuit*
- **Payload Title:** `SUPER MARIOA` / `SUPER MARIOD` (`AMAE`, `AX4J`)
- **Binary Size:** 21,232 bytes (SMA1) to 36,004 bytes (SMA4)
- **Entry Point:** `0x0200010C` (`0xEA000011`)
- **Architecture:** The gold standard of GBA MultiBoot engineering. A complete, arcade-accurate recreation of the original *Mario Bros.* supporting 4-player competitive coin-grabbing and phase-clearing. Shared across multiple releases: American, European, and Japanese editions embed the identical Japanese master binary (`AX4J`).

### 2. Kirby: Nightmare in Dream Land & The Amazing Mirror
- **Parent Releases:** *Kirby: Nightmare in Dream Land* (`AGBE`), *Kirby & The Amazing Mirror* (`B8KE`)
- **Payload Title:** `AGB KIRBY DX` (`AGBJ`)
- **Binary Size:** 131,072 bytes (128 KiB)
- **Entry Point:** `0x0200010C` (`0xEA000011`)
- **Architecture:** Pushes full minigame engines (*Quick Draw*, *Bomb Rally*, *Speed Eaters*) to slave consoles. Features rich parallax background scrolling, 16-color animated Kirby sprites, sound effects, and sub-frame input responsiveness.

### 3. Sonic Tiny Chao Garden
- **Parent Releases:** *Sonic Advance* (`ASOE`), *Sonic Advance 2* (`A2NE`), *Sonic Pinball Party* (`BPNP`)
- **Payload Title:** `SONICADVANCE` (`ASOP` / `ASOE`)
- **Binary Size:** 131,072 bytes (128 KiB)
- **Entry Point:** `0x0200010C` (`0xEA000011`)
- **Architecture:** A comprehensive virtual pet simulator running entirely in RAM. Players feed Chao with fruit, purchase toys with rings earned in minigames, and monitor mood and stamina stats. Can transfer Chao bidirectionally to Nintendo GameCube memory cards via Joybus link cable in *Sonic Adventure 2: Battle*.

### 4. F-Zero: Maximum Velocity & Falcon Densetsu
- **Parent Releases:** *F-Zero: Maximum Velocity* (`AFZE`), *F-Zero: Falcon Densetsu* (`BFZJ`)
- **Payload Title:** `F-ZERO ADVAN` (`AFZJ`)
- **Binary Size:** 131,072 bytes (128 KiB)
- **Entry Point:** `0x0200010C` (`0xEA000011`)
- **Architecture:** Demonstrates pseudo-3D Mode 7 track rendering executed purely from EWRAM. Transfers a dedicated single-pak multiplayer race track (*Silence*) and streamlined craft physics, delivering full 60 FPS 4-player split-action racing.

### 5. Advance Wars 1 & 2 (Single-Pak Skirmish)
- **Parent Releases:** *Advance Wars* (`AWRE`), *Advance Wars 2: Black Hole Rising* (`AW2E`)
- **Payload Title:** `ADVANCEWARS` (`AWRE`, `AW2P`)
- **Binary Size:** 6,452 bytes to 131,072 bytes
- **Entry Point:** `0x0200010C` (`0xEA000011`)
- **Architecture:** Tactical turn-based combat over serial link. Streams map layouts, Commanding Officer (CO) powers, and unit stats into client RAM, allowing tactical battles without requiring teammates to purchase duplicate cartridges.

### 6. WarioWare, Inc.: Mega Microgame$!
- **Parent Releases:** *WarioWare, Inc.: Mega Microgame$!* (`AZWE`), *Made in Wario* (`AZWJ`)
- **Payload Title:** `WARIOWARE` (`AZWE`)
- **Binary Size:** 16,384 bytes (16 KiB)
- **Entry Point:** `0x0200010C` (`0xEA000011`)
- **Architecture:** Ultra-compact microgame streaming engine. Downloads single microgames (e.g. *Crazy Cars*, *Fly Swatter*) in milliseconds over the serial port, executing fast assembly routines inside client EWRAM.

### 7. Bomberman Tournament & Max 2
- **Parent Releases:** *Bomberman Tournament* (`ABME`), *Bomberman Max 2 (Blue & Red)*
- **Payload Title:** `BOMBERMAN` (`ABME`, `BBMJ`)
- **Binary Size:** 65,536 bytes to 131,072 bytes
- **Entry Point:** `0x0200010C` (`0xEA000011`)
- **Architecture:** Hudson Soft's signature 4-player battle arena. Fully independent collision detection, bomb explosion vectors, skull curses, and sudden-death falling blocks running without external cartridge access.

### 8. Namco Museum & Pac-Man Collection
- **Parent Releases:** *Pac-Man Collection* (`APME`), *Namco Museum* (`ANME`)
- **Payload Title:** `PAC-MAN` / `NAMCO` (`APME`, `ANME`)
- **Binary Size:** 14,464 bytes to 131,072 bytes
- **Entry Point:** `0x0200010C` (`0xEA000011`)
- **Architecture:** Authentic classic arcade game downloads. Allows single-cartridge distribution of classic arcade ports (*Pac-Man*, *Galaga*, *Dig Dug*) to link cable partners.

---

## 3. Cross-Game Deduplication & Multi-Region Clustering Analysis

Of the 936 extracted MultiBoot payload instances across the 3,377 ROM corpus, exactly **642 unique SHA-256 binaries** exist. The remaining 294 payloads represent multi-region or cross-game duplicate clusters (**177 distinct clusters**):

1. **Mario Bros. Cluster (AX4J):**
   - SHA-256: `8e174f8b9ec6c8e547055745ba6d3e895780a56eb0cbe0a59ca8974a44ca70bb`
   - Embedded across 6 distinct retail ROMs: *Super Mario Advance 4* USA (`AX4E`), Europe (`AX4P`), and Japan (`AX4J`), including multiple production revisions. All embed the exact Japanese build of the standalone Mario Bros. payload.

2. **F-Zero Multi-Pak Cluster (AFZJ / BFZ):**
   - SHA-256: `e4cdde3a165b4c40eb1408842e47c1f802172776c507c5763eb92e54ee00b868`
   - Shared across 15 different retail and promotional builds of *F-Zero: Falcon Densetsu* (`BFZE`, `BFZP`, `BFZJ`).

3. **Standard Diagnostic & Factory Test Cluster (AGB TEST PRG):**
   - SHA-256: `9942b538053f3e1b343c1ee5a1dfd1645e2a2228b3a0050e6aa4e0a4f5fbe12b`
   - Embedded in 7 compilation multicarts (e.g. *2 Games in 1: Sonic Advance + Sonic Battle*, *Sonic Pinball Party*). Contains hardware diagnostic and serial cable link test routines.

---

## 4. Standalone Execution in Headless mGBA

Extracted MultiBoot payloads (`.mb.gba`) are valid standalone executables. When loaded into mGBA:
1. The emulator identifies the EWRAM entry branch (`launch_kind == 'multiboot'`).
2. Execution begins directly at EWRAM address `0x020000C0`, which immediately branches to `0x0200010C`.
3. The guest binary initializes PPU registers (`0x04000000`), sets up display Mode 0/1/2/4, enables sound channels, and begins handling input from `REG_KEYINPUT` (`0x04000130`).

Verification tests (`scripts/verify_multiboot_guest_runners.py` and `tests/test_multiboot_guest_runners.py`) certify 100% boot and input response across all flagship payloads with 240+ settled frames.

---

## 5. gbakit CLI & Python Extraction Reference

### CLI Usage

```bash
# Inspect all embedded MultiBoot payloads in a parent ROM:
gbakit rom multiboot <rom.gba> --json

# Extract a specific MultiBoot payload by index:
gbakit rom multiboot <rom.gba> -o work/payload_0.mb.gba --index 0 --json

# Verify payload entry point and complement checksum:
gbakit info work/payload_0.mb.gba --json
```

### Batch Corpus Extraction Script

```bash
# Run corpus-wide scanner and extractor:
python3 scripts/extract_corpus_multiboot.py \
  --corpus-dir /path/to/sha256/objects \
  --index-file data/reconciled-index.json \
  --work-dir work/multiboot-corpus \
  --catalog-out data/corpus-multiboot-catalog.json
```

---

## 6. Selected Corpus MultiBoot Catalog

| Payload Title | Code | Size | Entry EWRAM | Confirmed | Franchise | Primary Parent ROM | SHA-256 (Prefix) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `SUPER MARIOA` | `AMAE` | 20.7 KB | `0x0200010C` | Yes | Mario Bros. | Super Mario Advance (USA) | `d29dec02...` |
| `SUPER MARIOD` | `AX4J` | 35.2 KB | `0x0200010C` | Yes | Mario Bros. | Super Mario Advance 4 (USA, Rev 1) | `8e174f8b...` |
| `MARIO KART` | `AMKE` | 224.0 KB | `0x0200010C` | Yes | Mario Bros. | Mario Kart: Super Circuit (USA) | `aadc8b9f...` |
| `SONICADVANCE` | `ASOE` | 128.0 KB | `0x0200010C` | Yes | Sonic Chao | Sonic Advance (USA) | `afc29e33...` |
| `AGB KIRBY DX` | `AGBJ` | 128.0 KB | `0x0200010C` | Yes | Kirby | Kirby: Nightmare in Dream Land | `55551460...` |
| `F-ZERO ADVAN` | `AFZJ` | 128.0 KB | `0x0200010C` | Yes | F-Zero | F-Zero: Maximum Velocity (USA) | `e4cdde3a...` |
| `ADVANCEWARS` | `AWRE` | 128.0 KB | `0x0200010C` | Yes | Advance Wars | Advance Wars (USA) | `0379d0e5...` |
| `WARIOWARE` | `AZWE` | 16.0 KB | `0x0200010C` | Yes | WarioWare | WarioWare, Inc. (USA) | `c09be39a...` |
| `BOMBERMAN` | `ABME` | 64.0 KB | `0x0200010C` | Yes | Bomberman | Bomberman Tournament (USA) | `748e7150...` |
| `PAC-MAN` | `APME` | 14.1 KB | `0x0200010C` | Yes | Namco Museum | Pac-Man Collection (USA) | `a80415d8...` |
| `DR MARIO` | `B3DJ` | 29.1 KB | `0x02000110` | Yes | Mario Bros. | Dr. Mario + Puzzle League | `599a0a4c...` |
| `CHUCHUROCKET` | `ACRP` | 256.0 KB | `0x0200010C` | Bounded | Sega | ChuChu Rocket! (Europe) | `9bf990ea...` |
| `COLUMNSCROWN` | `ACGP` | 14.1 KB | `0x0200010C` | Yes | Sega | Columns Crown (Europe) | `1946006c...` |
| `AGB TEST PRG` | `AGBJ` | 472 B | `0x0200010C` | Yes | Diagnostic | Sonic Advance + Sonic Battle | `9942b538...` |

*(642 unique standalone MultiBoot binaries cataloged across 429 retail titles in `data/corpus-multiboot-catalog.json`)*

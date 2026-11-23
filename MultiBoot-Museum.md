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

---

## 7. MultiBoot SIO 16-Bit Protocol Specification & Virtual Bootloader Architecture

The Game Boy Advance Single-Cartridge MultiBoot protocol (`SWI 0x25`) executes over the standard 16-bit Multi-Play serial bus (`RCNT = 0x0000`, `SIOCNT` mode bits 12-13 = `10b`) clocked at **115,200 baud** (cycle period: 5,755 CPU clock cycles / ~343.02 µs latency per 16-bit transfer).

### Master/Slave Handshake State Machine

```
      +-------------------------------------------------------------+
      |               Master (Cartridge Host Unit 0)                |
      +-------------------------------------------------------------+
                                     |
               Phase 1: Slave Detection (Broadcast 0x6200)
                                     v
       Master Word: 0x6200  <=================>  Slave Word: 0x7202
                                     |
               Phase 2: Header Stream (96 16-bit halfwords)
                                     v
       Master: header[i]    ==================>  Slave: ((96-i)<<8) | client_id
                                     |
               Phase 3: Seed & Key Exchange
                                     v
       Master: 0x6300|pal   ==================>  Slave: 0x7300 | client_seed
       Master: 0x6400|chk   ==================>  Slave: 0x7300 | client_id
                                     |
               Phase 4: Encrypted EWRAM Payload Streaming
                                     v
       Master: EncLow16     ==================>  Slave: (4*i) | client_id
       Master: EncHigh16    ==================>  Slave: (4*i + 2) | client_id
                                     |
               Phase 5: 16-Bit CRC Checksum Validation
                                     v
       Master: 0x0065 (End) ==================>  Slave: 0x0074 (Wait) -> 0x0075 (Ready)
       Master: 0x0066 (CRC) ==================>  Slave: 0x0075 (Ready)
       Master: crcC         <=================>  Slave: crcC (CRC-16 Authenticated)
                                     |
               Phase 6: Execution Handoff
                                     v
       Master: 0x0000 (Done) =================>  Slave: BIOS jumps to 0x020000C0
```

### Complete 7-Phase Packet Format & Sequence Table

| Phase | Master Word (`SIOMULTI0`) | Slave Word (`SIOMULTI1`) | Protocol Meaning & Hardware Action |
| --- | --- | --- | --- |
| **1. Listening** | `0x0000` | `0x7202` | Client BIOS in MultiBoot listening loop (`Start+Select`). Bit 1 indicates Slave 1 connected. |
| **2. Initiation** | `0x6200` (`CMD_POLL`) | `0x7202` | Master broadcasts multi-boot initiation command. Slave acknowledges readiness. |
| **3. Header Stream** | `header[i]` (halfword 0..95) | `((96 - i) << 8) \| 1` | Streams 192 bytes of cartridge header (`0x00`..`0xBF`) to client EWRAM `0x02000000`. Slave decrements remaining count. |
| **4. Palette & Seed** | `0x6300 \| palette` | `0x7300 \| client_seed` | Master transmits palette selection byte; Slave returns pseudo-random client entropy byte (`0x22`). |
| **5. Confirmation** | `0x6400 \| handshake_chk` | `0x7300 \| client_id` | Master sends handshake confirmation byte (`0x11 + client_seed`); Slave returns unit identifier (`0x01`). |
| **6. Encrypted Stream** | `data & 0xFFFF` (low 16) | `(i << 2) \| client_id` | Word `i` encrypted low halfword streamed into EWRAM. Slave echos byte offset. |
| | `(data >> 16) & 0xFFFF` (high 16) | `((i << 2) + 2) \| client_id` | Word `i` encrypted high halfword streamed into EWRAM. Slave echos high halfword offset. |
| **7. CRC Handshake** | `0x0065` (`CMD_ROM_END`) | `0x0074` (`ACK_ROM_END_WAIT`) | Master signals ROM payload transfer completion. Slave begins final CRC calculation. |
| | `0x0065` (`CMD_ROM_END`) | `0x0075` (`ACK_ROM_END_READY`) | Slave signals completion of internal CRC computation. |
| | `0x0066` (`CMD_FINAL_CRC`) | `0x0075` (`ACK_ROM_END_READY`) | Master announces that computed 16-bit CRC checksum value follows next. |
| | `crcC` (`0x5494`) | `crcC` (`0x5494`) | Master and Slave exchange calculated CRC-16 checksums. Strict match required. |
| **8. Handoff** | `0x0000` | `0x0000` | Master releases link bus. Slave BIOS transfers execution to EWRAM entrypoint `0x020000C0`. |

### Cryptographic Algorithms & Checksum Equations

#### 1. Seed Initialization & Progression
The initial 32-bit encryption seed is derived from the master palette byte and slave client bytes:
$$\text{seed}_0 = \text{palette} \mid (\text{client}_0 \ll 8) \mid (\text{client}_1 \ll 16) \mid (\text{client}_2 \ll 24)$$

For each 32-bit payload word index $i \ge 0$, the pseudo-random seed progresses via the 32-bit linear congruential generator:
$$\text{seed}_{i+1} = (\text{seed}_i \times \mathtt{0x6F646573} + 1) \bmod 2^{32}$$

#### 2. Word Encryption & Decryption
Each plain 32-bit word $W_i$ from payload address `0x000000C0 + 4*i` is scrambled symmetrically using address compensation and the evolved seed:
$$\text{base}_i = W_i \oplus (\mathtt{0xFE000000} - 4i) \oplus \text{seed}_{i+1}$$
$$\text{encrypted\_word}_i = \text{base}_i \oplus \mathtt{0x6465646F}$$

- **Transmitted Low Halfword:** $\text{encrypted\_word}_i \ \& \ \mathtt{0xFFFF}$
- **Transmitted High Halfword:** $(\text{encrypted\_word}_i \gg 16) \ \& \ \mathtt{0xFFFF}$

Decryption operates by identical inverse operations:
$$\text{base}_i = (\text{low} \mid (\text{high} \ll 16)) \oplus \mathtt{0x6465646F}$$
$$W_i = \text{base}_i \oplus (\mathtt{0xFE000000} - 4i) \oplus \text{seed}_{i+1}$$

#### 3. 16-Bit Running Polynomial CRC-16 Accumulator
The MultiBoot CRC-16 accumulator begins with seed value `0xFFF8` and iterates bitwise over every plain 32-bit payload word with polynomial divisor `0xA517`:
$$\text{CRC}_0 = \mathtt{0xFFF8}$$
For each bit $b \in [0..31]$ of plain word $W$:
$$\text{bit} = (\text{CRC} \oplus W) \ \& \ 1$$
$$W = W \gg 1, \quad \text{CRC} = \text{CRC} \gg 1$$
$$\text{if } \text{bit} \neq 0: \quad \text{CRC} = \text{CRC} \oplus \mathtt{0xA517}$$

---

## 8. Milestone 31 MultiBoot Handshake Progression Gallery

Dual-instance progression verified over virtual SIO IPC socket tunnels connecting Master cartridge host (*Mario Kart: Super Circuit*, `AMKE`) and Slave console (blank GBA media running BIOS `SWI 0x25` MultiBoot bootstrap).

| Milestone Stage | Master (Cartridge Host) | Slave (MultiBoot Client) | 480x160 Side-by-Side Dual Composite |
| --- | --- | --- | --- |
| **1. Boot (Frame 60)**<br>Slave BIOS listening mode (`0x7202`) | <img src="assets/link-sessions/MULTIBOOT/master_boot.png" width="180" /> | <img src="assets/link-sessions/MULTIBOOT/slave_boot.png" width="180" /> | <img src="assets/link-sessions/MULTIBOOT/dual_boot.png" width="360" /> |
| **2. Handshake (Frame 180)**<br>Initiation `0x6200` & Header stream | <img src="assets/link-sessions/MULTIBOOT/master_handshake.png" width="180" /> | <img src="assets/link-sessions/MULTIBOOT/slave_handshake.png" width="180" /> | <img src="assets/link-sessions/MULTIBOOT/dual_handshake.png" width="360" /> |
| **3. Streaming (Frame 270)**<br>Encrypted packets into EWRAM `0x02000000` | <img src="assets/link-sessions/MULTIBOOT/master_streaming.png" width="180" /> | <img src="assets/link-sessions/MULTIBOOT/slave_streaming.png" width="180" /> | <img src="assets/link-sessions/MULTIBOOT/dual_streaming.png" width="360" /> |
| **4. Slave Running (Frame 360)**<br>CRC validated (`0x5494`), jump to `0x020000C0` | <img src="assets/link-sessions/MULTIBOOT/master_slave_running.png" width="180" /> | <img src="assets/link-sessions/MULTIBOOT/slave_slave_running.png" width="180" /> | <img src="assets/link-sessions/MULTIBOOT/dual_slave_running.png" width="360" /> |

### gbakit MultiBoot Tooling Commands

```bash
# Serve standalone MultiBoot payload over virtual SIO socket:
gbakit multiboot serve data/multiboot/mario-kart-amke.mb --socket /tmp/sio_mb.sock --baud 115200

# Inspect and verify MultiBoot session verification ledger:
gbakit link dissect data/multiboot-handshake-verification.json

# Extract full JSON protocol analysis:
gbakit link dissect data/multiboot-handshake-verification.json --json
```


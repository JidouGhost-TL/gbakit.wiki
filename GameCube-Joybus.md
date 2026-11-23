# Nintendo GameCube Joybus (DOL-011) Protocol & Timing Reference

> **[← Home](Home)** · **[Link & Multiplayer Communications](Link-Multiplayer)** · **[Corpus Interactive Inspector](https://jidoughost-tl.github.io/gbakit/link-multiplayer.html#joy-inspector)** · Clean-room register specifications, 1-wire serial protocol timing, command opcodes, dual-system handshake simulation, and catalog of all 894 supported retail titles.

| Hardware Specification | Clean-Room Parameter / Characteristic |
| --- | --- |
| **Cable Accessory** | DOL-011 (Nintendo GameCube Game Boy Advance Cable) |
| **Signaling Topology** | Single-wire bidirectional asynchronous serial over GBA SIO Pin 1 (`SI`) |
| **Effective Baud Rate** | ~56 kbaud (2,000,000 bps / 2 Mbps SI serial clocking, ~250 kHz PWM bit cell timing, ~4.7 µs period) |
| **Bit Encoding** | Pulse Width Modulation (PWM) with active pull-down and GameCube pull-up |
| **Physical Bit Period** | ~4.7 µs (~78.85 CPU cycles per bit on 16.777216 MHz ARM7TDMI) |
| **Electrical Interface** | 3.3V GBA logic, 3.43V logic pull-up (open-drain active low pull-down) |
| **GBA Memory Registers** | `RCNT` (`0x04000134`), `JOYCNT` (`0x04000140`), `JOY_RECV` (`0x04000150`), `JOY_TRANS` (`0x04000154`), `JOYSTAT` (`0x04000158`) |
| **Supported Retail Titles** | **894 commercial releases** (26.5% of scanned commercial corpus) |
| **Primary Capabilities** | Second-screen radar/inventory, MultiBoot EWRAM downloads, Fusion Suit unlock, Colosseum trading |

---

## 1. Hardware Architecture & Pinout Specification

The GameCube Joybus protocol connects a Game Boy Advance to a GameCube controller port via the DOL-011 link cable. The cable physically routes the GameCube Serial Interface (SI) lines to the GBA 6-pin Serial Input/Output (SIO) connector:

### DOL-011 Pinout & Wiring Map

| GameCube Controller Port Pin | GameCube Signal | Wire Direction | GBA SIO Port Pin | GBA SIO Signal | Description & Purpose |
| --- | --- | --- | --- | --- | --- |
| **Pin 1** | `+5V DC` | GCN → GBA | — | Unconnected | Controller motor / accessory supply (unused by standard GBA). |
| **Pin 2** | `Data (SI)` | Bidirectional | **Pin 1** | `SI` | Single-wire open-drain serial bidirectional data communication line. |
| **Pin 3** | `GND` | Common | **Pin 5** | `GND` | Signal logic ground reference. |
| **Pin 4** | `GND` | Common | **Pin 5** | `GND` | Shield ground reference. |
| **Pin 5** | `+3.43V DC` | GCN → GBA | **Pin 4 / Pin 6** | `SD / VCC` | Logic pull-up supply voltage sensing. |
| **Pin 6** | `Shield` | Chassis | — | Shield | Cable outer braided shield ground. |

### GBA Hardware MMIO Registers

| Address | Register | Width | Purpose & Clean-Room Bit Definitions |
| --- | --- | --- | --- |
| `0x04000134` | `RCNT` | 16-bit | Written with `0xC000` or `0xC304` to switch SIO controller into Joybus operating mode. |
| `0x04000140` | `JOYCNT` | 16-bit | Joybus Control: Bit 0: Reset flag · Bit 1: RECV Completed · Bit 2: SEND Completed · Bit 6: Joybus IRQ Enable. |
| `0x04000150` | `JOY_RECV` | 32-bit | Receive FIFO: Stores 4 incoming data bytes sent by GameCube host. |
| `0x04000154` | `JOY_TRANS` | 32-bit | Transmit Buffer: Stores 4 outgoing data bytes to be read by GameCube host. |
| `0x04000158` | `JOYSTAT` | 8-bit | Status Register: Bit 1: Send completed · Bit 3: Receive completed. Returned on Command `0x00`. |

---

## 2. Voltage Levels, Physical Layer & Bit Cell Timing

Signaling runs over GBA Pin 1 (`SI`) as an open-drain single-wire serial line with passive pull-up on the GameCube motherboard (~1 kΩ pull-up to 3.43V). When either side transmits, it actively pulls the line to ground (0V).

The link operates at **2 Mbps** with nominal **~4.7 µs** bit periods:

```text
Bit '0' (75% LOW duty, 3.0 µs low / 1.0 µs high):
    +---+           +---+
    |   |           |   |
----+   +-----------+   +-----------+
        |<-- 3 µs ->|1µs|

Bit '1' (25% LOW duty, 1.0 µs low / 3.0 µs high):
    +---------------+   +---------------+
    |               |   |               |
----+   +-----------+   +-----------+---+
        |1µs|<-- 3 µs ->|

Reset Pulse (>= 10.0 µs LOW):
    +---+                               +---+
    |   |                               |   |
----+   +-------------------------------+   +---
        |<---------- >= 10 µs --------->|
```

- **Bit '0':** Line pulled LOW for ~3.0 µs, released HIGH for ~1.0 µs.
- **Bit '1':** Line pulled LOW for ~1.0 µs, released HIGH for ~3.0 µs.
- **Reset Pulse:** Line pulled LOW for $\ge 10.0$ µs. Resets the GBA Joybus state machine.
- **Stop Bit:** Line pulled LOW for 1.0 µs, followed by line floating HIGH.
- **Cycle Latency:** At the GBA ARM7TDMI clock frequency of 16.777216 MHz, each serial bit occupies **~78.85 CPU cycles** (631 cycles for 8 bits, 1,892 cycles for 24 bits, 2,523 cycles for 32 bits).

---

## 3. Joybus Protocol Command Set

The GameCube master initiates all transfers by pulling the SI line low with a command opcode, followed by optional payload bytes. The GBA peripheral responds on the same wire:

| Opcode | Name | Master Payload | GBA Response | Description & Purpose |
| --- | --- | --- | --- | --- |
| `0x00` | `RESET_ID` | 1 byte (`0x00`) | 3 bytes: `0x0004` (Device ID) + `JOYSTAT` | Interrogates connected device. `0x0004` identifies a Game Boy Advance in Joybus mode. |
| `0x14` | `READ_STATUS` | 1 byte (`0x14`) | 4 bytes: `KEYINPUT` (16-bit) + Status (16-bit) | Reads button states (`0x03FF` unpressed), controller mode, and subscreen status. |
| `0x15` | `MULTIBOOT_BOOTSTRAP` | 5 bytes: `0x15` + Target Address (`0x02000000`) | 1 byte: `JOYSTAT` (`0x08`) | Initiates MultiBoot executable program load into GBA EWRAM (`0x02000000`). |
| `0x16` | `SEND_EWRAM_BLOCK` | 37 bytes: `0x16` + Addr (4B) + Data (32B) + Checksum (1B) | 1 byte: `JOYSTAT` (`0x08` ACK) | Streams 32-byte chunk into EWRAM. Validated by 8-bit additive wrapping checksum. |
| `0x17` | `RECV_EWRAM_BLOCK` | 1 byte (`0x17`) | 4 bytes: Sync Counter (32-bit BE) | GBA telemetry readback, frame counter synchronization, and trade room status. |
| `0xFF` | `SOFTWARE_RESET` | 1 byte (`0xFF`) | 3 bytes: `0x0004` + `JOYSTAT` | Resets the Joybus internal FIFO buffers and clears transmission error flags. |

### 8-Bit Additive Checksum Algorithm

For Command `0x16` (`SEND_EWRAM_BLOCK`), every 32-byte chunk is protected by an 8-bit additive checksum:

$$\text{Checksum} = \left( \sum_{i=0}^{31} \text{Byte}[i] \right) \bmod 256$$

The GBA Joybus hardware verifies that the received checksum matches the computed sum before copying the payload into physical EWRAM.

---

## 4. MultiBoot over Joybus (Download Play from GameCube)

GameCube games can boot a GBA without a cartridge inserted using Joybus MultiBoot:
1. GBA powers on with DOL-011 connected, holding no cartridge in BIOS listening mode.
2. GameCube sends Reset pulse ($\ge 10$ µs), interrogates GBA via Command `0x00` (receives `0x0004`).
3. GameCube initiates MultiBoot load via Command `0x15` targeting EWRAM base address `0x02000000`.
4. GameCube streams executable chunks (192-byte header + binary payload) in 32-byte blocks via Command `0x16` with 8-bit checksums.
5. GameCube issues execution handoff, and the GBA BIOS jumps to EWRAM entrypoint `0x020000C0` to execute the game purely in RAM!

---

## 5. Dual-System Handshake Protocols & Sequence Diagrams

### 1. Metroid Prime ↔ Metroid Fusion Suit Unlock (`AMFE`)

In *Metroid Prime*, connecting *Metroid Fusion* unlocks the Fusion Suit for Samus Aran and unlocks the emulated NES *Metroid* game:

```mermaid
sequenceDiagram
    autonumber
    participant GCN as Metroid Prime (GameCube)
    participant GBA as Metroid Fusion (GBA AMFE)

    Note over GCN,GBA: Phase 1: Boot & Physical Link Sensing
    GCN->>GCN: Scan Controller Port 2
    GBA->>GBA: RCNT = 0xC000 (Joybus SIO Mode)

    Note over GCN,GBA: Phase 2: Joybus Handshake & Device Probe
    GCN->>GBA: Command 0x00 (RESET_ID Probe)
    GBA-->>GCN: Response: 0x0004 (GBA ID) + JOYSTAT (0x02)
    GCN->>GBA: Command 0x14 (READ_STATUS)
    GBA-->>GCN: Response: KEYINPUT (0x03FF) + Status (0x0002)

    Note over GCN,GBA: Phase 3: MultiBoot EWRAM Payload Transfer
    GCN->>GBA: Command 0x15 (MULTIBOOT_BOOTSTRAP @ 0x02000000)
    GBA-->>GCN: ACK: JOYSTAT (0x08 RECV_COMPLETE)
    GCN->>GBA: Command 0x16 (SEND_EWRAM_BLOCK 1: 32B + Checksum 0xF0)
    GBA-->>GCN: ACK: JOYSTAT (0x08)
    GCN->>GBA: Command 0x16 (SEND_EWRAM_BLOCK 2: 32B + Checksum 0xF0)
    GBA-->>GCN: ACK: JOYSTAT (0x08)

    Note over GCN,GBA: Phase 4: Synchronized Session & Fusion Suit Unlock
    GCN->>GBA: Command 0x14 (Poll Buttons / Fusion Complete Flag)
    GBA-->>GCN: Response: Save Data Clear Flag Authenticated
    GCN->>GBA: Command 0x17 (RECV_EWRAM_BLOCK Telemetry)
    GBA-->>GCN: Response: Sync Counter (0x00000001)
    GCN->>GCN: Fusion Suit Unlocked in Metroid Prime!
```

### 2. The Legend of Zelda: Four Swords Adventures (`AZLE`) / Tingle Tuner

*The Legend of Zelda: Four Swords Adventures* uses the GBA as both an interactive controller and second-screen display for indoor areas, subscreen menus, and Tingle Tuner radar:

```mermaid
sequenceDiagram
    autonumber
    participant GCN as Zelda FSA (GameCube)
    participant GBA as GBA Controller (AZLE)

    GCN->>GBA: Command 0x00 (RESET_ID Probe)
    GBA-->>GCN: Response: 0x0004 (GBA Device ID)
    GCN->>GBA: Command 0x15 (Bootstrap Tingle Tuner / Subscreen Engine)
    GBA-->>GCN: ACK: 0x08 (RECV_COMPLETE)
    GCN->>GBA: Command 0x16 (Stream Map & Inventory VRAM: 32B Chunks)
    GBA-->>GCN: ACK: Checksum Validated
    loop Real-Time Interactive Game Loop (60 Hz)
        GCN->>GBA: Command 0x14 (Read D-Pad, A, B, L, R, Start)
        GBA-->>GCN: Key Input State (KEYINPUT)
        GCN->>GBA: Command 0x17 (Update Radar / Subscreen Telemetry)
        GBA-->>GCN: Subscreen Frame Counter Sync
    end
```

### 3. Pokemon Colosseum ↔ Pokemon Ruby/Sapphire (`AXVE` / `AXPE`)

In *Pokemon Colosseum*, trainers connect their GBA *Ruby* or *Sapphire* cartridge in Phenac City to enter the 3D Trade Room and trade party Pokemon:

```mermaid
sequenceDiagram
    autonumber
    participant GCN as Pokemon Colosseum (GameCube)
    participant GBA as Pokemon Ruby (AXVE)

    GCN->>GBA: Command 0x00 (Probe GBA on Port 2)
    GBA-->>GCN: Response: 0x0004 (GBA Joybus Peripheral)
    GCN->>GBA: Command 0x14 (Poll Cable Club Trade Room Readiness)
    GBA-->>GCN: Response: Trade Room Ready (KEYINPUT 0x03FF)
    GCN->>GBA: Command 0x15 (MultiBoot Trade Handshake @ 0x02000000)
    GBA-->>GCN: ACK: 0x08
    GCN->>GBA: Command 0x16 (Send Colosseum Party Data: 32-byte chunks)
    GBA-->>GCN: ACK: 8-bit Checksum Verified
    GCN->>GBA: Command 0x17 (Trade Handshake Telemetry & Sync Counter)
    GBA-->>GCN: Response: GBA Party Telemetry (Species, Level, OT ID)
    Note over GCN,GBA: Trade Room 3D Arena Synchronized
```

---

## 6. CLI Protocol Dissector Guide (`gbakit link dissect --joybus`)

The `gbakit` CLI provides full hardware cycle-accurate dissection of Joybus captures and verification ledgers.

### Command Usage

```bash
# Dissect a recorded Joybus capture session (human-readable table)
gbakit link dissect data/joybus-verification.json --joybus

# Export comprehensive dissection report in machine-readable JSON format
gbakit link dissect data/joybus-verification.json --json
```

### Sample Dissection Output

```text
================================================================================
 GBA JOYBUS SERIAL PROTOCOL (DOL-011) DISSECTOR — PROTOCOL ANALYSIS
================================================================================
 Target Game:     Metroid Fusion (AMFE)
 Protocol:        GameCube Joybus Serial Protocol (DOL-011)
 SIO Mode:        gamecube_joybus (SI / SIO Pin 1 Serial Protocol, 2 Mbps)
 Transport:       socketpair
 Baud Rate:       2000000 bps (Latency: 553.26 µs / 2523 cycles)
 Connected Nodes: 2 (Node 0: GameCube Master, Node 1: GBA Slave Peripheral)

--------------------------------------------------------------------------------
 RECORDED JOYBUS PACKET TRANSFERS & EWRAM OPERATIONS
--------------------------------------------------------------------------------
 Step | Frame | Phase                | Cmd  | Opcode Name          | Address    | Len | Checksum | Status | Latency  | Description
------+-------+----------------------+------+----------------------+------------+-----+----------+--------+----------+-----------------------------
   1 |   120 | joybus_handshake     | 0x00 | RESET_ID             |     --     |   3 |  --      | [OK]   | 150.4 µs | GameCube interrogates GBA Joybus device ID (0x0004)
      |       |  -> Host Payload:  [0x00]
      |       |  <- GBA Response:  [0x00, 0x04, 0x02]
   2 |   150 | joybus_handshake     | 0x14 | READ_STATUS          |     --     |   4 |  --      | [OK]   | 188.0 µs | Poll GBA KEYINPUT buttons and Joybus status flags
      |       |  -> Host Payload:  [0x14]
      |       |  <- GBA Response:  [0x03, 0xFF, 0x00, 0x02]
   3 |   210 | payload_transfer     | 0x15 | MULTIBOOT_BOOTSTRAP  | 0x02000000 |   4 |  --      | [OK]   | 225.6 µs | MultiBoot bootstrap handshake to EWRAM 0x02000000
      |       |  -> Host Payload:  [0x02, 0x00, 0x00, 0x00]
      |       |  <- GBA Response:  [0x08]
   4 |   240 | payload_transfer     | 0x16 | SEND_EWRAM_BLOCK     | 0x02000000 |  37 | 0xF0     | [OK]   | 1466.4 µs | Stream 32-byte EWRAM Block 1 (checksum 0xF0)
      |       |  -> Host Payload:  [0x02, 0x00, 0x00, 0x00, 0x10, 0x11, 0x12, 0x13, ... (37 bytes)]
      |       |  <- GBA Response:  [0x08]
   5 |   270 | payload_transfer     | 0x16 | SEND_EWRAM_BLOCK     | 0x02000020 |  37 | 0xF0     | [OK]   | 1466.4 µs | Stream 32-byte EWRAM Block 2 (checksum 0xF0)
      |       |  -> Host Payload:  [0x02, 0x00, 0x00, 0x20, 0x20, 0x21, 0x22, 0x23, ... (37 bytes)]
      |       |  <- GBA Response:  [0x08]
   6 |   360 | synchronized_session | 0x14 | READ_STATUS          |     --     |   4 |  --      | [OK]   | 188.0 µs | Active session: Controller D-Pad and action buttons
      |       |  -> Host Payload:  [0x14]
      |       |  <- GBA Response:  [0x03, 0xFF, 0x00, 0x02]
   7 |   390 | synchronized_session | 0x17 | RECV_EWRAM_BLOCK     |     --     |   4 |  --      | [OK]   | 188.0 µs | Receive sync telemetry counter
      |       |  -> Host Payload:  [0x17]
      |       |  <- GBA Response:  [0x00, 0x00, 0x00, 0x01]

--------------------------------------------------------------------------------
 PROTOCOL ANNOTATIONS & RECOGNITION
--------------------------------------------------------------------------------
 * Detected Nintendo GameCube Joybus (DOL-011) serial protocol bridge session.
 * GBA-GCN link operates over SI / SIO Pin 1 serial protocol clocked at 2 Mbps (~4.7 µs per bit).
 * Verified Joybus Command Set: 0x00 Reset/ID, 0x14 Read Status, 0x15 MultiBoot Bootstrap, 0x16 Send EWRAM Block, 0x17 Receive Telemetry.
 * Hardware cycle-accurate timing: 32-byte EWRAM block transfers authenticated with 8-bit checksums.

--------------------------------------------------------------------------------
 JOYBUS SERIAL LINK STATISTICS SUMMARY
--------------------------------------------------------------------------------
 Total Joybus Transfers:      7
 Master Transmitted Volume:   89 bytes
 Slave Transmitted Volume:    18 bytes
 Total Serial Bus Volume:     107 bytes
 SIO Clock Rate:              2000000 bps
 Hardware Latency per Cycle:  2523 CPU cycles (553.26 µs @ 16.78 MHz)
 Checksums Verified:          2 / 2 valid
 Joybus Integrity Status:     VERIFIED (Cycle-accurate framing, 0 checksum errors)
================================================================================
```

---

## 7. Complete Catalog of 894 Joybus Titles


| Game Code | Game Title | Release Key | Maker | Multiplayer Capabilities |
| --- | --- | --- | --- | --- |
| `BICE` | **Incredibles, The (USA, Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BICE-r0-008e1d141cb76498.html) | `BICE-r0-008e1d141cb76498` | `78` | Joybus · MultiBoot |
| `BHDJ` | **Hello! Idol Debut - Kids Idol Ikusei Game (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BHDJ-r0-00bb14cd21499c20.html) | `BHDJ-r0-00bb14cd21499c20` | `1Q` | Joybus · MultiBoot |
| `BNCE` | **Tim Burton's The Nightmare Before Christmas - The Pumpkin King (USA, Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BNCE-r0-01417b3bd73133a9.html) | `BNCE-r0-01417b3bd73133a9` | `4Q` | Joybus · MultiBoot · 4P Link |
| `BUDJ` | **Konjiki no Gashbell!! Yuujou no Zakeru - Dream Tag Tournament (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BUDJ-r0-0162c1e8ad130d2a.html) | `BUDJ-r0-0162c1e8ad130d2a` | `D9` | Joybus · MultiBoot · 4P Link |
| `A88P` | **Mario & Luigi - Superstar Saga (Europe) (En,Fr,De,Es,It) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A88P-r0-017565a819014087.html) | `A88P-r0-017565a819014087` | `01` | Joybus · MultiBoot · 4P Link |
| `BTIJ` | **Tantei Gakuen Q - Kyuukyoku Trick ni Idome! (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BTIJ-r0-020ca9ccb2afa93b.html) | `BTIJ-r0-020ca9ccb2afa93b` | `A4` | Joybus · MultiBoot · 4P Link |
| `BZ3P` | **Megaman Zero 3 (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZ3P-r0-021160becd368be6.html) | `BZ3P-r0-021160becd368be6` | `08` | Joybus · MultiBoot · 4P Link |
| `BCAD` | **Cars (Germany)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BCAD-r0-0230c63b4ac8a8cf.html) | `BCAD-r0-0230c63b4ac8a8cf` | `78` | Joybus · MultiBoot |
| `A5CE` | [SimCity 2000 (USA)](SimCity-2000) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A5CE-r0-02a951f2918e1305.html) | `A5CE-r0-02a951f2918e1305` | `20` | Joybus · MultiBoot |
| `BKZS` | **Banjo-Kazooie - La Venganza de Grunty (Spain)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BKZS-r0-02aadb93a905b61b.html) | `BKZS-r0-02aadb93a905b61b` | `78` | Joybus · MultiBoot |
| `AXPE` | [Pokemon - Sapphire Version (USA, Europe) (Rev 2)](Pokemon-Sapphire-Version-AXPE-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXPE-r2-02ca41513580a8b7.html) | `AXPE-r2-02ca41513580a8b7` | `01` | Joybus · MultiBoot · 4P Link |
| `B2DE` | [Donkey Kong Country 2 (USA)](Donkey-Kong-Country-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B2DE-r0-02d0756f7e95308a.html) | `B2DE-r0-02d0756f7e95308a` | `01` | Joybus · MultiBoot · 4P Link |
| `AJRP` | **Jet Set Radio (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AJRP-r0-037874d3d86e4c5d.html) | `AJRP-r0-037874d3d86e4c5d` | `8P` | Joybus · MultiBoot |
| `AZ2E` | [Zoids - Legacy (USA)](Zoids-Legacy) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AZ2E-r0-0379d0e57d77783e.html) | `AZ2E-r0-0379d0e57d77783e` | `70` | Joybus · MultiBoot · 4P Link |
| `BGJJ` | **Genseishin Justirisers - Souchaku! Hoshi no Senshi-tachi (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BGJJ-r0-0396a184b516433a.html) | `BGJJ-r0-0396a184b516433a` | `A4` | Joybus · MultiBoot · 4P Link |
| `AMYJ` | **Bomberman Max 2 - Max Version (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AMYJ-r0-03b06c4df0aca112.html) | `AMYJ-r0-03b06c4df0aca112` | `18` | Joybus · MultiBoot · 4P Link |
| `METJ` | [Metroid Fusion (Europe) (En,Fr,De,Es,It) (Beta) (2002-09-16)](Metroid-Fusion-METJ-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/METJ-r0-0404cd42585d2e27.html) | `METJ-r0-0404cd42585d2e27` | `01` | Joybus · MultiBoot |
| `BBLE` | **Teen Titans (USA) (En,Fr)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BBLE-r0-04241087037a1117.html) | `BBLE-r0-04241087037a1117` | `5G` | Joybus · MultiBoot · 4P Link |
| `B2TE` | **Tony Hawk's Underground 2 (USA, Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B2TE-r0-04742b4beb1b7774.html) | `B2TE-r0-04742b4beb1b7774` | `52` | Joybus · MultiBoot |
| `BM7P` | **Madagascar - Operation Penguin (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BM7P-r0-04c51b3c15e54126.html) | `BM7P-r0-04c51b3c15e54126` | `52` | Joybus · MultiBoot |
| `AA9J` | **Duel Masters (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AA9J-r0-04cf1536570d5f20.html) | `AA9J-r0-04cf1536570d5f20` | `A7` | Joybus · MultiBoot |
| `B8KJ` | **Hoshi no Kirby - Kagami no Daimeikyuu (Japan) (Rev 1) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B8KJ-r1-04d081f3a97a1bfc.html) | `B8KJ-r1-04d081f3a97a1bfc` | `01` | Joybus · MultiBoot · 4P Link |
| `BRRD` | **Bratz - Rock Angelz (Germany)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BRRD-r0-0507dfd829152355.html) | `BRRD-r0-0507dfd829152355` | `78` | Joybus · MultiBoot · 4P Link |
| `A3BE` | [Sabrina the Teenage Witch - Potion Commotion (USA) (En,Fr,Es)](Sabrina-the-Teenage-Witch-Potion-Commotion) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A3BE-r0-0522cf52b51982ed.html) | `A3BE-r0-0522cf52b51982ed` | `41` | Joybus · MultiBoot |
| `A2QE` | [Monster Rancher Advance 2 (USA)](Monster-Rancher-Advance-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A2QE-r0-05778f76f57b6ab8.html) | `A2QE-r0-05778f76f57b6ab8` | `9B` | Joybus · MultiBoot · 4P Link |
| `AGFJ` | **Ougon no Taiyou - Ushinawareshi Toki (Japan) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AGFJ-r0-05f3dcbb46447458.html) | `AGFJ-r0-05f3dcbb46447458` | `01` | Joybus · MultiBoot · 4P Link |
| `BZ3E` | [Megaman Zero 3 (USA)](Megaman-Zero-3-BZ3E) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZ3E-r0-067f420fbd4aabc1.html) | `BZ3E-r0-067f420fbd4aabc1` | `08` | Joybus · MultiBoot · 4P Link |
| `AA7E` | **All-Star Baseball 2004 Featuring Derek Jeter (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AA7E-r0-06c9b7dd1dc90920.html) | `AA7E-r0-06c9b7dd1dc90920` | `51` | Joybus · MultiBoot · 4P Link |
| `A2LE` | [Legends of Wrestling II (USA, Europe)](Legends-of-Wrestling-II) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A2LE-r0-07ebf45c939725cb.html) | `A2LE-r0-07ebf45c939725cb` | `51` | Joybus · MultiBoot |
| `AGSJ` | **Ougon no Taiyou - Hirakareshi Fuuin (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AGSJ-r0-088bedae4bad8b67.html) | `AGSJ-r0-088bedae4bad8b67` | `01` | Joybus · MultiBoot · 4P Link |
| `BQTF` | **Lea - Passion Veterinaire (France) (En,Fr)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BQTF-r0-08ca2939c052a50b.html) | `BQTF-r0-08ca2939c052a50b` | `41` | Joybus · MultiBoot |
| `BSUE` | **Shark Tale (USA, Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BSUE-r0-08e371f442d7ca15.html) | `BSUE-r0-08e371f442d7ca15` | `52` | Joybus · MultiBoot |
| `BRRE` | [Bratz - Rock Angelz (USA, Europe)](Bratz-Rock-Angelz) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BRRE-r0-08f5dc54324dd7e9.html) | `BRRE-r0-08f5dc54324dd7e9` | `78` | Joybus · MultiBoot · 4P Link |
| `BL4E` | **Disney's Game + TV Episode - Lizzie McGuire 2 - Lizzie Diaries (USA) (En,Fr)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BL4E-r0-09734de4cc247631.html) | `BL4E-r0-09734de4cc247631` | `4Q` | Joybus · MultiBoot · 4P Link |
| `BH7E` | **Over the Hedge - Hammy Goes Nuts! (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BH7E-r0-097774a246b85fde.html) | `BH7E-r0-097774a246b85fde` | `52` | Joybus |
| `BJYF` | **Jimmy Neutron un Garcon Genial - L'Attaque des Twonkies (France)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BJYF-r0-09fe9d36e894d92d.html) | `BJYF-r0-09fe9d36e894d92d` | `78` | Joybus · MultiBoot |
| `BSQE` | **SpongeBob SquarePants - Battle for Bikini Bottom (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BSQE-r0-0a6f08f0725a2c34.html) | `BSQE-r0-0a6f08f0725a2c34` | `78` | Joybus · MultiBoot |
| `BSTP` | **Spyro Fusion (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BSTP-r0-0ac8a659449934e2.html) | `BSTP-r0-0ac8a659449934e2` | `7D` | Joybus · MultiBoot · 4P Link |
| `U33J` | [Shin Bokura no Taiyou - Gyakushuu no Sabata (Japan)](Shin-Bokura-no-Taiyou-Gyakushuu-no-Sabata) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/U33J-r0-0b170fc99def2ca5.html) | `U33J-r0-0b170fc99def2ca5` | `A4` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `AD7P` | **Droopy's Tennis Open (Europe) (En,Fr,De,Es,It,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AD7P-r0-0b7a8f7091827ae4.html) | `AD7P-r0-0b7a8f7091827ae4` | `6Y` | Joybus · MultiBoot · 4P Link |
| `BJ2E` | **High School Musical - Livin' the Dream (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BJ2E-r0-0bb1918259edb2c3.html) | `BJ2E-r0-0bb1918259edb2c3` | `4Q` | Joybus · MultiBoot |
| `A2AP` | **Disney Sports - Basketball (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A2AP-r0-0c07eb509ca5d5b6.html) | `A2AP-r0-0c07eb509ca5d5b6` | `A4` | Joybus · MultiBoot · 4P Link |
| `ALPE` | [Lord of the Rings, The - The Two Towers (USA, Europe) (En,Fr,De,Es,It,Nl)](Lord-of-the-Rings-The-The-Two-Towers) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ALPE-r0-0c74d49252fce1e7.html) | `ALPE-r0-0c74d49252fce1e7` | `69` | Joybus · MultiBoot · 4P Link |
| `BMXP` | [Metroid - Zero Mission (Europe) (En,Fr,De,Es,It)](Metroid-Zero-Mission-BMXP-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMXP-r0-0d061ff36c62ebbf.html) | `BMXP-r0-0d061ff36c62ebbf` | `01` | Joybus · MultiBoot · 4P Link |
| `AKRP` | **Kurukuru Kururin (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AKRP-r0-0d06ca78f8fd9830.html) | `AKRP-r0-0d06ca78f8fd9830` | `01` | Joybus · MultiBoot · 4P Link |
| `BX3E` | **2 in 1 Game Pack - Spider-Man + Spider-Man 2 (USA) (En,Fr,De+En,Fr,De,Es)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BX3E-r0-0d7c7f4b20d5def1.html) | `BX3E-r0-0d7c7f4b20d5def1` | `52` | Joybus · MultiBoot |
| `AXVE` | [Pokemon - Ruby Version (USA, Europe) (Rev 1)](Pokemon-Ruby-Version-AXVE-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXVE-r1-0d80909998a901c7.html) | `AXVE-r1-0d80909998a901c7` | `01` | Joybus · MultiBoot · 4P Link |
| `AXVS` | [Pokemon - Edicion Rubi (Spain) (Rev 1)](Pokemon-Edicion-Rubi-AXVS) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXVS-r1-0db39958c19abced.html) | `AXVS-r1-0db39958c19abced` | `01` | Joybus · MultiBoot · 4P Link |
| `AE7E` | [Fire Emblem (USA) (Virtual Console)](Fire-Emblem) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AE7E-r0-0dd1ebbe907e6683.html) | `AE7E-r0-0dd1ebbe907e6683` | `01` | Joybus · MultiBoot · 4P Link |
| `BUTJ` | **Ultra Keibitai - Monster Attack (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BUTJ-r0-0e291011ac3b60d2.html) | `BUTJ-r0-0e291011ac3b60d2` | `2N` | Joybus · MultiBoot · 4P Link |
| `AORJ` | **Oriental Blue - Ao no Tengai (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AORJ-r0-0e9997636409c477.html) | `AORJ-r0-0e9997636409c477` | `01` | Joybus · MultiBoot · 4P Link |
| `BSPX` | **Spider-Man 2 (Europe) (En,Fr,De,Es)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BSPX-r0-0f194e208ba0d027.html) | `BSPX-r0-0f194e208ba0d027` | `52` | Joybus · MultiBoot |
| `BWZP` | **Winnie the Pooh's Rumbly Tumbly Adventure & Rayman 3 (Europe) (En,Fr,De,Es,It,Nl+En,Fr,De,Es,It,Nl,Sv,No,Da,Fi)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BWZP-r0-0f35fb6ef6fcffaa.html) | `BWZP-r0-0f35fb6ef6fcffaa` | `41` | Joybus · MultiBoot · 4P Link |
| `B8KE` | [Kirby & The Amazing Mirror (USA) (Virtual Console)](Kirby-and-The-Amazing-Mirror-B8KE) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B8KE-r0-0f3603575e7dec26.html) | `B8KE-r0-0f3603575e7dec26` | `01` | Joybus · MultiBoot · 4P Link |
| `B24P` | **Pokemon Mystery Dungeon - Red Rescue Team (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B24P-r0-0f9d125d513d9cba.html) | `B24P-r0-0f9d125d513d9cba` | `01` | Joybus · MultiBoot |
| `AXVE` | [Pokemon - Ruby Version (USA, Europe) (Rev 2)](Pokemon-Ruby-Version-AXVE-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXVE-r2-0fdd36e92b75bed6.html) | `AXVE-r2-0fdd36e92b75bed6` | `01` | Joybus · MultiBoot · 4P Link |
| `A7KP` | **Kirby - Nightmare in Dream Land (Europe) (En,Fr,De,Es,It) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A7KP-r0-1038802e5d156687.html) | `A7KP-r0-1038802e5d156687` | `01` | Joybus · MultiBoot · 4P Link |
| `AY5E` | **Yu-Gi-Oh! - The Eternal Duelist Soul (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AY5E-r0-1085ec7471106d15.html) | `AY5E-r0-1085ec7471106d15` | `A4` | Joybus · MultiBoot · 4P Link |
| `AB8J` | **Bakuten Shoot Beyblade 2002 - Ikuze! Bakutou! Chou Jiryoku Battle!! (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AB8J-r0-10c8a203b6d3fe7c.html) | `AB8J-r0-10c8a203b6d3fe7c` | `18` | Joybus · MultiBoot · 4P Link |
| `B4WJ` | **Rockman EXE 4 - Tournament Red Sun (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B4WJ-r0-10f8f233f2748c4e.html) | `B4WJ-r0-10f8f233f2748c4e` | `08` | Joybus · MultiBoot · 4P Link |
| `BNGJ` | **Mahou Sensei Negima! - Private Lesson - Damedesuu Toshokan-jima (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BNGJ-r0-1105324f36da41c8.html) | `BNGJ-r0-1105324f36da41c8` | `99` | Joybus · MultiBoot · 4P Link |
| `A7HE` | [Harry Potter and the Chamber of Secrets (USA, Europe) (En,Fr,De,Es,It,Nl,Pt,Sv,No,Da)](Harry-Potter-and-the-Chamber-of-Secrets) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A7HE-r0-1167fc07fdeb746a.html) | `A7HE-r0-1167fc07fdeb746a` | `69` | Joybus · MultiBoot |
| `AMTJ` | **Metroid Fusion (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AMTJ-r0-11c3ed10fa89d264.html) | `AMTJ-r0-11c3ed10fa89d264` | `01` | Joybus · MultiBoot |
| `ATWJ` | **Tetris Worlds (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ATWJ-r0-1205d6d87d70662b.html) | `ATWJ-r0-1205d6d87d70662b` | `8N` | Joybus · MultiBoot · 4P Link |
| `AYZP` | **Rayman 3 (Europe) (En,Fr,De,Es,It,Nl,Sv,No,Da,Fi)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AYZP-r0-126c91bdf5b8b446.html) | `AYZP-r0-126c91bdf5b8b446` | `41` | Joybus · MultiBoot · 4P Link |
| `AMFE` | [Monster Rancher Advance (USA)](Monster-Rancher-Advance) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AMFE-r0-127e6b1c9f28eecf.html) | `AMFE-r0-127e6b1c9f28eecf` | `9B` | Joybus · MultiBoot · 4P Link |
| `TCHK` | [AGS Aging Cartridge (World) (Rev 1) (v7.0) (Test Program)](AGB-Aging-Cartridge) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/TCHK-r16-12953a9b75d70b85.html) | `TCHK-r16-12953a9b75d70b85` | `01` | Joybus · 4P Link |
| `B52P` | **Crash & Spyro Super Pack Volume 2 (Europe) (En,Fr,De,Es,It,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B52P-r0-12a513e4098c816a.html) | `B52P-r0-12a513e4098c816a` | `7D` | Joybus · MultiBoot · 4P Link |
| `BLYX` | [Lemony Snicket's A Series of Unfortunate Events (Europe) (Fr,Es)](Lemony-Snickets-A-Series-of-Unfortunate-Events) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BLYX-r0-135e13f36b883066.html) | `BLYX-r0-135e13f36b883066` | `52` | Joybus · MultiBoot · 4P Link |
| `ABSJ` | **Bomberman Story (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ABSJ-r0-138df33ff85dbfdc.html) | `ABSJ-r0-138df33ff85dbfdc` | `18` | Joybus · MultiBoot · 4P Link |
| `BDMJ` | **Super Real Mahjong Dousoukai (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BDMJ-r0-1402fab850ff3cc0.html) | `BDMJ-r0-1402fab850ff3cc0` | `2N` | Joybus · MultiBoot · 4P Link |
| `BGDE` | **Baldur's Gate - Dark Alliance (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BGDE-r0-14269f56d73aba7c.html) | `BGDE-r0-14269f56d73aba7c` | `20` | Joybus · MultiBoot |
| `BM7S` | **Madagascar - Operacion Pinguino (Spain)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BM7S-r0-1429f7d9993761e7.html) | `BM7S-r0-1429f7d9993761e7` | `52` | Joybus · MultiBoot |
| `RZWJ` | [Mawaru - Made in Wario (Japan)](Mawaru-Made-in-Wario) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/RZWJ-r0-1470eb997cb6db23.html) | `RZWJ-r0-1470eb997cb6db23` | `01` | Joybus · MultiBoot |
| `BJNE` | **Adventures of Jimmy Neutron Boy Genius, The - Jet Fusion (USA, Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BJNE-r0-14dc2ea41af8e0bb.html) | `BJNE-r0-14dc2ea41af8e0bb` | `78` | Joybus · MultiBoot |
| `BI3D` | **Spider-Man 3 (Germany)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BI3D-r0-15c290823584d434.html) | `BI3D-r0-15c290823584d434` | `52` | Joybus · MultiBoot |
| `BL2E` | **Lizzie McGuire 2 - Lizzie Diaries (USA) (En,Fr)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BL2E-r0-15d02967a647e3a0.html) | `BL2E-r0-15d02967a647e3a0` | `4Q` | Joybus · MultiBoot · 4P Link |
| `BLWE` | [LEGO Star Wars - The Video Game (USA, Europe) (En,Fr,De,Es,It,Nl,Da)](LEGO-Star-Wars-The-Video-Game) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BLWE-r0-15f383f118a142fa.html) | `BLWE-r0-15f383f118a142fa` | `4F` | Joybus · MultiBoot |
| `AXVF` | [Pokemon - Version Rubis (France)](Pokemon-Version-Rubis-AXVF) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXVF-r0-160185eb928c649b.html) | `AXVF-r0-160185eb928c649b` | `01` | Joybus · MultiBoot · 4P Link |
| `AKVJ` | **K-1 Pocket Grand Prix (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AKVJ-r0-1669c4a2e3b48e35.html) | `AKVJ-r0-1669c4a2e3b48e35` | `A4` | Joybus · MultiBoot · 4P Link |
| `BZMJ` | **Zelda no Densetsu - Fushigi no Boushi (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZMJ-r0-16ac2572ba17e9cb.html) | `BZMJ-r0-16ac2572ba17e9cb` | `01` | Joybus · MultiBoot · 4P Link |
| `BPTP` | **Peter Pan - The Motion Picture Event (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPTP-r0-16ed888ab2c3d2d3.html) | `BPTP-r0-16ed888ab2c3d2d3` | `70` | Joybus · MultiBoot |
| `BWBD` | **2 Games in 1 - Disneys Prinzessinnen + Baerenbrueder (Germany) (De+En,Fr,De,Es,It,Nl,Sv,Da)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BWBD-r0-17220d41a1e5cdd9.html) | `BWBD-r0-17220d41a1e5cdd9` | `78` | Joybus · MultiBoot |
| `ATXP` | [Next Generation Tennis (Europe) (En,Fr,De,Es,It,Pt)](Next-Generation-Tennis) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ATXP-r0-1780c4b6b73ce6e8.html) | `ATXP-r0-1780c4b6b73ce6e8` | `6X` | Joybus · MultiBoot · 4P Link |
| `A9GE` | **Stadium Games (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A9GE-r0-17925836fe7360d4.html) | `A9GE-r0-17925836fe7360d4` | `7M` | Joybus · MultiBoot |
| `AAWJ` | **Contra Hard Spirits (Japan) (En)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AAWJ-r0-17d40819bcc3ee4a.html) | `AAWJ-r0-17d40819bcc3ee4a` | `EM` | Joybus · MultiBoot · 4P Link |
| `B3HE` | **Shrek the Third (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B3HE-r0-17dc573681ca526e.html) | `B3HE-r0-17dc573681ca526e` | `52` | Joybus · MultiBoot |
| `BRRF` | **Bratz - Rock Angelz (France)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BRRF-r0-17fc5634a33ad5bf.html) | `BRRF-r0-17fc5634a33ad5bf` | `78` | Joybus · MultiBoot · 4P Link |
| `BH5S` | **Vecinos Invasores (Spain)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BH5S-r0-1829d8996944908d.html) | `BH5S-r0-1829d8996944908d` | `52` | Joybus · MultiBoot |
| `BANE` | **Van Helsing (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BANE-r0-183bcd7ba276d457.html) | `BANE-r0-183bcd7ba276d457` | `7D` | Joybus · MultiBoot |
| `BJYE` | [Adventures of Jimmy Neutron Boy Genius, The - Attack of the Twonkies (USA, Europe)](Adventures-of-Jimmy-Neutron-Boy-Genius-The-Attack-of-the-Twonkies) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BJYE-r0-18d516cf91a90d18.html) | `BJYE-r0-18d516cf91a90d18` | `78` | Joybus · MultiBoot |
| `B4PJ` | **Sims, The (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B4PJ-r0-1902a03ba93d5e1f.html) | `B4PJ-r0-1902a03ba93d5e1f` | `13` | Joybus · MultiBoot · 4P Link |
| `B4WJ` | **Rockman EXE 4 - Tournament Red Sun (Japan) (Rev 1)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B4WJ-r1-1904692bc383fc2c.html) | `B4WJ-r1-1904692bc383fc2c` | `08` | Joybus · MultiBoot · 4P Link |
| `BESE` | **Extreme Skate Adventure (USA, Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BESE-r0-192c2f02312e4371.html) | `BESE-r0-192c2f02312e4371` | `52` | Joybus · MultiBoot |
| `AE7J` | **Fire Emblem - Seima no Kouseki (Japan) (Beta)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AE7J-r0-193602a881d004d6.html) | `AE7J-r0-193602a881d004d6` | `01` | Joybus · MultiBoot · 4P Link |
| `A5DP` | **Disney Sports - Snowboarding (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A5DP-r0-196c814e27fd746a.html) | `A5DP-r0-196c814e27fd746a` | `A4` | Joybus · MultiBoot · 4P Link |
| `AGFJ` | **Ougon no Taiyou - Ushinawareshi Toki (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AGFJ-r0-19dd48b74726f323.html) | `AGFJ-r0-19dd48b74726f323` | `01` | Joybus · MultiBoot · 4P Link |
| `B9JE` | **Pokemon Mystery Dungeon - Red Rescue Team (USA) (Demo) (Kiosk)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B9JE-r0-1ae520cfcf8e64e1.html) | `B9JE-r0-1ae520cfcf8e64e1` | `01` | Joybus · MultiBoot |
| `BZHE` | **Legend of Zelda, The - The Minish Cap (USA) (Demo) (Kiosk)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZHE-r0-1babc4d5754cc03d.html) | `BZHE-r0-1babc4d5754cc03d` | `01` | Joybus · MultiBoot · 4P Link |
| `AJRE` | **Jet Grind Radio (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AJRE-r0-1bbcfdbf0cb23744.html) | `AJRE-r0-1bbcfdbf0cb23744` | `78` | Joybus · MultiBoot |
| `AUSJ` | **From TV Animation One Piece - Mezase! King of Berry (Japan) (Beta)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AUSJ-r0-1c1ae516fe191107.html) | `AUSJ-r0-1c1ae516fe191107` | `D9` | Joybus · MultiBoot · 4P Link |
| `BCHE` | [Chicken Little (USA, Europe) (En,Fr,De,Es,It,Nl)](Castlevania-Harmony-of-Dissonance) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BCHE-r0-1c38dba4b01694b4.html) | `BCHE-r0-1c38dba4b01694b4` | `4Q` | Joybus · MultiBoot · 4P Link |
| `BJBJ` | **007 - Everything or Nothing (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BJBJ-r0-1c3ee2537a19fc88.html) | `BJBJ-r0-1c3ee2537a19fc88` | `13` | Joybus · MultiBoot · 4P Link |
| `BDZS` | **2 Games in 1 - Monstruos, S.A. + Buscando a Nemo (Spain) (En,Es,Nl+Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BDZS-r0-1c70a64102b28ca0.html) | `BDZS-r0-1c70a64102b28ca0` | `78` | Joybus · MultiBoot |
| `AN8P` | **Tales of Phantasia (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AN8P-r0-1c9bfa8adacd7340.html) | `AN8P-r0-1c9bfa8adacd7340` | `01` | Joybus · MultiBoot |
| `AH9J` | **Hobbit no Bouken - Lord of the Rings - Hajimari no Monogatari (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AH9J-r0-1ca66d2f406212e5.html) | `AH9J-r0-1ca66d2f406212e5` | `A4` | Joybus · MultiBoot · 4P Link |
| `BMGJ` | [Mario Golf - GBA Tour (Japan) (Virtual Console)](Mario-Golf-GBA-Tour-BMGJ) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMGJ-r0-1cb988a7490c433a.html) | `BMGJ-r0-1cb988a7490c433a` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `ABTE` | **Quake (USA) (Proto)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ABTE-r0-1cc084d228983744.html) | `ABTE-r0-1cc084d228983744` | `01` | Joybus · MultiBoot · 4P Link |
| `BBGE` | **Batman Begins (USA, Europe) (En,Fr,De,Es,It,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BBGE-r0-1cf4376fb235252b.html) | `BBGE-r0-1cf4376fb235252b` | `69` | Joybus · MultiBoot |
| `AXPJ` | [Pocket Monsters - Sapphire (Japan) (Rev 1)](Pocket-Monsters-Sapphire-AXPJ-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXPJ-r1-1d0d335740875c52.html) | `AXPJ-r1-1d0d335740875c52` | `01` | Joybus · MultiBoot · 4P Link |
| `BDGP` | [Digimon Racing (Europe) (En,Fr,De,Es,It)](Digimon-Racing-BDGP) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BDGP-r0-1db82fb277eec515.html) | `BDGP-r0-1db82fb277eec515` | `B2` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `BY6P` | **Yu-Gi-Oh! - Ultimate Masters Edition - World Championship Tournament 2006 (Europe) (En,Ja,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BY6P-r0-1dd8af1aad3e6ce7.html) | `BY6P-r0-1dd8af1aad3e6ce7` | `A4` | Joybus · MultiBoot · 4P Link |
| `BINY` | **2 Games in 1 - Alla Ricerca di Nemo + Gli Incredibili - Una 'Normale' Famiglia di Supereroi (Italy) (Es,It+It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BINY-r0-1e3048f8631a0c46.html) | `BINY-r0-1e3048f8631a0c46` | `78` | Joybus · MultiBoot |
| `BPRJ` | [Pocket Monsters - FireRed (Japan)](Pocket-Monsters-FireRed-BPRJ) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPRJ-r0-1e4af44b0c75cc86.html) | `BPRJ-r0-1e4af44b0c75cc86` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `BMGS` | [Mario Golf - Advance Tour (Spain)](Mario-Golf-Advance-Tour-BMGS) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMGS-r0-1e681d97301e790a.html) | `BMGS-r0-1e681d97301e790a` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `B8DP` | **Around the World in 80 Days (Europe) (En,Fr,De,Es,It,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B8DP-r0-1f0786e3a323ef14.html) | `B8DP-r0-1f0786e3a323ef14` | `FL` | Joybus · MultiBoot |
| `AKRJ` | **Kurukuru Kururin (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AKRJ-r0-1f71d26876aab766.html) | `AKRJ-r0-1f71d26876aab766` | `01` | Joybus · MultiBoot · 4P Link |
| `BTWE` | **Tiger Woods PGA Tour 2004 (USA, Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BTWE-r0-1fd3e381d002f0c2.html) | `BTWE-r0-1fd3e381d002f0c2` | `69` | Joybus · MultiBoot · 4P Link |
| `AH8P` | **Hot Wheels - Velocity X (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AH8P-r0-201647f83b08c255.html) | `AH8P-r0-201647f83b08c255` | `78` | Joybus · MultiBoot |
| `AYDJ` | **Yu-Gi-Oh! - Dungeon Dice Monsters (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AYDJ-r0-20ca57cd48243ee5.html) | `AYDJ-r0-20ca57cd48243ee5` | `A4` | Joybus · MultiBoot · 4P Link |
| `AFEJ` | [Fire Emblem - Fuuin no Tsurugi (Japan) (Virtual Console)](Fire-Emblem-Rekka-no-Ken) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AFEJ-r0-20cece9e5656e607.html) | `AFEJ-r0-20cece9e5656e607` | `01` | Joybus · MultiBoot · 4P Link |
| `BDFE` | **2 Games in 1 - SpongeBob SquarePants - Revenge of the Flying Dutchman + SpongeBob SquarePants - SuperSponge (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BDFE-r0-21282fb783d2e0bb.html) | `BDFE-r0-21282fb783d2e0bb` | `78` | Joybus · MultiBoot |
| `BSUI` | **Shark Tale (Italy)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BSUI-r0-212d29ca489489f0.html) | `BSUI-r0-212d29ca489489f0` | `52` | Joybus · MultiBoot |
| `U3IP` | [Boktai - The Sun Is in Your Hand (Europe) (En,Fr,De,Es,It)](Boktai-The-Sun-Is-in-Your-Hand-U3IP) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/U3IP-r0-214285b09200848d.html) | `U3IP-r0-214285b09200848d` | `A4` | Joybus · MultiBoot · 4P Link |
| `AEAJ` | [Snap Kid's (Japan)](Snap-Kids) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AEAJ-r0-2147033af285ca33.html) | `AEAJ-r0-2147033af285ca33` | `B4` | Joybus · MultiBoot · 4P Link |
| `A2AE` | [Disney Sports - Basketball (USA)](Disney-Sports-Basketball) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A2AE-r0-2257e2afd309b29a.html) | `A2AE-r0-2257e2afd309b29a` | `A4` | Joybus · MultiBoot · 4P Link |
| `AWQP` | **Wings (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AWQP-r0-226326800295d4c5.html) | `AWQP-r0-226326800295d4c5` | `7J` | Joybus · MultiBoot · 4P Link |
| `BZSE` | **That's So Raven 2 - Supernatural Style (USA) (En,Fr)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZSE-r0-2270d7e38057d9b1.html) | `BZSE-r0-2270d7e38057d9b1` | `4Q` | Joybus · 4P Link |
| `AXVD` | [Pokemon - Rubin-Edition (Germany)](Pokemon-Rubin-Edition-AXVD-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXVD-r0-22b28a91be484178.html) | `AXVD-r0-22b28a91be484178` | `01` | Joybus · MultiBoot · 4P Link |
| `AVMJ` | **V-Master Cross (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AVMJ-r0-22b795f72e06389a.html) | `AVMJ-r0-22b795f72e06389a` | `8N` | Joybus · MultiBoot · 4P Link |
| `BWBI` | **2 Games in 1 - Disney Principesse + Koda, Fratello Orso (Italy) (It+En,Fr,De,Es,It,Nl,Sv,Da)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BWBI-r0-231b477541af62ad.html) | `BWBI-r0-231b477541af62ad` | `78` | Joybus · MultiBoot |
| `BSHJ` | **Minna no Soft Series - Shanghai (Japan) (Rev 1)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BSHJ-r1-2358f8833424a1ee.html) | `BSHJ-r1-2358f8833424a1ee` | `8N` | Joybus · MultiBoot |
| `AXPS` | [Pokemon - Edicion Zafiro (Spain)](Pokemon-Edicion-Zafiro-AXPS) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXPS-r0-23f26d9858944b86.html) | `AXPS-r0-23f26d9858944b86` | `01` | Joybus · MultiBoot · 4P Link |
| `ALNJ` | **Lunar Legend (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ALNJ-r0-24112f503b4ef033.html) | `ALNJ-r0-24112f503b4ef033` | `AG` | Joybus · MultiBoot · 4P Link |
| `BPRF` | [Pokemon - Version Rouge Feu (France)](Pokemon-Version-Rouge-Feu) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPRF-r0-245866842349cedb.html) | `BPRF-r0-245866842349cedb` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `BG4J` | **SD Gundam Force (Japan) (En)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BG4J-r0-24714ad9d7b9afaf.html) | `BG4J-r0-24714ad9d7b9afaf` | `B2` | Joybus · MultiBoot |
| `BH9X` | **Tony Hawk's American Sk8land (Europe) (Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BH9X-r0-24d9a6b2d8138751.html) | `BH9X-r0-24d9a6b2d8138751` | `52` | Joybus · MultiBoot |
| `BXHP` | **2-in-1 Fun Pack - Shrek 2 + Madagascar - Operation Penguin (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BXHP-r0-24f6c7424ad1b26a.html) | `BXHP-r0-24f6c7424ad1b26a` | `52` | Joybus · MultiBoot |
| `AYPP` | **SEGA Arcade Gallery (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AYPP-r0-25336b6cbde9b6cd.html) | `AYPP-r0-25336b6cbde9b6cd` | `8P` | Joybus · MultiBoot |
| `ABWE` | **Butt-Ugly Martians - B.K.M. Battles (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ABWE-r0-264fdc8b3f1dd677.html) | `ABWE-r0-264fdc8b3f1dd677` | `7D` | Joybus · MultiBoot |
| `BBXD` | **Bibi Blocksberg - Der Magische Hexenkreis (Germany)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BBXD-r0-266a182a9e8a387a.html) | `BBXD-r0-266a182a9e8a387a` | `7K` | Joybus · 4P Link |
| `AMYE` | **Bomberman Max 2 - Red Advance (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AMYE-r0-268eda4c9bfed2cd.html) | `AMYE-r0-268eda4c9bfed2cd` | `5G` | Joybus · MultiBoot · 4P Link |
| `AWVE` | **X2 - Wolverine's Revenge (USA, Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AWVE-r0-26eac12f29b1bec1.html) | `AWVE-r0-26eac12f29b1bec1` | `52` | Joybus · MultiBoot |
| `AYNE` | **Planet of the Apes (USA) (En,Fr,De,Es,It,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AYNE-r0-276aa09dcef2db45.html) | `AYNE-r0-276aa09dcef2db45` | `41` | Joybus · MultiBoot |
| `A55D` | [Wer Wird Millionaer (Germany)](Wer-Wird-Millionaer) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A55D-r0-27ef82982b323664.html) | `A55D-r0-27ef82982b323664` | `7J` | Joybus · MultiBoot |
| `AT7P` | **Tootuff - The Gag Machine (Europe) (En,Fr,De,Es,It) (Proto)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AT7P-r0-28249c2d1f7da4f8.html) | `AT7P-r0-28249c2d1f7da4f8` | `70` | Joybus · MultiBoot |
| `B35P` | **Strawberry Shortcake - Ice Cream Island - Riding Camp (Europe) (En,Fr,De,Es,It,Nl,Pt,Da)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B35P-r0-2838e25bb43b95f3.html) | `B35P-r0-2838e25bb43b95f3` | `FK` | Joybus · MultiBoot · 4P Link |
| `AAGJ` | **Angelique (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AAGJ-r0-2848bd6bb017d2a8.html) | `AAGJ-r0-2848bd6bb017d2a8` | `C8` | Joybus · MultiBoot |
| `A5CE` | [SimCity 2000 (USA) (Rev 1)](SimCity-2000) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A5CE-r1-28c675ee8995416f.html) | `A5CE-r1-28c675ee8995416f` | `20` | Joybus · MultiBoot |
| `BMQE` | [Magical Quest 3 Starring Mickey & Donald (USA) (En,Fr,De)](Magical-Quest-3-Starring-Mickey-and-Donald) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMQE-r0-28ce9d2e800b54c0.html) | `BMQE-r0-28ce9d2e800b54c0` | `08` | Joybus · MultiBoot · 4P Link |
| `BSIX` | **Shrek 2 - Beg for Mercy (Europe) (Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BSIX-r0-28e8ec59330ee50b.html) | `BSIX-r0-28e8ec59330ee50b` | `52` | Joybus · MultiBoot |
| `BPGJ` | [Pocket Monsters - LeafGreen (Japan)](Pocket-Monsters-LeafGreen-BPGJ) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPGJ-r0-2957b392dc09fc8d.html) | `BPGJ-r0-2957b392dc09fc8d` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `AZWJ` | **Made in Wario (Japan) (Demo) (Kiosk, GameCube)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AZWJ-r0-296ea782c610c56b.html) | `AZWJ-r0-296ea782c610c56b` | `01` | Joybus · MultiBoot |
| `AS4E` | **Shrek - Swamp Kart Speedway (USA, Europe) (En,Fr,De,Es,It,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AS4E-r0-29807b45c7faf85b.html) | `AS4E-r0-29807b45c7faf85b` | `6S` | Joybus · MultiBoot · 4P Link |
| `AYDE` | **Yu-Gi-Oh! - Dungeon Dice Monsters (USA) (En,Es)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AYDE-r0-298bb77f816272c4.html) | `AYDE-r0-298bb77f816272c4` | `A4` | Joybus · MultiBoot · 4P Link |
| `BDZH` | **2 Games in 1 - Monsters en Co. + Finding Nemo (Netherlands) (En,Es,Nl+Fr,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BDZH-r0-29ccb240c64de753.html) | `BDZH-r0-29ccb240c64de753` | `78` | Joybus · MultiBoot |
| `AT6E` | **Tony Hawk's Pro Skater 4 (USA, Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AT6E-r0-29d60b5b066d0196.html) | `AT6E-r0-29d60b5b066d0196` | `52` | Joybus · MultiBoot |
| `BHUP` | **Pferd & Pony - Mein Gestuet (Germany) (En,De)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BHUP-r0-2a3f6e11e2a69a34.html) | `BHUP-r0-2a3f6e11e2a69a34` | `FR` | Joybus |
| `AZIY` | **Finding Nemo (Europe) (Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AZIY-r0-2a7323289e2a156c.html) | `AZIY-r0-2a7323289e2a156c` | `78` | Joybus · MultiBoot |
| `BLYD` | **Lemony Snicket - Raetselhafte Ereignisse (Germany)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BLYD-r0-2a88941606fc44f9.html) | `BLYD-r0-2a88941606fc44f9` | `52` | Joybus · MultiBoot · 4P Link |
| `BMIJ` | [Wagamama Fairy Mirumo de Pon! - Dokidoki Memorial Panic (Japan)](Wagamama-Fairy-Mirumo-de-Pon-Dokidoki-Memorial-Panic) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMIJ-r0-2af73b87af007ba1.html) | `BMIJ-r0-2af73b87af007ba1` | `A4` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `B85A` | [Hamtaro - Ham-Ham Games (Japan, USA) (En,Ja)](Tottoko-Hamutarou-Hamu-Hamu-Sports) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B85A-r0-2b20acddd425242b.html) | `B85A-r0-2b20acddd425242b` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `A7KJ` | [Hoshi no Kirby - Yume no Izumi Deluxe (Japan) (Virtual Console)](Hoshi-no-Kirby-Yume-no-Izumi-Deluxe) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A7KJ-r0-2bd00e36fdd7e443.html) | `A7KJ-r0-2bd00e36fdd7e443` | `01` | Joybus · MultiBoot · 4P Link |
| `BGEE` | **SD Gundam Force (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BGEE-r0-2d4bbe9fa0b7051c.html) | `BGEE-r0-2d4bbe9fa0b7051c` | `B2` | Joybus · MultiBoot |
| `A3WJ` | **Bakuten Shoot Beyblade 2002 - Gekisen! Team Battle!! Seiryuu no Shou - Takao Hen (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A3WJ-r0-2df731e763871ed3.html) | `A3WJ-r0-2df731e763871ed3` | `18` | Joybus · MultiBoot · 4P Link |
| `ARNJ` | **Neoromance Game - Harukanaru Toki no Naka de (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ARNJ-r0-2e1893a8adbad391.html) | `ARNJ-r0-2e1893a8adbad391` | `C8` | Joybus · MultiBoot |
| `A84E` | [Hamtaro - Rainbow Rescue (USA) (Proto) (2003-07-29)](Hamtaro-Rainbow-Rescue) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A84E-r0-2e3a8e3962c9d5fb.html) | `A84E-r0-2e3a8e3962c9d5fb` | `01` | Joybus · MultiBoot |
| `BSEE` | **Shrek 2 (USA, Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BSEE-r0-2ec32cb8c69ff8bb.html) | `BSEE-r0-2ec32cb8c69ff8bb` | `52` | Joybus · MultiBoot |
| `BRAE` | **Racing Gears Advance (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BRAE-r0-2f300e80a3974937.html) | `BRAE-r0-2f300e80a3974937` | `GH` | Joybus · MultiBoot · 4P Link |
| `BLJK` | [Legendz - Buhwarhaneun Siryeonyi Seom (Korea)](Legendz-Buhwarhaneun-Siryeonyi-Seom) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BLJK-r0-2f3fa0d68c38d5a3.html) | `BLJK-r0-2f3fa0d68c38d5a3` | `B2` | Joybus · MultiBoot · 4P Link |
| `ANVJ` | [Shiren Monsters - Netsal (Japan) (Demo) (Kiosk, GameCube)](Shiren-Monsters-Netsal) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ANVJ-r0-2f4c6603f2d7f4ec.html) | `ANVJ-r0-2f4c6603f2d7f4ec` | `91` | Joybus · MultiBoot · 4P Link |
| `AXPE` | [Pokemon - Sapphire Version (USA, Europe) (Rev 1)](Pokemon-Sapphire-Version-AXPE-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXPE-r1-2f680a43e5c57aed.html) | `AXPE-r1-2f680a43e5c57aed` | `01` | Joybus · MultiBoot · 4P Link |
| `AMTJ` | **Metroid Fusion (Japan) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AMTJ-r0-2f7a42efd1ca2cf4.html) | `AMTJ-r0-2f7a42efd1ca2cf4` | `01` | Joybus · MultiBoot |
| `BRVE` | **That's So Raven (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BRVE-r0-2f8e638b8c687d72.html) | `BRVE-r0-2f8e638b8c687d72` | `4Q` | Joybus · MultiBoot |
| `BPGE` | [Pokemon - LeafGreen Version (USA, Europe) (Rev 1)](Pokemon-LeafGreen-Version-BPGE) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPGE-r1-2f978f635b9593f6.html) | `BPGE-r1-2f978f635b9593f6` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `AR9P` | **Reign of Fire (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AR9P-r0-3198d3b411bc06f4.html) | `AR9P-r0-3198d3b411bc06f4` | `6L` | Joybus · MultiBoot · 4P Link |
| `BSQP` | **SpongeBob SquarePants - Battle for Bikini Bottom (Europe) (En,Fr,De)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BSQP-r0-319c4705da1dd973.html) | `BSQP-r0-319c4705da1dd973` | `78` | Joybus · MultiBoot |
| `BCHJ` | **Chicken Little (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BCHJ-r0-31b72a259a63253e.html) | `BCHJ-r0-31b72a259a63253e` | `G9` | Joybus · MultiBoot · 4P Link |
| `ANVJ` | [Shiren Monsters - Netsal (Japan)](Shiren-Monsters-Netsal) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ANVJ-r0-31d27522804bb725.html) | `ANVJ-r0-31d27522804bb725` | `91` | Joybus · MultiBoot · 4P Link |
| `A4DP` | **Disney Sports - Skateboarding (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A4DP-r0-324529f440474f09.html) | `A4DP-r0-324529f440474f09` | `A4` | Joybus · MultiBoot · 4P Link |
| `BWBF` | **2 Games in 1 - Disney Princesse + Frere des Ours (France) (Fr+En,Fr,De,Es,It,Nl,Sv,Da)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BWBF-r0-326d0633a25fb5b0.html) | `BWBF-r0-326d0633a25fb5b0` | `78` | Joybus · MultiBoot |
| `AFEC` | **Huo-Wen Zhanji - Fengyin Zhi Jian (China) (Proto)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AFEC-r0-328baf85f433b574.html) | `AFEC-r0-328baf85f433b574` | `FQ` | Joybus · MultiBoot · 4P Link |
| `A88E` | [Mario & Luigi - Superstar Saga (USA) (Virtual Console)](Mario-and-Luigi-Superstar-Saga) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A88E-r0-32d154cb176e2b78.html) | `A88E-r0-32d154cb176e2b78` | `01` | Joybus · MultiBoot · 4P Link |
| `BPEJ` | [Pocket Monsters - Emerald (Japan)](Pocket-Monsters-Emerald) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPEJ-r0-33f5610b9186b4ad.html) | `BPEJ-r0-33f5610b9186b4ad` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `B85A` | [Tottoko Hamutarou - Hamu-Hamu Sports (Japan) (Demo) (Kiosk, GameCube)](Tottoko-Hamutarou-Hamu-Hamu-Sports) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B85A-r0-3443f95585a844ff.html) | `B85A-r0-3443f95585a844ff` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `BZ4J` | **Final Fantasy IV Advance (Japan) (Rev 1)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZ4J-r1-3447b439981485dd.html) | `BZ4J-r1-3447b439981485dd` | `GD` | Joybus · MultiBoot |
| `A2QJ` | **Monster Farm Advance 2 (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A2QJ-r0-34eb7628fa53333c.html) | `A2QJ-r0-34eb7628fa53333c` | `9B` | Joybus · MultiBoot · 4P Link |
| `BSXE` | **SSX 3 (USA, Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BSXE-r0-354086476b278956.html) | `BSXE-r0-354086476b278956` | `69` | Joybus · MultiBoot · 4P Link |
| `BD3J` | **Dragon Quest Characters - Torneko no Daibouken 3 Advance - Fushigi no Dungeon (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BD3J-r0-35bfff00dccd8de1.html) | `BD3J-r0-35bfff00dccd8de1` | `GD` | Joybus · MultiBoot |
| `BPYE` | **Prince of Persia - The Sands of Time (USA) (En,Fr,Es) (Rev 1)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPYE-r1-36d0d7abff2b6cfa.html) | `BPYE-r1-36d0d7abff2b6cfa` | `41` | Joybus · MultiBoot |
| `BKZE` | **Banjo-Kazooie - Grunty's Revenge (USA, Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BKZE-r0-36fe9ed931dea1f1.html) | `BKZE-r0-36fe9ed931dea1f1` | `78` | Joybus · MultiBoot |
| `AZIX` | **Finding Nemo (Europe) (Fr,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AZIX-r0-37417d14cde26d63.html) | `AZIX-r0-37417d14cde26d63` | `78` | Joybus · MultiBoot |
| `AWNE` | **Spirits & Spells (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AWNE-r0-379d2511b6cace8f.html) | `AWNE-r0-379d2511b6cace8f` | `6U` | Joybus · MultiBoot · 4P Link |
| `AE7J` | **Fire Emblem - Rekka no Ken (Japan) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AE7J-r0-381cfbd28cb2dc96.html) | `AE7J-r0-381cfbd28cb2dc96` | `01` | Joybus · MultiBoot · 4P Link |
| `BEDE` | **Ed, Edd n Eddy - The Mis-Edventures (USA) (En,Fr)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BEDE-r0-3885f9ba95fb1e8a.html) | `BEDE-r0-3885f9ba95fb1e8a` | `5D` | Joybus · MultiBoot · 4P Link |
| `ASWE` | **Star Wars - Jedi Power Battles (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ASWE-r0-38a1c78f627712e0.html) | `ASWE-r0-38a1c78f627712e0` | `78` | Joybus · MultiBoot |
| `BHGE` | [Gunstar Super Heroes (USA)](Gunstar-Super-Heroes-BHGE) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BHGE-r0-392eff9282764f7e.html) | `BHGE-r0-392eff9282764f7e` | `8P` | Joybus · MultiBoot |
| `AW4E` | [Mortal Kombat - Tournament Edition (USA) (En,Fr,De,Es,It)](Mortal-Kombat-Tournament-Edition) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AW4E-r0-3a30e249c70c540d.html) | `AW4E-r0-3a30e249c70c540d` | `5D` | Joybus · MultiBoot · 4P Link |
| `BSOP` | [Shaman King - Master of Spirits (Europe) (En,Fr,De)](Shaman-King-Master-of-Spirits) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BSOP-r0-3a54c26a185ed113.html) | `BSOP-r0-3a54c26a185ed113` | `A4` | Joybus · 4P Link |
| `AIAJ` | **Ice Age (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AIAJ-r0-3a5679715c873637.html) | `AIAJ-r0-3a5679715c873637` | `2H` | Joybus · MultiBoot |
| `AYZE` | **Rayman 3 (USA) (En,Fr,Es)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AYZE-r0-3a9e63aef6ec813f.html) | `AYZE-r0-3a9e63aef6ec813f` | `41` | Joybus · MultiBoot · 4P Link |
| `BFJE` | **Frogger's Journey - The Forgotten Relic (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BFJE-r0-3ab7f261854c3506.html) | `BFJE-r0-3ab7f261854c3506` | `A4` | Joybus · MultiBoot |
| `BKDJ` | **Crash Bandicoot Advance - Wakuwaku Tomodachi Daisakusen! (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BKDJ-r0-3ac5303fdacd19fc.html) | `BKDJ-r0-3ac5303fdacd19fc` | `7D` | Joybus · MultiBoot · 4P Link |
| `B8MP` | **Mario Party Advance (Europe) (En,Fr,De,Es,It) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B8MP-r0-3ad9bd530ff8d549.html) | `B8MP-r0-3ad9bd530ff8d549` | `01` | Joybus · MultiBoot · 4P Link |
| `BCNJ` | **Crash Bandicoot Bakusou! Nitro Cart (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BCNJ-r0-3aeb0d69ef3a7f1c.html) | `BCNJ-r0-3aeb0d69ef3a7f1c` | `A4` | Joybus · MultiBoot · 4P Link |
| `ANFJ` | **Monster Gate (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ANFJ-r0-3b48a60acb92f0ca.html) | `ANFJ-r0-3b48a60acb92f0ca` | `A4` | Joybus · MultiBoot · 4P Link |
| `BKZX` | **Banjo-Kazooie - Grunty's Revenge (Europe) (En,Fr,De)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BKZX-r0-3be0d3cd18628b21.html) | `BKZX-r0-3be0d3cd18628b21` | `78` | Joybus · MultiBoot |
| `BHPJ` | **Harry Potter - Quidditch World Cup (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BHPJ-r0-3cc8a9c75fe56c00.html) | `BHPJ-r0-3cc8a9c75fe56c00` | `13` | Joybus · MultiBoot |
| `AFBJ` | **Frogger - Mahou no Kuni no Daibouken (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AFBJ-r0-3ce3cf6c51e1af54.html) | `AFBJ-r0-3ce3cf6c51e1af54` | `A4` | Joybus · MultiBoot · 4P Link |
| `BNCJ` | **Tim Burton's The Nightmare Before Christmas - The Pumpkin King (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BNCJ-r0-3cfed1599c8be48b.html) | `BNCJ-r0-3cfed1599c8be48b` | `G9` | Joybus · MultiBoot · 4P Link |
| `BPRE` | [Pokemon - FireRed Version (USA, Europe)](Pokemon-FireRed-Version-BPRE) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPRE-r0-3d0c79f1627022e1.html) | `BPRE-r0-3d0c79f1627022e1` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `A55H` | **Weekend Miljonairs (Netherlands)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A55H-r0-3e6ddef3b7301e98.html) | `A55H-r0-3e6ddef3b7301e98` | `7J` | Joybus · MultiBoot |
| `AM9P` | **Mike Tyson Boxing (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AM9P-r0-3eb6ab522d41891c.html) | `AM9P-r0-3eb6ab522d41891c` | `41` | Joybus · MultiBoot |
| `BZFJ` | **Zoids Saga - Fuzors (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZFJ-r0-3fcb73780b7a75d8.html) | `BZFJ-r0-3fcb73780b7a75d8` | `DA` | Joybus · MultiBoot · 4P Link |
| `AMYP` | [Bomberman Max 2 - Red Advance (Europe) (En,Fr,De)](Bomberman-Max-2-Red-Advance) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AMYP-r0-3fff7d76166a9cc8.html) | `AMYP-r0-3fff7d76166a9cc8` | `7D` | Joybus · MultiBoot · 4P Link |
| `BBJP` | **2 Games in 1 - SpongeBob SquarePants - Battle for Bikini Bottom + Jimmy Neutron Boy Genius (Europe) (En,Fr,De+En,Fr,De,Es)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BBJP-r0-404e2d29b4369216.html) | `BBJP-r0-404e2d29b4369216` | `78` | Joybus · MultiBoot · 4P Link |
| `AZID` | **Findet Nemo (Germany)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AZID-r0-4116788abf6c8094.html) | `AZID-r0-4116788abf6c8094` | `78` | Joybus · MultiBoot |
| `V49J` | [Screw Breaker - Goushin DoriRureRo (Japan)](Screw-Breaker-Goushin-DoriRureRo) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/V49J-r0-411cc8ffdacd5698.html) | `V49J-r0-411cc8ffdacd5698` | `01` | Joybus · MultiBoot · 4P Link |
| `BH3E` | **Happy Feet (USA) (En,Fr)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BH3E-r0-4185b6791dc36ae7.html) | `BH3E-r0-4185b6791dc36ae7` | `5D` | Joybus · MultiBoot · 4P Link |
| `AGFE` | [Golden Sun - The Lost Age (USA, Europe)](Golden-Sun-The-Lost-Age-AGFE) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AGFE-r0-4199d82f845edf3e.html) | `AGFE-r0-4199d82f845edf3e` | `01` | Joybus · MultiBoot · 4P Link |
| `A9GP` | **Stadium Games (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A9GP-r0-41ad45201b42ac1c.html) | `A9GP-r0-41ad45201b42ac1c` | `7U` | Joybus · MultiBoot |
| `B53E` | **Crash & Spyro Superpack - Spyro Orange - The Cortex Conspiracy + Crash Bandicoot Purple - Ripto's Rampage (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B53E-r0-424246a0522d14b4.html) | `B53E-r0-424246a0522d14b4` | `7D` | Joybus · MultiBoot · 4P Link |
| `BLKE` | **Lion King 1 1-2, The (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BLKE-r0-42fda2c2ee0048ab.html) | `BLKE-r0-42fda2c2ee0048ab` | `4Q` | Joybus · MultiBoot |
| `BPWE` | **Power Rangers - Ninja Storm (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPWE-r0-430cf63ae776e2cf.html) | `BPWE-r0-430cf63ae776e2cf` | `78` | Joybus · MultiBoot |
| `A7HJ` | **Harry Potter to Himitsu no Heya (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A7HJ-r0-4402cda973089a4a.html) | `A7HJ-r0-4402cda973089a4a` | `13` | Joybus · MultiBoot |
| `BE8J` | **Fire Emblem - Seima no Kouseki (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BE8J-r0-44fd343625ab9e6b.html) | `BE8J-r0-44fd343625ab9e6b` | `01` | Joybus · MultiBoot · 4P Link |
| `BIOP` | **Bionicle (Europe) (En,Fr,De,Da)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BIOP-r0-4505abfab1f3de90.html) | `BIOP-r0-4505abfab1f3de90` | `78` | Joybus · MultiBoot · 4P Link |
| `BE8P` | **Fire Emblem - The Sacred Stones (Europe) (En,Fr,De,Es,It) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BE8P-r0-457e6b6b6b46f891.html) | `BE8P-r0-457e6b6b6b46f891` | `01` | Joybus · MultiBoot · 4P Link |
| `BPXE` | **Polar Express, The (USA, Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPXE-r0-45ceea50d1ffd033.html) | `BPXE-r0-45ceea50d1ffd033` | `78` | Joybus · MultiBoot |
| `BJBE` | **007 - Everything or Nothing (USA, Europe) (En,Fr,De)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BJBE-r0-45d0003d5612d4f0.html) | `BJBE-r0-45d0003d5612d4f0` | `69` | Joybus · MultiBoot · 4P Link |
| `AQ2P` | **Gadget Racers (Europe) (En,Fr,De)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AQ2P-r0-45fa72224d23d64f.html) | `AQ2P-r0-45fa72224d23d64f` | `7J` | Joybus · MultiBoot · 4P Link |
| `BANP` | **Van Helsing (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BANP-r0-464858e4e5546d14.html) | `BANP-r0-464858e4e5546d14` | `7D` | Joybus · MultiBoot |
| `B53P` | **Crash & Spyro Super Pack Volume 3 (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B53P-r0-46494b6226e0a545.html) | `B53P-r0-46494b6226e0a545` | `7D` | Joybus · MultiBoot · 4P Link |
| `AZKJ` | **Simple 2960 Tomodachi Series Vol. 1 - The Table Game Collection - Mahjong, Shougi, Hanafuda, Reversi (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AZKJ-r0-46b7bee6c217cf76.html) | `AZKJ-r0-46b7bee6c217cf76` | `G9` | Joybus · MultiBoot · 4P Link |
| `AECJ` | **Samurai Evolution - Oukoku Geist (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AECJ-r0-4705f189ccaf037f.html) | `AECJ-r0-4705f189ccaf037f` | `B4` | Joybus · MultiBoot · 4P Link |
| `AJOJ` | **Magical Houshin (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AJOJ-r0-474b2f8276a39ac7.html) | `AJOJ-r0-474b2f8276a39ac7` | `C8` | Joybus · MultiBoot · 4P Link |
| `AXPF` | [Pokemon - Version Saphir (France) (Rev 1)](Pokemon-Version-Saphir-AXPF) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXPF-r1-476ef6e6534894d0.html) | `AXPF-r1-476ef6e6534894d0` | `01` | Joybus · MultiBoot · 4P Link |
| `B88E` | **Mario & Luigi - Superstar Saga (USA) (Demo) (Kiosk)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B88E-r0-479c3eafa77a16e3.html) | `B88E-r0-479c3eafa77a16e3` | `01` | Joybus · 4P Link |
| `BS7P` | **2 in 1 Game Pack - Shrek 2 & Shark Tale (Europe) (En,Fr,De,Es,It,Sv+En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BS7P-r0-48072d27d2106e25.html) | `BS7P-r0-48072d27d2106e25` | `52` | Joybus · MultiBoot |
| `ATWJ` | **Tetris Worlds (Japan) (Rev 1)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ATWJ-r1-482abf38d150face.html) | `ATWJ-r1-482abf38d150face` | `8N` | Joybus · MultiBoot · 4P Link |
| `BSZP` | **2 Games in 1 - SpongeBob SquarePants - SuperSponge + SpongeBob SquarePants - Battle for Bikini Bottom (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BSZP-r0-483fd24cffcf4631.html) | `BSZP-r0-483fd24cffcf4631` | `78` | Joybus · MultiBoot |
| `BH3P` | [Happy Feet (Europe) (En,Fr,De,Es,It)](Happy-Feet) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BH3P-r0-486e6f7427252adc.html) | `BH3P-r0-486e6f7427252adc` | `5D` | Joybus · MultiBoot · 4P Link |
| `AL4J` | **Shin Megami Tensei Devil Children - Hikari no Sho (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AL4J-r0-498fb2daef820921.html) | `AL4J-r0-498fb2daef820921` | `EB` | Joybus · MultiBoot · 4P Link |
| `BHDJ` | **Hello! Idol Debut - Kids Idol Ikusei Game (Japan) (Rev 1)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BHDJ-r1-49d3ab0778275070.html) | `BHDJ-r1-49d3ab0778275070` | `1Q` | Joybus · MultiBoot |
| `AK5J` | **Kinniku Banzuke - Kimero! Kiseki no Kanzen Seiha (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AK5J-r0-4a2451fde31ac04c.html) | `AK5J-r0-4a2451fde31ac04c` | `A4` | Joybus · MultiBoot · 4P Link |
| `A88J` | **Mario & Luigi RPG (Japan) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A88J-r0-4a67d65e92f05f03.html) | `A88J-r0-4a67d65e92f05f03` | `01` | Joybus · MultiBoot · 4P Link |
| `BJKP` | **Juka and the Monophonic Menace (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BJKP-r0-4a8ea79bb677ca9c.html) | `BJKP-r0-4a8ea79bb677ca9c` | `7J` | Joybus · 4P Link |
| `BLYI` | **Lemony Snicket - Una Serie di Sfortunati Eventi (Italy)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BLYI-r0-4aeb7509e7299759.html) | `BLYI-r0-4aeb7509e7299759` | `52` | Joybus · MultiBoot · 4P Link |
| `BPGJ` | [Pocket Monsters - LeafGreen (Japan) (Rev 1)](Pocket-Monsters-LeafGreen-BPGJ) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPGJ-r1-4b5160d47d671692.html) | `BPGJ-r1-4b5160d47d671692` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `B4BJ` | **Rockman EXE 4 - Tournament Blue Moon (Japan) (Rev 1)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B4BJ-r1-4b70e9e646adde84.html) | `B4BJ-r1-4b70e9e646adde84` | `08` | Joybus · MultiBoot · 4P Link |
| `B35E` | **Strawberry Shortcake - Summertime Adventure (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B35E-r0-4b993ea398925a33.html) | `B35E-r0-4b993ea398925a33` | `5G` | Joybus |
| `AWQE` | **Wings (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AWQE-r0-4bf79da45469c206.html) | `AWQE-r0-4bf79da45469c206` | `5N` | Joybus · MultiBoot · 4P Link |
| `B2ME` | **Shaman King - Master of Spirits 2 (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B2ME-r0-4c19fffd355d3a71.html) | `B2ME-r0-4c19fffd355d3a71` | `A4` | Joybus · MultiBoot · 4P Link |
| `BRNJ` | **Licca-chan no Oshare Nikki (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BRNJ-r0-4c6e8dd251882fc0.html) | `BRNJ-r0-4c6e8dd251882fc0` | `99` | Joybus · MultiBoot · 4P Link |
| `AZTJ` | **Zero-Tours (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AZTJ-r0-4cb55fff4e7daecb.html) | `AZTJ-r0-4cb55fff4e7daecb` | `AG` | Joybus · MultiBoot · 4P Link |
| `ADZE` | **Dragon Ball Z - Collectible Card Game (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ADZE-r0-4cd9ad352ead5b83.html) | `ADZE-r0-4cd9ad352ead5b83` | `70` | Joybus · MultiBoot |
| `????` | **4d2b8f32ac00452b** | `` | `01` | Joybus · 4P Link |
| `A7KJ` | [Hoshi no Kirby - Yume no Izumi Deluxe (Japan)](Hoshi-no-Kirby-Yume-no-Izumi-Deluxe) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A7KJ-r0-4d306911d2d7bad5.html) | `A7KJ-r0-4d306911d2d7bad5` | `01` | Joybus · MultiBoot · 4P Link |
| `AGRJ` | **JGTO Kounin Golf Master - Japan Golf Tour Game (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AGRJ-r0-4d5ac437c3f79687.html) | `AGRJ-r0-4d5ac437c3f79687` | `A4` | Joybus · MultiBoot · 4P Link |
| `B8KJ` | **Hoshi no Kirby - Kagami no Daimeikyuu (Japan) (Rev 1)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B8KJ-r1-4d8bae4e34032f9b.html) | `B8KJ-r1-4d8bae4e34032f9b` | `01` | Joybus · MultiBoot · 4P Link |
| `BZ5J` | **Final Fantasy V Advance (Japan) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZ5J-r0-4e6b2c2b3270ef52.html) | `BZ5J-r0-4e6b2c2b3270ef52` | `GD` | Joybus · MultiBoot |
| `ADAE` | **Dark Arena (USA, Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ADAE-r0-4e7cbae8e87b71f8.html) | `ADAE-r0-4e7cbae8e87b71f8` | `5G` | Joybus · MultiBoot |
| `AMCJ` | **Mail de Cute (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AMCJ-r0-4e7ff8c32e0da82c.html) | `AMCJ-r0-4e7ff8c32e0da82c` | `A4` | Joybus · MultiBoot · 4P Link |
| `BRTP` | [Robots (Europe) (En,Fr,De,Es,It)](Robots) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BRTP-r0-4ecd011cf0d9174c.html) | `BRTP-r0-4ecd011cf0d9174c` | `7D` | Joybus · MultiBoot · 4P Link |
| `AWLF` | **Famille Delajungle, La - Le Film (France)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AWLF-r0-4ed1e1eaaa9ea06f.html) | `AWLF-r0-4ed1e1eaaa9ea06f` | `78` | Joybus · MultiBoot · 4P Link |
| `AGFE` | [Golden Sun - The Lost Age (USA, Europe) (Virtual Console)](Golden-Sun-The-Lost-Age-AGFE) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AGFE-r0-4ef0222f084a929b.html) | `AGFE-r0-4ef0222f084a929b` | `01` | Joybus · MultiBoot · 4P Link |
| `BUYE` | **Ant Bully, The (USA) (En,Fr)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BUYE-r0-4f52192abda8957a.html) | `BUYE-r0-4f52192abda8957a` | `5D` | Joybus · MultiBoot · 4P Link |
| `BF2P` | **Fairly OddParents!, The - Shadow Showdown (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BF2P-r0-4f933c2004483918.html) | `BF2P-r0-4f933c2004483918` | `78` | Joybus |
| `AN8J` | **Tales of Phantasia (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AN8J-r0-4fb64dca75162618.html) | `AN8J-r0-4fb64dca75162618` | `AF` | Joybus · MultiBoot |
| `BLPP` | **2 Games in 1 - The Lion King + Disney Princess (Europe) (En,Fr,De,Es,It,Nl,Sv,Da+En)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BLPP-r0-4fcd8f319cc10179.html) | `BLPP-r0-4fcd8f319cc10179` | `78` | Joybus · MultiBoot |
| `AHRJ` | **Harry Potter to Kenja no Ishi (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AHRJ-r0-4feeca43fa394e9e.html) | `AHRJ-r0-4feeca43fa394e9e` | `13` | Joybus · MultiBoot |
| `BX5E` | **Rayman - 10th Anniversary (USA) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BX5E-r0-504a09717ad1cd37.html) | `BX5E-r0-504a09717ad1cd37` | `41` | Joybus · MultiBoot · 4P Link |
| `A3QP` | **Sound of Thunder, A (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A3QP-r0-515b0d24024834f5.html) | `A3QP-r0-515b0d24024834f5` | `6L` | Joybus · MultiBoot · 4P Link |
| `AL3J` | **Shaman King Card Game - Chou Senjiryakketsu 3 (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AL3J-r0-5199ec51c238d1cb.html) | `AL3J-r0-5199ec51c238d1cb` | `EA` | Joybus · MultiBoot · 4P Link |
| `METJ` | [Metroid Fusion (Europe) (En,Fr,De,Es,It) (Beta) (2002-09-11)](Metroid-Fusion-METJ-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/METJ-r0-5277658adc0f5f68.html) | `METJ-r0-5277658adc0f5f68` | `01` | Joybus · MultiBoot |
| `BLPD` | **2 Games in 1 - Disneys Prinzessinnen + Der Koenig der Loewen (Germany) (De+En,Fr,De,Es,It,Nl,Sv,Da)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BLPD-r0-52f671719765677a.html) | `BLPD-r0-52f671719765677a` | `78` | Joybus · MultiBoot |
| `AAWE` | **Contra Advance - The Alien Wars EX (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AAWE-r0-534e15112a285464.html) | `AAWE-r0-534e15112a285464` | `A4` | Joybus · MultiBoot · 4P Link |
| `BREJ` | **Riviera - Yakusoku no Chi Riviera (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BREJ-r0-5380b31c65472a78.html) | `BREJ-r0-5380b31c65472a78` | `EP` | Joybus · MultiBoot · 4P Link |
| `APJJ` | **Bouken Yuuki Pluster World - Densetsu no Plust Gate (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/APJJ-r0-5394fb03d59e2f09.html) | `APJJ-r0-5394fb03d59e2f09` | `A7` | Joybus · MultiBoot · 4P Link |
| `AXVE` | [Pokemon - Ruby Version (USA, Europe)](Pokemon-Ruby-Version-AXVE-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXVE-r0-53d591215de2cab8.html) | `AXVE-r0-53d591215de2cab8` | `01` | Joybus · MultiBoot · 4P Link |
| `AWLE` | **Wild Thornberrys Movie, The (USA, Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AWLE-r0-53dadc585472af4b.html) | `AWLE-r0-53dadc585472af4b` | `78` | Joybus · MultiBoot · 4P Link |
| `A3BP` | **Tom Clancy's Splinter Cell (Europe) (En,Fr,De,Es,It,Nl) (Beta)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A3BP-r0-53e6e605a80258be.html) | `A3BP-r0-53e6e605a80258be` | `41` | Joybus · MultiBoot |
| `AZ2J` | **Zoids Saga II (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AZ2J-r0-5466ac48fe33f6e8.html) | `AZ2J-r0-5466ac48fe33f6e8` | `DA` | Joybus · MultiBoot · 4P Link |
| `BRTE` | **Robots (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BRTE-r0-547fd647fc2a7954.html) | `BRTE-r0-547fd647fc2a7954` | `7D` | Joybus · MultiBoot · 4P Link |
| `AXVD` | [Pokemon - Rubin-Edition (Germany) (Debug Version)](Pokemon-Rubin-Edition-AXVD-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXVD-r0-548e9db988d387f8.html) | `AXVD-r0-548e9db988d387f8` | `01` | Joybus · MultiBoot · 4P Link |
| `BH5I` | **Gang del Bosco, La (Italy)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BH5I-r0-54def94ac6db7b47.html) | `BH5I-r0-54def94ac6db7b47` | `52` | Joybus · MultiBoot |
| `BP7J` | **Power Pro Kun Pocket 7 (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BP7J-r0-54fe895a178b51c6.html) | `BP7J-r0-54fe895a178b51c6` | `CM` | Joybus · MultiBoot · 4P Link |
| `BLJJ` | [Legendz - Yomigaeru Shiren no Shima (Japan)](Legendz-Yomigaeru-Shiren-no-Shima) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BLJJ-r0-553f3849b096a05d.html) | `BLJJ-r0-553f3849b096a05d` | `B2` | Joybus · MultiBoot · 4P Link |
| `A7KE` | [Kirby - Nightmare in Dream Land (USA) (Virtual Console)](Kirby-Nightmare-in-Dream-Land) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A7KE-r0-55551460e06cb340.html) | `A7KE-r0-55551460e06cb340` | `01` | Joybus · MultiBoot · 4P Link |
| `BCWE` | **Catwoman (USA, Europe) (En,Fr,De,Es,It,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BCWE-r0-55860b55712b7fd3.html) | `BCWE-r0-55860b55712b7fd3` | `69` | Joybus · MultiBoot · 4P Link |
| `ACFE` | **Cruis'n Velocity (USA, Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ACFE-r0-558ea6cf3f5aa073.html) | `ACFE-r0-558ea6cf3f5aa073` | `5D` | Joybus |
| `BZ5E` | [Final Fantasy V Advance (USA)](Final-Fantasy-V-Advance) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZ5E-r0-55c5f8222759b556.html) | `BZ5E-r0-55c5f8222759b556` | `01` | Joybus · MultiBoot |
| `BRTJ` | **Robots (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BRTJ-r0-55cad229e3be9782.html) | `BRTJ-r0-55cad229e3be9782` | `7D` | Joybus · MultiBoot · 4P Link |
| `AAUJ` | **Shin Megami Tensei (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AAUJ-r0-5603ef0d0318642d.html) | `AAUJ-r0-5603ef0d0318642d` | `EB` | Joybus · MultiBoot · 4P Link |
| `AP5E` | **Powerpuff Girls, The - Him and Seek (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AP5E-r0-56178d2c872f9904.html) | `AP5E-r0-56178d2c872f9904` | `6L` | Joybus · MultiBoot |
| `A5DJ` | **Disney Sports - Snowboarding (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A5DJ-r0-563cbde88f29af3d.html) | `A5DJ-r0-563cbde88f29af3d` | `A4` | Joybus · MultiBoot · 4P Link |
| `AZUP` | **Street Fighter Alpha 3 (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AZUP-r0-5696d5cf33c73b5d.html) | `AZUP-r0-5696d5cf33c73b5d` | `41` | Joybus · MultiBoot · 4P Link |
| `BH8E` | **Harry Potter and the Goblet of Fire (USA, Europe) (En,Fr,De,Es,It,Nl,Da)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BH8E-r0-56e3fad021ec4fc7.html) | `BH8E-r0-56e3fad021ec4fc7` | `69` | Joybus · MultiBoot |
| `BMOJ` | **Minna no Ouji-sama (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMOJ-r0-57381312afaad22b.html) | `BMOJ-r0-57381312afaad22b` | `A4` | Joybus · MultiBoot · 4P Link |
| `BT9E` | **Tak 2 - The Staff of Dreams (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BT9E-r0-573bc027e97fe95b.html) | `BT9E-r0-573bc027e97fe95b` | `78` | Joybus · MultiBoot |
| `BMXP` | [Metroid - Zero Mission (Europe) (En,Fr,De,Es,It) (Beta)](Metroid-Zero-Mission-BMXP-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMXP-r0-5796183c3fba5860.html) | `BMXP-r0-5796183c3fba5860` | `01` | Joybus · MultiBoot · 4P Link |
| `BCBE` | [Crushed Baseball (USA)](Crushed-Baseball) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BCBE-r0-57f111358648bfda.html) | `BCBE-r0-57f111358648bfda` | `7V` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `BMGJ` | [Mario Golf - GBA Tour (Japan)](Mario-Golf-GBA-Tour-BMGJ) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMGJ-r0-58e6fb2fcee1f539.html) | `BMGJ-r0-58e6fb2fcee1f539` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `BEVE` | **everGirl (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BEVE-r0-58f1d286d5d3fd53.html) | `BEVE-r0-58f1d286d5d3fd53` | `78` | Joybus · MultiBoot · 4P Link |
| `A6DP` | **Disney Sports - Football (Soccer) (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A6DP-r0-591594fbe03561d4.html) | `A6DP-r0-591594fbe03561d4` | `A4` | Joybus · MultiBoot · 4P Link |
| `BR8E` | **Ghost Rider (USA, Europe) (En,Fr,De,Es,It,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BR8E-r0-5931ddf03286b4bf.html) | `BR8E-r0-5931ddf03286b4bf` | `54` | Joybus · MultiBoot |
| `A88J` | **Mario & Luigi RPG (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A88J-r0-598a2ce90b01c5de.html) | `A88J-r0-598a2ce90b01c5de` | `01` | Joybus · MultiBoot · 4P Link |
| `A3NJ` | **Monster Summoner (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A3NJ-r0-59ad8569f3a2e3fe.html) | `A3NJ-r0-59ad8569f3a2e3fe` | `H3` | Joybus · MultiBoot · 4P Link |
| `AWVF` | **X-Men 2 - La Vengeance de Wolverine (France)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AWVF-r0-5a61f7b1626dce0c.html) | `AWVF-r0-5a61f7b1626dce0c` | `52` | Joybus · MultiBoot |
| `AC5E` | **DemiKids - Dark Version (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AC5E-r0-5a6c050a34db8fe0.html) | `AC5E-r0-5a6c050a34db8fe0` | `EB` | Joybus · MultiBoot · 4P Link |
| `AVSP` | **Sword of Mana (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AVSP-r0-5a9706a219996399.html) | `AVSP-r0-5a9706a219996399` | `01` | Joybus · MultiBoot · 4P Link |
| `AKDJ` | **Kaeru B Back (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AKDJ-r0-5aa40cdae3661d9c.html) | `AKDJ-r0-5aa40cdae3661d9c` | `8J` | Joybus · MultiBoot |
| `AYZE` | **Rayman 3 (USA) (Beta)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AYZE-r0-5aab6c1e4e0e8d25.html) | `AYZE-r0-5aab6c1e4e0e8d25` | `41` | Joybus · MultiBoot · 4P Link |
| `BH9E` | **Tony Hawk's American Sk8land (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BH9E-r0-5aba14ffb5b7784d.html) | `BH9E-r0-5aba14ffb5b7784d` | `52` | Joybus · MultiBoot |
| `A9RP` | **Road Rash - Jailbreak (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A9RP-r0-5af56d4621e31046.html) | `A9RP-r0-5af56d4621e31046` | `20` | Joybus · MultiBoot |
| `BEDP` | **Ed, Edd n Eddy - The Mis-Edventures (Europe) (En,Fr)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BEDP-r0-5bad7265b089a07d.html) | `BEDP-r0-5bad7265b089a07d` | `5D` | Joybus · MultiBoot · 4P Link |
| `BC9E` | [Spider-Man - Battle for New York (USA)](Spider-Man-Battle-for-New-York) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BC9E-r0-5bf4b4a9e2d89410.html) | `BC9E-r0-5bf4b4a9e2d89410` | `52` | Joybus · MultiBoot |
| `BIDE` | **American Idol (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BIDE-r0-5c037227289a4c4c.html) | `BIDE-r0-5c037227289a4c4c` | `36` | Joybus · MultiBoot |
| `BOSJ` | **Boboboubo Boubobo - Bakutou Hajike Taisen (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BOSJ-r0-5ca196c5265ae19f.html) | `BOSJ-r0-5ca196c5265ae19f` | `18` | Joybus · MultiBoot · 4P Link |
| `BULP` | **Ultimate Spider-Man (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BULP-r0-5d5d45d05d9ebfa8.html) | `BULP-r0-5d5d45d05d9ebfa8` | `52` | Joybus · MultiBoot |
| `AQ2J` | **Choro Q Advance 2 (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AQ2J-r0-5dab9589288849dc.html) | `AQ2J-r0-5dab9589288849dc` | `A7` | Joybus · MultiBoot · 4P Link |
| `AC5J` | **Shin Megami Tensei Devil Children - Yami no Sho (Japan) (Beta)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AC5J-r0-5dc484ef9de26012.html) | `AC5J-r0-5dc484ef9de26012` | `EB` | Joybus · MultiBoot · 4P Link |
| `AVSX` | **Sword of Mana (Europe) (Fr,De)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AVSX-r0-5e347a833484a1a5.html) | `AVSX-r0-5e347a833484a1a5` | `01` | Joybus · MultiBoot · 4P Link |
| `AE7X` | **Fire Emblem (Europe) (En,Fr,De) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AE7X-r0-5e5fb0faefbe4716.html) | `AE7X-r0-5e5fb0faefbe4716` | `01` | Joybus · MultiBoot · 4P Link |
| `AGSF` | **Golden Sun (France)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AGSF-r0-5eb59f508c25548f.html) | `AGSF-r0-5eb59f508c25548f` | `01` | Joybus · MultiBoot · 4P Link |
| `BSSE` | **Spy Muppets - License to Croak (USA) (En,Fr,De,Es,It,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BSSE-r0-609709c5c74fd12f.html) | `BSSE-r0-609709c5c74fd12f` | `6S` | Joybus · MultiBoot |
| `BMGP` | [Mario Golf - Advance Tour (Europe) (Virtual Console)](Mario-Golf-Advance-Tour-BMGP-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMGP-r0-60c67a6b5026e140.html) | `BMGP-r0-60c67a6b5026e140` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `B4LJ` | **Sugar Sugar Rune - Heart Ga Ippai! Moegi Gakuen (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B4LJ-r0-60cd9464a0af146c.html) | `B4LJ-r0-60cd9464a0af146c` | `B2` | Joybus · MultiBoot |
| `BJUP` | **Tak and the Power of Juju (Europe) (En,Fr,De)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BJUP-r0-60f0b155a034e058.html) | `BJUP-r0-60f0b155a034e058` | `78` | Joybus · MultiBoot |
| `AZID` | **Findet Nemo (Germany) (Beta)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AZID-r0-6102679b71811951.html) | `AZID-r0-6102679b71811951` | `78` | Joybus · MultiBoot |
| `BX4E` | **2 in 1 Game Pack - Tony Hawk's Underground + Kelly Slater's Pro Surfer (USA, Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BX4E-r0-612e1ab7ddefe853.html) | `BX4E-r0-612e1ab7ddefe853` | `52` | Joybus · MultiBoot · 4P Link |
| `BFJJ` | **Frogger - Kodaibunmei no Nazo (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BFJJ-r0-6153c758c76b4a3f.html) | `BFJJ-r0-6153c758c76b4a3f` | `A4` | Joybus · MultiBoot · 4P Link |
| `AXVI` | [Pokemon - Versione Rubino (Italy)](Pokemon-Versione-Rubino-AXVI) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXVI-r0-61844250fc2766db.html) | `AXVI-r0-61844250fc2766db` | `01` | Joybus · MultiBoot · 4P Link |
| `ATWX` | **Tetris Worlds (Europe) (En,Fr,De,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ATWX-r0-61b589cf19d9a54c.html) | `ATWX-r0-61b589cf19d9a54c` | `78` | Joybus · MultiBoot · 4P Link |
| `BN2J` | **Naruto - Saikyou Ninja Daikesshuu 2 (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BN2J-r0-61ea3676cf75c7c8.html) | `BN2J-r0-61ea3676cf75c7c8` | `DA` | Joybus · MultiBoot · 4P Link |
| `TCHK` | [AGB Aging Cartridge (World) (v1.0) (Test Program)](AGB-Aging-Cartridge) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/TCHK-r0-61f4222cb17fc0ac.html) | `TCHK-r0-61f4222cb17fc0ac` | `01` | Joybus · 4P Link |
| `AZWJ` | **Made in Wario (Japan) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AZWJ-r0-62146bb4aa919d5a.html) | `AZWJ-r0-62146bb4aa919d5a` | `01` | Joybus · MultiBoot |
| `BWKJ` | **Wanko de Kururin! Wancle (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BWKJ-r0-6291b1a21f840892.html) | `BWKJ-r0-6291b1a21f840892` | `BL` | Joybus · MultiBoot · 4P Link |
| `BDJJ` | [Digimon Racing (Japan)](Digimon-Racing-BDJJ) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BDJJ-r0-634a839098212d85.html) | `BDJJ-r0-634a839098212d85` | `B2` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `AHWJ` | **Hot Wheels Advance (Japan) (En)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AHWJ-r0-6360977f16b552c5.html) | `AHWJ-r0-6360977f16b552c5` | `DF` | Joybus · MultiBoot · 4P Link |
| `BE8E` | [Fire Emblem - The Sacred Stones (USA, Australia)](Fire-Emblem-The-Sacred-Stones) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BE8E-r0-638cda9d9b726572.html) | `BE8E-r0-638cda9d9b726572` | `01` | Joybus · MultiBoot · 4P Link |
| `BPEI` | [Pokemon - Versione Smeraldo (Italy)](Pokemon-Versione-Smeraldo) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPEI-r0-63cbff3500b657cb.html) | `BPEI-r0-63cbff3500b657cb` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `B4BE` | **Megaman - Battle Network 4 - Blue Moon (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B4BE-r0-63ea187c792f4bfc.html) | `B4BE-r0-63ea187c792f4bfc` | `08` | Joybus · MultiBoot · 4P Link |
| `BCJE` | **Charlotte's Web (USA) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BCJE-r0-6536f6cd411f99d7.html) | `BCJE-r0-6536f6cd411f99d7` | `8P` | Joybus · MultiBoot |
| `U32J` | [Zoku Bokura no Taiyou - Taiyou Shounen Django (Japan) (Rev 1)](Zoku-Bokura-no-Taiyou-Taiyou-Shounen-Django-U32J) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/U32J-r1-65856f9d2eff795a.html) | `U32J-r1-65856f9d2eff795a` | `GB` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `A56J` | **Dokidoki Cooking Series 1 - Komugi-chan no Happy Cake (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A56J-r0-65b0cbfbaa2ad41b.html) | `A56J-r0-65b0cbfbaa2ad41b` | `BL` | Joybus · MultiBoot · 4P Link |
| `BH5E` | **Over the Hedge (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BH5E-r0-66056b4cdd8dd49c.html) | `BH5E-r0-66056b4cdd8dd49c` | `52` | Joybus · MultiBoot |
| `AWNJ` | **Mahou no Pumpkin - Ann to Greg no Daibouken (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AWNJ-r0-6641c1b437d65abd.html) | `AWNJ-r0-6641c1b437d65abd` | `BL` | Joybus · MultiBoot · 4P Link |
| `A2RP` | **Bratz (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A2RP-r0-66489b0b8f52407c.html) | `A2RP-r0-66489b0b8f52407c` | `41` | Joybus · MultiBoot |
| `BGDP` | **Baldur's Gate - Dark Alliance (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BGDP-r0-66cf2869256946f2.html) | `BGDP-r0-66cf2869256946f2` | `41` | Joybus · MultiBoot |
| `BSTE` | [Spyro Orange - The Cortex Conspiracy (USA)](Spyro-Orange-The-Cortex-Conspiracy) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BSTE-r0-66f015ab78f4065b.html) | `BSTE-r0-66f015ab78f4065b` | `7D` | Joybus · MultiBoot · 4P Link |
| `B4BP` | **Megaman - Battle Network 4 - Blue Moon (Europe) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B4BP-r0-67a428f084999f75.html) | `B4BP-r0-67a428f084999f75` | `08` | Joybus · MultiBoot · 4P Link |
| `A2AJ` | **Disney Sports - Basketball (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A2AJ-r0-67fdce26a56ec7b6.html) | `A2AJ-r0-67fdce26a56ec7b6` | `A4` | Joybus · MultiBoot · 4P Link |
| `AEEP` | **Ecks vs. Sever II - Ballistic (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AEEP-r0-6809f46184a11f8d.html) | `AEEP-r0-6809f46184a11f8d` | `6L` | Joybus · MultiBoot · 4P Link |
| `AXPF` | [Pokemon - Version Saphir (France)](Pokemon-Version-Saphir-AXPF) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXPF-r0-687dcb560ad4ecec.html) | `AXPF-r0-687dcb560ad4ecec` | `01` | Joybus · MultiBoot · 4P Link |
| `BM5E` | [Mario vs. Donkey Kong (USA, Australia)](Mario-vs-Donkey-Kong) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BM5E-r0-688fa9c01be4cbfe.html) | `BM5E-r0-688fa9c01be4cbfe` | `01` | Joybus · MultiBoot · 4P Link |
| `BS7E` | **2 in 1 Game Pack - Shrek 2 + Shark Tale (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BS7E-r0-6898b2b87b3a555a.html) | `BS7E-r0-6898b2b87b3a555a` | `52` | Joybus · MultiBoot |
| `BW3P` | **2 Games in 1 - Sonic Advance + ChuChu Rocket! (Europe) (En,Ja,Fr,De,Es)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BW3P-r0-68b4c1d09904107f.html) | `BW3P-r0-68b4c1d09904107f` | `8P` | Joybus · MultiBoot · 4P Link |
| `BWYP` | **Winter Sports (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BWYP-r0-690214e05e7e5b77.html) | `BWYP-r0-690214e05e7e5b77` | `LH` | Joybus |
| `TCHK` | [AGS Aging Cartridge (World) (v7.1) (Test Program)](AGB-Aging-Cartridge) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/TCHK-r17-6968bd01df531b4c.html) | `TCHK-r17-6968bd01df531b4c` | `01` | Joybus · 4P Link |
| `BX6E` | **2 Games in 1 - SpongeBob SquarePants - Battle for Bikini Bottom + The Fairly OddParents! - Breakin' da Rules (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BX6E-r0-696f39fc0a886bb9.html) | `BX6E-r0-696f39fc0a886bb9` | `78` | Joybus · MultiBoot |
| `BW5P` | **2 Games in 1 - Sonic Advance + Sonic Pinball Party (Europe) (En,Ja,Fr,De,Es+En,Ja,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BW5P-r0-699614b3fddd28b4.html) | `BW5P-r0-699614b3fddd28b4` | `8P` | Joybus · MultiBoot · 4P Link |
| `B4WE` | [Megaman - Battle Network 4 - Red Sun (USA) (Virtual Console)](Megaman-Battle-Network-4-Red-Sun-B4WE) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B4WE-r0-69c5670b526993e5.html) | `B4WE-r0-69c5670b526993e5` | `08` | Joybus · MultiBoot · 4P Link |
| `BZ4J` | **Final Fantasy IV Advance (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZ4J-r0-69f502676ca696ad.html) | `BZ4J-r0-69f502676ca696ad` | `GD` | Joybus · MultiBoot |
| `U3IJ` | [Bokura no Taiyou - Taiyou Action RPG (Japan)](Bokura-no-Taiyou-Taiyou-Action-RPG) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/U3IJ-r0-6a0c358516567e10.html) | `U3IJ-r0-6a0c358516567e10` | `GB` | Joybus · MultiBoot · 4P Link |
| `B2FE` | **Family Feud (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B2FE-r0-6a50e8699f744b8c.html) | `B2FE-r0-6a50e8699f744b8c` | `54` | Joybus · MultiBoot |
| `AXPJ` | [Pocket Monsters - Sapphire (Japan)](Pocket-Monsters-Sapphire-AXPJ-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXPJ-r0-6a5ff7656531ab41.html) | `AXPJ-r0-6a5ff7656531ab41` | `01` | Joybus · MultiBoot · 4P Link |
| `BPGD` | [Pokemon - Blattgruene Edition (Germany)](Pokemon-Blattgruene-Edition) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPGD-r0-6ab7183caf8bf093.html) | `BPGD-r0-6ab7183caf8bf093` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `BLPI` | **2 Games in 1 - Disney Principesse + Il Re Leone (Italy) (It+En,Fr,De,Es,It,Nl,Sv,Da)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BLPI-r0-6b821c8cf792f587.html) | `BLPI-r0-6b821c8cf792f587` | `78` | Joybus · MultiBoot |
| `AXPS` | [Pokemon - Edicion Zafiro (Spain) (Rev 1)](Pokemon-Edicion-Zafiro-AXPS) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXPS-r1-6b91637f07b902cf.html) | `AXPS-r1-6b91637f07b902cf` | `01` | Joybus · MultiBoot · 4P Link |
| `BICX` | **Incredibles, The (Europe) (Fr,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BICX-r0-6bdfd1638136c08e.html) | `BICX-r0-6bdfd1638136c08e` | `78` | Joybus · MultiBoot |
| `BHPE` | **Harry Potter - Quidditch World Cup (USA, Europe) (En,Fr,De,Es,It,Nl,Da)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BHPE-r0-6bfe1697ddf12438.html) | `BHPE-r0-6bfe1697ddf12438` | `69` | Joybus · MultiBoot |
| `BDZF` | **2 Games in 1 - Monstres & Cie + Le Monde de Nemo (France) (En,Fr,It+Fr,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BDZF-r0-6c7d14b432e621e0.html) | `BDZF-r0-6c7d14b432e621e0` | `78` | Joybus · MultiBoot |
| `B8AE` | **Crash Superpack - Crash Bandicoot 2 - N-Tranced + Crash Nitro Kart (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B8AE-r0-6c8d6d6b638c48bc.html) | `B8AE-r0-6c8d6d6b638c48bc` | `7D` | Joybus · MultiBoot · 4P Link |
| `BIOE` | **Bionicle (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BIOE-r0-6cd99f48817d590b.html) | `BIOE-r0-6cd99f48817d590b` | `78` | Joybus · MultiBoot · 4P Link |
| `BFFP` | **Final Fantasy I & II - Dawn of Souls (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BFFP-r0-6d13e8c0be823b59.html) | `BFFP-r0-6d13e8c0be823b59` | `01` | Joybus · MultiBoot |
| `BFWZ` | **2 Games in 1 - Finding Nemo + Finding Nemo - The Continuing Adventures (Europe) (Es,It+En,Es,It,Sv,Da)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BFWZ-r0-6d490728f51b181c.html) | `BFWZ-r0-6d490728f51b181c` | `78` | Joybus · MultiBoot · 4P Link |
| `B8CJ` | **Kingdom Hearts - Chain of Memories (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B8CJ-r0-6d659a3fe3c653ba.html) | `B8CJ-r0-6d659a3fe3c653ba` | `GD` | Joybus · MultiBoot · 4P Link |
| `BICD` | **Unglaublichen, Die (Germany)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BICD-r0-6e3443b2169005fa.html) | `BICD-r0-6e3443b2169005fa` | `78` | Joybus · MultiBoot |
| `B8PJ` | **Power Pro Kun Pocket 1, 2 (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B8PJ-r0-6e5830a7c3855462.html) | `B8PJ-r0-6e5830a7c3855462` | `CM` | Joybus · MultiBoot · 4P Link |
| `ALFE` | [Dragon Ball Z - The Legacy of Goku II (USA)](Dragon-Ball-Z-The-Legacy-of-Goku-II) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ALFE-r0-6e6c370c339ec917.html) | `ALFE-r0-6e6c370c339ec917` | `70` | Joybus · MultiBoot |
| `????` | **6e9f623a069b4cb8** | `` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `ADDJ` | [Diadroids World - Evil Teikoku no Yabou (Japan)](Diadroids-World-Evil-Teikoku-no-Yabou) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ADDJ-r0-6f11248fe4946628.html) | `ADDJ-r0-6f11248fe4946628` | `E5` | Joybus |
| `AE7Y` | **Fire Emblem (Europe) (En,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AE7Y-r0-6f2c30823ab02373.html) | `AE7Y-r0-6f2c30823ab02373` | `01` | Joybus · MultiBoot · 4P Link |
| `AKTJ` | [Hello Kitty Collection - Miracle Fashion Maker (Japan)](Hello-Kitty-Collection-Miracle-Fashion-Maker) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AKTJ-r0-6f3d81ae707aa797.html) | `AKTJ-r0-6f3d81ae707aa797` | `9C` | Joybus · MultiBoot |
| `AOBP` | **Asterix & Obelix - Bash Them All! (Europe) (En,Fr,De,Es,It,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AOBP-r0-6f54ab6ca7f23349.html) | `AOBP-r0-6f54ab6ca7f23349` | `70` | Joybus · MultiBoot · 4P Link |
| `AQ3E` | **SpongeBob SquarePants - Revenge of the Flying Dutchman (USA, Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AQ3E-r0-6f5b328b9a2fe157.html) | `AQ3E-r0-6f5b328b9a2fe157` | `78` | Joybus · MultiBoot |
| `B8CE` | [Kingdom Hearts - Chain of Memories (USA)](Kingdom-Hearts-Chain-of-Memories) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B8CE-r0-6f6e7b61bb7b6ef7.html) | `B8CE-r0-6f6e7b61bb7b6ef7` | `GD` | Joybus · MultiBoot · 4P Link |
| `????` | **701e354e60f3cf4d** | `` | `01` | Joybus |
| `BM3J` | **Mickey to Donald no Magical Quest 3 (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BM3J-r0-706d6fa533812525.html) | `BM3J-r0-706d6fa533812525` | `08` | Joybus · MultiBoot · 4P Link |
| `BOMJ` | **Bomberman Jetters - Game Collection (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BOMJ-r0-70a0aa8329a5d324.html) | `BOMJ-r0-70a0aa8329a5d324` | `18` | Joybus · MultiBoot · 4P Link |
| `AZWJ` | **Made in Wario (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AZWJ-r0-70af07c2518ca0d9.html) | `AZWJ-r0-70af07c2518ca0d9` | `01` | Joybus · MultiBoot |
| `BFNJ` | **Finding Nemo (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BFNJ-r0-70b4c544bbf35823.html) | `BFNJ-r0-70b4c544bbf35823` | `G2` | Joybus · MultiBoot |
| `B2MP` | [Shaman King - Master of Spirits 2 (Europe) (En,Fr,De)](Shaman-King-Master-of-Spirits-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B2MP-r0-71a634ec37b85bcc.html) | `B2MP-r0-71a634ec37b85bcc` | `A4` | Joybus · MultiBoot · 4P Link |
| `B2QP` | **Prince of Persia - The Sands of Time & Lara Croft Tomb Raider - The Prophecy (Europe) (En,Fr,De,Es,It,Nl+En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B2QP-r0-71c873f542a90c48.html) | `B2QP-r0-71c873f542a90c48` | `41` | Joybus · MultiBoot |
| `BMGF` | [Mario Golf - Advance Tour (France)](Mario-Golf-Advance-Tour-BMGF) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMGF-r0-71f355faf7c9fb64.html) | `BMGF-r0-71f355faf7c9fb64` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `BW4P` | **2 Games in 1 - Sonic Advance + Sonic Battle (Europe) (En,Ja,Fr,De,Es+En,Ja,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BW4P-r0-722668237af632f8.html) | `BW4P-r0-722668237af632f8` | `8P` | Joybus · MultiBoot · 4P Link |
| `BPRE` | [Pokemon - FireRed Version (USA, Europe) (Rev 1)](Pokemon-FireRed-Version-BPRE) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPRE-r1-729041b940afe031.html) | `BPRE-r1-729041b940afe031` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `AAWP` | **Contra Advance - The Alien Wars EX (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AAWP-r0-7292c8ad88c14163.html) | `AAWP-r0-7292c8ad88c14163` | `A4` | Joybus · MultiBoot · 4P Link |
| `PSAE` | **e-Reader (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/PSAE-r0-72bf37f887e896ad.html) | `PSAE-r0-72bf37f887e896ad` | `01` | Joybus · MultiBoot · 4P Link |
| `BZ3E` | [Megaman Zero 3 (USA) (Virtual Console)](Megaman-Zero-3-BZ3E) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZ3E-r0-732289427aaeb644.html) | `BZ3E-r0-732289427aaeb644` | `08` | Joybus · MultiBoot · 4P Link |
| `BDZD` | **2 Games in 1 - Die Monster AG + Findet Nemo (Germany)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BDZD-r0-73374c72b04c5fb8.html) | `BDZD-r0-73374c72b04c5fb8` | `78` | Joybus · MultiBoot |
| `TCHK` | [AGS Aging Cartridge (World) (v10.0) (Test Program)](AGB-Aging-Cartridge) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/TCHK-r49-736b5ef7e17633aa.html) | `TCHK-r49-736b5ef7e17633aa` | `01` | Joybus · 4P Link |
| `AHEJ` | **Bakuten Shoot Beyblade - Gekitou! Saikyou Blader (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AHEJ-r0-740dcfdaaa4f39f0.html) | `AHEJ-r0-740dcfdaaa4f39f0` | `18` | Joybus · MultiBoot · 4P Link |
| `AXPI` | [Pokemon - Versione Zaffiro (Italy)](Pokemon-Versione-Zaffiro-AXPI) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXPI-r0-74795c4301e02121.html) | `AXPI-r0-74795c4301e02121` | `01` | Joybus · MultiBoot · 4P Link |
| `BTOE` | **Tony Hawk's Underground (USA, Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BTOE-r0-74c7ac7cfdb488c1.html) | `BTOE-r0-74c7ac7cfdb488c1` | `52` | Joybus · MultiBoot |
| `B4WP` | **Megaman - Battle Network 4 - Red Sun (Europe) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B4WP-r0-74d14b187f5cdab5.html) | `B4WP-r0-74d14b187f5cdab5` | `08` | Joybus · MultiBoot · 4P Link |
| `A8DJ` | **Doubutsu-jima no Chobigurumi (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A8DJ-r0-756a546899a1fdf4.html) | `A8DJ-r0-756a546899a1fdf4` | `2N` | Joybus · MultiBoot · 4P Link |
| `AM6E` | **Mike Tyson Boxing (USA) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AM6E-r0-758f03f068830972.html) | `AM6E-r0-758f03f068830972` | `41` | Joybus · MultiBoot |
| `BGAJ` | **SD Gundam G Generation Advance (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BGAJ-r0-75f362524e1278a7.html) | `BGAJ-r0-75f362524e1278a7` | `B2` | Joybus · MultiBoot |
| `BCNP` | **Crash Nitro Kart (Europe) (En,Fr,De,Es,It,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BCNP-r0-7634554efcef8bb5.html) | `BCNP-r0-7634554efcef8bb5` | `7D` | Joybus · MultiBoot · 4P Link |
| `AVSE` | [Sword of Mana (USA, Australia)](Sword-of-Mana) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AVSE-r0-767d6139a8d5a9c7.html) | `AVSE-r0-767d6139a8d5a9c7` | `01` | Joybus · MultiBoot · 4P Link |
| `BM5P` | **Mario vs. Donkey Kong (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BM5P-r0-771ef10cbc0a0af9.html) | `BM5P-r0-771ef10cbc0a0af9` | `01` | Joybus · MultiBoot · 4P Link |
| `AUQP` | **Butt-Ugly Martians - B.K.M. Battles (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AUQP-r0-77b29a2d7ebc6d31.html) | `AUQP-r0-77b29a2d7ebc6d31` | `7D` | Joybus · MultiBoot |
| `BHUE` | **Horsez (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BHUE-r0-77bc5371c85b0363.html) | `BHUE-r0-77bc5371c85b0363` | `41` | Joybus |
| `BDZE` | **2 Games in 1 - Monsters, Inc. + Finding Nemo (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BDZE-r0-78266941da152537.html) | `BDZE-r0-78266941da152537` | `78` | Joybus · MultiBoot |
| `BLKP` | **Lion King, The (Europe) (En,Fr,De,Es,It,Nl,Sv,Da)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BLKP-r0-784850586e24e514.html) | `BLKP-r0-784850586e24e514` | `4Q` | Joybus · MultiBoot |
| `AYIE` | **Urban Yeti! (USA, Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AYIE-r0-78793c5cbf1d6209.html) | `AYIE-r0-78793c5cbf1d6209` | `5M` | Joybus · MultiBoot |
| `AP5P` | **Powerpuff Girls, The - Him and Seek (Europe) (En,Fr,De,Es)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AP5P-r0-78b83eb20f0434e6.html) | `AP5P-r0-78b83eb20f0434e6` | `6L` | Joybus · MultiBoot |
| `BPGE` | [Pokemon - LeafGreen Version (USA, Europe)](Pokemon-LeafGreen-Version-BPGE) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPGE-r0-78d310d557ceebc5.html) | `BPGE-r0-78d310d557ceebc5` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `B8MP` | **Mario Party Advance (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B8MP-r0-78d37038ba791be6.html) | `B8MP-r0-78d37038ba791be6` | `01` | Joybus · MultiBoot · 4P Link |
| `BXGP` | **2-in-1 Fun Pack - Shrek 2 + Madagascar (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BXGP-r0-79c791f2652057fc.html) | `BXGP-r0-79c791f2652057fc` | `52` | Joybus · MultiBoot |
| `BS3J` | **Simple 2960 Tomodachi Series Vol. 3 - The Itsudemo Puzzle - Massugu Soroete Straws (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BS3J-r0-79cb5b2c89f04d22.html) | `BS3J-r0-79cb5b2c89f04d22` | `G9` | Joybus · MultiBoot · 4P Link |
| `BKZI` | **Banjo-Kazooie - La Vendetta di Grunty (Italy)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BKZI-r0-79ccea79746f5134.html) | `BKZI-r0-79ccea79746f5134` | `78` | Joybus · MultiBoot |
| `BFWP` | **2 Games in 1 - Finding Nemo + Finding Nemo - The Continuing Adventures (Europe) (En+En,Es,It,Sv,Da)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BFWP-r0-7a29bd4eeff08975.html) | `BFWP-r0-7a29bd4eeff08975` | `78` | Joybus · MultiBoot · 4P Link |
| `AN7J` | **Famista Advance (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AN7J-r0-7a6aa90866b6b5e4.html) | `AN7J-r0-7a6aa90866b6b5e4` | `AF` | Joybus · MultiBoot · 4P Link |
| `BX5P` | **Rayman - 10th Anniversary (Europe) (En,Fr,De,Es,It,Nl,Sv,No,Da,Fi)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BX5P-r0-7adbd9a0fcac0946.html) | `BX5P-r0-7adbd9a0fcac0946` | `41` | Joybus · MultiBoot · 4P Link |
| `ADOJ` | **Domo-kun no Fushigi Television (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ADOJ-r0-7badea0627052261.html) | `ADOJ-r0-7badea0627052261` | `01` | Joybus · MultiBoot |
| `BPED` | [Pokemon - Smaragd-Edition (Germany)](Pokemon-Smaragd-Edition) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPED-r0-7c599c56849efeeb.html) | `BPED-r0-7c599c56849efeeb` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `BGKJ` | **Gegege no Kitarou - Kikiippatsu! Youkai Rettou (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BGKJ-r0-7c6c4806b637e632.html) | `BGKJ-r0-7c6c4806b637e632` | `A4` | Joybus · MultiBoot |
| `BDFP` | **2 Games in 1 - SpongeBob SquarePants - Revenge of the Flying Dutchman + SpongeBob SquarePants - SuperSponge (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BDFP-r0-7c6e76f8ac9167b1.html) | `BDFP-r0-7c6e76f8ac9167b1` | `78` | Joybus · MultiBoot |
| `AXDE` | **Mortal Kombat - Deadly Alliance (USA) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXDE-r0-7cd9b2d968e4746c.html) | `AXDE-r0-7cd9b2d968e4746c` | `5D` | Joybus · MultiBoot · 4P Link |
| `B8KP` | **Kirby & The Amazing Mirror (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B8KP-r0-7cfaae602e91ded2.html) | `B8KP-r0-7cfaae602e91ded2` | `01` | Joybus · MultiBoot · 4P Link |
| `BLFE` | **2 Games in 1 - Dragon Ball Z - The Legacy of Goku I & II (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BLFE-r0-7d1d76efc87df45d.html) | `BLFE-r0-7d1d76efc87df45d` | `70` | Joybus · MultiBoot |
| `BFIE` | **FIFA Soccer 2004 (USA, Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BFIE-r0-7d2499645581ef78.html) | `BFIE-r0-7d2499645581ef78` | `69` | Joybus · 4P Link |
| `BCAJ` | **Cars (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BCAJ-r0-7d6322b2d4e6fee7.html) | `BCAJ-r0-7d6322b2d4e6fee7` | `78` | Joybus · MultiBoot |
| `ARNJ` | **Neoromance Game - Harukanaru Toki no Naka de (Japan) (Rev 1)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ARNJ-r1-7d82a3da02e205b5.html) | `ARNJ-r1-7d82a3da02e205b5` | `C8` | Joybus · MultiBoot |
| `A6DJ` | **Disney Sports - Soccer (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A6DJ-r0-7df5a7e1a7aaae55.html) | `A6DJ-r0-7df5a7e1a7aaae55` | `A4` | Joybus · MultiBoot · 4P Link |
| `B4BP` | **Megaman - Battle Network 4 - Blue Moon (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B4BP-r0-7eb12321dd8af8d7.html) | `B4BP-r0-7eb12321dd8af8d7` | `08` | Joybus · MultiBoot · 4P Link |
| `AE7J` | **Fire Emblem - Rekka no Ken (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AE7J-r0-7ec691a7411864ab.html) | `AE7J-r0-7ec691a7411864ab` | `01` | Joybus · MultiBoot · 4P Link |
| `AGFI` | **Golden Sun - L'Era Perduta (Italy)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AGFI-r0-7f3fbb2ee3e49378.html) | `AGFI-r0-7f3fbb2ee3e49378` | `01` | Joybus · MultiBoot · 4P Link |
| `BSIE` | **Shrek 2 - Beg for Mercy (USA, Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BSIE-r0-7fe009a208fbe46c.html) | `BSIE-r0-7fe009a208fbe46c` | `52` | Joybus · MultiBoot |
| `????` | **7fe61b1db212c99f** | `` | `01` | Joybus · 4P Link |
| `BJ2E` | **High School Musical - Livin' the Dream (USA) (Beta)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BJ2E-r0-8000a7c8d1437fa3.html) | `BJ2E-r0-8000a7c8d1437fa3` | `ES` | Joybus · MultiBoot |
| `BE8P` | **Fire Emblem - The Sacred Stones (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BE8P-r0-80f94bf10da412e6.html) | `BE8P-r0-80f94bf10da412e6` | `01` | Joybus · MultiBoot · 4P Link |
| `BQ7P` | **Monster House (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BQ7P-r0-8110f704ea9727f4.html) | `BQ7P-r0-8110f704ea9727f4` | `78` | Joybus · MultiBoot · 4P Link |
| `B25X` | **Scooby-Doo! - Unmasked (Europe) (En,Fr)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B25X-r0-81128f94386db3da.html) | `B25X-r0-81128f94386db3da` | `78` | Joybus · MultiBoot · 4P Link |
| `AXPJ` | [Pocket Monsters - Sapphire (Japan) (Pokemon Box)](Pocket-Monsters-Sapphire-AXPJ-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXPJ-r0-812a0edaa5065fe1.html) | `AXPJ-r0-812a0edaa5065fe1` | `01` | Joybus · MultiBoot · 4P Link |
| `BSUX` | **Shark Tale (Europe) (Fr,De,Es)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BSUX-r0-815d75160b6dabc4.html) | `BSUX-r0-815d75160b6dabc4` | `52` | Joybus · MultiBoot |
| `A5TJ` | **Shin Megami Tensei II (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A5TJ-r0-819a6a19a40bfbe7.html) | `A5TJ-r0-819a6a19a40bfbe7` | `EB` | Joybus · MultiBoot · 4P Link |
| `BREJ` | **Riviera - Yakusoku no Chi Riviera (Japan) (Rev 1)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BREJ-r1-824af6ff84fd5cef.html) | `BREJ-r1-824af6ff84fd5cef` | `EP` | Joybus · MultiBoot · 4P Link |
| `BBRP` | **Brother Bear (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BBRP-r0-8253f5c877319b45.html) | `BBRP-r0-8253f5c877319b45` | `4Q` | Joybus · MultiBoot |
| `BVBJ` | [bit Generations - Dialhex (Japan) (En)](bit-Generations-Dialhex) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BVBJ-r0-82b75fe95d951e9e.html) | `BVBJ-r0-82b75fe95d951e9e` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `BK8J` | **Kappa no Kai-kata - Kaatan Daibouken! (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BK8J-r0-82c70e1a3bf5ed78.html) | `BK8J-r0-82c70e1a3bf5ed78` | `A4` | Joybus · MultiBoot · 4P Link |
| `BK3J` | **Cardcaptor Sakura - Sakura Card de Mini Game (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BK3J-r0-82f8f7aec276d481.html) | `BK3J-r0-82f8f7aec276d481` | `1Q` | Joybus · MultiBoot · 4P Link |
| `BMQP` | **Magical Quest 3 Starring Mickey & Donald (Europe) (En,Fr,De)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMQP-r0-8315a2ea7297124b.html) | `BMQP-r0-8315a2ea7297124b` | `08` | Joybus · MultiBoot · 4P Link |
| `AFEJ` | [Fire Emblem - Rekka no Ken (Japan) (Beta) (2003-02-06)](Fire-Emblem-Rekka-no-Ken) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AFEJ-r0-83e72b7a96c01253.html) | `AFEJ-r0-83e72b7a96c01253` | `01` | Joybus · MultiBoot · 4P Link |
| `B25E` | **Scooby-Doo! - Unmasked (USA) (En,Fr)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B25E-r0-841cfc2e5bd6ba40.html) | `B25E-r0-841cfc2e5bd6ba40` | `78` | Joybus · MultiBoot · 4P Link |
| `ASKJ` | **Sutakomi - Star Communicator (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ASKJ-r0-8431715720d40839.html) | `ASKJ-r0-8431715720d40839` | `EM` | Joybus · 4P Link |
| `B4BE` | **Megaman - Battle Network 4 - Blue Moon (USA) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B4BE-r0-8433737f03bd4420.html) | `B4BE-r0-8433737f03bd4420` | `08` | Joybus · MultiBoot · 4P Link |
| `BSHJ` | **Minna no Soft Series - Shanghai (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BSHJ-r0-847856193b87d520.html) | `BSHJ-r0-847856193b87d520` | `8N` | Joybus · MultiBoot |
| `BDZP` | **2 Games in 1 - Monsters, Inc. + Finding Nemo (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BDZP-r0-84af0879e26c5e15.html) | `BDZP-r0-84af0879e26c5e15` | `78` | Joybus · MultiBoot |
| `AMHP` | [Bomberman Max 2 - Blue Advance (Europe) (En,Fr,De)](Bomberman-Max-2-Blue-Advance) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AMHP-r0-84c73c0d0f0c68fe.html) | `AMHP-r0-84c73c0d0f0c68fe` | `7D` | Joybus · MultiBoot · 4P Link |
| `BUXD` | **Bibi und Tina - Ferien auf dem Martinshof (Germany) (Rev 1)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BUXD-r1-84def3d5152667cc.html) | `BUXD-r1-84def3d5152667cc` | `7K` | Joybus · 4P Link |
| `BMXE` | [Metroid - Zero Mission (USA) (Beta)](Metroid-Zero-Mission-BMXE-3) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMXE-r0-852b842ff6268285.html) | `BMXE-r0-852b842ff6268285` | `01` | Joybus · MultiBoot · 4P Link |
| `` | **85d79c92bb4a1da9** | `` | `` | Joybus · MultiBoot · 4P Link · UART |
| `BSPE` | [Spider-Man 2 (USA, Europe)](Spider-Man-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BSPE-r0-8643634f8923cb30.html) | `BSPE-r0-8643634f8923cb30` | `52` | Joybus · MultiBoot |
| `BJUX` | **Tak and the Power of Juju (Europe) (Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BJUX-r0-8657ddf732f6261a.html) | `BJUX-r0-8657ddf732f6261a` | `78` | Joybus · MultiBoot |
| `B25Y` | **Scooby-Doo! - Unmasked (Europe) (Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B25Y-r0-86ce5bb453af3c1b.html) | `B25Y-r0-86ce5bb453af3c1b` | `78` | Joybus · MultiBoot · 4P Link |
| `BMGI` | [Mario Golf - Advance Tour (Italy)](Mario-Golf-Advance-Tour-BMGI) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMGI-r0-86e8f9a3bdf8a55f.html) | `BMGI-r0-86e8f9a3bdf8a55f` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `AO4E` | **Tom Clancy's Splinter Cell (USA) (En,Fr,Es)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AO4E-r0-86f373f3790d116f.html) | `AO4E-r0-86f373f3790d116f` | `41` | Joybus · MultiBoot |
| `BWRE` | **World Reborn (USA) (Proto)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BWRE-r0-870a399fecdd3065.html) | `BWRE-r0-870a399fecdd3065` | `20` | Joybus · MultiBoot |
| `AY3E` | **Army Men - Turf Wars (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AY3E-r0-876b52a1a73e3a8e.html) | `AY3E-r0-876b52a1a73e3a8e` | `5H` | Joybus · MultiBoot · 4P Link |
| `BMXP` | [Metroid - Zero Mission (Europe) (En,Fr,De,Es,It) (Virtual Console)](Metroid-Zero-Mission-BMXP-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMXP-r0-87e37f07695b5593.html) | `BMXP-r0-87e37f07695b5593` | `01` | Joybus · MultiBoot · 4P Link |
| `AXDP` | **Mortal Kombat - Deadly Alliance (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXDP-r0-8822be14a830ca26.html) | `AXDP-r0-8822be14a830ca26` | `5D` | Joybus · MultiBoot · 4P Link |
| `BFWX` | **2 Games in 1 - Finding Nemo + Finding Nemo - The Continuing Adventures (Europe) (Fr,Nl+Fr,De,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BFWX-r0-88b8a6e1858e5144.html) | `BFWX-r0-88b8a6e1858e5144` | `78` | Joybus · MultiBoot · 4P Link |
| `AMVJ` | **Magical Vacation (Japan) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AMVJ-r0-88d427c44a20b19d.html) | `AMVJ-r0-88d427c44a20b19d` | `01` | Joybus · MultiBoot · 4P Link |
| `BFEE` | **Dogz - Fashion (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BFEE-r0-895d57f345bc28b4.html) | `BFEE-r0-895d57f345bc28b4` | `41` | Joybus · MultiBoot · 4P Link |
| `BKKJ` | **Minna no Shiiku Series - Boku no Kabuto, Kuwagata (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BKKJ-r0-899af1f3cdc306e7.html) | `BKKJ-r0-899af1f3cdc306e7` | `BL` | Joybus · MultiBoot · 4P Link |
| `U32P` | [Boktai 2 - Solar Boy Django (Europe) (En,Fr,De,Es,It)](Boktai-2-Solar-Boy-Django) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/U32P-r0-8a8cc80b597fa30f.html) | `U32P-r0-8a8cc80b597fa30f` | `A4` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `AZME` | **Muppets, The - On with the Show! (USA, Europe) (En,Fr,De,Es,It,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AZME-r0-8b7a77482e172e4f.html) | `AZME-r0-8b7a77482e172e4f` | `6S` | Joybus · MultiBoot |
| `BSZX` | **2 Games in 1 - SpongeBob SquarePants - SuperSponge + SpongeBob SquarePants - Battle for Bikini Bottom (Europe) (En+En,Fr,De)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BSZX-r0-8c1fe6710809b1ad.html) | `BSZX-r0-8c1fe6710809b1ad` | `78` | Joybus · MultiBoot |
| `AWUE` | **Sabre Wulf (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AWUE-r0-8cbe1baf21ac9463.html) | `AWUE-r0-8cbe1baf21ac9463` | `78` | Joybus · MultiBoot |
| `AAWJ` | **Contra Hard Spirits (Japan) (En) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AAWJ-r0-8d9ec2c56107e7d7.html) | `AAWJ-r0-8d9ec2c56107e7d7` | `EM` | Joybus · MultiBoot · 4P Link |
| `BMGD` | [Mario Golf - Advance Tour (Germany)](Mario-Golf-Advance-Tour) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMGD-r0-8e15ea4a1134c291.html) | `BMGD-r0-8e15ea4a1134c291` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `AHNP` | **Spy Hunter (Europe) (En,Ja,Fr,De,Es)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AHNP-r0-8ec24e1fe74fac50.html) | `AHNP-r0-8ec24e1fe74fac50` | `5D` | Joybus · MultiBoot · 4P Link |
| `AH8E` | **Hot Wheels - Velocity X (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AH8E-r0-8ed33b088d3c1df5.html) | `AH8E-r0-8ed33b088d3c1df5` | `78` | Joybus · MultiBoot |
| `BWBS` | **2 Games in 1 - Disney Princesas + Hermano Oso (Spain) (Es+En,Fr,De,Es,It,Nl,Sv,Da)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BWBS-r0-8f8cdce43e7ad347.html) | `BWBS-r0-8f8cdce43e7ad347` | `78` | Joybus · MultiBoot |
| `AGFF` | **Golden Sun - L'Age Perdu (France)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AGFF-r0-8f9a854618332d4a.html) | `AGFF-r0-8f9a854618332d4a` | `01` | Joybus · MultiBoot · 4P Link |
| `AVDJ` | **Legend of Dynamic - Goushouden - Houkai no Rondo (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AVDJ-r0-8fdfa4bf01581dcd.html) | `AVDJ-r0-8fdfa4bf01581dcd` | `D9` | Joybus · MultiBoot |
| `????` | **91402c881595a39b** | `` | `01` | Joybus · MultiBoot · 4P Link |
| `BD2J` | **Duel Masters 2 - Invincible Advance (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BD2J-r0-915fada793849b6b.html) | `BD2J-r0-915fada793849b6b` | `A7` | Joybus · MultiBoot |
| `A5DE` | [Disney Sports - Snowboarding (USA)](Disney-Sports-Snowboarding) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A5DE-r0-919f99362d732528.html) | `A5DE-r0-919f99362d732528` | `A4` | Joybus · MultiBoot · 4P Link |
| `BGZE` | **Madagascar (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BGZE-r0-91ad85e8582f3a78.html) | `BGZE-r0-91ad85e8582f3a78` | `52` | Joybus · MultiBoot |
| `AFBE` | **Frogger's Adventures 2 - The Lost Wand (USA) (En,Es)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AFBE-r0-91cbe813cb96506e.html) | `AFBE-r0-91cbe813cb96506e` | `A4` | Joybus · MultiBoot · 4P Link |
| `BIND` | **2 Games in 1 - Findet Nemo + Die Unglaublichen (Germany)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BIND-r0-921696a0c5f7b184.html) | `BIND-r0-921696a0c5f7b184` | `78` | Joybus · MultiBoot |
| `BS8J` | **Spyro Advance - Wakuwaku Tomodachi Daisakusen! (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BS8J-r0-92de2441d9ec0bac.html) | `BS8J-r0-92de2441d9ec0bac` | `7D` | Joybus · MultiBoot · 4P Link |
| `ASIE` | [Sims, The - Bustin' Out (USA, Europe) (En,Fr,De,Es,It,Nl)](Sims-The-Bustin-Out) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ASIE-r0-92ead9ff9467dbc2.html) | `ASIE-r0-92ead9ff9467dbc2` | `69` | Joybus · MultiBoot · 4P Link |
| `AXPD` | [Pokemon - Saphir-Edition (Germany)](Pokemon-Saphir-Edition-AXPD) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXPD-r0-93273046f4a89990.html) | `AXPD-r0-93273046f4a89990` | `01` | Joybus · MultiBoot · 4P Link |
| `????` | **9333d687cb16e4fc** | `` | `01` | Joybus · MultiBoot |
| `BD5J` | **Duel Masters 2 - Kirifuda Shoubu Ver. (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BD5J-r0-938d3c96df6d8493.html) | `BD5J-r0-938d3c96df6d8493` | `A7` | Joybus · MultiBoot |
| `AMMJ` | **Momotarou Matsuri (Japan) (Rev 1)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AMMJ-r1-938fa27a934ac3f4.html) | `AMMJ-r1-938fa27a934ac3f4` | `18` | Joybus · MultiBoot |
| `AS3E` | **Kelly Slater's Pro Surfer (USA, Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AS3E-r0-93be76156f5c3cde.html) | `AS3E-r0-93be76156f5c3cde` | `52` | Joybus · MultiBoot · 4P Link |
| `B44P` | **3 Games in 1 - Rugrats - I Gotta Go Party + SpongeBob SquarePants - SuperSponge + Tak and the Power of Juju (Europe) (En+En+En,Fr,De)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B44P-r0-94138b8747e2495b.html) | `B44P-r0-94138b8747e2495b` | `78` | Joybus · MultiBoot · 4P Link |
| `BNDE` | **Codename - Kids Next Door - Operation S.O.D.A. (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BNDE-r0-9462aa17c8e9c5e4.html) | `BNDE-r0-9462aa17c8e9c5e4` | `54` | Joybus · MultiBoot |
| `AIAE` | **Ice Age (USA) (En,Fr,Es)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AIAE-r0-94acd89a91a9b8a9.html) | `AIAE-r0-94acd89a91a9b8a9` | `41` | Joybus · MultiBoot |
| `A84J` | **Tottoko Hamutarou 4 - Nijiiro Daikoushin Dechu (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A84J-r0-94fe1a5a479f0720.html) | `A84J-r0-94fe1a5a479f0720` | `01` | Joybus · MultiBoot |
| `AHRE` | [Harry Potter and the Sorcerer's Stone (USA, Europe) (En,Fr,De,Es,It,Nl,Pt,Sv,No,Da)](Harry-Potter-and-the-Sorcerers-Stone) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AHRE-r0-9532eeccbeeb09e3.html) | `AHRE-r0-9532eeccbeeb09e3` | `69` | Joybus · MultiBoot |
| `BMGU` | [Mario Golf - Advance Tour (Australia)](Mario-Golf-Advance-Tour-BMGU) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMGU-r0-95549077594083a8.html) | `BMGU-r0-95549077594083a8` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `BI3I` | **Spider-Man 3 (Italy)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BI3I-r0-9566f981321c0a5c.html) | `BI3I-r0-9566f981321c0a5c` | `52` | Joybus · MultiBoot |
| `ASWX` | **Star Wars - Jedi Power Battles (Europe) (En,Fr,De,Es)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ASWX-r0-957a93d321302b29.html) | `ASWX-r0-957a93d321302b29` | `78` | Joybus · MultiBoot |
| `V49E` | [Drill Dozer (USA)](Drill-Dozer) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/V49E-r0-95b8a2b69103dcbc.html) | `V49E-r0-95b8a2b69103dcbc` | `01` | Joybus · MultiBoot · 4P Link |
| `AIAP` | **Ice Age (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AIAP-r0-95eda9f84b3aeace.html) | `AIAP-r0-95eda9f84b3aeace` | `41` | Joybus · MultiBoot |
| `BD4E` | [Crash Bandicoot Purple - Ripto's Rampage (USA) (Rev 1)](Crash-Bandicoot-Purple-Riptos-Rampage) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BD4E-r1-9600098f85758fe3.html) | `BD4E-r1-9600098f85758fe3` | `7D` | Joybus · MultiBoot · 4P Link |
| `BMMP` | **Scooby-Doo! - Mystery Mayhem (Europe) (En,Fr,De)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMMP-r0-967193006c196f1d.html) | `BMMP-r0-967193006c196f1d` | `78` | Joybus · MultiBoot |
| `AZIE` | **Finding Nemo (USA, Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AZIE-r0-96781106c023ec6f.html) | `AZIE-r0-96781106c023ec6f` | `78` | Joybus · MultiBoot |
| `AXVF` | [Pokemon - Version Rubis (France) (Rev 1)](Pokemon-Version-Rubis-AXVF) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXVF-r1-9678645ca67932a4.html) | `AXVF-r1-9678645ca67932a4` | `01` | Joybus · MultiBoot · 4P Link |
| `AMTE` | [Metroid Fusion (USA) (Virtual Console)](Metroid-Fusion) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AMTE-r0-96a41f24aabd4ec9.html) | `AMTE-r0-96a41f24aabd4ec9` | `01` | Joybus · MultiBoot |
| `AEXJ` | **King of Fighters EX 2, The - Howling Blood (Japan) (Rev 1)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AEXJ-r1-96d094ab2dfe293f.html) | `AEXJ-r1-96d094ab2dfe293f` | `9N` | Joybus · MultiBoot |
| `AMHJ` | **Bomberman Max 2 - Bomberman Version (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AMHJ-r0-971be60d8cd34099.html) | `AMHJ-r0-971be60d8cd34099` | `18` | Joybus · MultiBoot · 4P Link |
| `AHWE` | **Hot Wheels - Burnin' Rubber (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AHWE-r0-9737fccc9982dcf2.html) | `AHWE-r0-9737fccc9982dcf2` | `78` | Joybus · MultiBoot · 4P Link |
| `BSTE` | [Spyro Orange - The Cortex Conspiracy (USA) (Rev 1)](Spyro-Orange-The-Cortex-Conspiracy) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BSTE-r1-974ff2bab4e5d7d2.html) | `BSTE-r1-974ff2bab4e5d7d2` | `7D` | Joybus · MultiBoot · 4P Link |
| `BE8J` | **Fire Emblem - Seima no Kouseki (Japan) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BE8J-r0-9901c7f03f413532.html) | `BE8J-r0-9901c7f03f413532` | `01` | Joybus · MultiBoot · 4P Link |
| `AGFD` | [Golden Sun - Die Vergessene Epoche (Germany)](Golden-Sun-Die-Vergessene-Epoche) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AGFD-r0-993cfc34b6b28f6a.html) | `AGFD-r0-993cfc34b6b28f6a` | `01` | Joybus · MultiBoot · 4P Link |
| `B8ME` | [Mario Party Advance (USA)](Mario-Party-Advance) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B8ME-r0-9966220a787c51f6.html) | `B8ME-r0-9966220a787c51f6` | `01` | Joybus · MultiBoot · 4P Link |
| `BWUD` | **Wilden Fussball-Kerle, Die - Entscheidung im Teufelstopf (Germany)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BWUD-r0-99ff28f3e2b352df.html) | `BWUD-r0-99ff28f3e2b352df` | `7K` | Joybus · 4P Link |
| `BPSJ` | **Cinnamoroll - Koko ni Iru yo (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPSJ-r0-9a677452e232f7e8.html) | `BPSJ-r0-9a677452e232f7e8` | `9C` | Joybus · MultiBoot · 4P Link |
| `BI3F` | **Spider-Man 3 (France)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BI3F-r0-9a6d145e92b69974.html) | `BI3F-r0-9a6d145e92b69974` | `52` | Joybus · MultiBoot |
| `AFBP` | **Frogger's Adventures 2 - The Lost Wand (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AFBP-r0-9a800c31772b0887.html) | `AFBP-r0-9a800c31772b0887` | `A4` | Joybus · MultiBoot · 4P Link |
| `AZUE` | **Street Fighter Alpha 3 (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AZUE-r0-9b2170fc6b440a7c.html) | `AZUE-r0-9b2170fc6b440a7c` | `08` | Joybus · MultiBoot · 4P Link |
| `AEXE` | **King of Fighters EX 2, The - Howling Blood (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AEXE-r0-9b5c8a6d949dfc00.html) | `AEXE-r0-9b5c8a6d949dfc00` | `51` | Joybus · MultiBoot |
| `BZTE` | **VeggieTales - LarryBoy and the Bad Apple (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZTE-r0-9bb14a7ea8e89bf8.html) | `BZTE-r0-9bb14a7ea8e89bf8` | `4Z` | Joybus |
| `AVSY` | **Sword of Mana (Europe) (Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AVSY-r0-9bc8fc44116b8a5a.html) | `AVSY-r0-9bc8fc44116b8a5a` | `01` | Joybus · MultiBoot · 4P Link |
| `BREE` | **Riviera - The Promised Land (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BREE-r0-9c11c7c147eed526.html) | `BREE-r0-9c11c7c147eed526` | `EB` | Joybus · MultiBoot · 4P Link |
| `AGBJ` | **Wild Thornberrys Movie, The (USA, Europe) (Beta)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AGBJ-r0-9c60e94a712b141a.html) | `AGBJ-r0-9c60e94a712b141a` | `01` | Joybus · MultiBoot · 4P Link |
| `????` | **9cbac31f7ed968d9** | `` | `01` | Joybus · MultiBoot |
| `AZJP` | **Dragon Ball Z - Supersonic Warriors (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AZJP-r0-9d41a69d263fdbde.html) | `AZJP-r0-9d41a69d263fdbde` | `B2` | Joybus · MultiBoot · 4P Link |
| `BTQJ` | **Tantei Gakuen Q - Meitantei wa Kimi da! (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BTQJ-r0-9d74c0129cc7f488.html) | `BTQJ-r0-9d74c0129cc7f488` | `A4` | Joybus · MultiBoot · 4P Link |
| `A4NJ` | **Bokujou Monogatari - Mineral Town no Nakama-tachi (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A4NJ-r0-9d82f8d67714d84d.html) | `A4NJ-r0-9d82f8d67714d84d` | `99` | Joybus · MultiBoot |
| `AN8E` | **Tales of Phantasia (USA, Australia)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AN8E-r0-9df35c5abfadf2d1.html) | `AN8E-r0-9df35c5abfadf2d1` | `01` | Joybus · MultiBoot |
| `????` | **9eac81ade75cd7ea** | `` | `01` | Joybus · MultiBoot · 4P Link |
| `A8DJ` | **Doubutsu-jima no Chobigurumi (Japan) (Rev 1)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A8DJ-r1-9ec7a31b40d441ec.html) | `A8DJ-r1-9ec7a31b40d441ec` | `2N` | Joybus · MultiBoot · 4P Link |
| `AGRE` | **ESPN Final Round Golf 2002 (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AGRE-r0-9f3d1c31958c19a8.html) | `AGRE-r0-9f3d1c31958c19a8` | `A4` | Joybus · MultiBoot · 4P Link |
| `BN2E` | **Naruto - Ninja Council 2 (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BN2E-r0-9faf9865da9f5d98.html) | `BN2E-r0-9faf9865da9f5d98` | `DA` | Joybus · MultiBoot · 4P Link |
| `AMTP` | [Metroid Fusion (Europe) (En,Fr,De,Es,It)](Metroid-Fusion-AMTP) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AMTP-r0-a024ef6fa8ff1944.html) | `AMTP-r0-a024ef6fa8ff1944` | `01` | Joybus · MultiBoot |
| `BE8E` | [Fire Emblem - The Sacred Stones (USA) (Virtual Console)](Fire-Emblem-The-Sacred-Stones) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BE8E-r0-a106b01154fd72e9.html) | `BE8E-r0-a106b01154fd72e9` | `01` | Joybus · MultiBoot · 4P Link |
| `B35P` | **Strawberry Shortcake - Ice Cream Island - Riding Camp (Europe) (En,Fr,De,Es,It,Nl,Pt,Da) (Rev 1)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B35P-r1-a11f69724f36981c.html) | `B35P-r1-a11f69724f36981c` | `FK` | Joybus · MultiBoot · 4P Link |
| `AMOJ` | **EX Monopoly (Japan) (Rev 1)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AMOJ-r1-a12637951daa55b6.html) | `AMOJ-r1-a12637951daa55b6` | `A7` | Joybus · MultiBoot · 4P Link |
| `B2DJ` | **Super Donkey Kong 2 (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B2DJ-r0-a12dd5a0933e051a.html) | `B2DJ-r0-a12dd5a0933e051a` | `01` | Joybus · MultiBoot · 4P Link |
| `BY6J` | **Yu-Gi-Oh! Duel Monsters Expert 2006 (Japan) (En,Ja,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BY6J-r0-a14ff3d2f0cd14ca.html) | `BY6J-r0-a14ff3d2f0cd14ca` | `A4` | Joybus · MultiBoot · 4P Link |
| `BXGE` | **2-in-1 Fun Pack - Shrek 2 + Madagascar (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BXGE-r0-a175113ea14290f2.html) | `BXGE-r0-a175113ea14290f2` | `52` | Joybus · MultiBoot |
| `????` | **a2361ec17eda1d09** | `` | `01` | Joybus · MultiBoot · 4P Link |
| `AUSJ` | **From TV Animation One Piece - Mezase! King of Berry (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AUSJ-r0-a26fb2c5622fb567.html) | `AUSJ-r0-a26fb2c5622fb567` | `D9` | Joybus · MultiBoot · 4P Link |
| `BCNE` | **Crash Nitro Kart (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BCNE-r0-a280a04d6796030c.html) | `BCNE-r0-a280a04d6796030c` | `7D` | Joybus · MultiBoot · 4P Link |
| `ATWY` | **Tetris Worlds (Europe) (En,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ATWY-r0-a285b318071118b1.html) | `ATWY-r0-a285b318071118b1` | `78` | Joybus · MultiBoot · 4P Link |
| `B8CP` | **Kingdom Hearts - Chain of Memories (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B8CP-r0-a28761aff292e7f7.html) | `B8CP-r0-a28761aff292e7f7` | `GD` | Joybus · MultiBoot · 4P Link |
| `    ` | **a2ef04e82bc0ae12** | `` | `70` | Joybus · MultiBoot · 4P Link |
| `AMVJ` | **Magical Vacation (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AMVJ-r0-a3209cc16050f458.html) | `AMVJ-r0-a3209cc16050f458` | `01` | Joybus · MultiBoot · 4P Link |
| `BT5F` | **2 Jeux en 1 - Titeuf - Ze Gag Machine + Titeuf - Mega Compet (France)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BT5F-r0-a3c35b4b690aeeb8.html) | `BT5F-r0-a3c35b4b690aeeb8` | `70` | Joybus · MultiBoot |
| `AKMJ` | **Kiwame Mahjong Deluxe - Mirai Senshi 21 (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AKMJ-r0-a41265f2a5c779fb.html) | `AKMJ-r0-a41265f2a5c779fb` | `E7` | Joybus · MultiBoot · 4P Link |
| `BMGP` | [Mario Golf - Advance Tour (Europe)](Mario-Golf-Advance-Tour-BMGP-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMGP-r0-a419aba177fb5497.html) | `BMGP-r0-a419aba177fb5497` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `ASNB` | [All-Star Baseball 2004 (USA) (Beta 1)](All-Star-Baseball-2004) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ASNB-r0-a4a8ab7e5d7f0bd9.html) | `ASNB-r0-a4a8ab7e5d7f0bd9` | `51` | Joybus · MultiBoot · 4P Link |
| `BINP` | **2 Games in 1 - Finding Nemo + The Incredibles (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BINP-r0-a50c8a3715fd59e4.html) | `BINP-r0-a50c8a3715fd59e4` | `78` | Joybus · MultiBoot |
| `ALFP` | [Dragon Ball Z - The Legacy of Goku II (Europe) (En,Fr,De,Es,It)](Dragon-Ball-Z-The-Legacy-of-Goku-II-ALFP) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ALFP-r0-a51382a23fbfba42.html) | `ALFP-r0-a51382a23fbfba42` | `70` | Joybus · MultiBoot |
| `AMTE` | [Metroid Fusion (USA)](Metroid-Fusion) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AMTE-r0-a56ce3d7f8f3f4f4.html) | `AMTE-r0-a56ce3d7f8f3f4f4` | `01` | Joybus · MultiBoot |
| `BMDE` | **Madden NFL 2004 (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMDE-r0-a5a607535a377b55.html) | `BMDE-r0-a5a607535a377b55` | `69` | Joybus · MultiBoot · 4P Link |
| `BSOE` | **Shaman King - Master of Spirits (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BSOE-r0-a5b7419577ac8ad3.html) | `BSOE-r0-a5b7419577ac8ad3` | `A4` | Joybus · 4P Link |
| `TCHK` | [AGS Aging Cartridge (World) (Rev 3) (v9.0) (Test Program)](AGB-Aging-Cartridge) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/TCHK-r48-a5dac843f942d397.html) | `TCHK-r48-a5dac843f942d397` | `01` | Joybus · 4P Link |
| `BPYP` | **Prince of Persia - The Sands of Time (Europe) (En,Fr,De,Es,It,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPYP-r0-a6295f3a42565c72.html) | `BPYP-r0-a6295f3a42565c72` | `41` | Joybus · MultiBoot |
| `BG2J` | **Kessaku Sen! - Ganbare Goemon 1, 2 - Yuki Hime to Magginesu (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BG2J-r0-a65353d79f9e4025.html) | `BG2J-r0-a65353d79f9e4025` | `A4` | Joybus · MultiBoot |
| `BH7P` | **Over the Hedge - Hammy Goes Nuts! (Europe) (En,Fr,De,Es,It,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BH7P-r0-a655bc5c7205d893.html) | `BH7P-r0-a655bc5c7205d893` | `52` | Joybus · MultiBoot |
| `BD7E` | **Proud Family, The (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BD7E-r0-a6cc051d81981e7b.html) | `BD7E-r0-a6cc051d81981e7b` | `4Q` | Joybus · MultiBoot · 4P Link |
| `B6JJ` | **Super Robot Taisen J (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B6JJ-r0-a6d5e22f0e937865.html) | `B6JJ-r0-a6d5e22f0e937865` | `D9` | Joybus · MultiBoot |
| `AXVJ` | [Pocket Monsters - Ruby (Japan) (Rev 1)](Pocket-Monsters-Ruby-AXVJ-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXVJ-r1-a7ea012b67a27da2.html) | `AXVJ-r1-a7ea012b67a27da2` | `01` | Joybus · MultiBoot · 4P Link |
| `AZWE` | **WarioWare, Inc. - Mega Microgame$! (USA) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AZWE-r0-a836d34a1661474a.html) | `AZWE-r0-a836d34a1661474a` | `01` | Joybus · MultiBoot |
| `BFQE` | **Mazes of Fate (USA) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BFQE-r0-a8d60b646efc1ac3.html) | `BFQE-r0-a8d60b646efc1ac3` | `GG` | Joybus |
| `AN9J` | **Tales of the World - Narikiri Dungeon 2 (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AN9J-r0-a92c0f6dbb5c013b.html) | `AN9J-r0-a92c0f6dbb5c013b` | `AF` | Joybus · MultiBoot · 4P Link |
| `A8RJ` | **Tennis no Ouji-sama 2003 - Passion Red (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A8RJ-r0-a963094427ad0c2c.html) | `A8RJ-r0-a963094427ad0c2c` | `A4` | Joybus · MultiBoot · 4P Link |
| `BTDJ` | **Poke Inu (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BTDJ-r0-a9d4e9a0ac5c9d00.html) | `BTDJ-r0-a9d4e9a0ac5c9d00` | `2L` | Joybus · MultiBoot · 4P Link |
| `BPEE` | [Pokemon - Emerald Version (USA, Europe)](Pokemon-Emerald-Version) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPEE-r0-a9dec84dfe7f62ab.html) | `BPEE-r0-a9dec84dfe7f62ab` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `BLPS` | **2 Games in 1 - Disney Princesas + El Rey Leon (Spain) (Es+En,Fr,De,Es,It,Nl,Sv,Da)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BLPS-r0-a9f47f6eb0368c8b.html) | `BLPS-r0-a9f47f6eb0368c8b` | `78` | Joybus · MultiBoot |
| `BI3P` | **Spider-Man 3 (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BI3P-r0-a9fdeec6cf8a9ba6.html) | `BI3P-r0-a9fdeec6cf8a9ba6` | `52` | Joybus · MultiBoot |
| `BZPE` | **2 Games in One! - Dr. Mario + Puzzle League (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZPE-r0-aa5326dd9110b330.html) | `BZPE-r0-aa5326dd9110b330` | `01` | Joybus · MultiBoot · 4P Link |
| `AO4P` | **Tom Clancy's Splinter Cell (Europe) (En,Fr,De,Es,It,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AO4P-r0-aa8d89a89e5c827e.html) | `AO4P-r0-aa8d89a89e5c827e` | `41` | Joybus · MultiBoot |
| `U3IE` | [Boktai - The Sun Is in Your Hand (USA)](Boktai-The-Sun-Is-in-Your-Hand-U3IE) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/U3IE-r0-aad4eaf0b3ab9f80.html) | `U3IE-r0-aad4eaf0b3ab9f80` | `A4` | Joybus · MultiBoot · 4P Link |
| `BPRS` | [Pokemon - Edicion Rojo Fuego (Spain)](Pokemon-Edicion-Rojo-Fuego) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPRS-r0-ab696c065639e4d7.html) | `BPRS-r0-ab696c065639e4d7` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `BMXE` | [Metroid - Zero Mission (USA) (Virtual Console)](Metroid-Zero-Mission-BMXE-3) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMXE-r0-ac4dd992dbad8823.html) | `BMXE-r0-ac4dd992dbad8823` | `01` | Joybus · MultiBoot · 4P Link |
| `AAJJ` | **Shin Kisekae Monogatari (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AAJJ-r0-ac88a68928f54923.html) | `AAJJ-r0-ac88a68928f54923` | `99` | Joybus · MultiBoot · 4P Link |
| `BZ3J` | **Rockman Zero 3 (Japan) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZ3J-r0-ad100d0f73dce570.html) | `BZ3J-r0-ad100d0f73dce570` | `08` | Joybus · MultiBoot · 4P Link |
| `B24E` | [Pokemon Mystery Dungeon - Red Rescue Team (USA, Australia)](Pokemon-Mystery-Dungeon-Red-Rescue-Team) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B24E-r0-ad316814c77ed083.html) | `B24E-r0-ad316814c77ed083` | `01` | Joybus · MultiBoot |
| `BPRI` | [Pokemon - Versione Rosso Fuoco (Italy)](Pokemon-Versione-Rosso-Fuoco) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPRI-r0-ad52b593ef0c7439.html) | `BPRI-r0-ad52b593ef0c7439` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `A4DE` | **Disney Sports - Skateboarding (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A4DE-r0-ad64cff510dd8592.html) | `A4DE-r0-ad64cff510dd8592` | `A4` | Joybus · MultiBoot · 4P Link |
| `BMXC` | [Miteluode - Lingdian Renwu (China)](Miteluode-Lingdian-Renwu) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMXC-r0-ad8e6ead0494162b.html) | `BMXC-r0-ad8e6ead0494162b` | `01` | Joybus · MultiBoot · 4P Link |
| `A4WJ` | **Gachasute! Dino Device 2 - Phoenix (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A4WJ-r0-ada4eb8d385673d4.html) | `A4WJ-r0-ada4eb8d385673d4` | `2N` | Joybus · MultiBoot · 4P Link |
| `BUXD` | **Bibi und Tina - Ferien auf dem Martinshof (Germany)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BUXD-r0-ae1ee0d8a25dd523.html) | `BUXD-r0-ae1ee0d8a25dd523` | `7K` | Joybus · 4P Link |
| `BGNJ` | **Kidou Senshi Gundam Seed - Tomo to Kimi to Koko de. (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BGNJ-r0-ae8226e3f7578022.html) | `BGNJ-r0-ae8226e3f7578022` | `B2` | Joybus · MultiBoot |
| `BBRE` | [Brother Bear (USA)](Brother-Bear) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BBRE-r0-aebaac20a98b6ba8.html) | `BBRE-r0-aebaac20a98b6ba8` | `4Q` | Joybus · MultiBoot |
| `BDZI` | **2 Games in 1 - Monsters & Co. + Alla Ricerca di Nemo (Italy) (En,Fr,It+Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BDZI-r0-aecac5b276f2d42c.html) | `BDZI-r0-aecac5b276f2d42c` | `78` | Joybus · MultiBoot |
| `BJPP` | **Harry Potter Collection (Europe) (En,Fr,De,Es,It,Nl,Pt,Sv,No,Da)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BJPP-r0-af054fb2e9bc1769.html) | `BJPP-r0-af054fb2e9bc1769` | `69` | Joybus · MultiBoot |
| `BRAP` | [Racing Gears Advance (Europe) (En,Fr,De,Es,It)](Racing-Gears-Advance) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BRAP-r0-af12ef0d39364078.html) | `BRAP-r0-af12ef0d39364078` | `7J` | Joybus · MultiBoot · 4P Link |
| `B3HP` | [Shrek the Third (Europe) (En,Fr,De,Es,It,Nl)](Shrek-the-Third) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B3HP-r0-af16c5e72fbb47d2.html) | `B3HP-r0-af16c5e72fbb47d2` | `52` | Joybus · MultiBoot |
| `ANTJ` | **Nihon Pro Mahjong Renmei Kounin - Tetsuman Advance - Menkyo Kaiden Series (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ANTJ-r0-af5e54b257d43516.html) | `ANTJ-r0-af5e54b257d43516` | `D6` | Joybus · MultiBoot · 4P Link |
| `A88E` | [Mario & Luigi - Superstar Saga (USA)](Mario-and-Luigi-Superstar-Saga) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A88E-r0-af9066e7eacdab91.html) | `A88E-r0-af9066e7eacdab91` | `01` | Joybus · MultiBoot · 4P Link |
| `BLVJ` | [Legendz - Sign of Nekuromu (Japan)](Legendz-Sign-of-Nekuromu) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BLVJ-r0-aff1d97032fa2a92.html) | `BLVJ-r0-aff1d97032fa2a92` | `B2` | Joybus · MultiBoot · 4P Link |
| `BF5E` | **FIFA Soccer 2005 (USA, Europe) (En,Fr,De,Es,It,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BF5E-r0-affcf268f0c3dd0b.html) | `BF5E-r0-affcf268f0c3dd0b` | `69` | Joybus · 4P Link |
| `AXVS` | [Pokemon - Edicion Rubi (Spain)](Pokemon-Edicion-Rubi-AXVS) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXVS-r0-b03c3d0230889a40.html) | `AXVS-r0-b03c3d0230889a40` | `01` | Joybus · MultiBoot · 4P Link |
| `B4WE` | [Megaman - Battle Network 4 - Red Sun (USA)](Megaman-Battle-Network-4-Red-Sun-B4WE) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B4WE-r0-b04adfca9cae47fc.html) | `B4WE-r0-b04adfca9cae47fc` | `08` | Joybus · MultiBoot · 4P Link |
| `BM7E` | **Madagascar - Operation Penguin (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BM7E-r0-b0cece80fc4620bf.html) | `BM7E-r0-b0cece80fc4620bf` | `52` | Joybus · MultiBoot |
| `BJUE` | **Tak and the Power of Juju (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BJUE-r0-b1dea3c30fd2d2d3.html) | `BJUE-r0-b1dea3c30fd2d2d3` | `78` | Joybus · MultiBoot |
| `AU3P` | **Moorhen 3 - The Chicken Chase! (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AU3P-r0-b1e7bb69c49fa798.html) | `AU3P-r0-b1e7bb69c49fa798` | `41` | Joybus · MultiBoot |
| `BXHE` | **2-in-1 Fun Pack - Shrek 2 + Madagascar - Operation Penguin (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BXHE-r0-b294107e0256048a.html) | `BXHE-r0-b294107e0256048a` | `52` | Joybus · MultiBoot |
| `BEIE` | [Little Einsteins (USA)](Little-Einsteins) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BEIE-r0-b2d41d3f6d9adbe5.html) | `BEIE-r0-b2d41d3f6d9adbe5` | `4Q` | Joybus · MultiBoot · 4P Link |
| `BZRE` | **Enchanted - Once Upon Andalasia (USA) (En,Fr)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZRE-r0-b2ea80624f0f5d97.html) | `BZRE-r0-b2ea80624f0f5d97` | `4Q` | Joybus · 4P Link |
| `BCVP` | **2 Games in 1 - Scooby-Doo! - Mystery Mayhem + Scooby-Doo and the Cyber Chase (Europe) (En,Fr,De+En)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BCVP-r0-b33385c49f786c34.html) | `BCVP-r0-b33385c49f786c34` | `78` | Joybus · MultiBoot |
| `BFGJ` | **Bokujou Monogatari - Mineral Town no Nakama-tachi for Girl (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BFGJ-r0-b35da879aaab4327.html) | `BFGJ-r0-b35da879aaab4327` | `99` | Joybus · MultiBoot |
| `ALNE` | **Lunar Legend (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ALNE-r0-b38689b2315492d6.html) | `ALNE-r0-b38689b2315492d6` | `41` | Joybus · MultiBoot · 4P Link |
| `A7OE` | [007 - NightFire (USA, Europe) (En,Fr,De)](007-NightFire) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A7OE-r0-b39b223cfa5a6e19.html) | `A7OE-r0-b39b223cfa5a6e19` | `69` | Joybus · MultiBoot · 4P Link |
| `ADWE` | **Downforce (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ADWE-r0-b3e94a0c15986f9d.html) | `ADWE-r0-b3e94a0c15986f9d` | `60` | Joybus · MultiBoot |
| `U32E` | [Boktai 2 - Solar Boy Django (USA)](Boktai-2-Solar-Boy-Django-U32E) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/U32E-r0-b51b6c667f4ff78f.html) | `U32E-r0-b51b6c667f4ff78f` | `A4` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `BCJP` | **Charlotte's Web (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BCJP-r0-b52577ba2f5c43d7.html) | `BCJP-r0-b52577ba2f5c43d7` | `8P` | Joybus · MultiBoot |
| `BQ7E` | **Monster House (USA) (En,Fr)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BQ7E-r0-b536b125953d4087.html) | `BQ7E-r0-b536b125953d4087` | `78` | Joybus · MultiBoot · 4P Link |
| `BGZI` | **Madagascar (Italy)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BGZI-r0-b54435757d98eac1.html) | `BGZI-r0-b54435757d98eac1` | `52` | Joybus · MultiBoot |
| `BYVE` | **Yu-Gi-Oh! Double Pack 2 (USA) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BYVE-r0-b56ff2d3ea4cd1f5.html) | `BYVE-r0-b56ff2d3ea4cd1f5` | `A4` | Joybus · MultiBoot · 4P Link |
| `BSEX` | **Shrek 2 (Europe) (Fr,De,Es,It,Sv)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BSEX-r0-b5db90500f7a7c2c.html) | `BSEX-r0-b5db90500f7a7c2c` | `52` | Joybus · MultiBoot |
| `BLRE` | **Lord of the Rings, The - The Return of the King (USA, Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BLRE-r0-b5f556593c5fbe35.html) | `BLRE-r0-b5f556593c5fbe35` | `69` | Joybus · MultiBoot · 4P Link |
| `BFFJ` | **Final Fantasy I, II Advance (Japan) (Rev 1)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BFFJ-r1-b654190a7e0292da.html) | `BFFJ-r1-b654190a7e0292da` | `C3` | Joybus · MultiBoot |
| `AKYJ` | **Captain Tsubasa - Eikou no Kiseki (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AKYJ-r0-b77b54040d382328.html) | `AKYJ-r0-b77b54040d382328` | `A4` | Joybus · 4P Link |
| `BCAY` | **Cars (Europe) (Es,Pt)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BCAY-r0-b7a96c624f9717cc.html) | `BCAY-r0-b7a96c624f9717cc` | `78` | Joybus · MultiBoot |
| `AT7F` | **Titeuf - Ze Gag Machine (France)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AT7F-r0-b80a467771fa2854.html) | `AT7F-r0-b80a467771fa2854` | `70` | Joybus · MultiBoot |
| `ALFJ` | **Dragon Ball Z - The Legacy of Goku II International (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ALFJ-r0-b82ca939b0d57489.html) | `ALFJ-r0-b82ca939b0d57489` | `D9` | Joybus · MultiBoot |
| `B2DP` | **Donkey Kong Country 2 (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B2DP-r0-b90dbd4543a56651.html) | `B2DP-r0-b90dbd4543a56651` | `01` | Joybus · MultiBoot · 4P Link |
| `AH9E` | **Hobbit, The - The Prelude to the Lord of the Rings (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AH9E-r0-b911978db02a9450.html) | `AH9E-r0-b911978db02a9450` | `7D` | Joybus · MultiBoot · 4P Link |
| `BFXE` | **Phil of the Future (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BFXE-r0-b97766a8f736bc18.html) | `BFXE-r0-b97766a8f736bc18` | `4Q` | Joybus · MultiBoot |
| `AYZP` | **Rayman 3 (Europe) (En,Fr,De,Es,It,Nl,Sv,No,Da,Fi) (Beta)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AYZP-r0-b9d8082ae9756f5d.html) | `AYZP-r0-b9d8082ae9756f5d` | `41` | Joybus · MultiBoot · 4P Link |
| `AVSJ` | **Shinyaku Seiken Densetsu (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AVSJ-r0-ba0a396e1757b92f.html) | `AVSJ-r0-ba0a396e1757b92f` | `GD` | Joybus · MultiBoot · 4P Link |
| `BODD` | **Oddworld - Munch's Oddysee (Germany)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BODD-r0-ba35d3b46321a7a9.html) | `BODD-r0-ba35d3b46321a7a9` | `78` | Joybus · MultiBoot |
| `A3BP` | **Sabrina the Teenage Witch - Potion Commotion (Europe) (En,Fr,De,Es,It,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A3BP-r0-bb1f9261f5100d2a.html) | `A3BP-r0-bb1f9261f5100d2a` | `41` | Joybus · MultiBoot |
| `BFEP` | **Dogz - Fashion (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BFEP-r0-bb5f803c69ec7f31.html) | `BFEP-r0-bb5f803c69ec7f31` | `41` | Joybus · MultiBoot · 4P Link |
| `BFFE` | [Final Fantasy I & II - Dawn of Souls (USA)](Final-Fantasy-I-and-II-Dawn-of-Souls-BFFE) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BFFE-r0-bbafb77d2be577ca.html) | `BFFE-r0-bbafb77d2be577ca` | `01` | Joybus · MultiBoot |
| `AE7Y` | **Fire Emblem (Europe) (En,Es,It) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AE7Y-r0-bc5de6c7a4c261de.html) | `AE7Y-r0-bc5de6c7a4c261de` | `01` | Joybus · MultiBoot · 4P Link |
| `BATE` | **Batman - Rise of Sin Tzu (USA) (En,Fr,Es)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BATE-r0-bc8a19170703fb34.html) | `BATE-r0-bc8a19170703fb34` | `41` | Joybus · MultiBoot |
| `BFFJ` | **Final Fantasy I, II Advance (Japan) (Rev 1) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BFFJ-r1-bc9c6a2436f2d71f.html) | `BFFJ-r1-bc9c6a2436f2d71f` | `C3` | Joybus · MultiBoot |
| `B4BJ` | **Rockman EXE 4 - Tournament Blue Moon (Japan) (Rev 1) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B4BJ-r1-bce9cc462e376fa2.html) | `B4BJ-r1-bce9cc462e376fa2` | `08` | Joybus · MultiBoot · 4P Link |
| `A3QE` | **Sound of Thunder, A (USA) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A3QE-r0-bcfcf623a1addb0f.html) | `A3QE-r0-bcfcf623a1addb0f` | `6L` | Joybus · MultiBoot · 4P Link |
| `AMTC` | [Miteluode Ronghe (China)](Miteluode-Ronghe) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AMTC-r0-bcfd956f5d257916.html) | `AMTC-r0-bcfd956f5d257916` | `01` | Joybus · MultiBoot |
| `BPYE` | **Prince of Persia - The Sands of Time (USA) (En,Fr,Es)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPYE-r0-bd6f9244bfad17b5.html) | `BPYE-r0-bd6f9244bfad17b5` | `41` | Joybus · MultiBoot |
| `AAWP` | **Contra Advance - The Alien Wars EX (Europe) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AAWP-r0-bd78733a7239f9f0.html) | `AAWP-r0-bd78733a7239f9f0` | `A4` | Joybus · MultiBoot · 4P Link |
| `AXVI` | [Pokemon - Versione Rubino (Italy) (Rev 1)](Pokemon-Versione-Rubino-AXVI) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXVI-r1-be116b6fa8d8c12d.html) | `AXVI-r1-be116b6fa8d8c12d` | `01` | Joybus · MultiBoot · 4P Link |
| `BZME` | **Legend of Zelda, The - The Minish Cap (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZME-r0-bedc74df62755f70.html) | `BZME-r0-bedc74df62755f70` | `01` | Joybus · MultiBoot · 4P Link |
| `BL5P` | **2 Games in 1 - Bionicle + Knights' Kingdom (Europe) (En,Fr,De,Da+En,De)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BL5P-r0-bf1faf0f00e5705b.html) | `BL5P-r0-bf1faf0f00e5705b` | `78` | Joybus · MultiBoot · 4P Link |
| `AHWP` | **Hot Wheels - Burnin' Rubber (Europe) (En,Fr)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AHWP-r0-bfb3512b7bff2b1c.html) | `AHWP-r0-bfb3512b7bff2b1c` | `78` | Joybus · MultiBoot · 4P Link |
| `BZ4P` | **Final Fantasy IV Advance (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZ4P-r0-bfee8d0e3b4637ef.html) | `BZ4P-r0-bfee8d0e3b4637ef` | `01` | Joybus · MultiBoot |
| `BPTE` | **Peter Pan - The Motion Picture Event (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPTE-r0-bfef3398e5ce835d.html) | `BPTE-r0-bfef3398e5ce835d` | `70` | Joybus · MultiBoot |
| `BIDD` | **Deutschland Sucht den Superstar (Germany)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BIDD-r0-c0495d7501c6220c.html) | `BIDD-r0-c0495d7501c6220c` | `36` | Joybus · MultiBoot |
| `AGSS` | **Golden Sun (Spain)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AGSS-r0-c067f04d05a65677.html) | `AGSS-r0-c067f04d05a65677` | `01` | Joybus · MultiBoot · 4P Link |
| `AZWE` | **WarioWare, Inc. - Mega Microgame$! (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AZWE-r0-c09be39a09b37f6a.html) | `AZWE-r0-c09be39a09b37f6a` | `01` | Joybus · MultiBoot |
| `AMEE` | **Army Men - Operation Green (USA) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AMEE-r0-c0e1f5f998728d02.html) | `AMEE-r0-c0e1f5f998728d02` | `5H` | Joybus · MultiBoot · 4P Link |
| `B27P` | **Top Spin 2 (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B27P-r0-c13c3c2c67024b0b.html) | `B27P-r0-c13c3c2c67024b0b` | `54` | Joybus · MultiBoot |
| `AGSE` | [Golden Sun (USA, Europe)](Golden-Sun) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AGSE-r0-c14f1151897e8d73.html) | `AGSE-r0-c14f1151897e8d73` | `01` | Joybus · MultiBoot · 4P Link |
| `BVAJ` | [bit Generations - Coloris (Japan) (En)](bit-Generations-Coloris) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BVAJ-r0-c19ad6c97f3a43c2.html) | `BVAJ-r0-c19ad6c97f3a43c2` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `AJYE` | [Drake & Josh (USA) (En,Fr)](Drake-and-Josh) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AJYE-r0-c19e54dace0b4619.html) | `AJYE-r0-c19e54dace0b4619` | `78` | Joybus · MultiBoot · 4P Link |
| `BCVE` | **2 Games in 1 - Scooby-Doo! - Mystery Mayhem + Scooby-Doo and the Cyber Chase (USA) (En,Fr,De+En)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BCVE-r0-c1b8c1ba5ab37656.html) | `BCVE-r0-c1b8c1ba5ab37656` | `78` | Joybus · MultiBoot |
| `BHZP` | **2 Games in 1 - Hot Wheels - Velocity X + Hot Wheels - World Race (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BHZP-r0-c1e19a7174c000b3.html) | `BHZP-r0-c1e19a7174c000b3` | `78` | Joybus · MultiBoot · 4P Link |
| `ASIE` | [Sims, The - Bustin' Out (USA) (En,Fr,De,Es,It,Nl) (Rev 1)](Sims-The-Bustin-Out) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ASIE-r1-c1fc9976b968336f.html) | `ASIE-r1-c1fc9976b968336f` | `69` | Joybus · MultiBoot · 4P Link |
| `BZ5J` | **Final Fantasy V Advance (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZ5J-r0-c200a630c8b3d894.html) | `BZ5J-r0-c200a630c8b3d894` | `GD` | Joybus · MultiBoot |
| `A9LJ` | **Tennis no Ouji-sama 2003 - Cool Blue (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A9LJ-r0-c23eaba28241fc2d.html) | `A9LJ-r0-c23eaba28241fc2d` | `A4` | Joybus · MultiBoot · 4P Link |
| `AGMJ` | **JGTO Kounin Golf Master Mobile - Japan Golf Tour Game (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AGMJ-r0-c2453e16a0e610f0.html) | `AGMJ-r0-c2453e16a0e610f0` | `A4` | Joybus · MultiBoot · 4P Link |
| `AXPD` | [Pokemon - Saphir-Edition (Germany) (Rev 1)](Pokemon-Saphir-Edition-AXPD) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXPD-r1-c27271a60fdeadc6.html) | `AXPD-r1-c27271a60fdeadc6` | `01` | Joybus · MultiBoot · 4P Link |
| `BULE` | **Ultimate Spider-Man (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BULE-r0-c2bf1dfc21cc6b7c.html) | `BULE-r0-c2bf1dfc21cc6b7c` | `52` | Joybus · MultiBoot |
| `BH5P` | **Over the Hedge (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BH5P-r0-c2da80da1beeb067.html) | `BH5P-r0-c2da80da1beeb067` | `52` | Joybus · MultiBoot |
| `A5CP` | **SimCity 2000 (Europe) (En,Fr,De,Es,It) (Rev 1)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A5CP-r1-c2e097713ff7dccc.html) | `A5CP-r1-c2e097713ff7dccc` | `20` | Joybus · MultiBoot |
| `BW7P` | **2 Games in 1 - Sonic Battle + ChuChu Rocket! (Europe) (En,Ja,Fr,De,Es,It+En,Ja,Fr,De,Es)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BW7P-r0-c2e761660b68bcef.html) | `BW7P-r0-c2e761660b68bcef` | `8P` | Joybus · MultiBoot · 4P Link |
| `????` | **c3677beef91f28ef** | `` | `01` | Joybus · MultiBoot · 4P Link |
| `BESX` | **Extreme Skate Adventure (Europe) (Fr,De)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BESX-r0-c36bd46b540f72e3.html) | `BESX-r0-c36bd46b540f72e3` | `52` | Joybus · MultiBoot |
| `AXPE` | [Pokemon - Sapphire Version (USA, Europe)](Pokemon-Sapphire-Version-AXPE-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXPE-r0-c36c1b899503e882.html) | `AXPE-r0-c36c1b899503e882` | `01` | Joybus · MultiBoot · 4P Link |
| `BQWE` | **Strawberry Shortcake - Summertime Adventure - Special Edition (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BQWE-r0-c3c07cdcdb133e42.html) | `BQWE-r0-c3c07cdcdb133e42` | `5G` | Joybus · MultiBoot |
| `A4ND` | **Harvest Moon - Friends of Mineral Town (Germany)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A4ND-r0-c3ece9fef8bf75d3.html) | `A4ND-r0-c3ece9fef8bf75d3` | `E9` | Joybus · MultiBoot |
| `BM7Y` | **Madagascar - Operation Penguin (Europe) (It,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BM7Y-r0-c480bc5a14f0a82d.html) | `BM7Y-r0-c480bc5a14f0a82d` | `52` | Joybus · MultiBoot |
| `BPDJ` | **Bouken Yuuki Pluster World - Densetsu no Plust Gate EX (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPDJ-r0-c4be70dac83a201b.html) | `BPDJ-r0-c4be70dac83a201b` | `A7` | Joybus · MultiBoot · 4P Link |
| `BHVE` | **Scurge - Hive (USA) (En,Fr,Es)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BHVE-r0-c5da833364e836f4.html) | `BHVE-r0-c5da833364e836f4` | `S5` | Joybus · MultiBoot · 4P Link |
| `AZJP` | **Dragon Ball Z - Supersonic Warriors (Europe) (En,Fr,De,Es,It) (Beta 2)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AZJP-r0-c682e2d318b07cc3.html) | `AZJP-r0-c682e2d318b07cc3` | `B2` | Joybus · MultiBoot · 4P Link |
| `AGFS` | **Golden Sun - La Edad Perdida (Spain)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AGFS-r0-c6bb68229971c36f.html) | `AGFS-r0-c6bb68229971c36f` | `01` | Joybus · MultiBoot · 4P Link |
| `BI3E` | **Spider-Man 3 (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BI3E-r0-c6c8c07696ae8a72.html) | `BI3E-r0-c6c8c07696ae8a72` | `52` | Joybus · MultiBoot |
| `BPGI` | [Pokemon - Versione Verde Foglia (Italy)](Pokemon-Versione-Verde-Foglia) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPGI-r0-c71599a482c43df2.html) | `BPGI-r0-c71599a482c43df2` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `BULX` | **Ultimate Spider-Man (Europe) (Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BULX-r0-c7765f5c6434593c.html) | `BULX-r0-c7765f5c6434593c` | `52` | Joybus · MultiBoot |
| `BH5H` | **Over the Hedge - Beesten bij de Buren (Netherlands)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BH5H-r0-c83fe36e54a42c36.html) | `BH5H-r0-c83fe36e54a42c36` | `52` | Joybus · MultiBoot |
| `BZMP` | **Legend of Zelda, The - The Minish Cap (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZMP-r0-c84645731952b767.html) | `BZMP-r0-c84645731952b767` | `01` | Joybus · MultiBoot · 4P Link |
| `BH5F` | **Nos Voisins, les Hommes (France)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BH5F-r0-c887a650326218e5.html) | `BH5F-r0-c887a650326218e5` | `52` | Joybus · MultiBoot |
| `BGZS` | **Madagascar (Spain)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BGZS-r0-c907d6cd6c6d62d3.html) | `BGZS-r0-c907d6cd6c6d62d3` | `52` | Joybus · MultiBoot |
| `B2AP` | **2 in 1 - Asterix & Obelix - Bash Them All! + Asterix & Obelix XXL (Europe) (En,Fr,De,Es,It,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B2AP-r0-c953d372c151d147.html) | `B2AP-r0-c953d372c151d147` | `70` | Joybus · MultiBoot · 4P Link |
| `BFWY` | **2 Games in 1 - Findet Nemo + Findet Nemo - Das Abenteuer Geht Weiter (Germany) (De+Fr,De,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BFWY-r0-c98da43dd648af6a.html) | `BFWY-r0-c98da43dd648af6a` | `78` | Joybus · MultiBoot · 4P Link |
| `AH9P` | **Hobbit, The - The Prelude to the Lord of the Rings (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AH9P-r0-c9bdcb76b4a7300f.html) | `AH9P-r0-c9bdcb76b4a7300f` | `7D` | Joybus · MultiBoot · 4P Link |
| `A7KP` | **Kirby - Nightmare in Dream Land (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A7KP-r0-c9e7ede4f74b291c.html) | `A7KP-r0-c9e7ede4f74b291c` | `01` | Joybus · MultiBoot · 4P Link |
| `A4NE` | [Harvest Moon - Friends of Mineral Town (USA)](Harvest-Moon-Friends-of-Mineral-Town-A4NE) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A4NE-r0-ca6cebe7211b6f26.html) | `A4NE-r0-ca6cebe7211b6f26` | `E9` | Joybus · MultiBoot |
| `A7KE` | [Kirby - Nightmare in Dream Land (USA)](Kirby-Nightmare-in-Dream-Land) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A7KE-r0-caa4e11b61022579.html) | `A7KE-r0-caa4e11b61022579` | `01` | Joybus · MultiBoot · 4P Link |
| `BI3S` | **Spider-Man 3 (Spain)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BI3S-r0-cad36659ff6bd3fa.html) | `BI3S-r0-cad36659ff6bd3fa` | `52` | Joybus · MultiBoot |
| `????` | **cb2aaaf09048e865** | `` | `01` | Joybus · MultiBoot |
| `BMHE` | **Medal of Honor - Infiltrator (USA, Europe) (En,Fr,De)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMHE-r0-cb2afd12e286890f.html) | `BMHE-r0-cb2afd12e286890f` | `69` | Joybus · MultiBoot · 4P Link |
| `AEXE` | **King of Fighters EX 2, The - Howling Blood (USA) (Beta) (2003-04-03)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AEXE-r0-cb5c697614c92572.html) | `AEXE-r0-cb5c697614c92572` | `51` | Joybus · MultiBoot |
| `A6DE` | **Disney Sports - Soccer (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A6DE-r0-cb7ee4c90be3dd79.html) | `A6DE-r0-cb7ee4c90be3dd79` | `A4` | Joybus · MultiBoot · 4P Link |
| `????` | **cbbef2d4de850321** | `` | `01` | Joybus · MultiBoot |
| `BICS` | **Increibles, Los (Spain)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BICS-r0-cbc2148623093eb9.html) | `BICS-r0-cbc2148623093eb9` | `78` | Joybus · MultiBoot |
| `BPGF` | [Pokemon - Version Vert Feuille (France)](Pokemon-Version-Vert-Feuille) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPGF-r0-cc0fa93f4631d081.html) | `BPGF-r0-cc0fa93f4631d081` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `BX3P` | **2 in 1 Game Pack - Spider-Man & Spider-Man 2 (Europe) (En,Fr,De+En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BX3P-r0-cc3824308428b94d.html) | `BX3P-r0-cc3824308428b94d` | `52` | Joybus · MultiBoot |
| `A88P` | **Mario & Luigi - Superstar Saga (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A88P-r0-cc95f813a6721981.html) | `A88P-r0-cc95f813a6721981` | `01` | Joybus · MultiBoot · 4P Link |
| `ALEP` | **Bruce Lee - Return of the Legend (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ALEP-r0-cca747b9c57cfdd4.html) | `ALEP-r0-cca747b9c57cfdd4` | `7D` | Joybus · MultiBoot |
| `ALPJ` | **Lord of the Rings, The - Futatsu no Tou (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ALPJ-r0-cce30deee0549184.html) | `ALPJ-r0-cce30deee0549184` | `13` | Joybus · MultiBoot · 4P Link |
| `A4LJ` | **Sylvanian Families 4 - Meguru Kisetsu no Tapestry (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A4LJ-r0-cd67965b69e032e7.html) | `A4LJ-r0-cd67965b69e032e7` | `E5` | Joybus |
| `AMFJ` | **Monster Farm Advance (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AMFJ-r0-cd7604d8bd38dce5.html) | `AMFJ-r0-cd7604d8bd38dce5` | `9B` | Joybus · MultiBoot · 4P Link |
| `BPRJ` | [Pocket Monsters - FireRed (Japan) (Rev 1)](Pocket-Monsters-FireRed-BPRJ) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPRJ-r1-cec5fc4dbe38cd80.html) | `BPRJ-r1-cec5fc4dbe38cd80` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `AHNE` | **Spy Hunter (USA) (En,Ja,Fr,De,Es)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AHNE-r0-cf32ee296ac04fd6.html) | `AHNE-r0-cf32ee296ac04fd6` | `5D` | Joybus · MultiBoot · 4P Link |
| `BR9J` | **Relaxuma na Mainichi (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BR9J-r0-cf5237d713c60b9f.html) | `BR9J-r0-cf5237d713c60b9f` | `9C` | Joybus · MultiBoot |
| `AE7X` | **Fire Emblem (Europe) (En,Fr,De)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AE7X-r0-cfa5c1c3303c5d6e.html) | `AE7X-r0-cfa5c1c3303c5d6e` | `01` | Joybus · MultiBoot · 4P Link |
| `B8KE` | [Kirby & The Amazing Mirror (USA)](Kirby-and-The-Amazing-Mirror-B8KE) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B8KE-r0-cfb194cd0cb37378.html) | `B8KE-r0-cfb194cd0cb37378` | `01` | Joybus · MultiBoot · 4P Link |
| `A4NP` | **Harvest Moon - Friends of Mineral Town (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A4NP-r0-cfe6ec353fce12d8.html) | `A4NP-r0-cfe6ec353fce12d8` | `E9` | Joybus · MultiBoot |
| `AIBJ` | **Guranbo (Japan) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AIBJ-r0-cff89c0e845e0127.html) | `AIBJ-r0-cff89c0e845e0127` | `08` | Joybus · MultiBoot · 4P Link |
| `BKEJ` | [Konjiki no Gashbell!! The Card Battle for GBA (Japan)](Konjiki-no-Gashbell-The-Card-Battle-for-GBA) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BKEJ-r0-d01b486ec175fd37.html) | `BKEJ-r0-d01b486ec175fd37` | `D9` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `B4WJ` | **Rockman EXE 4 - Tournament Red Sun (Japan) (Rev 1) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B4WJ-r1-d02a3cb338e08c7e.html) | `B4WJ-r1-d02a3cb338e08c7e` | `08` | Joybus · MultiBoot · 4P Link |
| `BQ4E` | **SpongeBob SquarePants - Creature from the Krusty Krab (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BQ4E-r0-d02a9c2e4032a717.html) | `BQ4E-r0-d02a9c2e4032a717` | `78` | Joybus · MultiBoot |
| `AOSJ` | **Samurai Deeper Kyo (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AOSJ-r0-d03946b754ff65ec.html) | `AOSJ-r0-d03946b754ff65ec` | `9N` | Joybus · MultiBoot |
| `AMTP` | [Metroid Fusion (Europe) (En,Fr,De,Es,It) (Virtual Console)](Metroid-Fusion-AMTP) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AMTP-r0-d04d29ea7e70b3bf.html) | `AMTP-r0-d04d29ea7e70b3bf` | `01` | Joybus · MultiBoot |
| `B3TJ` | **Tales of the World - Narikiri Dungeon 3 (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B3TJ-r0-d083d66b818b1353.html) | `B3TJ-r0-d083d66b818b1353` | `AF` | Joybus · MultiBoot · 4P Link |
| `BMXJ` | [Metroid - Zero Mission (Japan)](Metroid-Zero-Mission-BMXJ-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMXJ-r0-d087ca6e2d180810.html) | `BMXJ-r0-d087ca6e2d180810` | `01` | Joybus · MultiBoot · 4P Link |
| `AIBJ` | **Guranbo (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AIBJ-r0-d11a31fa34801c24.html) | `AIBJ-r0-d11a31fa34801c24` | `08` | Joybus · MultiBoot · 4P Link |
| `BMEP` | **Max Payne Advance (Europe) (En,Fr,De)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMEP-r0-d13e6139d28d29b7.html) | `BMEP-r0-d13e6139d28d29b7` | `7S` | Joybus · MultiBoot · 4P Link |
| `BGZP` | **Madagascar (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BGZP-r0-d14dee1a7a003d58.html) | `BGZP-r0-d14dee1a7a003d58` | `52` | Joybus · MultiBoot |
| `BICJ` | **Mr. Incredible (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BICJ-r0-d195ed7e21220159.html) | `BICJ-r0-d195ed7e21220159` | `G9` | Joybus · MultiBoot |
| `B4WP` | **Megaman - Battle Network 4 - Red Sun (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B4WP-r0-d1d19044b38f0ebd.html) | `B4WP-r0-d1d19044b38f0ebd` | `08` | Joybus · MultiBoot · 4P Link |
| `BWBP` | **2 Games in 1 - Disney Princess + Brother Bear (Europe) (En+En,Fr,De,Es,It,Nl,Sv,Da)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BWBP-r0-d1e3705a53dd573c.html) | `BWBP-r0-d1e3705a53dd573c` | `78` | Joybus · MultiBoot |
| `BINZ` | **2 Games in 1 - Buscando a Nemo + Los Increibles (Spain) (Es,It+Es)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BINZ-r0-d22a168daa70e716.html) | `BINZ-r0-d22a168daa70e716` | `78` | Joybus · MultiBoot |
| `B8MJ` | **Mario Party Advance (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B8MJ-r0-d22d2ef5600b62b7.html) | `B8MJ-r0-d22d2ef5600b62b7` | `01` | Joybus · MultiBoot · 4P Link |
| `B3PJ` | **PukuPuku Tennen Kairanban - Youkoso! Illusion Land he (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B3PJ-r0-d2780daf061cdb67.html) | `B3PJ-r0-d2780daf061cdb67` | `99` | Joybus · MultiBoot · 4P Link |
| `BWFJ` | **Wagamama Fairy Mirumo de Pon! - Yume no Kakera (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BWFJ-r0-d28a15e12b4a6676.html) | `BWFJ-r0-d28a15e12b4a6676` | `A4` | Joybus |
| `ALRP` | **LEGO Racers 2 (Europe) (En,Fr,De,Es,It,Nl,Sv,Da)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ALRP-r0-d31c33508e52f16e.html) | `ALRP-r0-d31c33508e52f16e` | `5Q` | Joybus · MultiBoot · 4P Link |
| `AAWE` | **Contra Advance - The Alien Wars EX (USA) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AAWE-r0-d32e048d31201359.html) | `AAWE-r0-d32e048d31201359` | `A4` | Joybus · MultiBoot · 4P Link |
| `AEXE` | **King of Fighters EX 2, The - Howling Blood (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AEXE-r0-d374ada18c16e78c.html) | `AEXE-r0-d374ada18c16e78c` | `EB` | Joybus · MultiBoot |
| `AKZJ` | **Kamaitachi no Yoru Advance (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AKZJ-r0-d3dcb52173c1105a.html) | `AKZJ-r0-d3dcb52173c1105a` | `91` | Joybus · MultiBoot |
| `AG6J` | **Mugenborg (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AG6J-r0-d42a0dab0d2590b0.html) | `AG6J-r0-d42a0dab0d2590b0` | `A4` | Joybus · MultiBoot |
| `BZ4J` | **Final Fantasy IV Advance (Japan) (Rev 1) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZ4J-r1-d431e83e03ff0093.html) | `BZ4J-r1-d431e83e03ff0093` | `GD` | Joybus · MultiBoot |
| `BZ3J` | **Rockman Zero 3 (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZ3J-r0-d4385d42557b1114.html) | `BZ3J-r0-d4385d42557b1114` | `08` | Joybus · MultiBoot · 4P Link |
| `BZPP` | **2 Games in 1 - Dr. Mario + Puzzle League (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZPP-r0-d4f2161b051b3740.html) | `BZPP-r0-d4f2161b051b3740` | `01` | Joybus · MultiBoot · 4P Link |
| `BW6P` | [2 Games in 1 - Sonic Battle + Sonic Pinball Party (Europe) (En,Ja,Fr,De,Es,It)](2-Games-in-1-Sonic-Battle-Sonic-Pinball-Party) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BW6P-r0-d55f76fd79b790b4.html) | `BW6P-r0-d55f76fd79b790b4` | `8P` | Joybus · MultiBoot · 4P Link |
| `AZWE` | **WarioWare, Inc. - Mega Microgame$! (USA) (Beta)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AZWE-r0-d5e81d7c456f49f9.html) | `AZWE-r0-d5e81d7c456f49f9` | `01` | Joybus · MultiBoot |
| `B85P` | [Hamtaro - Ham-Ham Games (Europe) (En,Fr,De,Es,It)](Hamtaro-Ham-Ham-Games-B85P) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B85P-r0-d5fb1e05c2661fa2.html) | `B85P-r0-d5fb1e05c2661fa2` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `BONE` | **One Piece (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BONE-r0-d62a5f4099ca5b2f.html) | `BONE-r0-d62a5f4099ca5b2f` | `B2` | Joybus · MultiBoot · 4P Link |
| `AD7P` | **Droopy's Tennis Open (Europe) (En,Fr,De,Es,It,Nl) (Beta)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AD7P-r0-d694d749c0085309.html) | `AD7P-r0-d694d749c0085309` | `6Y` | Joybus · MultiBoot · 4P Link |
| `BC9P` | **Spider-Man - Battle for New York (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BC9P-r0-d6b49eb062571238.html) | `BC9P-r0-d6b49eb062571238` | `52` | Joybus · MultiBoot |
| `A5CP` | **SimCity 2000 (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A5CP-r0-d790dac4413ee282.html) | `A5CP-r0-d790dac4413ee282` | `20` | Joybus · MultiBoot |
| `AGSD` | **Golden Sun (Germany)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AGSD-r0-d7a61803600a002b.html) | `AGSD-r0-d7a61803600a002b` | `01` | Joybus · MultiBoot · 4P Link |
| `BBRX` | **Brother Bear (Europe) (Fr,De,Es,It,Nl,Sv,Da)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BBRX-r0-d7e6d7f35eeb08bd.html) | `BBRX-r0-d7e6d7f35eeb08bd` | `78` | Joybus · MultiBoot |
| `BNEE` | **2 Games in 1 - Finding Nemo - The Continuing Adventures + The Incredibles (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BNEE-r0-d829c2299ba3e67b.html) | `BNEE-r0-d829c2299ba3e67b` | `78` | Joybus · MultiBoot · 4P Link |
| `A88C` | **Maliou Yu Luyiji RPG (China) (Proto)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A88C-r0-d856c55facf477fb.html) | `A88C-r0-d856c55facf477fb` | `FQ` | Joybus · MultiBoot · 4P Link |
| `BD4P` | **Crash Bandicoot Fusion (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BD4P-r0-d8a82041dcf3d561.html) | `BD4P-r0-d8a82041dcf3d561` | `7D` | Joybus · MultiBoot · 4P Link |
| `B4OE` | **Sims 2, The - Pets (USA, Brazil) (En)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B4OE-r0-d906e0765118135c.html) | `B4OE-r0-d906e0765118135c` | `69` | Joybus · MultiBoot · 4P Link |
| `BQ4P` | **SpongeBob SquarePants - Creature from the Krusty Krab (Europe) (En,Fr,De,Es,It,Nl,Sv,Da)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BQ4P-r0-d92623d92fee75f6.html) | `BQ4P-r0-d92623d92fee75f6` | `78` | Joybus · MultiBoot |
| `BLPF` | **2 Games in 1 - Disney Princesse + Le Roi Lion (France) (Fr+En,Fr,De,Es,It,Nl,Sv,Da)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BLPF-r0-d98a22b074237cea.html) | `BLPF-r0-d98a22b074237cea` | `78` | Joybus · MultiBoot |
| `BM5J` | **Mario vs. Donkey Kong (Japan) (Demo) (Kiosk, GameCube)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BM5J-r0-d9c5181e54685cee.html) | `BM5J-r0-d9c5181e54685cee` | `01` | Joybus · MultiBoot · 4P Link |
| `BESE` | **Extreme Skate Adventure (USA) (Rev 1)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BESE-r1-da101d63777c3fcd.html) | `BESE-r1-da101d63777c3fcd` | `52` | Joybus · MultiBoot |
| `AXVJ` | [Pocket Monsters - Ruby (Japan) (Pokemon Box)](Pocket-Monsters-Ruby-AXVJ-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXVJ-r0-da5b5bfe2fe98de6.html) | `AXVJ-r0-da5b5bfe2fe98de6` | `01` | Joybus · MultiBoot · 4P Link |
| `BM5J` | **Mario vs. Donkey Kong (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BM5J-r0-da676715ec0b9c6c.html) | `BM5J-r0-da676715ec0b9c6c` | `01` | Joybus · MultiBoot · 4P Link |
| `BWPJ` | [Wagamama Fairy Mirumo de Pon! - Nazo no Kagi to Shinjitsu no Tobira (Japan)](Wagamama-Fairy-Mirumo-de-Pon-Nazo-no-Kagi-to-Shinjitsu-no-Tobira) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BWPJ-r0-dabc403c52e5ff35.html) | `BWPJ-r0-dabc403c52e5ff35` | `A4` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `B27E` | **Top Spin 2 (USA) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B27E-r0-daf1cf05aa37abf7.html) | `B27E-r0-daf1cf05aa37abf7` | `9G` | Joybus · MultiBoot |
| `PSAJ` | **Card e-Reader+ (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/PSAJ-r0-db0a82027ac17da6.html) | `PSAJ-r0-db0a82027ac17da6` | `01` | Joybus · MultiBoot · 4P Link |
| `MRDK` | **Mario vs. Donkey Kong (USA) (Demo) (Kiosk, GameCube)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/MRDK-r0-db4fff90b9f4f87c.html) | `MRDK-r0-db4fff90b9f4f87c` | `01` | Joybus · MultiBoot · 4P Link |
| `ANFJ` | **Monster Gate (Japan) (Rev 1)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ANFJ-r1-dbb092d781c69da1.html) | `ANFJ-r1-dbb092d781c69da1` | `A4` | Joybus · MultiBoot · 4P Link |
| `BUZE` | **Ultimate Arcade Games (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BUZE-r0-dbb2059433f630a3.html) | `BUZE-r0-dbb2059433f630a3` | `5M` | Joybus · MultiBoot · 4P Link |
| `U32J` | [Zoku Bokura no Taiyou - Taiyou Shounen Django (Japan)](Zoku-Bokura-no-Taiyou-Taiyou-Shounen-Django-U32J) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/U32J-r0-dbdd96dc07d23f12.html) | `U32J-r0-dbdd96dc07d23f12` | `GB` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `BSPI` | [Spider-Man 2 (Italy)](Spider-Man-2-BSPI) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BSPI-r0-dc407969d773ada3.html) | `BSPI-r0-dc407969d773ada3` | `52` | Joybus · MultiBoot |
| `B4SJ` | **Tennis no Ouji-sama 2004 - Stylish Silver (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B4SJ-r0-dc8b8d42d2822073.html) | `B4SJ-r0-dc8b8d42d2822073` | `A4` | Joybus · MultiBoot · 4P Link |
| `BGZX` | **Madagascar (Europe) (Fr,De,Pt)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BGZX-r0-dc9fbf6d91bce59e.html) | `BGZX-r0-dc9fbf6d91bce59e` | `52` | Joybus · MultiBoot |
| `AYPE` | **SEGA Arcade Gallery (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AYPE-r0-de0e0152d55666b2.html) | `AYPE-r0-de0e0152d55666b2` | `78` | Joybus · MultiBoot |
| `BHTJ` | **Harry Potter to Azkaban no Shuujin (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BHTJ-r0-dea4a2254cfefd31.html) | `BHTJ-r0-dea4a2254cfefd31` | `13` | Joybus · MultiBoot · 4P Link |
| `BACP` | **Action Man - Robot Atak (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BACP-r0-ded58c36d7d03c00.html) | `BACP-r0-ded58c36d7d03c00` | `70` | Joybus · MultiBoot |
| `BRRS` | **Bratz - Rock Angelz (Spain)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BRRS-r0-def07735918ab18c.html) | `BRRS-r0-def07735918ab18c` | `78` | Joybus · MultiBoot · 4P Link |
| `BHZE` | **2 Games in 1 - Hot Wheels - Velocity X + Hot Wheels - World Race (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BHZE-r0-df640e574ee25d92.html) | `BHZE-r0-df640e574ee25d92` | `78` | Joybus · MultiBoot · 4P Link |
| `BLBX` | **2 Games in 1 - Brother Bear + The Lion King (Europe) (En,Fr,De,Es,It,Nl,Sv,Da)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BLBX-r0-df66803cabd01ddc.html) | `BLBX-r0-df66803cabd01ddc` | `4Q` | Joybus · MultiBoot |
| `AVAJ` | **Tennis no Ouji-sama - Aim at the Victory! (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AVAJ-r0-dfaf7ba9610d9516.html) | `AVAJ-r0-dfaf7ba9610d9516` | `A4` | Joybus · MultiBoot · 4P Link |
| `BH9P` | **Tony Hawk's American Sk8land (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BH9P-r0-dfb8d1c8d7f03c8d.html) | `BH9P-r0-dfb8d1c8d7f03c8d` | `52` | Joybus · MultiBoot |
| `ABSE` | **Bomberman Tournament (USA, Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ABSE-r0-e02e6cc3e91f4f4c.html) | `ABSE-r0-e02e6cc3e91f4f4c` | `52` | Joybus · MultiBoot · 4P Link |
| `B9TJ` | **Shark Tale (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B9TJ-r0-e0b43987b543b076.html) | `B9TJ-r0-e0b43987b543b076` | `C0` | Joybus · MultiBoot |
| `AXVD` | [Pokemon - Rubin-Edition (Germany) (Rev 1)](Pokemon-Rubin-Edition-AXVD-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXVD-r1-e0b620d576bc503e.html) | `AXVD-r1-e0b620d576bc503e` | `01` | Joybus · MultiBoot · 4P Link |
| `AR9E` | **Reign of Fire (USA) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AR9E-r0-e0deda4906e0b9da.html) | `AR9E-r0-e0deda4906e0b9da` | `6L` | Joybus · MultiBoot · 4P Link |
| `BZPJ` | **Dr. Mario & Panel de Pon (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZPJ-r0-e19037166ae8e1e8.html) | `BZPJ-r0-e19037166ae8e1e8` | `01` | Joybus · MultiBoot · 4P Link |
| `BT9X` | **Tak 2 - The Staff of Dreams (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BT9X-r0-e19b85875b4a07bb.html) | `BT9X-r0-e19b85875b4a07bb` | `78` | Joybus · MultiBoot |
| `BZ5P` | **Final Fantasy V Advance (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZ5P-r0-e23fad60069bca42.html) | `BZ5P-r0-e23fad60069bca42` | `01` | Joybus · MultiBoot |
| `B24J` | **Pokemon Fushigi no Dungeon - Aka no Kyuujotai (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B24J-r0-e2a2d8ada2383948.html) | `B24J-r0-e2a2d8ada2383948` | `01` | Joybus · MultiBoot |
| `AXPI` | [Pokemon - Versione Zaffiro (Italy) (Rev 1)](Pokemon-Versione-Zaffiro-AXPI) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXPI-r1-e2f75b0ce7c55d5c.html) | `AXPI-r1-e2f75b0ce7c55d5c` | `01` | Joybus · MultiBoot · 4P Link |
| `BPES` | [Pokemon - Edicion Esmeralda (Spain)](Pokemon-Edicion-Esmeralda) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPES-r0-e32c82bd10f174cf.html) | `BPES-r0-e32c82bd10f174cf` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `B76J` | **Hudson Best Collection Vol. 6 - Bouken-jima Collection (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B76J-r0-e40386d56591b91e.html) | `B76J-r0-e40386d56591b91e` | `18` | Joybus |
| `BGXJ` | **Gunstar Super Heroes (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BGXJ-r0-e47c574d43716466.html) | `BGXJ-r0-e47c574d43716466` | `8P` | Joybus · MultiBoot |
| `AOSE` | **Samurai Deeper Kyo (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AOSE-r0-e506e70d235733e1.html) | `AOSE-r0-e506e70d235733e1` | `NR` | Joybus · MultiBoot |
| `BF2E` | **Fairly OddParents!, The - Shadow Showdown (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BF2E-r0-e560a4e55220805d.html) | `BF2E-r0-e560a4e55220805d` | `78` | Joybus |
| `ATIJ` | **Tennis no Ouji-sama - Genius Boys Academy (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ATIJ-r0-e5bc9daaa8e74f1a.html) | `ATIJ-r0-e5bc9daaa8e74f1a` | `A4` | Joybus · MultiBoot · 4P Link |
| `AFEJ` | [Fire Emblem - Fuuin no Tsurugi (Japan)](Fire-Emblem-Rekka-no-Ken) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AFEJ-r0-e62288883544705b.html) | `AFEJ-r0-e62288883544705b` | `01` | Joybus · MultiBoot · 4P Link |
| `BTDE` | **Pocket Dogs (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BTDE-r0-e69c1fa888129f01.html) | `BTDE-r0-e69c1fa888129f01` | `GG` | Joybus · MultiBoot · 4P Link |
| `V49P` | [Drill Dozer (Europe) (En,Fr,De,Es,It) (Virtual Console)](Drill-Dozer-V49P) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/V49P-r0-e6cc0b5212ab52d5.html) | `V49P-r0-e6cc0b5212ab52d5` | `01` | Joybus · MultiBoot · 4P Link |
| `BHVP` | **Scurge - Hive (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BHVP-r0-e72807975f98e5ca.html) | `BHVP-r0-e72807975f98e5ca` | `S5` | Joybus · MultiBoot · 4P Link |
| `A4XJ` | **Gachasute! Dino Device 2 - Dragon (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A4XJ-r0-e745c6b3dd7b5365.html) | `A4XJ-r0-e745c6b3dd7b5365` | `2N` | Joybus · MultiBoot · 4P Link |
| `BFGE` | [Harvest Moon - More Friends of Mineral Town (USA)](Harvest-Moon-More-Friends-of-Mineral-Town-BFGE) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BFGE-r0-e754155f92b4809d.html) | `BFGE-r0-e754155f92b4809d` | `E9` | Joybus · MultiBoot |
| `AOKJ` | **Okumanchouja Game - Nottori Daisakusen! (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AOKJ-r0-e76400245d2b4909.html) | `AOKJ-r0-e76400245d2b4909` | `A7` | Joybus · MultiBoot |
| `BPEF` | [Pokemon - Version Emeraude (France)](Pokemon-Version-Emeraude) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPEF-r0-e79b40e6189550b4.html) | `BPEF-r0-e79b40e6189550b4` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `AMHE` | [Bomberman Max 2 - Blue Advance (USA)](Bomberman-Max-2-Blue-Advance-AMHE) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AMHE-r0-e7ab828cda726d11.html) | `AMHE-r0-e7ab828cda726d11` | `5G` | Joybus · MultiBoot · 4P Link |
| `BICI` | **Incredibili, Gli - Una 'Normale' Famiglia di Supereroi (Italy)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BICI-r0-e8b63d7205a344d1.html) | `BICI-r0-e8b63d7205a344d1` | `78` | Joybus · MultiBoot |
| `BCAE` | [Cars (USA, Europe)](Cars) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BCAE-r0-e8fc4f34695f05b2.html) | `BCAE-r0-e8fc4f34695f05b2` | `78` | Joybus · MultiBoot |
| `BINX` | **2 Games in 1 - Finding Nemo + The Incredibles (Europe) (Fr,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BINX-r0-e906cbdbf37d7aee.html) | `BINX-r0-e906cbdbf37d7aee` | `78` | Joybus · MultiBoot |
| `AXVJ` | [Pocket Monsters - Ruby (Japan)](Pocket-Monsters-Ruby-AXVJ-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AXVJ-r0-e911caa1ffbf8704.html) | `AXVJ-r0-e911caa1ffbf8704` | `01` | Joybus · MultiBoot · 4P Link |
| `B8MJ` | **Mario Party Advance (Japan) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B8MJ-r0-e990d15b025340a6.html) | `B8MJ-r0-e990d15b025340a6` | `01` | Joybus · MultiBoot · 4P Link |
| `BHGP` | **Gunstar Future Heroes (Europe) (En,Ja,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BHGP-r0-e9a500841b5a56f2.html) | `BHGP-r0-e9a500841b5a56f2` | `8P` | Joybus · MultiBoot |
| `AW7J` | **Minna no Shiiku Series 2 - Boku no Kuwagata (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AW7J-r0-e9b3653841d6bc1d.html) | `AW7J-r0-e9b3653841d6bc1d` | `BL` | Joybus · MultiBoot · 4P Link |
| `ACBE` | **Car Battler Joe (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ACBE-r0-e9d2ea6862408043.html) | `ACBE-r0-e9d2ea6862408043` | `E9` | Joybus · MultiBoot · 4P Link |
| `ALRE` | **LEGO Racers 2 (USA) (En,Fr)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ALRE-r0-ea2cf5aaa5df5841.html) | `ALRE-r0-ea2cf5aaa5df5841` | `5Q` | Joybus · MultiBoot · 4P Link |
| `A5SJ` | [Oshare Wanko (Japan)](Oshare-Wanko) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A5SJ-r0-eb084aeb2974ee37.html) | `A5SJ-r0-eb084aeb2974ee37` | `BL` | Joybus · MultiBoot · 4P Link |
| `BLYE` | **Lemony Snicket's A Series of Unfortunate Events (USA, Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BLYE-r0-eb0e2af0dffe04e1.html) | `BLYE-r0-eb0e2af0dffe04e1` | `52` | Joybus · MultiBoot · 4P Link |
| `ACBJ` | **Gekitou! Car Battler Go!! (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ACBJ-r0-eb3a10e90dda5395.html) | `ACBJ-r0-eb3a10e90dda5395` | `99` | Joybus · MultiBoot · 4P Link |
| `B4GJ` | **Tennis no Ouji-sama 2004 - Glorious Gold (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B4GJ-r0-ebe027f621b219cf.html) | `B4GJ-r0-ebe027f621b219cf` | `A4` | Joybus · MultiBoot · 4P Link |
| `BGZH` | **Madagascar (Netherlands)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BGZH-r0-ec2b35208291538a.html) | `BGZH-r0-ec2b35208291538a` | `52` | Joybus · MultiBoot |
| `BW5E` | **Combo Pack - Sonic Advance + Sonic Pinball Party (USA) (En,Ja,Fr,De,Es+En,Ja,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BW5E-r0-ec51663053a8b8df.html) | `BW5E-r0-ec51663053a8b8df` | `8P` | Joybus · MultiBoot · 4P Link |
| `BCAZ` | **Cars (Europe) (Sv,No,Da,Fi)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BCAZ-r0-ece3c5e15d8ceafa.html) | `BCAZ-r0-ece3c5e15d8ceafa` | `78` | Joybus · MultiBoot |
| `A3IJ` | [Boktai - The Sun Is in Your Hand (USA) (Sample)](Boktai-The-Sun-Is-in-Your-Hand) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A3IJ-r224-ecfc68885942fab1.html) | `A3IJ-r224-ecfc68885942fab1` | `GB` | Joybus · MultiBoot · 4P Link |
| `ALEE` | **Bruce Lee - Return of the Legend (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ALEE-r0-ecfd25e7b6f9d5c5.html) | `ALEE-r0-ecfd25e7b6f9d5c5` | `7D` | Joybus · MultiBoot |
| `A9QJ` | **Kururin Paradise (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A9QJ-r0-ed9bac12fe065d11.html) | `A9QJ-r0-ed9bac12fe065d11` | `01` | Joybus · MultiBoot · 4P Link |
| `AWUP` | **Sabre Wulf (Europe) (En,Fr,De)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AWUP-r0-edcb010dd8ad83bb.html) | `AWUP-r0-edcb010dd8ad83bb` | `78` | Joybus · MultiBoot |
| `RZWE` | [WarioWare - Twisted! (USA, Australia)](WarioWare-Twisted) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/RZWE-r0-ee1f05e0dde1ca1c.html) | `RZWE-r0-ee1f05e0dde1ca1c` | `01` | Joybus · MultiBoot |
| `????` | **ee716c7032fa75b0** | `` | `01` | Joybus |
| `BGZJ` | **Madagascar (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BGZJ-r0-ee89d36e50be4099.html) | `BGZJ-r0-ee89d36e50be4099` | `B2` | Joybus · MultiBoot |
| `BPRD` | [Pokemon - Feuerrote Edition (Germany)](Pokemon-Feuerrote-Edition) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPRD-r0-eed4fb0242bcbb6e.html) | `BPRD-r0-eed4fb0242bcbb6e` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `AVEE` | **Ultimate Beach Soccer (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AVEE-r0-eed58607e7c099dc.html) | `AVEE-r0-eed58607e7c099dc` | `6U` | Joybus · MultiBoot |
| `AL4E` | **DemiKids - Light Version (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AL4E-r0-ef4c3e3d2147505a.html) | `AL4E-r0-ef4c3e3d2147505a` | `EB` | Joybus · MultiBoot · 4P Link |
| `BD4E` | [Crash Bandicoot Purple - Ripto's Rampage (USA)](Crash-Bandicoot-Purple-Riptos-Rampage) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BD4E-r0-ef59bc4de5806ba1.html) | `BD4E-r0-ef59bc4de5806ba1` | `7D` | Joybus · MultiBoot · 4P Link |
| `BZCE` | **Suite Life of Zack & Cody, The - Tipton Caper (USA) (En,Fr)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZCE-r0-ef9a36641e738c4a.html) | `BZCE-r0-ef9a36641e738c4a` | `4Q` | Joybus · 4P Link |
| `BMXJ` | [Metroid - Zero Mission (Japan) (Virtual Console)](Metroid-Zero-Mission-BMXJ-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMXJ-r0-f082be55a3e233d4.html) | `BMXJ-r0-f082be55a3e233d4` | `01` | Joybus · MultiBoot · 4P Link |
| `AFEJ` | [Fire Emblem - Rekka no Ken (Japan) (Beta) (2003-02-19)](Fire-Emblem-Rekka-no-Ken) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AFEJ-r0-f08ba500343d0663.html) | `AFEJ-r0-f08ba500343d0663` | `01` | Joybus · MultiBoot · 4P Link |
| `A9RE` | **Road Rash - Jailbreak (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A9RE-r0-f0af99188e7ffaf0.html) | `A9RE-r0-f0af99188e7ffaf0` | `20` | Joybus · MultiBoot |
| `AE7E` | [Fire Emblem (USA, Australia)](Fire-Emblem) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AE7E-r0-f1200d19771b366b.html) | `AE7E-r0-f1200d19771b366b` | `01` | Joybus · MultiBoot · 4P Link |
| `BODE` | **Oddworld - Munch's Oddysee (USA, Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BODE-r0-f172f3cadf5e084f.html) | `BODE-r0-f172f3cadf5e084f` | `78` | Joybus · MultiBoot |
| `BZ3P` | **Megaman Zero 3 (Europe) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZ3P-r0-f1a47e675e91a0c3.html) | `BZ3P-r0-f1a47e675e91a0c3` | `08` | Joybus · MultiBoot · 4P Link |
| `BLRJ` | **Lord of the Rings, The - Ou no Kikan (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BLRJ-r0-f250158fe77e6a26.html) | `BLRJ-r0-f250158fe77e6a26` | `13` | Joybus · MultiBoot · 4P Link |
| `BZMJ` | **Zelda no Densetsu - Fushigi no Boushi (Japan) (Demo) (Kiosk, GameCube)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZMJ-r0-f2e91f7f9950ae84.html) | `BZMJ-r0-f2e91f7f9950ae84` | `01` | Joybus · MultiBoot · 4P Link |
| `B8ME` | [Mario Party Advance (USA) (Virtual Console)](Mario-Party-Advance) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B8ME-r0-f306036d138eee83.html) | `B8ME-r0-f306036d138eee83` | `01` | Joybus · MultiBoot · 4P Link |
| `BUYP` | **Ant Bully, The (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BUYP-r0-f3092e3e2da1f3e2.html) | `BUYP-r0-f3092e3e2da1f3e2` | `5D` | Joybus · MultiBoot · 4P Link |
| `B8KP` | **Kirby & The Amazing Mirror (Europe) (En,Fr,De,Es,It) (Virtual Console)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B8KP-r0-f31427d1702f4e3b.html) | `B8KP-r0-f31427d1702f4e3b` | `01` | Joybus · MultiBoot · 4P Link |
| `AVCE` | **Corvette (USA) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AVCE-r0-f3c17d6681771598.html) | `AVCE-r0-f3c17d6681771598` | `6S` | Joybus · MultiBoot · 4P Link |
| `B8DE` | **Around the World in 80 Days (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B8DE-r0-f3c3586a824ac671.html) | `B8DE-r0-f3c3586a824ac671` | `FL` | Joybus · MultiBoot |
| `BMEE` | **Max Payne (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMEE-r0-f40118daf0fa2a80.html) | `BMEE-r0-f40118daf0fa2a80` | `7S` | Joybus · MultiBoot · 4P Link |
| `BURE` | **Paws & Claws - Pet Resort (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BURE-r0-f40310c87c739f33.html) | `BURE-r0-f40310c87c739f33` | `78` | Joybus · MultiBoot |
| `BY6E` | **Yu-Gi-Oh! - Ultimate Masters - World Championship Tournament 2006 (USA) (En,Ja,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BY6E-r0-f405c620da05a817.html) | `BY6E-r0-f405c620da05a817` | `A4` | Joybus · MultiBoot · 4P Link |
| `BM7X` | **Madagascar - Operation Penguin (Europe) (Fr,De)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BM7X-r0-f410c3b3273220f7.html) | `BM7X-r0-f410c3b3273220f7` | `52` | Joybus · MultiBoot |
| `AS4E` | **Shrek - Swamp Kart Speedway (USA) (En,Fr,De,Es,It,Nl) (Rev 1)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AS4E-r1-f429b77fbbac75ca.html) | `AS4E-r1-f429b77fbbac75ca` | `6S` | Joybus · MultiBoot · 4P Link |
| `AEEE` | **Ballistic - Ecks vs. Sever (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AEEE-r0-f4ce2962ef8e9a87.html) | `AEEE-r0-f4ce2962ef8e9a87` | `6L` | Joybus · MultiBoot · 4P Link |
| `BMGE` | [Mario Golf - Advance Tour (USA) (Virtual Console)](Mario-Golf-Advance-Tour-BMGE-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMGE-r0-f505c6409f36e1c4.html) | `BMGE-r0-f505c6409f36e1c4` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `BM2J` | [Momotarou Dentetsu G - Gold Deck o Tsukure! (Japan)](Momotarou-Dentetsu-G-Gold-Deck-o-Tsukure) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BM2J-r0-f5853a1d314d9f53.html) | `BM2J-r0-f5853a1d314d9f53` | `18` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `BMGE` | [Mario Golf - Advance Tour (USA)](Mario-Golf-Advance-Tour-BMGE-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMGE-r0-f58b827e5b1d2ccb.html) | `BMGE-r0-f58b827e5b1d2ccb` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `BHTE` | [Harry Potter and the Prisoner of Azkaban (USA, Europe) (En,Fr,De,Es,It,Nl,Da)](Harry-Potter-and-the-Prisoner-of-Azkaban) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BHTE-r0-f596a7b90af7504c.html) | `BHTE-r0-f596a7b90af7504c` | `69` | Joybus · MultiBoot · 4P Link |
| `ADME` | **Doom (USA, Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ADME-r0-f5f4f0aac6c1884e.html) | `ADME-r0-f5f4f0aac6c1884e` | `52` | Joybus · 4P Link |
| `AGRP` | **ESPN Final Round Golf (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AGRP-r0-f62e40330e329a57.html) | `AGRP-r0-f62e40330e329a57` | `A4` | Joybus · MultiBoot · 4P Link |
| `AMOJ` | **EX Monopoly (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AMOJ-r0-f649513b06b42a8d.html) | `AMOJ-r0-f649513b06b42a8d` | `A7` | Joybus · MultiBoot · 4P Link |
| `ARAJ` | **Shin Nihon Pro Wrestling - Toukon Retsuden Advance (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/ARAJ-r0-f67243265283b887.html) | `ARAJ-r0-f67243265283b887` | `DA` | Joybus · 4P Link |
| `BH5D` | **Ab durch die Hecke (Germany)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BH5D-r0-f67c84a4b7054e46.html) | `BH5D-r0-f67c84a4b7054e46` | `52` | Joybus · MultiBoot |
| `BECJ` | **Angel Collection 2 - Pichimo ni Narou (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BECJ-r0-f6d5c0077060a5f2.html) | `BECJ-r0-f6d5c0077060a5f2` | `BL` | Joybus · MultiBoot · 4P Link |
| `AC5J` | **Shin Megami Tensei Devil Children - Yami no Sho (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AC5J-r0-f74115d7e84475c9.html) | `AC5J-r0-f74115d7e84475c9` | `EB` | Joybus · MultiBoot · 4P Link |
| `A9QC` | **Zhuanzhuanbang Tiantang (China) (Proto)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A9QC-r0-f755bd508ea93b43.html) | `A9QC-r0-f755bd508ea93b43` | `FQ` | Joybus · MultiBoot · 4P Link |
| `AYDP` | **Yu-Gi-Oh! - Dungeon Dice Monsters (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AYDP-r0-f7809568ca8d8648.html) | `AYDP-r0-f7809568ca8d8648` | `A4` | Joybus · MultiBoot · 4P Link |
| `BPGS` | [Pokemon - Edicion Verde Hoja (Spain)](Pokemon-Edicion-Verde-Hoja) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPGS-r0-f8908e0bd32cf270.html) | `BPGS-r0-f8908e0bd32cf270` | `01` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `BJKE` | **Juka and the Monophonic Menace (USA) (En,Fr,Es)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BJKE-r0-f8b190797f13f811.html) | `BJKE-r0-f8b190797f13f811` | `S5` | Joybus · 4P Link |
| `AIEJ` | **Isseki Hatchou - Kore 1ppon de 8shurui! (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AIEJ-r0-f8d2857075b2de7b.html) | `AIEJ-r0-f8d2857075b2de7b` | `A4` | Joybus · MultiBoot · 4P Link |
| `A3EJ` | **Bakuten Shoot Beyblade 2002 - Gekisen! Team Battle!! Kouryuu no Shou - Daichi Hen (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A3EJ-r0-f8f50e0e49438f4b.html) | `A3EJ-r0-f8f50e0e49438f4b` | `18` | Joybus · MultiBoot · 4P Link |
| `BDGE` | [Digimon Racing (USA) (En,Fr,De,Es,It)](Digimon-Racing) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BDGE-r0-f955ffeb7bed54f7.html) | `BDGE-r0-f955ffeb7bed54f7` | `B2` | Joybus · MultiBoot · 4P Link · Wireless RFU |
| `B4BJ` | **Rockman EXE 4 - Tournament Blue Moon (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B4BJ-r0-f976a84ef226e47d.html) | `B4BJ-r0-f976a84ef226e47d` | `08` | Joybus · MultiBoot · 4P Link |
| `AYNP` | **Planet of the Apes (Europe) (En,Fr,De,Es,It,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AYNP-r0-f978a8942f9bce21.html) | `AYNP-r0-f978a8942f9bce21` | `41` | Joybus · MultiBoot |
| `BFBP` | **2 Disney Games - Disney Sports - Football + Disney Sports - Skateboarding (Europe) (En,Fr,De,Es,It)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BFBP-r0-f97c95207d412842.html) | `BFBP-r0-f97c95207d412842` | `4Q` | Joybus · MultiBoot · 4P Link |
| `BX2E` | **2 in 1 Game Pack - Spider-Man - Mysterio's Menace + X2 - Wolverine's Revenge (USA, Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BX2E-r0-f980ba7a26aa6b59.html) | `BX2E-r0-f980ba7a26aa6b59` | `52` | Joybus · MultiBoot |
| `A4DJ` | **Disney Sports - Skateboarding (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A4DJ-r0-f9aa6ca453f66f3c.html) | `A4DJ-r0-f9aa6ca453f66f3c` | `A4` | Joybus · MultiBoot · 4P Link |
| `AZUJ` | **Street Fighter Zero 3 Upper (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AZUJ-r0-fa5e790e88874eb9.html) | `AZUJ-r0-fa5e790e88874eb9` | `08` | Joybus · MultiBoot · 4P Link |
| `BIDP` | **Pop Idol (Europe)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BIDP-r0-fa7cad05194fec86.html) | `BIDP-r0-fa7cad05194fec86` | `36` | Joybus · MultiBoot |
| `A39J` | **Lode Runner (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A39J-r0-fb0c784708af1d93.html) | `A39J-r0-fb0c784708af1d93` | `8N` | Joybus · MultiBoot · 4P Link |
| `A2RE` | [Bratz (USA) (En,Fr,Es)](Bratz) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A2RE-r0-fb4811eac43aa876.html) | `A2RE-r0-fb4811eac43aa876` | `41` | Joybus · MultiBoot |
| `BF2D` | **Cosmo & Wanda - Wenn Elfen Helfen! - Das Schattenduell (Germany)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BF2D-r0-fb967e22feda4c81.html) | `BF2D-r0-fb967e22feda4c81` | `78` | Joybus |
| `BCAX` | **Cars (Europe) (Fr,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BCAX-r0-fbda2214c8a94361.html) | `BCAX-r0-fbda2214c8a94361` | `78` | Joybus · MultiBoot |
| `AGSI` | **Golden Sun (Italy)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AGSI-r0-fc6ef60c1c271de7.html) | `AGSI-r0-fc6ef60c1c271de7` | `01` | Joybus · MultiBoot · 4P Link |
| `BMXE` | [Metroid - Zero Mission (USA)](Metroid-Zero-Mission-BMXE-3) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMXE-r0-fc94f65380b65b87.html) | `BMXE-r0-fc94f65380b65b87` | `01` | Joybus · MultiBoot · 4P Link |
| `BQPE` | **Kim Possible 3 - Team Possible (USA) (En,Fr)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BQPE-r0-fcfd38827038c5d4.html) | `BQPE-r0-fcfd38827038c5d4` | `4Q` | Joybus · MultiBoot · 4P Link |
| `BU2E` | **2 Games in 1 - SpongeBob SquarePants - Battle for Bikini Bottom + Nicktoons - Freeze Frame Frenzy (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BU2E-r0-fd3a8e2d1222b9f8.html) | `BU2E-r0-fd3a8e2d1222b9f8` | `78` | Joybus · MultiBoot |
| `A2UJ` | [Mother 1+2 (Japan)](Mother-1-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A2UJ-r0-fd444702f465698e.html) | `A2UJ-r0-fd444702f465698e` | `01` | Joybus · MultiBoot |
| `BZUE` | **Teen Titans 2 (USA) (En,Fr)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZUE-r0-fd706b370ef5905f.html) | `BZUE-r0-fd706b370ef5905f` | `5G` | Joybus · MultiBoot · 4P Link |
| `BF6E` | **FIFA Soccer 06 (USA, Europe) (En,Fr,De,Es,It,Nl)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BF6E-r0-fd822d9b835158da.html) | `BF6E-r0-fd822d9b835158da` | `69` | Joybus · MultiBoot · 4P Link |
| `BZ4E` | [Final Fantasy IV Advance (USA)](Final-Fantasy-IV-Advance) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BZ4E-r0-fdc7a48c4cf22746.html) | `BZ4E-r0-fdc7a48c4cf22746` | `01` | Joybus · MultiBoot |
| `BCAI` | **Cars - Motori Ruggenti (Italy)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BCAI-r0-fdda6791920c9ab2.html) | `BCAI-r0-fdda6791920c9ab2` | `78` | Joybus · MultiBoot |
| `A6RE` | **Shifting Gears - Road Trip (USA)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/A6RE-r0-fe8256ea951832bf.html) | `A6RE-r0-fe8256ea951832bf` | `5Z` | Joybus · MultiBoot · 4P Link |
| `BMHJ` | **Medal of Honor Advance (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMHJ-r0-fe9cc7ce1702b1a0.html) | `BMHJ-r0-fe9cc7ce1702b1a0` | `13` | Joybus · MultiBoot · 4P Link |
| `BMME` | **Scooby-Doo! - Mystery Mayhem (USA) (En,Fr)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMME-r0-feb46a26569f4fbb.html) | `BMME-r0-feb46a26569f4fbb` | `78` | Joybus · MultiBoot |
| `BQ7X` | **Monster House (Europe) (En,Fr,De,Es)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BQ7X-r0-ff1a8f57761b12c1.html) | `BQ7X-r0-ff1a8f57761b12c1` | `78` | Joybus · MultiBoot · 4P Link |
| `AQCJ` | **Combat Choro Q - Advance Daisakusen (Japan)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/AQCJ-r0-ff2a0408d0c01364.html) | `AQCJ-r0-ff2a0408d0c01364` | `A7` | Joybus · MultiBoot |
| `B4OX` | [Sims 2, The - Pets (Europe) (En,Fr,De,Es,It,Nl)](Sims-2-The-Pets) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B4OX-r0-ff7ba5c9a372373c.html) | `B4OX-r0-ff7ba5c9a372373c` | `69` | Joybus · MultiBoot · 4P Link |
| `BVCJ` | **bit Generations - Dotstream (Japan) (En)** · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BVCJ-r0-ffb57892f1e70946.html) | `BVCJ-r0-ffb57892f1e70946` | `01` | Joybus · MultiBoot |

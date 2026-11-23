# Nintendo Wireless Adapter (AGB-015 RFU) Protocol & Architecture

> **[← Home](Home)** · **[Link & Multiplayer Communications](Link-Multiplayer)** · **[Corpus Interactive Inspector](https://jidoughost-tl.github.io/gbakit/link-multiplayer.html#rfu-inspector)** · Clean-room register specifications, 32-bit SIO protocol, RF frame layout, command set, and catalog of all 123 supported retail titles.

| Hardware Specification | Clean-Room Parameter / Characteristic |
| --- | --- |
| **Accessory Model** | AGB-015 (Nintendo Game Boy Advance Wireless Adapter) |
| **RF Transceiver & Baseband** | Integrated 2.4 GHz ISM band RF baseband microcontroller (Mitsumi architecture) |
| **SIO Bus Interface** | 32-bit Synchronous SIO mode (`SIODATA32` @ `0x04000120`, `SIOCNT` @ `0x04000128`) |
| **Bus Clock Rate** | 2 MHz SIO shift clock (driven by GBA internal clock / Master mode) |
| **Power Supply** | 3.3V DC via Pin 1 (`VCC`) on the 6-pin `EXT.` serial port (~1mA current) |
| **Supported Retail Titles** | **123 commercial releases** across Pokémon, Mega Man, Boktai, Digimon, and classic series |
| **SDK Firmware Signatures** | `RFU_V1024`, `RFU-MBOOT`, `NINTENDOSio32ID` |

---

## 1. Physical Architecture & Baseband Circuitry

The AGB-015 Wireless Adapter clips securely into the cartridge notch of the Game Boy Advance console and connects electrically to the 6-pin `EXT.` serial port. Internally, the adapter houses:
- **Baseband Microcontroller:** Dedicated 2.4 GHz packet processor managing radio channels, frequency hopping, packet queues, and hardware frame integrity.
- **RF Front-End:** High-frequency 2.4 GHz antenna and transceiver operating in the unlicensed ISM radio band.
- **Onboard Packet FIFO:** Transmit and receive buffers that decouple real-time radio packet transmission from the GBA CPU's frame-rendering loop.
- **Hardware Frame Check Sequence:** Automatic CRC-16 checksum verification and retransmission retry logic.

---

## 2. 32-Bit SIO Communication Protocol (`0x9966LLCC`)

Communication between the GBA CPU and the AGB-015 baseband microcontroller occurs over the synchronous 32-bit serial interface (`SIODATA32` at `0x04000120`) operating at a 2 MHz shift clock rate. Every command exchange follows a rigid framing convention:

### Host-to-Device Command Packet Framing
```text
+-----------------------+-------------------+---------------------+
| Bits 31..16 (16 bits) | Bits 15..8 (8 bits)| Bits 7..0 (8 bits)  |
+-----------------------+-------------------+---------------------+
| Preamble / Sync Word  | Payload Word Count| Command Opcode      |
|        0x9966         |      LL (words)   |      CC (0x10..0x3D)|
+-----------------------+-------------------+---------------------+
```

- **Preamble Sync (`0x9966`):** Hardware synchronization pattern recognized by the baseband controller.
- **Payload Length (`LL`):** Specifies the number of following 32-bit payload words (`0x00`..`0x60`, up to 96 words / 384 bytes).
- **Command Opcode (`CC`):** Selects the requested action (`0x10`..`0x3D`).

### Device-to-Host Response Framing
- **Command Success ACK:** Returns `0x9966LL(CC + 0x80)`, where `(CC + 0x80)` denotes acknowledgement of command `CC`, followed by `LL` response payload words.
- **Error Frame (`0x996601EE`):** Indicates a command failure, buffer overflow, or RF communication error, followed by a 32-bit error bitfield word.

---

## 3. Complete AGB-015 RFU Command Set (20 Opcodes)

| Opcode | Command Name | SIO Frame (`0x9966LLCC`) | Direction | Payload Length | Functional Purpose |
| --- | --- | --- | --- | --- | --- |
| `0x10` | `SYSTEM_RESET` | `0x99660010` | GBA → RFU | 0 words | Resets internal Mitsumi baseband microcontroller, flushes transmit/receive buffers, initializes 2.4 GHz RF state machine. |
| `0x11` | `SYSTEM_STATUS` | `0x99660011` | GBA → RFU | 0 words | Interrogates adapter state; returns 2 words: firmware version (e.g. `0x01024`), hardware revision, and current RF link status. |
| `0x12` | `SYSTEM_CONFIG` | `0x99660312` | GBA → RFU | 3 words | Configures RF frequency channel (2.402–2.480 GHz ISM band), TX power output, and packet retransmission retry count. |
| `0x13` | `SYSTEM_SLEEP` | `0x99660013` | GBA → RFU | 0 words | Puts RF baseband controller into ultra-low-power standby mode (~10 µA current draw). |
| `0x14` | `SYSTEM_WAKEUP` | `0x99660014` | GBA → RFU | 0 words | Wakes baseband controller from standby mode; re-engages 2.4 GHz phase-locked loop (PLL). |
| `0x15` | `BROADCAST_BEACON_START` | `0x9966LL15` | GBA → RFU | Variable (1..6) | Starts transmission of periodic beacon frames advertising game room, game code, host nickname, and player slots. |
| `0x16` | `BROADCAST_SEARCH` | `0x99660116` | GBA → RFU | 1 word | Scans all 2.4 GHz radio channels for active host beacon packets matching target game code. |
| `0x17` | `CONNECT_REQUEST` | `0x99660217` | GBA → RFU | 2 words | Client initiates peer-to-peer connection request to a discovered host ID. |
| `0x18` | `CONNECT_ACCEPT` | `0x99660118` | GBA → RFU | 1 word | Host accepts incoming connection from client unit ID. |
| `0x19` | `CONNECT_REJECT` | `0x99660119` | GBA → RFU | 1 word | Host rejects connection request (e.g. lobby full, version mismatch). |
| `0x1A` | `CONNECT_STATUS` | `0x9966001A` | GBA → RFU | 0 words | Queries link status of connected client slots, link quality metrics, and RSSI signal levels. |
| `0x20` | `DATA_SEND_READY` | `0x99660020` | GBA → RFU | 0 words | Checks if the internal transmit FIFO buffer has capacity for outgoing packet frames. |
| `0x24` | `DATA_SEND` / `BROADCAST_BEACON` | `0x9966LL24` | GBA → RFU | Variable (1..60) | Enqueues user data packet or broadcasts host room beacon over 2.4 GHz RF. Calculates CRC-16. |
| `0x25` | `DATA_RECV` | `0x99660025` | GBA → RFU | 0 words | Reads received packet payload from internal receive FIFO into GBA CPU memory. |
| `0x26` | `DATA_FLUSH` | `0x99660026` | GBA → RFU | 0 words | Flushes transmit and receive FIFO buffers; discards unread packets. |
| `0x27` | `SCAN_RESPONSE` | `0x9966LL27` | RFU → GBA | Variable (1..60) | Returns discovered active host beacons and room metadata to searching client consoles. |
| `0x28` | `CONNECT_HANDSHAKE` | `0x9966LL28` | Bidirectional | Variable (1..4) | Connect request from client and host slot allocation accept (Slots 0..3). |
| `0x29` | `DISCONNECT_NOTICE` | `0x99660129` | Bidirectional | 1 word | Graceful departure notification from participating trainer slot. |
| `0x30` | `UNION_ROOM_SYNC` / `MBOOT_INIT` | `0x9966LL30` | Bidirectional | Variable (1..60) | Union Room chat message broadcast, trainer coordinates, and party metadata sync. |
| `0x31` | `MULTIBOOT_HEADER_SEND` | `0x99663031` | GBA → RFU | 48 words (192 B) | Broadcasts 192-byte standard cartridge header to listening client consoles. |
| `0x32` | `MULTIBOOT_PAYLOAD_SEND` | `0x9966LL32` | GBA → RFU | Variable (1..60) | Broadcasts encrypted chunks of MultiBoot executable payload to slave consoles. |
| `0x33` | `MULTIBOOT_EXEC` | `0x99660133` | GBA → RFU | 1 word | Broadcasts final verification token and execution trigger to start slave game execution in EWRAM. |
| `0x3D` | `DISCONNECT` | `0x9966013D` | GBA → RFU | 1 word | Gracefully disconnects node from active session and returns radio to idle state. |

---

## 4. 32-Bit SIO UART Framing & Clock Arbitration

Communication between the GBA ARM7TDMI core and the AGB-015 Mitsumi baseband processor operates over the synchronous 32-bit Serial Input/Output interface:
- **SIO Data Register:** `SIODATA32` (`0x04000120`) transfers 32 bits per shift cycle.
- **SIO Control Register:** `SIOCNT` (`0x04000128`):
  - Bits `12..13` = `00b`: Normal 32-bit synchronous serial mode.
  - Bits `0..1` = `11b`: Internal 2 MHz shift clock (`2,000,000 bps`).
  - Bit `14` = `1b`: SIO Interrupt Request (IRQ) asserted on 32-bit transfer completion.
- **Transfer Latency:** A 32-bit word shifts in 16 clock cycles at 2 MHz, completing in 128 GBA CPU cycles (~7.6 µs at 16.78 MHz).
- **Packet Wire Framing:**
  ```text
  +-------------------------+--------------------+-------------------+
  |  Bits 31..16 (16 bits)  | Bits 15..8 (8 bits)| Bits 7..0 (8 bits)|
  +-------------------------+--------------------+-------------------+
  |   Preamble Sync Word    | Payload Word Count |  Command Opcode   |
  |         0x9966          |     LL (words)     |    CC (Opcode)    |
  +-------------------------+--------------------+-------------------+
  ```
- **CRC-16-CCITT:** Frame integrity is secured via CRC-16 polynomial `x^16 + x^12 + x^5 + 1` (`0x1021`) initialized to `0xFFFF` over the header word, slot mask, and payload words.

---

## 5. Pokémon Union Room Protocol Suite & State Machine

In *Pokémon FireRed*, *LeafGreen*, and *Emerald*, the 2F Pokémon Center Wireless Club Union Room operates an authentic 6-phase state machine coordinating peer discovery, slot arbitration, grid movement, and chat:

```mermaid
sequenceDiagram
    autonumber
    participant Host as Host (Slot 0: RED - FireRed)
    participant C1 as Client 1 (Slot 1: LEAF - LeafGreen)
    participant C2 as Client 2 (Slot 2: BRENDAN - Emerald)
    participant C3 as Client 3 (Slot 3: MAY - LeafGreen)

    Note over Host,C3: Phase 1: RFU Initialization & Baseband Reset
    Host->>Host: 0x99660010 (SYSTEM_RESET) - Flush FIFOs
    Host->>Host: 0x99660211 (SYSTEM_STATUS) -> RFU_V1024 OK

    Note over Host,C3: Phase 2: Host Beacon Broadcast (2.4 GHz RF)
    Host->>C1: 0x99660424 (BROADCAST_BEACON: 'BPRE', 'RED', Room 0x2001)
    Host->>C2: 0x99660424 (BROADCAST_BEACON: 'BPRE', 'RED', Room 0x2001)
    Host->>C3: 0x99660424 (BROADCAST_BEACON: 'BPRE', 'RED', Room 0x2001)

    Note over Host,C3: Phase 3: Client Discovery & Channel Scan
    C1-->>Host: 0x99660627 (SCAN_RESPONSE: 'BPGE', 'LEAF')
    C2-->>Host: 0x99660627 (SCAN_RESPONSE: 'BPEE', 'BRENDAN')
    C3-->>Host: 0x99660627 (SCAN_RESPONSE: 'BPGE', 'MAY')

    Note over Host,C3: Phase 4: Connection Handshake & 4-Slot Allocation
    Host->>C1: 0x99660428 (CONNECT_HANDSHAKE: Mask 0x0F, Slot 1 OK)
    Host->>C2: 0x99660428 (CONNECT_HANDSHAKE: Mask 0x0F, Slot 2 OK)
    Host->>C3: 0x99660428 (CONNECT_HANDSHAKE: Mask 0x0F, Slot 3 OK)

    Note over Host,C3: Phase 5: Union Room Synchronization
    Host->>C1: 0x99660430 (COORDINATES: RED X:12,Y:8 | LEAF X:14,Y:8)
    Host->>C2: 0x99660430 (COORDINATES: BREN X:10,Y:6 | MAY X:16,Y:6)
    Host->>C3: 0x99660830 (CHAT: "HELLO!", "LETS BTL", "TRADE?", "NICE!")
    Host->>C1: 0x99660430 (CARDS: TID, Party 6, Star Ratings)

    Note over Host,C3: Phase 6: Graceful Disconnect
    C2-->>Host: 0x99660129 (DISCONNECT_NOTICE: Slot 2 Exit)
    Host->>C1: 0x9966013D (DISCONNECT_COMPLETE: Baseband Idle)
```

### Protocol State Machine Phases

1. **Phase 1: RFU Initialization & Reset (`0x0010` / `0x0011`):**
   - Opcode `0x0010` (`SYSTEM_RESET`): Resets the internal Mitsumi RF baseband controller and purges transmit/receive FIFO buffers.
   - Opcode `0x0011` (`SYSTEM_STATUS`): Interrogates baseband firmware revision (`0x01024` for driver string `RFU_V1024`) and confirms PLL lock.
2. **Phase 2: Host Beacon Broadcast (`0x0024`):**
   - Transmits periodic beacon advertising:
     - Game code: `0x42505245` (`BPRE` Pokémon FireRed)
     - Trainer Name: `0x52454400` (`RED\0`)
     - Trainer ID & Gender: `0x13370001` (TID 4919, Male avatar)
     - Room Facility: `0x20010004` (Union Room `0x2001`, Max 4 slots)
3. **Phase 3: Client Peer Discovery & Scan (`0x0027`):**
   - Clients scan 2.4 GHz RF channels, identify host beacons, and return scan response metadata with game codes and trainer names.
4. **Phase 4: Connection Handshake & Slot Allocation (`0x0028`):**
   - Clients request entry; host validates version compatibility and allocates slots:
     - Slot 0: Host (`RED` / `BPRE`)
     - Slot 1: Client 1 (`LEAF` / `BPGE`)
     - Slot 2: Client 2 (`BRENDAN` / `BPEE`)
     - Slot 3: Client 3 (`MAY` / `BPGE`)
5. **Phase 5: Union Room Chat & Trainer Synchronization (`0x0030`):**
   - **Movement Coordinates:** Synchronizes 2D grid positions (X, Y) and facing directions (UP, DOWN, LEFT, RIGHT).
   - **8-Byte Chat Messages:** Broadcasts 8-character dialogue strings (`"HELLO!  "`, `"LETS BTL"`, `"TRADE?  "`, `"NICE!   "`).
   - **Trainer Cards:** Synchronizes trainer public metadata, party size (6 Pokémon), and badge progress.
6. **Phase 6: Graceful Disconnect (`0x0029` / `0x003D`):**
   - Opcode `0x0029` sends departure notice when a participant exits the room; opcode `0x003D` teardown returns the RF transceiver to low-power idle standby.

---

## 6. SIO Packet Dissector CLI Support (`gbakit link dissect`)

The `gbakit` CLI includes full support for dissecting, validating, and reporting RFU session captures:

```bash
# Dissect RFU capture with automatic protocol detection
gbakit link dissect data/pokemon-wireless-verification.json

# Force RFU frame unpacking and display
gbakit link dissect data/pokemon-wireless-verification.json --rfu

# Export dissection report as machine-readable JSON
gbakit link dissect data/pokemon-wireless-verification.json --json
```

### Dissector Frame Unpacking & Integrity Verification
- **Header Parsing:** Unpacks 32-bit command word `0x9966LLCC` into preamble (`0x9966`), word length (`LL`), and command opcode (`CC`).
- **Slot Mask Decoupling:** Identifies target and sender node slots (Bits 0..3 for Slots 0..3).
- **Payload Unpacking:** Displays 32-bit payload words in hex and decoded representations (coordinates, chat strings).
- **CRC-16 Check:** Recomputes CRC-16-CCITT across the frame and verifies zero transmission or bit errors.

---

## 7. Multi-Instance Visual Verification Gallery (4 Players)

Multi-perspective 240x160 screen captures and 480x320 2x2 multi-pane composite images recorded during the automated simulation runner (`scripts/run_pokemon_wireless_session.py`):

| Emulation Stage | Composite 4-Player Multi-Pane (480x320) | Active Protocol State |
| --- | --- | --- |
| **Stage 1: Boot** | <img src="assets/link-sessions/RFU_UNION_ROOM/composite_boot.png" width="320" /> | BIOS Logo Validation & Baseband Reset (`0x0010`) |
| **Stage 2: Title** | <img src="assets/link-sessions/RFU_UNION_ROOM/composite_title.png" width="320" /> | Title Screen & Wireless Adapter Interrogation (`0x0011`) |
| **Stage 3: Receptionist** | <img src="assets/link-sessions/RFU_UNION_ROOM/composite_receptionist.png" width="320" /> | 2F Wireless Club Entry & Host Beacon Broadcast (`0x0024`) |
| **Stage 4: Union Room** | <img src="assets/link-sessions/RFU_UNION_ROOM/composite_union_room.png" width="320" /> | 4-Player Union Room Coordinates & Chat Sync (`0x0030`) |

---

## 8. Complete Catalog of 123 Wireless Adapter Titles

| Game Code | Game Title | Release Key | Maker | Detected RFU Driver Signatures |
| --- | --- | --- | --- | --- |
| `BKAJ` | [Sennen Kazoku (Japan)](Sennen-Kazoku-BKAJ-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BKAJ-r0-0000c46dc2c00c45.html) | `BKAJ-r0-0000c46dc2c00c45` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `FMBJ` | [Famicom Mini 11 - Mario Bros. (Japan)](Famicom-Mini-11-Mario-Bros) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/FMBJ-r0-06438689da8fca36.html) | `FMBJ-r0-06438689da8fca36` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BTMP` | [Mario Power Tennis (Europe) (En,Fr,De,Es,It)](Mario-Power-Tennis-BTMP) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BTMP-r0-0a27490e4cfa8ea1.html) | `BTMP-r0-0a27490e4cfa8ea1` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `U33J` | [Shin Bokura no Taiyou - Gyakushuu no Sabata (Japan)](Shin-Bokura-no-Taiyou-Gyakushuu-no-Sabata) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/U33J-r0-0b170fc99def2ca5.html) | `U33J-r0-0b170fc99def2ca5` | `A4` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `FDME` | [Classic NES Series - Dr. Mario (USA, Europe)](Classic-NES-Series-Dr-Mario) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/FDME-r0-0c8e7923a5fbb99f.html) | `FDME-r0-0c8e7923a5fbb99f` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BRBP` | [Megaman - Battle Network 5 - Team Protoman (Europe) (Virtual Console)](Megaman-Battle-Network-5-Team-Protoman-BRBP-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BRBP-r0-0daf07681f2f2cf4.html) | `BRBP-r0-0daf07681f2f2cf4` | `08` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `FWCJ` | [Famicom Mini 14 - Wrecking Crew (Japan)](Famicom-Mini-14-Wrecking-Crew) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/FWCJ-r0-156b442e17cfa1c5.html) | `FWCJ-r0-156b442e17cfa1c5` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BRKP` | [Megaman - Battle Network 5 - Team Colonel (Europe)](Megaman-Battle-Network-5-Team-Colonel-BRKP-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BRKP-r0-1683e6593af074f5.html) | `BRKP-r0-1683e6593af074f5` | `08` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `BTMJ` | [Mario Tennis Advance (Japan) (Virtual Console)](Mario-Tennis-Advance-BTMJ) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BTMJ-r0-17e5e2c7f5e683fb.html) | `BTMJ-r0-17e5e2c7f5e683fb` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BMGJ` | [Mario Golf - GBA Tour (Japan) (Virtual Console)](Mario-Golf-GBA-Tour-BMGJ) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMGJ-r0-1cb988a7490c433a.html) | `BMGJ-r0-1cb988a7490c433a` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BDGP` | [Digimon Racing (Europe) (En,Fr,De,Es,It)](Digimon-Racing-BDGP) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BDGP-r0-1db82fb277eec515.html) | `BDGP-r0-1db82fb277eec515` | `B2` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BPRJ` | [Pocket Monsters - FireRed (Japan)](Pocket-Monsters-FireRed-BPRJ) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPRJ-r0-1e4af44b0c75cc86.html) | `BPRJ-r0-1e4af44b0c75cc86` | `01` | `NINTENDOSio32ID`, `RFU BOOT`, `RFU CONFIG`, `RFU CP POLL`, `RFU ERROR`, `RFU RESET`, `RFU SC POLL`, `RFU SEND ERR`, `RFU SP POLL`, `RFU START`, `RFU WAIT`, `RFU-MBOOT` |
| `BMGS` | [Mario Golf - Advance Tour (Spain)](Mario-Golf-Advance-Tour-BMGS) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMGS-r0-1e681d97301e790a.html) | `BMGS-r0-1e681d97301e790a` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BR6J` | [Rockman EXE 6 - Dennoujuu Falzar (Japan)](Rockman-EXE-6-Dennoujuu-Falzar-BR6J) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BR6J-r0-21300170c404371d.html) | `BR6J-r0-21300170c404371d` | `08` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `BKAJ` | [Sennen Kazoku (Japan) (Rev 1)](Sennen-Kazoku-BKAJ-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BKAJ-r1-219f91b477b908cc.html) | `BKAJ-r1-219f91b477b908cc` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `FICJ` | [Famicom Mini 03 - Ice Climber (Japan) (En)](Famicom-Mini-03-Ice-Climber) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/FICJ-r0-231935df9e0ddabb.html) | `FICJ-r0-231935df9e0ddabb` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BRXJ` | [Vattroller X - Taikenban (Japan) (Demo) (Kiosk, GameCube)](Vattroller-X-Taikenban) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BRXJ-r0-236d9d15f038de29.html) | `BRXJ-r0-236d9d15f038de29` | `B2` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BPRF` | [Pokemon - Version Rouge Feu (France)](Pokemon-Version-Rouge-Feu) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPRF-r0-245866842349cedb.html) | `BPRF-r0-245866842349cedb` | `01` | `NINTENDOSio32ID`, `RFU BOOT`, `RFU CONFIG`, `RFU CP POLL`, `RFU ERROR`, `RFU RESET`, `RFU SC POLL`, `RFU SEND ERR`, `RFU SP POLL`, `RFU START`, `RFU WAIT`, `RFU-MBOOT`, `RFU_V1024` |
| `BRBJ` | [Rockman EXE 5 - Team of Blues (Japan)](Rockman-EXE-5-Team-of-Blues-BRBJ) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BRBJ-r0-284ae3c7c9d3b6ea.html) | `BRBJ-r0-284ae3c7c9d3b6ea` | `08` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `BPGJ` | [Pocket Monsters - LeafGreen (Japan)](Pocket-Monsters-LeafGreen-BPGJ) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPGJ-r0-2957b392dc09fc8d.html) | `BPGJ-r0-2957b392dc09fc8d` | `01` | `NINTENDOSio32ID`, `RFU BOOT`, `RFU CONFIG`, `RFU CP POLL`, `RFU ERROR`, `RFU RESET`, `RFU SC POLL`, `RFU SEND ERR`, `RFU SP POLL`, `RFU START`, `RFU WAIT`, `RFU-MBOOT` |
| `BMIJ` | [Wagamama Fairy Mirumo de Pon! - Dokidoki Memorial Panic (Japan)](Wagamama-Fairy-Mirumo-de-Pon-Dokidoki-Memorial-Panic) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMIJ-r0-2af73b87af007ba1.html) | `BMIJ-r0-2af73b87af007ba1` | `A4` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `B85A` | [Hamtaro - Ham-Ham Games (Japan, USA) (En,Ja)](Tottoko-Hamutarou-Hamu-Hamu-Sports) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B85A-r0-2b20acddd425242b.html) | `B85A-r0-2b20acddd425242b` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `FICE` | [Classic NES Series - Ice Climber (USA, Europe)](Classic-NES-Series-Ice-Climber) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/FICE-r0-2f68937c830fe192.html) | `FICE-r0-2f68937c830fe192` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BPGE` | [Pokemon - LeafGreen Version (USA, Europe) (Rev 1)](Pokemon-LeafGreen-Version-BPGE) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPGE-r1-2f978f635b9593f6.html) | `BPGE-r1-2f978f635b9593f6` | `01` | `NINTENDOSio32ID`, `RFU BOOT`, `RFU CONFIG`, `RFU CP POLL`, `RFU ERROR`, `RFU RESET`, `RFU SC POLL`, `RFU SEND ERR`, `RFU SP POLL`, `RFU START`, `RFU WAIT`, `RFU-MBOOT`, `RFU_V1024` |
| `B2WE` | [Chronicles of Narnia, The - The Lion, the Witch and the Wardrobe (USA, Europe) (En,Fr,De,Es,It,Nl,Sv,Da)](Chronicles-of-Narnia-The-The-Lion-the-Witch-and-the-Wardrobe) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B2WE-r0-33f3b74cebf9b157.html) | `B2WE-r0-33f3b74cebf9b157` | `4Q` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BPEJ` | [Pocket Monsters - Emerald (Japan)](Pocket-Monsters-Emerald) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPEJ-r0-33f5610b9186b4ad.html) | `BPEJ-r0-33f5610b9186b4ad` | `01` | `NINTENDOSio32ID`, `RFU BOOT`, `RFU CONFIG`, `RFU CP POLL`, `RFU ERROR`, `RFU RESET`, `RFU SC POLL`, `RFU SEND ERR`, `RFU SP POLL`, `RFU START`, `RFU WAIT`, `RFU-MBOOT` |
| `B85A` | [Tottoko Hamutarou - Hamu-Hamu Sports (Japan) (Demo) (Kiosk, GameCube)](Tottoko-Hamutarou-Hamu-Hamu-Sports) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B85A-r0-3443f95585a844ff.html) | `B85A-r0-3443f95585a844ff` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `FCLJ` | [Famicom Mini 12 - Clu Clu Land (Japan)](Famicom-Mini-12-Clu-Clu-Land) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/FCLJ-r0-34851731cb778606.html) | `FCLJ-r0-34851731cb778606` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `FXVJ` | [Famicom Mini 07 - Xevious (Japan) (En)](Famicom-Mini-07-Xevious) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/FXVJ-r0-38b3924b1c39a6be.html) | `FXVJ-r0-38b3924b1c39a6be` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BTMJ` | [Mario Tennis Advance (Japan)](Mario-Tennis-Advance-BTMJ) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BTMJ-r0-3c98ffabbdf9dbc8.html) | `BTMJ-r0-3c98ffabbdf9dbc8` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `B4UP` | [Shrek - Super Slam (Europe) (En,Fr,De,Es,It,Nl)](Shrek-Super-Slam-B4UP) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B4UP-r0-3cae12daf38035a6.html) | `B4UP-r0-3cae12daf38035a6` | `52` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BPRE` | [Pokemon - FireRed Version (USA, Europe)](Pokemon-FireRed-Version-BPRE) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPRE-r0-3d0c79f1627022e1.html) | `BPRE-r0-3d0c79f1627022e1` | `01` | `NINTENDOSio32ID`, `RFU BOOT`, `RFU CONFIG`, `RFU CP POLL`, `RFU ERROR`, `RFU RESET`, `RFU SC POLL`, `RFU SEND ERR`, `RFU SP POLL`, `RFU START`, `RFU WAIT`, `RFU-MBOOT`, `RFU_V1024` |
| `B4UE` | [Shrek - Super Slam (USA)](Shrek-Super-Slam) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B4UE-r0-429d12571575453a.html) | `B4UE-r0-429d12571575453a` | `52` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `FBFJ` | [Famicom Mini 13 - Balloon Fight (Japan)](Famicom-Mini-13-Balloon-Fight) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/FBFJ-r0-441bb0b8c083d308.html) | `FBFJ-r0-441bb0b8c083d308` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `FMKJ` | [Famicom Mini 18 - Makaimura (Japan)](Famicom-Mini-18-Makaimura) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/FMKJ-r0-4a20563455d7eff5.html) | `FMKJ-r0-4a20563455d7eff5` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BRKP` | [Megaman - Battle Network 5 - Team Colonel (Europe) (Virtual Console)](Megaman-Battle-Network-5-Team-Colonel-BRKP-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BRKP-r0-4ade0c4ebcf2d3f2.html) | `BRKP-r0-4ade0c4ebcf2d3f2` | `08` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `BPGJ` | [Pocket Monsters - LeafGreen (Japan) (Rev 1)](Pocket-Monsters-LeafGreen-BPGJ) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPGJ-r1-4b5160d47d671692.html) | `BPGJ-r1-4b5160d47d671692` | `01` | `NINTENDOSio32ID`, `RFU BOOT`, `RFU CONFIG`, `RFU CP POLL`, `RFU ERROR`, `RFU RESET`, `RFU SC POLL`, `RFU SEND ERR`, `RFU SP POLL`, `RFU START`, `RFU WAIT`, `RFU-MBOOT` |
| `FPMJ` | [Famicom Mini 06 - Pac-Man (Japan) (En)](Famicom-Mini-06-Pac-Man) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/FPMJ-r0-526150cadcb7a5a9.html) | `FPMJ-r0-526150cadcb7a5a9` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BR5E` | [Megaman - Battle Network 6 - Cybeast Gregar (USA)](Megaman-Battle-Network-6-Cybeast-Gregar-BR5E-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BR5E-r0-572e113eeb53bb29.html) | `BR5E-r0-572e113eeb53bb29` | `08` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `BCBE` | [Crushed Baseball (USA)](Crushed-Baseball) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BCBE-r0-57f111358648bfda.html) | `BCBE-r0-57f111358648bfda` | `7V` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BMGJ` | [Mario Golf - GBA Tour (Japan)](Mario-Golf-GBA-Tour-BMGJ) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMGJ-r0-58e6fb2fcee1f539.html) | `BMGJ-r0-58e6fb2fcee1f539` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `FDMJ` | [Famicom Mini 15 - Dr. Mario (Japan)](Famicom-Mini-15-Dr-Mario) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/FDMJ-r0-5b68373e5b7f6ea7.html) | `FDMJ-r0-5b68373e5b7f6ea7` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `BR6P` | [Megaman - Battle Network 6 - Cybeast Falzar (Europe) (Virtual Console)](Megaman-Battle-Network-6-Cybeast-Falzar-BR6P-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BR6P-r0-5c372fc70e7413a2.html) | `BR6P-r0-5c372fc70e7413a2` | `08` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `B2KJ` | [Kiss x Kiss - Seirei Gakuen (Japan)](Kiss-x-Kiss-Seirei-Gakuen) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B2KJ-r0-5d0a400d61e61c3d.html) | `B2KJ-r0-5d0a400d61e61c3d` | `B2` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `FSME` | [Classic NES Series - Super Mario Bros. (USA, Europe)](Classic-NES-Series-Super-Mario-Bros) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/FSME-r0-5e8ee5d663a77676.html) | `FSME-r0-5e8ee5d663a77676` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `FXVE` | [Classic NES Series - Xevious (USA, Europe)](Classic-NES-Series-Xevious) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/FXVE-r0-604fd742a0c19ef0.html) | `FXVE-r0-604fd742a0c19ef0` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BMGP` | [Mario Golf - Advance Tour (Europe) (Virtual Console)](Mario-Golf-Advance-Tour-BMGP-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMGP-r0-60c67a6b5026e140.html) | `BMGP-r0-60c67a6b5026e140` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BDJJ` | [Digimon Racing (Japan)](Digimon-Racing-BDJJ) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BDJJ-r0-634a839098212d85.html) | `BDJJ-r0-634a839098212d85` | `B2` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BPEI` | [Pokemon - Versione Smeraldo (Italy)](Pokemon-Versione-Smeraldo) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPEI-r0-63cbff3500b657cb.html) | `BPEI-r0-63cbff3500b657cb` | `01` | `NINTENDOSio32ID`, `RFU BOOT`, `RFU CONFIG`, `RFU CP POLL`, `RFU ERROR`, `RFU RESET`, `RFU SC POLL`, `RFU SEND ERR`, `RFU SP POLL`, `RFU START`, `RFU WAIT`, `RFU-MBOOT` |
| `U32J` | [Zoku Bokura no Taiyou - Taiyou Shounen Django (Japan) (Rev 1)](Zoku-Bokura-no-Taiyou-Taiyou-Shounen-Django-U32J) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/U32J-r1-65856f9d2eff795a.html) | `U32J-r1-65856f9d2eff795a` | `GB` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `BPGD` | [Pokemon - Blattgruene Edition (Germany)](Pokemon-Blattgruene-Edition) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPGD-r0-6ab7183caf8bf093.html) | `BPGD-r0-6ab7183caf8bf093` | `01` | `NINTENDOSio32ID`, `RFU BOOT`, `RFU CONFIG`, `RFU CP POLL`, `RFU ERROR`, `RFU RESET`, `RFU SC POLL`, `RFU SEND ERR`, `RFU SP POLL`, `RFU START`, `RFU WAIT`, `RFU-MBOOT`, `RFU_V1024` |
| `BUFE` | [2 Games in 1! - Dragon Ball Z - Buu's Fury + Dragon Ball GT - Transformation (USA)](2-Games-in-1-Dragon-Ball-Z-Buus-Fury-Dragon-Ball-GT-Transformation) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BUFE-r0-6ae7ce9bb46c2624.html) | `BUFE-r0-6ae7ce9bb46c2624` | `70` | `RFU-MBOOT` |
| `????` | **6e9f623a069b4cb8** | `` | `01` | `NINTENDOSio32ID`, `RFU BOOT`, `RFU CONFIG`, `RFU CP POLL`, `RFU ERROR`, `RFU RESET`, `RFU SC POLL`, `RFU SEND ERR`, `RFU SP POLL`, `RFU START`, `RFU WAIT`, `RFU-MBOOT` |
| `BMGF` | [Mario Golf - Advance Tour (France)](Mario-Golf-Advance-Tour-BMGF) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMGF-r0-71f355faf7c9fb64.html) | `BMGF-r0-71f355faf7c9fb64` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `B3AE` | [Lord of the Rings, The - The Third Age (USA, Europe) (En,Fr,De,Es,It)](Lord-of-the-Rings-The-The-Third-Age) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B3AE-r0-721d5d0339f4c97a.html) | `B3AE-r0-721d5d0339f4c97a` | `69` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BPRE` | [Pokemon - FireRed Version (USA, Europe) (Rev 1)](Pokemon-FireRed-Version-BPRE) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPRE-r1-729041b940afe031.html) | `BPRE-r1-729041b940afe031` | `01` | `NINTENDOSio32ID`, `RFU BOOT`, `RFU CONFIG`, `RFU CP POLL`, `RFU ERROR`, `RFU RESET`, `RFU SC POLL`, `RFU SEND ERR`, `RFU SP POLL`, `RFU START`, `RFU WAIT`, `RFU-MBOOT`, `RFU_V1024` |
| `BPGE` | [Pokemon - LeafGreen Version (USA, Europe)](Pokemon-LeafGreen-Version-BPGE) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPGE-r0-78d310d557ceebc5.html) | `BPGE-r0-78d310d557ceebc5` | `01` | `NINTENDOSio32ID`, `RFU BOOT`, `RFU CONFIG`, `RFU CP POLL`, `RFU ERROR`, `RFU RESET`, `RFU SC POLL`, `RFU SEND ERR`, `RFU SP POLL`, `RFU START`, `RFU WAIT`, `RFU-MBOOT`, `RFU_V1024` |
| `BR6J` | [Rockman EXE 6 - Dennoujuu Falzar (Japan) (Virtual Console)](Rockman-EXE-6-Dennoujuu-Falzar-BR6J) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BR6J-r0-79f89a909f645b34.html) | `BR6J-r0-79f89a909f645b34` | `08` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `BG8J` | [Ganbare! Dodge Fighters (Japan)](Ganbare-Dodge-Fighters) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BG8J-r0-7b87f76abc1c3727.html) | `BG8J-r0-7b87f76abc1c3727` | `B2` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `BPED` | [Pokemon - Smaragd-Edition (Germany)](Pokemon-Smaragd-Edition) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPED-r0-7c599c56849efeeb.html) | `BPED-r0-7c599c56849efeeb` | `01` | `NINTENDOSio32ID`, `RFU BOOT`, `RFU CONFIG`, `RFU CP POLL`, `RFU ERROR`, `RFU RESET`, `RFU SC POLL`, `RFU SEND ERR`, `RFU SP POLL`, `RFU START`, `RFU WAIT`, `RFU-MBOOT` |
| `BRKE` | [Megaman - Battle Network 5 - Team Colonel (USA) (Virtual Console)](Megaman-Battle-Network-5-Team-Colonel-BRKE) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BRKE-r0-7df7cf6ac0236351.html) | `BRKE-r0-7df7cf6ac0236351` | `08` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `BVBJ` | [bit Generations - Dialhex (Japan) (En)](bit-Generations-Dialhex) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BVBJ-r0-82b75fe95d951e9e.html) | `BVBJ-r0-82b75fe95d951e9e` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BMGI` | [Mario Golf - Advance Tour (Italy)](Mario-Golf-Advance-Tour-BMGI) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMGI-r0-86e8f9a3bdf8a55f.html) | `BMGI-r0-86e8f9a3bdf8a55f` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BTMP` | [Mario Power Tennis (Europe) (En,Fr,De,Es,It) (Virtual Console)](Mario-Power-Tennis-BTMP) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BTMP-r0-879746aed414b34b.html) | `BTMP-r0-879746aed414b34b` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BRBP` | [Megaman - Battle Network 5 - Team Protoman (Europe)](Megaman-Battle-Network-5-Team-Protoman-BRBP-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BRBP-r0-88e626b6bf6155c2.html) | `BRBP-r0-88e626b6bf6155c2` | `08` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `U32P` | [Boktai 2 - Solar Boy Django (Europe) (En,Fr,De,Es,It)](Boktai-2-Solar-Boy-Django) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/U32P-r0-8a8cc80b597fa30f.html) | `U32P-r0-8a8cc80b597fa30f` | `A4` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `BRBJ` | [Rockman EXE 5 - Team of Blues (Japan) (Virtual Console)](Rockman-EXE-5-Team-of-Blues-BRBJ) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BRBJ-r0-8cea3b512770660d.html) | `BRBJ-r0-8cea3b512770660d` | `08` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `FICC` | [Famicom Mini Collection (China) (En) (Proto)](Famicom-Mini-Collection) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/FICC-r0-8d7d91742dafaa1c.html) | `FICC-r0-8d7d91742dafaa1c` | `FQ` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BR6E` | [Megaman - Battle Network 6 - Cybeast Falzar (USA) (Virtual Console)](Megaman-Battle-Network-6-Cybeast-Falzar-BR6E) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BR6E-r0-8de4830cb09a55e5.html) | `BR6E-r0-8de4830cb09a55e5` | `08` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `BMGD` | [Mario Golf - Advance Tour (Germany)](Mario-Golf-Advance-Tour-BMGD) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMGD-r0-8e15ea4a1134c291.html) | `BMGD-r0-8e15ea4a1134c291` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `JPAJ` | [Pokemon - Aurora Ticket Distribution (USA) (Kiosk)](Pokemon-Aurora-Ticket-Distribution) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/JPAJ-r0-90c3dccecbea1e7f.html) | `JPAJ-r0-90c3dccecbea1e7f` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BG3E` | [Dragon Ball Z - Buu's Fury (USA)](Dragon-Ball-Z-Buus-Fury-BG3E) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BG3E-r0-940ad5f01db4465b.html) | `BG3E-r0-940ad5f01db4465b` | `70` | `RFU-MBOOT` |
| `BMGU` | [Mario Golf - Advance Tour (Australia)](Mario-Golf-Advance-Tour) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMGU-r0-95549077594083a8.html) | `BMGU-r0-95549077594083a8` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `FDDJ` | [Famicom Mini 16 - Dig Dug (Japan)](Famicom-Mini-16-Dig-Dug) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/FDDJ-r0-9a7acb4a1d48fc34.html) | `FDDJ-r0-9a7acb4a1d48fc34` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BR5J` | [Rockman EXE 6 - Dennoujuu Gregar (Japan) (Virtual Console)](Rockman-EXE-6-Dennoujuu-Gregar-BR5J) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BR5J-r0-9b31d762be54ab6f.html) | `BR5J-r0-9b31d762be54ab6f` | `08` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `FSMJ` | [Famicom Mini 01 - Super Mario Bros. (Japan) (En) (Rev 1)](Famicom-Mini-01-Super-Mario-Bros) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/FSMJ-r1-9d44c1e5cb6ad97c.html) | `FSMJ-r1-9d44c1e5cb6ad97c` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BR5P` | [Megaman - Battle Network 6 - Cybeast Gregar (Europe)](Megaman-Battle-Network-6-Cybeast-Gregar-BR5P) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BR5P-r0-9eb8c3e26c037a45.html) | `BR5P-r0-9eb8c3e26c037a45` | `08` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `BR6E` | [Megaman - Battle Network 6 - Cybeast Falzar (USA)](Megaman-Battle-Network-6-Cybeast-Falzar-BR6E) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BR6E-r0-a37c1028adb72082.html) | `BR6E-r0-a37c1028adb72082` | `08` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `BMGP` | [Mario Golf - Advance Tour (Europe)](Mario-Golf-Advance-Tour-BMGP-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMGP-r0-a419aba177fb5497.html) | `BMGP-r0-a419aba177fb5497` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BPEE` | [Pokemon - Emerald Version (USA, Europe)](Pokemon-Emerald-Version) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPEE-r0-a9dec84dfe7f62ab.html) | `BPEE-r0-a9dec84dfe7f62ab` | `01` | `NINTENDOSio32ID`, `RFU BOOT`, `RFU CONFIG`, `RFU CP POLL`, `RFU ERROR`, `RFU RESET`, `RFU SC POLL`, `RFU SEND ERR`, `RFU SP POLL`, `RFU START`, `RFU WAIT`, `RFU-MBOOT` |
| `BPRS` | [Pokemon - Edicion Rojo Fuego (Spain)](Pokemon-Edicion-Rojo-Fuego) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPRS-r0-ab696c065639e4d7.html) | `BPRS-r0-ab696c065639e4d7` | `01` | `NINTENDOSio32ID`, `RFU BOOT`, `RFU CONFIG`, `RFU CP POLL`, `RFU ERROR`, `RFU RESET`, `RFU SC POLL`, `RFU SEND ERR`, `RFU SP POLL`, `RFU START`, `RFU WAIT`, `RFU-MBOOT`, `RFU_V1024` |
| `BPRI` | [Pokemon - Versione Rosso Fuoco (Italy)](Pokemon-Versione-Rosso-Fuoco) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPRI-r0-ad52b593ef0c7439.html) | `BPRI-r0-ad52b593ef0c7439` | `01` | `NINTENDOSio32ID`, `RFU BOOT`, `RFU CONFIG`, `RFU CP POLL`, `RFU ERROR`, `RFU RESET`, `RFU SC POLL`, `RFU SEND ERR`, `RFU SP POLL`, `RFU START`, `RFU WAIT`, `RFU-MBOOT`, `RFU_V1024` |
| `FTWJ` | [Famicom Mini 19 - Twin Bee (Japan)](Famicom-Mini-19-Twin-Bee) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/FTWJ-r0-ad87847573efc8f3.html) | `FTWJ-r0-ad87847573efc8f3` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BR5E` | [Megaman - Battle Network 6 - Cybeast Gregar (USA) (Virtual Console)](Megaman-Battle-Network-6-Cybeast-Gregar-BR5E-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BR5E-r0-adedfc118720c601.html) | `BR5E-r0-adedfc118720c601` | `08` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `BVHJ` | [bit Generations - Digidrive (Japan) (En)](bit-Generations-Digidrive) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BVHJ-r0-b1038ab5c1fc7f2a.html) | `BVHJ-r0-b1038ab5c1fc7f2a` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BRBE` | [Megaman - Battle Network 5 - Team Protoman (USA)](Megaman-Battle-Network-5-Team-Protoman-BRBE) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BRBE-r0-b35f5890f54784c9.html) | `BRBE-r0-b35f5890f54784c9` | `08` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `U32E` | [Boktai 2 - Solar Boy Django (USA)](Boktai-2-Solar-Boy-Django-U32E) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/U32E-r0-b51b6c667f4ff78f.html) | `U32E-r0-b51b6c667f4ff78f` | `A4` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `BTME` | [Mario Tennis - Power Tour (USA) (En,Fr,De,Es,It) (Virtual Console)](Mario-Tennis-Power-Tour-BTME) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BTME-r0-b7d084b43a917bf7.html) | `BTME-r0-b7d084b43a917bf7` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BKJJ` | [Keroro Gunsou - Taiketsu! Gekisou Keronprix Daisakusen de Arimasu!! (Japan)](Keroro-Gunsou-Taiketsu-Gekisou-Keronprix-Daisakusen-de-Arimasu) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BKJJ-r0-baf7eb66f3d35210.html) | `BKJJ-r0-baf7eb66f3d35210` | `BN` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BR6P` | [Megaman - Battle Network 6 - Cybeast Falzar (Europe)](Megaman-Battle-Network-6-Cybeast-Falzar-BR6P-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BR6P-r0-bd392dfce8c12524.html) | `BR6P-r0-bd392dfce8c12524` | `08` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `BTME` | [Mario Tennis - Power Tour (USA, Australia) (En,Fr,De,Es,It)](Mario-Tennis-Power-Tour-BTME) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BTME-r0-bffa41f7ca1bd0c2.html) | `BTME-r0-bffa41f7ca1bd0c2` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BRKJ` | [Rockman EXE 5 - Team of Colonel (Japan)](Rockman-EXE-5-Team-of-Colonel-BRKJ) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BRKJ-r0-c066880ffd7c668a.html) | `BRKJ-r0-c066880ffd7c668a` | `08` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `BVAJ` | [bit Generations - Coloris (Japan) (En)](bit-Generations-Coloris) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BVAJ-r0-c19ad6c97f3a43c2.html) | `BVAJ-r0-c19ad6c97f3a43c2` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BR5P` | [Megaman - Battle Network 6 - Cybeast Gregar (Europe) (Virtual Console)](Megaman-Battle-Network-6-Cybeast-Gregar-BR5P) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BR5P-r0-c3183eef863b92d5.html) | `BR5P-r0-c3183eef863b92d5` | `08` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `FDKJ` | [Famicom Mini 02 - Donkey Kong (Japan) (En)](Famicom-Mini-02-Donkey-Kong) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/FDKJ-r0-c3b05c5b0f4fe4ad.html) | `FDKJ-r0-c3b05c5b0f4fe4ad` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BPGI` | [Pokemon - Versione Verde Foglia (Italy)](Pokemon-Versione-Verde-Foglia) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPGI-r0-c71599a482c43df2.html) | `BPGI-r0-c71599a482c43df2` | `01` | `NINTENDOSio32ID`, `RFU BOOT`, `RFU CONFIG`, `RFU CP POLL`, `RFU ERROR`, `RFU RESET`, `RFU SC POLL`, `RFU SEND ERR`, `RFU SP POLL`, `RFU START`, `RFU WAIT`, `RFU-MBOOT`, `RFU_V1024` |
| `B3AJ` | [Lord of the Rings, The - Nakatsukuni Daisanki (Japan)](Lord-of-the-Rings-The-Nakatsukuni-Daisanki) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B3AJ-r0-c89385633526f32a.html) | `B3AJ-r0-c89385633526f32a` | `13` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BPGF` | [Pokemon - Version Vert Feuille (France)](Pokemon-Version-Vert-Feuille) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPGF-r0-cc0fa93f4631d081.html) | `BPGF-r0-cc0fa93f4631d081` | `01` | `NINTENDOSio32ID`, `RFU BOOT`, `RFU CONFIG`, `RFU CP POLL`, `RFU ERROR`, `RFU RESET`, `RFU SC POLL`, `RFU SEND ERR`, `RFU SP POLL`, `RFU START`, `RFU WAIT`, `RFU-MBOOT`, `RFU_V1024` |
| `BPRJ` | [Pocket Monsters - FireRed (Japan) (Rev 1)](Pocket-Monsters-FireRed-BPRJ) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPRJ-r1-cec5fc4dbe38cd80.html) | `BPRJ-r1-cec5fc4dbe38cd80` | `01` | `NINTENDOSio32ID`, `RFU BOOT`, `RFU CONFIG`, `RFU CP POLL`, `RFU ERROR`, `RFU RESET`, `RFU SC POLL`, `RFU SEND ERR`, `RFU SP POLL`, `RFU START`, `RFU WAIT`, `RFU-MBOOT` |
| `BKEJ` | [Konjiki no Gashbell!! The Card Battle for GBA (Japan)](Konjiki-no-Gashbell-The-Card-Battle-for-GBA) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BKEJ-r0-d01b486ec175fd37.html) | `BKEJ-r0-d01b486ec175fd37` | `D9` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `FSDJ` | [Famicom Mini 30 - SD Gundam World - Gachapon Senshi Scramble Wars (Japan)](Famicom-Mini-30-SD-Gundam-World-Gachapon-Senshi-Scramble-Wars) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/FSDJ-r0-d378703b348fe5bc.html) | `FSDJ-r0-d378703b348fe5bc` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BRKE` | [Megaman - Battle Network 5 - Team Colonel (USA)](Megaman-Battle-Network-5-Team-Colonel-BRKE) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BRKE-r0-d4b7aefc3918c9f8.html) | `BRKE-r0-d4b7aefc3918c9f8` | `08` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `B85P` | [Hamtaro - Ham-Ham Games (Europe) (En,Fr,De,Es,It)](Hamtaro-Ham-Ham-Games) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/B85P-r0-d5fb1e05c2661fa2.html) | `B85P-r0-d5fb1e05c2661fa2` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `BKRJ` | [No No No Puzzle Chailien (Japan)](No-No-No-Puzzle-Chailien) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BKRJ-r0-d62a437dfdf20029.html) | `BKRJ-r0-d62a437dfdf20029` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `BWPJ` | [Wagamama Fairy Mirumo de Pon! - Nazo no Kagi to Shinjitsu no Tobira (Japan)](Wagamama-Fairy-Mirumo-de-Pon-Nazo-no-Kagi-to-Shinjitsu-no-Tobira) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BWPJ-r0-dabc403c52e5ff35.html) | `BWPJ-r0-dabc403c52e5ff35` | `A4` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `U32J` | [Zoku Bokura no Taiyou - Taiyou Shounen Django (Japan)](Zoku-Bokura-no-Taiyou-Taiyou-Shounen-Django-U32J) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/U32J-r0-dbdd96dc07d23f12.html) | `U32J-r0-dbdd96dc07d23f12` | `GB` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `BRBE` | [Megaman - Battle Network 5 - Team Protoman (USA) (Virtual Console)](Megaman-Battle-Network-5-Team-Protoman-BRBE) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BRBE-r0-de013102a3e0c9cb.html) | `BRBE-r0-de013102a3e0c9cb` | `08` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `BPES` | [Pokemon - Edicion Esmeralda (Spain)](Pokemon-Edicion-Esmeralda) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPES-r0-e32c82bd10f174cf.html) | `BPES-r0-e32c82bd10f174cf` | `01` | `NINTENDOSio32ID`, `RFU BOOT`, `RFU CONFIG`, `RFU CP POLL`, `RFU ERROR`, `RFU RESET`, `RFU SC POLL`, `RFU SEND ERR`, `RFU SP POLL`, `RFU START`, `RFU WAIT`, `RFU-MBOOT` |
| `FP7E` | [Classic NES Series - Pac-Man (USA, Europe)](Classic-NES-Series-Pac-Man) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/FP7E-r0-e5dd09eb171d1081.html) | `FP7E-r0-e5dd09eb171d1081` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BPEF` | [Pokemon - Version Emeraude (France)](Pokemon-Version-Emeraude) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPEF-r0-e79b40e6189550b4.html) | `BPEF-r0-e79b40e6189550b4` | `01` | `NINTENDOSio32ID`, `RFU BOOT`, `RFU CONFIG`, `RFU CP POLL`, `RFU ERROR`, `RFU RESET`, `RFU SC POLL`, `RFU SEND ERR`, `RFU SP POLL`, `RFU START`, `RFU WAIT`, `RFU-MBOOT` |
| `BKAJ` | [Sennen Kazoku (Japan) (Rev 1) (Virtual Console)](Sennen-Kazoku-BKAJ-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BKAJ-r1-eb178c04d0773554.html) | `BKAJ-r1-eb178c04d0773554` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `FDKE` | [Classic NES Series - Donkey Kong (USA, Europe)](Classic-NES-Series-Donkey-Kong) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/FDKE-r0-eb95e91780768410.html) | `FDKE-r0-eb95e91780768410` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `FMPJ` | [Famicom Mini 08 - Mappy (Japan) (En)](Famicom-Mini-08-Mappy) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/FMPJ-r0-ec1bd6efabfb1689.html) | `FMPJ-r0-ec1bd6efabfb1689` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BPRD` | [Pokemon - Feuerrote Edition (Germany)](Pokemon-Feuerrote-Edition) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPRD-r0-eed4fb0242bcbb6e.html) | `BPRD-r0-eed4fb0242bcbb6e` | `01` | `NINTENDOSio32ID`, `RFU BOOT`, `RFU CONFIG`, `RFU CP POLL`, `RFU ERROR`, `RFU RESET`, `RFU SC POLL`, `RFU SEND ERR`, `RFU SP POLL`, `RFU START`, `RFU WAIT`, `RFU-MBOOT`, `RFU_V1024` |
| `BVDJ` | [bit Generations - Boundish (Japan) (En)](bit-Generations-Boundish) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BVDJ-r0-f37ee29693a3c4da.html) | `BVDJ-r0-f37ee29693a3c4da` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BMGE` | [Mario Golf - Advance Tour (USA) (Virtual Console)](Mario-Golf-Advance-Tour-BMGE-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMGE-r0-f505c6409f36e1c4.html) | `BMGE-r0-f505c6409f36e1c4` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BM2J` | [Momotarou Dentetsu G - Gold Deck o Tsukure! (Japan)](Momotarou-Dentetsu-G-Gold-Deck-o-Tsukure) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BM2J-r0-f5853a1d314d9f53.html) | `BM2J-r0-f5853a1d314d9f53` | `18` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BMGE` | [Mario Golf - Advance Tour (USA)](Mario-Golf-Advance-Tour-BMGE-2) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BMGE-r0-f58b827e5b1d2ccb.html) | `BMGE-r0-f58b827e5b1d2ccb` | `01` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BRXJ` | [Vattroller X (Japan)](Vattroller-X-Taikenban) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BRXJ-r0-f70d8207bee9d0b0.html) | `BRXJ-r0-f70d8207bee9d0b0` | `B2` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BRKJ` | [Rockman EXE 5 - Team of Colonel (Japan) (Virtual Console)](Rockman-EXE-5-Team-of-Colonel-BRKJ) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BRKJ-r0-f87917db65c9ef35.html) | `BRKJ-r0-f87917db65c9ef35` | `08` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |
| `BPGS` | [Pokemon - Edicion Verde Hoja (Spain)](Pokemon-Edicion-Verde-Hoja) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BPGS-r0-f8908e0bd32cf270.html) | `BPGS-r0-f8908e0bd32cf270` | `01` | `NINTENDOSio32ID`, `RFU BOOT`, `RFU CONFIG`, `RFU CP POLL`, `RFU ERROR`, `RFU RESET`, `RFU SC POLL`, `RFU SEND ERR`, `RFU SP POLL`, `RFU START`, `RFU WAIT`, `RFU-MBOOT`, `RFU_V1024` |
| `BDGE` | [Digimon Racing (USA) (En,Fr,De,Es,It)](Digimon-Racing) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BDGE-r0-f955ffeb7bed54f7.html) | `BDGE-r0-f955ffeb7bed54f7` | `B2` | `NINTENDOSio32ID`, `RFU-MBOOT` |
| `BR5J` | [Rockman EXE 6 - Dennoujuu Gregar (Japan)](Rockman-EXE-6-Dennoujuu-Gregar-BR5J) · [Corpus Web Browser](https://jidoughost-tl.github.io/gbakit/titles/BR5J-r0-fa6808a5c63c2cc0.html) | `BR5J-r0-fa6808a5c63c2cc0` | `08` | `NINTENDOSio32ID`, `RFU-MBOOT`, `RFU_V1024` |

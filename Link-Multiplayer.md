# Serial Link Cable & Multiplayer Communications Reference

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/link-multiplayer.html)** · Clean-room register specifications, 16-bit ring networking, GameCube Joybus protocol, Nintendo Wireless Adapter (AGB-015), and MultiBoot SWI 0x25.

| Communication Architecture | Detected ROMs | % of Corpus | Primary Hardware Registers / Signatures |
| --- | --- | --- | --- |
| **Single-Cartridge MultiBoot** | 2,940 | 87.1% | Thumb SWI `0xDF25`, ARM SWI `0xEF000025`, `MultiBootParam` |
| **4-Player Multi-Play SIO Link** | 1,689 | 50.0% | `SIOMULTI0..3` (`0x04000120..0x04000126`), `SIOCNT` (`0x04000128`) |
| **GameCube Joybus Link Cable** | 894 | 26.5% | `JOYCNT` (`0x04000140`), `RCNT = 0xC000` / `0xC304`, DOL-011 protocol |
| **Nintendo Wireless Adapter** | 123 | 3.6% | `RFU_V1024`, `RFU-MBOOT`, `NINTENDOSio32ID`, AGB-015 2.4 GHz RF |
| **SIO UART Serial Mode** | 1 | 0.03% | `SIO_UART` SDK signature string, 8-N-1 asynchronous serial |
| **Total with Communication Features** | **3,082** | **91.3%** | **3,082 of 3,377 scanned commercial releases** |

---

## 1. Overview & External Port Architecture

The Game Boy Advance provides a versatile 6-pin external serial communications port (`EXT.`) driven by an internal Serial Input/Output (SIO) controller. The hardware supports multiple distinct physical and electrical operating modes:
1. **Multi-Play Mode:** 16-bit deterministic ring network connecting up to 4 consoles at 115,200 baud.
2. **Normal Serial Mode:** 8-bit and 32-bit synchronous master/slave shift register (SPI-compatible).
3. **UART Mode:** Standard asynchronous RS-232 serial communication with FIFO buffers.
4. **General Purpose (GPIO) Mode:** Software bit-banging of individual serial pins via `RCNT`.
5. **GameCube Joybus Mode:** High-speed single-wire bidirectional asynchronous protocol connecting to Nintendo GameCube controller ports via the DOL-011 cable.
6. **2.4 GHz RF Wireless:** Cordless multi-console networking via the AGB-015 Wireless Adapter.

Furthermore, the GBA BIOS embeds the `MultiBoot` routine (`SWI 0x25`), enabling single-cartridge multiplayer ("Download Play") by streaming executable payloads directly into client console EWRAM without requiring slave cartridges.

---

## 2. SIO Hardware Register Maps & External Port Pinout

### External 6-Pin Connector (`EXT.`)

| Pin | Signal | Direction | Signal Description & Electrical Characteristics |
| --- | --- | --- | --- |
| `1` | `VCC` | Output | 3.3V DC power supply from GBA battery (max ~1mA on standard hardware; supplies RF transceiver circuitry on AGB-015 Wireless Adapter). |
| `2` | `SO` | Output / Bi | Serial Data Output in Normal/Multi-Play mode. Bidirectional single-wire data line in Joybus mode. Bit-banged GPIO output via RCNT. |
| `3` | `SI` | Input | Serial Data Input from preceding unit in link chain. Can trigger CPU interrupt on falling edge via RCNT bit 8. |
| `4` | `SD` | Bidirectional | Serial Data / Select line. Connects together across all link cable plugs to verify complete multi-console ring connection. |
| `5` | `SC` | Bi / Clock | Serial Clock line. Driven by Master console (or internal baud generator) in synchronous modes; received by Slaves. |
| `6` | `GND` | Power | Common system ground reference (0V). |

### SIO Memory-Mapped Registers (`0x04000120..0x04000158`)

| Address | Register Name | Access | Width | Description & Bit Definitions |
| --- | --- | --- | --- | --- |
| `0x04000120` | `SIODATA32` / `SIOMULTI0` | R/W | 32 / 16-bit | In Normal 32-bit mode: 32-bit shift register (`SIODATA32`). In Multi-Play mode: 16-bit data register from Unit 0 (Master, `SIOMULTI0`). |
| `0x04000122` | `SIOMULTI1` | R | 16-bit | Multi-Play receive data register from Unit 1 (Slave 1). Populated simultaneously across all units during ring network transfer. |
| `0x04000124` | `SIOMULTI2` | R | 16-bit | Multi-Play receive data register from Unit 2 (Slave 2). Populated during 3-player and 4-player ring transfers. |
| `0x04000126` | `SIOMULTI3` | R | 16-bit | Multi-Play receive data register from Unit 3 (Slave 3). Populated during 4-player ring transfers. |
| `0x04000128` | `SIOCNT` | R/W | 16-bit | Serial Interface Control. Bits 0..1: Baud rate (9600, 38400, 57600, 115200 bps in Multi-Play) / Clock select (Normal). Bits 2..3: Multi-Play Unit ID (00=Master, 01=Slave 1, 10=Slave 2, 11=Slave 3). Bit 4: Error flag. Bit 5: SD Connected flag. Bit 7: Start/Busy flag. Bits 12..13: SIO Mode (00=Normal, 01=Multi-Play, 10=UART, 11=GPIO/Joybus). Bit 14: SIO IRQ Enable. |
| `0x0400012A` | `SIODATA8` | R/W | 8-bit | Normal 8-bit mode serial shift register. Transmits and receives 1 byte synchronously with external or internal clock. |
| `0x04000134` | `RCNT` | R/W | 16-bit | SIO Mode & General Purpose / Joybus Control. Bits 0..3: SC, SD, SI, SO pin data states. Bits 4..7: Pin direction (0=Input, 1=Output). Bit 8: SI Interrupt Enable. Bits 14..15: Operating Mode (00=GPIO, 10=Joybus mode `0xC000` / `0xC304`, 11=Serial Communication via SIOCNT). |
| `0x04000140` | `JOYCNT` | R/W | 16-bit | GameCube Joybus Control. Bit 0: Reset flag. Bit 1: RECV Completed flag. Bit 2: SEND Completed flag. Bit 6: Joybus IRQ Enable. |
| `0x04000150` | `JOY_RECV` | R/W | 32-bit | Joybus Receive Data register. Stores 4 incoming bytes received from the Nintendo GameCube host. |
| `0x04000154` | `JOY_TRANS` | R/W | 32-bit | Joybus Transmit Data register. Stores 4 outgoing bytes to be read by the Nintendo GameCube host. |
| `0x04000158` | `JOYSTAT` | R/W | 8-bit | Joybus Status Register. Bit 1: Send completed flag. Bit 3: Receive completed flag. Transmitted to GameCube upon command `0x00` status requests. |

---

## 3. SIO Operating Modes

### 1. Multi-Play Mode (16-bit Ring Network)
Multi-Play mode implements a deterministic 16-bit token ring network connecting 2, 3, or 4 GBA consoles using standard AGB-005 Link Cables.
- **Baud Rates:** Master selects transmission clock via `SIOCNT` bits 0..1: `9,600 bps` (00b), `38,400 bps` (01b), `57,600 bps` (10b), or `115,200 bps` (11b). Almost all retail titles run at 115,200 baud for minimum latency (~1.2 ms per full 4-player exchange).
- **Arbitration & Exchange:** Master writes its outgoing 16-bit word into `SIODATA8/SIOMULTI0` (`0x04000120`) and sets `SIOCNT` bit 7 (Start). Slaves write their 16-bit words into their local `SIOMULTI` registers. The hardware simultaneously shifts data through all 4 consoles in a closed ring.
- **Simultaneous Broadcast:** Upon completion, every console holds the exact 16-bit words from all participants in registers `SIOMULTI0`, `SIOMULTI1`, `SIOMULTI2`, and `SIOMULTI3`. The hardware automatically clears bit 7 and fires the SIO interrupt (if enabled via bit 14).
- **Unit ID:** Console automatically derives its participant ID from `SIOCNT` bits 2..3 (`00` = Master, `01` = Slave 1, `02` = Slave 2, `03` = Slave 3).

### 2. Normal Serial Mode (8-bit and 32-bit Master/Slave)
Synchronous SPI-like serial shift register. In 8-bit mode (`SIODATA8`), backwards-compatible with Game Boy and Game Boy Color link cables at 256 KHz or 2 MHz clock rates. In 32-bit mode (`SIODATA32`), exchanges a full 32-bit word between two connected GBA consoles in ~16 microseconds.

### 3. UART Mode (Universal Asynchronous Receiver/Transmitter)
Standard asynchronous RS-232 serial communication without a dedicated clock line. Selectable baud rates (9600 to 115200 bps), 7 or 8 data bits, parity checking (even/odd), and 1 or 2 stop bits with hardware FIFO buffers. Primarily implemented in Nintendo development kits, factory test suites, and serial debugging cables.

### 4. General Purpose (GPIO) Mode
Direct software bit-banging of the 4 serial lines (SC, SD, SI, SO) via `RCNT` (`0x04000134`) with direction control. Used for custom peripheral interfaces, barcode readers, and external sensors.

### 5. GameCube Joybus Mode
Dedicated single-wire bidirectional asynchronous protocol operating at ~250 kHz PWM encoding, interfacing the GBA serial port directly to a Nintendo GameCube controller port.

---

## 4. Single-Cartridge MultiBoot Handshake & EWRAM Bootstrap (SWI 0x25)

MultiBoot allows a single cartridge in a master GBA to stream a complete standalone executable (up to 256 KiB) over the serial link cable directly into the 256 KiB On-Chip External Work RAM (EWRAM at `0x02000000..0x0203FFFF`) of connected slave consoles holding <kbd>Start</kbd>+<kbd>Select</kbd> on boot with no cartridge inserted.

### BIOS Calling Convention
- **Opcode:** Thumb mode: `0xDF25` (`SWI 0x25`) · ARM mode: `0xEF000025` (`SWI 0x00000025`).
- **Registers:** `r0` points to a 76-byte `MultiBootParam` structure; `r1` specifies transfer mode (0=Normal 256KHz, 1=Multi-Play 115200 baud, 2=Fast 2MHz).

### `MultiBootParam` Memory Structure

| Offset | Field | Type | Description |
| --- | --- | --- | --- |
| `0x00..0x0F` | `system_work` | `u8[16]` | Reserved workspace for GBA BIOS internal routines. |
| `0x10` | `handshake_data` | `u8` | Handshake status byte exchanged between master and client. |
| `0x11` | `padding` | `u8` | Alignment padding byte. |
| `0x12` | `handshake_timeout` | `u16` | Timeout counter for slave acknowledgement frames. |
| `0x14` | `probe_target` | `u8` | Target unit ID currently being probed. |
| `0x15..0x17` | `client_data` | `u8[3]` | Client identification tokens returned by slave units 1, 2, and 3. |
| `0x18` | `palette_data` | `u8` | Palette index controlling the slave Nintendo boot logo animation. |
| `0x19` | `client_bit` | `u8` | Bitmask of currently connected and acknowledged slave units. |
| `0x1A` | `boot_srcp` | `const u8*` | Pointer to source executable payload in RAM or ROM. |
| `0x1E` | `boot_endp` | `const u8*` | Pointer to end address of payload (max 256 KiB EWRAM limit). |
| `0x22` | `masterp` | `u8*` | Pointer to master state work buffer. |
| `0x26` | `checksum_data` | `u16` | CRC-16 checksum accumulator for payload validation. |
| `0x28` | `client_flag` | `u32` | Final client bootstrap flags. |

### Handshake Sequence & State Machine

| Phase | Token / Opcode | Master Action | Client / Slave Action | Hardware & Bus State |
| --- | --- | --- | --- | --- |
| Phase 1: Detection | `0x6200` / `0x720X` | Broadcasts `0x6200` recognition token across Multi-Play bus at 115,200 baud. | Client BIOS in MultiBoot slave mode replies with `0x720X` where X is slave ID (1, 2, or 3). | SIO Multi-Play mode active. Master establishes connected client mask. |
| Phase 2: Header Streaming | 192-byte header | Streams 192 bytes (96 words) of canonical cartridge header (title, game code, CRC, maker). | Slaves receive and mirror header into EWRAM buffer (`0x02000000..0x020000BF`). | Master validates slave echoed words match header bytes verbatim. |
| Phase 3: Key Handshake | `0x6100` + seed | Transmits `0x6100` command and pseudo-random seed bytes to all connected slaves. | Slaves acknowledge and initialize rolling Linear Feedback Shift Register (LFSR) cipher. | Deterministic rolling encryption key synchronizes between master and clients. |
| Phase 4: Payload Transfer | 16-bit LFSR encrypted | Streams executable payload (up to 256 KiB) in 16-bit encrypted words. | Slaves decrypt on the fly and write sequentially into EWRAM (`0x020000C0..boot_endp`). | Transfer rate ~11 KiB/s over SIO Multi-Play; takes 15–20s for a full 256 KiB game. |
| Phase 5: Checksum Validation | `0x0065` / `0x0075` | Sends CRC verification command `0x0065`. | Slaves compute 16-bit CRC over EWRAM payload and reply with `0x0075` handshake token. | Master verifies slave payload integrity; aborts if CRC mismatch occurs. |
| Phase 6: Bootstrap Jump | `0x0066` / `0x0076` | Sends execution start command `0x0066`. | Slaves reply `0x0076`, BIOS switches CPU to ARM user mode, and jumps to EWRAM entry point (`0x02000000`). | Client console is now running the downloaded game entirely out of 256 KiB EWRAM! |

### MultiBoot Standalone Payload Gallery

Pre-extracted and standalone MultiBoot `.mb` binaries streamable via SWI `0x25` into client EWRAM (`0x02000000`). Each payload operates fully out of RAM with no cartridge required in client consoles:

| Screenshot | Binary Payload | Size | Target Entry Point | Extraction Source Offset | Description |
| --- | --- | --- | --- | --- | --- |
| <img src="screenshots/mario-kart-amke.png" width="120" /> | [mario-kart-amke.mb](https://jidoughost-tl.github.io/gbakit/assets/multiboot/mario-kart-amke.mb) | 224 KiB | `0x02000000` | AMKE `0x308000` | Mario Kart Super Circuit single-cartridge 4-player VS and Battle Mode client. |
| <img src="screenshots/advance-wars-single-pak.png" width="120" /> | [advance-wars-single-pak.mb](https://jidoughost-tl.github.io/gbakit/assets/multiboot/advance-wars-single-pak.mb) | 128 KiB | `0x02000000` | AWRE `0x3bd0e0` | Advance Wars Single-Pak multiplayer tactical skirmish engine. |
| <img src="screenshots/f-zero-single-cart.png" width="120" /> | [f-zero-single-cart.mb](https://jidoughost-tl.github.io/gbakit/assets/multiboot/f-zero-single-cart.mb) | 128 KiB | `0x02000000` | AFZE `0x3149f4` | F-Zero Maximum Velocity single-cartridge Grand Prix. |
| <img src="screenshots/sonic-tiny-chao-garden.png" width="120" /> | [sonic-tiny-chao-garden.mb](https://jidoughost-tl.github.io/gbakit/assets/multiboot/sonic-tiny-chao-garden.mb) | 128 KiB | `0x02000000` | ASOE `0x7ba324` | Sonic Advance Tiny Chao Garden standalone mini-game with mini-games and Chao petting. |
| <img src="screenshots/kirby-amazing-mirror-subgame.png" width="120" /> | [kirby-amazing-mirror-subgame.mb](https://jidoughost-tl.github.io/gbakit/assets/multiboot/kirby-amazing-mirror-subgame.mb) | 128 KiB | `0x02000000` | B8KE `0xd6dd04` | Kirby & The Amazing Mirror 4-player multiplayer subgame collection. |
| <img src="screenshots/dr-mario-standalone.png" width="120" /> | [multiboot-thumb-fixture.mb](https://jidoughost-tl.github.io/gbakit/assets/multiboot/multiboot-thumb-fixture.mb) | 32 KiB | `0x02000000` | Clean-Room Fixture | Standard Thumb SWI 0x25 MultiBoot test fixture with visual color bars. |
| <img src="screenshots/pokemon-firered-wireless.png" width="120" /> | [multiboot-arm-fixture.mb](https://jidoughost-tl.github.io/gbakit/assets/multiboot/multiboot-arm-fixture.mb) | 32 KiB | `0x02000000` | Clean-Room Fixture | Standard ARM SWI 0x25 MultiBoot test fixture with visual color bars. |

---

## 5. Nintendo GameCube Joybus Protocol (DOL-011)

> [!TIP]
> For the complete Joybus register guide, 56 kbaud / PWM wire timing oscilloscope analysis, command set, and catalog of all 894 supported retail titles, see the dedicated reference page:
> **[GameCube Joybus Protocol Reference (DOL-011)](GameCube-Joybus)**.

### DOL-011 Single-Wire Oscilloscope Timing & PWM Bit Encoding

Signaling operates over Pin 2 (`SO`) using single-wire open-drain asynchronous PWM at ~250 kHz bit periods (56 kbaud):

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

The GameCube Joybus interfaces with the GBA link port via the DOL-011 GBA-to-GameCube cable. Signaling is bidirectional open-drain at ~250 kHz with pull-up resistors. Bits are pulse-width modulated:
- `'0'` bit: LOW for 3 us and HIGH for 1 us.
- `'1'` bit: LOW for 1 us and HIGH for 3 us.

### Joybus Commands

| Command | Command Name | Host (GameCube) Payload | Device (GBA) Response | Functional Purpose |
| --- | --- | --- | --- | --- |
| `0x00` | Status Inquiry | 1 byte (`0x00`) | 3 bytes: `0x0004` (GBA Device ID) + `JOYSTAT` byte | GameCube interrogates controller port; identifies connected hardware as GBA in Joybus mode. |
| `0x14` | Read 4 Bytes | 1 byte (`0x14`) | 4 bytes: Contents of GBA `JOY_TRANS` register (`0x04000154`) | GameCube reads controller inputs, screen cursor positions, or game data packets from GBA. |
| `0x15` | Write 4 Bytes | 5 bytes: `0x15` + 4 data bytes for GBA `JOY_RECV` (`0x04000150`) | 1 byte: `JOYSTAT` acknowledgement byte | GameCube writes screen coordinates, minigame payloads, or force feedback vibration packets to GBA. |

---

## 6. Nintendo Wireless Adapter Architecture (AGB-015 RFU)

> [!TIP]
> For the complete AGB-015 hardware architecture, 32-bit SIO shift register command reference (all 20 opcodes `0x10..0x3D`), packet frame decoding, and catalog of all 123 supported retail titles, see the dedicated reference page:
> **[Nintendo Wireless Adapter (AGB-015 RFU) Protocol & Architecture](Wireless-Adapter-RFU)**.

The AGB-015 Wireless Adapter clips into the GBA cartridge notch and plugs into the `EXT.` port. It contains an internal Mitsumi baseband microcontroller, 2.4 GHz RF transceiver, antenna, and packet buffer powered via Pin 1 (VCC 3.3V). It connects to the GBA CPU via a high-speed synchronous 32-bit SIO command protocol.

### AGB-015 RF Packet Architecture

| Packet Component | Byte Size | Encoding / Value | Protocol Purpose |
| --- | --- | --- | --- |
| Preamble & Sync Word | 2 bytes | `0x9966` sync pattern | Bit-level receiver synchronization for Mitsumi 2.4 GHz RF baseband demodulator. |
| Packet Header / Command | 1 byte | Command opcode (Beacon, Connect, Data, Ack) | Identifies frame type: beacon broadcast, connection request, data stream, or disconnect. |
| Payload Length | 1 byte | 0..252 bytes | Specifies length of user data payload in current RF packet frame. |
| User Payload | 0..252 bytes | Game-specific multiplayer packet data | Encapsulates Union Room player coordinates, trade data, battle moves, or MultiBoot chunks. |
| Frame Check Sequence | 2 bytes | CRC-16 polynomial | Error detection across RF frame; corrupt packets are automatically rejected and re-polled. |

### Clean-Room Detected Driver SDK Signatures
- `RFU_V1024`: Primary Driver Firmware v1.024
- `RFU-MBOOT`: Wireless MultiBoot Subsystem
- `NINTENDOSio32ID`: 32-bit SIO Port Handshake ID
- `RFU START`, `RFU WAIT`, `RFU RESET`, `RFU SP POLL`, `RFU CP POLL`, `RFU BOOT`, `RFU CONFIG`, `RFU SC POLL`, `RFU SEND ERR`

---

## 7. Master Franchise Showcases

### Top Featured Multi-Play SIO Titles (4P Link Cable)

| Game Title | Code | Multiplayer Capabilities | Multi-Play Features |
| --- | --- | --- | --- |
| **Mario Kart: Super Circuit** | `AMKE` | **🎮 4P Link** · **💾 MultiBoot** | 4-player VS races and Battle Mode across Multi-Play link cables. |
| **The Legend of Zelda: Four Swords** | `AZLE` | **🎮 4P Link** · **💾 MultiBoot** | 2 to 4-player cooperative puzzle solving and rupee competition. |
| **Advance Wars** | `AWRE` | **🎮 4P Link** · **💾 MultiBoot** | Turn-based tactical multiplayer maps across linked consoles. |
| [Advance Wars 2: Black Hole Rising](Advance-Wars-2-Black-Hole-Rising) | `AW2E` | **🎮 4P Link** · **💾 MultiBoot** | Multi-cartridge and single-cartridge link tactical combat. |
| [Pokemon - Ruby Version](Pokemon-Ruby-Version-AXVE-2) | `AXVE` | **🎮 4P Link** · **📺 Joybus** · **💾 MultiBoot** | Cable Club battles, trades, Record Corner, and 4-player Berry Blending. |
| [Pokemon - Sapphire Version](Pokemon-Sapphire-Version-AXPE-2) | `AXPE` | **🎮 4P Link** · **📺 Joybus** · **💾 MultiBoot** | Cable Club trading and link battling with Ruby and Emerald. |
| [Pokemon - Emerald Version](Pokemon-Emerald-Version) | `BPEE` | **🎮 4P Link** · **📺 Joybus** · **📡 Wireless** · **💾 MultiBoot** | Battle Frontier Multi-Battle mode, wireless Union Room, Berry Crusher. |
| [Golden Sun](Golden-Sun) | `AGSE` | **🎮 4P Link** · **💾 MultiBoot** | Link battle arena duel mode using saved party data. |
| **Golden Sun: The Lost Age** | `AGFE` | **🎮 4P Link** · **💾 MultiBoot** | Serial link cable character transfer and arena battling. |
| **Sonic Advance** | `ASOE` | **🎮 4P Link** · **💾 MultiBoot** | 4-player competitive race mode and single-cartridge Chao hunt. |
| [Kirby & The Amazing Mirror](Kirby-and-The-Amazing-Mirror) | `B8KE` | **🎮 4P Link** · **💾 MultiBoot** | 4-player cooperative labyrinth exploration and Cell Phone warp summons. |
| **F-Zero: Maximum Velocity** | `AFZE` | **🎮 4P Link** · **💾 MultiBoot** | High-speed 4-player futuristic hovercar Grand Prix. |

### Top Featured GameCube Joybus Titles (DOL-011 Link Cable)

| Game Title | Code | Connected GameCube Game | Joybus Connectivity Features |
| --- | --- | --- | --- |
| [Metroid Fusion](Metroid-Fusion) | `AMTE` | *Metroid Prime* | Unlocks the Metroid Fusion Suit skin and the complete original NES Metroid game in Metroid Prime. |
| [Metroid: Zero Mission](Metroid-Zero-Mission-BMXE-2) | `BMXE` | *Metroid Prime 2: Echoes* | Transfers sound test soundtrack and exclusive Metroid gallery artwork to GameCube. |
| [Pokemon Pinball: Ruby & Sapphire](Pokemon-Pinball-Ruby-and-Sapphire-BPPE) | `BPPE` | *Game Boy Player* | Sends Joybus rumble commands on `0x04000134` to vibrate GameCube controller motors. |
| [Pokemon Ruby & Sapphire](Pokemon-Ruby-Version-AXVE-2) | `AXVE` | *Pokemon Colosseum / XD* | Uploads 3D party pokemon for colosseum battles and trade transfers. |
| [Mario Golf: Advance Tour](Mario-Golf-Advance-Tour-BMGE-2) | `BMGE` | *Mario Golf: Toadstool Tour* | Transfers custom GBA golfers with gained experience levels into 3D GameCube tournaments. |
| [Mario Tennis: Power Tour](Mario-Tennis-Power-Tour-BTME) | `BTME` | *Mario Power Tennis* | Transfers customized RPG tennis characters into GameCube tournaments. |
| **Sonic Advance 3** | `B3SE` | *Sonic Adventure 2: Battle* | Transfers virtual pet Chao into the GBA Tiny Chao Garden for handheld nurturing. |
| [Mega Man Zero 3](Megaman-Zero-3) | `BZ3E` | *Mega Man Network Transmission* | Unlocks hidden cyber-elf cards, chip customizers, and battle modifications. |

### Top Featured Nintendo Wireless Adapter Titles (AGB-015 RFU)

| Game Title | Code | Detected RFU Signatures | Wireless Features |
| --- | --- | --- | --- |
| [Pokemon - FireRed Version](Pokemon-FireRed-Version-BPRE) | `BPRE` | `RFU_V1024`, `RFU-MBOOT`, `NINTENDOSio32ID` | Cordless Union Room (up to 5 players), Direct Corner trades, battles, Berry Crusher. |
| [Pokemon - LeafGreen Version](Pokemon-LeafGreen-Version-BPGE) | `BPGE` | `RFU_V1024`, `RFU-MBOOT`, `NINTENDOSio32ID` | Seamless RF wireless connectivity with FireRed and Emerald versions. |
| [Pokemon - Emerald Version](Pokemon-Emerald-Version) | `BPEE` | `RFU_V1024`, `RFU-MBOOT`, `NINTENDOSio32ID` | Wireless Union Room, Berry Crusher minigame, multi-trainer wireless link battles. |
| [Mega Man Battle Network 5: Team Protoman](Megaman-Battle-Network-5-Team-Protoman-BRBE-2) | `BRBE` | `RFU_V1024`, `RFU-MBOOT`, `NINTENDOSio32ID` | Cordless NetBattles, chip trader data exchange, and wireless tournament play. |
| [Mega Man Battle Network 5: Team Colonel](Megaman-Battle-Network-5-Team-Colonel-BRKE) | `BRKE` | `RFU_V1024`, `RFU-MBOOT`, `NINTENDOSio32ID` | Wireless cross-team battling and Navi chip distribution. |
| [Shin Bokura no Taiyou: Gyakushuu no Sabata (Boktai 3)](Shin-Bokura-no-Taiyou-Gyakushuu-no-Sabata) | `U33J` | `RFU_V1024`, `RFU-MBOOT`, `NINTENDOSio32ID` | Cordless sunlight energy transfer, Crossover Battles with Mega Man, multiplayer co-op. |
| [Sennen Kazoku](Sennen-Kazoku-BKAJ-2) | `BKAJ` | `RFU_V1024`, `RFU-MBOOT`, `NINTENDOSio32ID` | Nintendo spiritual successor to Tamagotchi with wireless family visiting. |
| [Digimon Racing](Digimon-Racing-BDGP) | `BDGP` | `RFU_V1024`, `RFU-MBOOT`, `NINTENDOSio32ID` | Cordless 4-player kart racing and item combat across radio channels. |
| [Classic NES Series: Dr. Mario](Classic-NES-Series-Dr-Mario) | `FDME` | `RFU_V1024`, `RFU-MBOOT`, `NINTENDOSio32ID` | Wireless 2-player competitive pill matching and virus clearing. |

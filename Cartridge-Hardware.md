# Cartridge Hardware & Physical Sensors Reference

Comprehensive clean-room reference for physical hardware peripherals integrated directly onto Game Boy Advance cartridge printed circuit boards (PCBs) — Real-Time Clocks (RTC), optical photodiode solar sensors, dual-axis motion accelerometers, piezoelectric gyroscopes, and built-in or Joybus vibration motors — plus our **3,409-ROM corpus-wide catalog of 343 Niche & Rare Accessory ROMs** (Game Boy Player, Wireless Adapter RFU, e-Reader ecosystem, Link-Port Toy Adapters, Mobile Adapter GB, Play-Yan/MP3, `SIO_UART`, and special utility carts).

> **Automatic Detection in `gbakit`:** Run `gbakit inspect path/to/game.gba [--json]` to automatically detect both cartridge PCB sensors and niche accessories directly from ROM bytes.

## Hardware Summary

- **Physical PCB Sensor Titles Verified:** 78 ROMs (18 header families)
  - **Real-Time Clock (RTC):** 65 titles
  - **Solar Sensor:** 9 titles
  - **Tilt & Gyro Sensors:** 6 titles
  - **Rumble Motors:** 9 titles
- **Niche & Rare Accessory ROMs Verified:** **343 ROMs** across 3,409 scanned ROMs (56 overlap with the 78 PCB sensor titles) — see **[Niche and Rare Accessories (343 ROMs)](#niche-and-rare-accessories-343-roms)** below.

---

## 1. Cartridge GPIO Port Architecture (`0x080000C4..0x080000C8`)

Specialized cartridge PCBs implement a 4-bit general-purpose input/output (GPIO) controller mapped directly into the cartridge ROM bus header:

| Register Address | Register Name | Access | Bit Definitions & Description |
| --- | --- | --- | --- |
| `0x080000C4` | `GPIO_PORT_DIRECTION` | R/W | Bits 0..3: Pin direction mask. `1` = Output (GBA drives pin), `0` = Input (Cartridge peripheral drives pin). Bits 4..15: Unused. |
| `0x080000C6` | `GPIO_PORT_DATA` | R/W | Bits 0..3: Data line states. Writes output pin levels; reads sample incoming pin voltages from the cartridge peripheral. |
| `0x080000C8` | `GPIO_PORT_CONTROL` | R/W | Bit 0: Read/Write Enable. Writing `0x0001` enables write access to Direction and Data registers; writing `0x0000` locks the port and returns normal ROM data. |

---

## 2. Real-Time Clock (RTC) Subsystem (65 Titles)

Maintains continuous real-world wall-clock time powered by an on-cartridge lithium coin battery when the GBA is switched off.

- **Hardware IC:** Seiko Instruments S-3511A / S-3530A / SIIRTC compatible 4-pin serial interface.
- **Cartridge GPIO Pinout:**
  - `Bit 0`: `SIO` (Serial Data bidirectional)
  - `Bit 1`: `SCK` (Serial Clock output)
  - `Bit 2`: `CS` (Chip Select output, active HIGH)
  - `Bit 3`: Unused / tied to GND or VCC
- **Serial Protocol:** 3-wire synchronous serial protocol. Commands: `0x06` (Reset), `0x60` (Status Register read), `0x64` (Read 7-byte Time Packet: Year, Month, Day, Day-of-Week, Hour, Minute, Second in BCD format).
- **SDK Signatures:** `SIIRTC_V001`, `SIIRTC_V`, `RTC_V`.
- **Verified Titles:** *Pokémon Ruby & Sapphire* (`AXV`/`AXP`), *Pokémon Emerald* (`BPE`), *Boktai 1/2/3* (`U3I`/`A3I`/`U32`/`U33`), *Sennen Kazoku* (`BKA`), *Rockman EXE 4.5: Real Operation* (`BR4`), *Legendz* series (`BLJ`/`BLV`), *Pokémon 10th Anniversary Distribution* (`BUU`), *Aurora Ticket Distribution* (`JPA`).
- **Clean-Room Note:** *Pokémon FireRed & LeafGreen* (`BPR`/`BPG`) contain leftover `SIIRTC_V001` string fragments in code from the Ruby/Sapphire SDK engine, but their cartridge PCBs lack RTC hardware and rely solely on an in-game step counter.

---

## 3. Photodiode Solar Sensor Subsystem (9 Titles)

Developed by Konami for Hideo Kojima's *Boktai* series. Features an optical photodiode sensor and analog-to-digital converter (ADC) mounted on the upper transparent cartridge edge.

- **Mechanism:** Photodiode light sensor paired with serial comparator / ADC circuit on transparent cartridge PCB.
- **Cartridge GPIO Pinout:** `Bit 3` = `DOUT` (Serial Data Out from ADC). Clock and latch lines bit-banged via GPIO bits 1 and 2.
- **Measurement Range:** Bit-banged counter/ADC conversion measuring sunlight intensity across 10 discrete solar bars (Level 0 = indoor/dark, Level 10 = maximum direct sunlight).
- **In-Game Mechanics:** Powers Django's Solar Gun, charges battery stations, purifies immortal vampires in the Pile Driver, and grows Solar Trees.
- **ROM Context Strings:** `"SOLAR SENSOR"`, `"Solar Gun"`, `"Solar"`.
- **Verified Titles:** *Boktai: The Sun Is in Your Hand* (`U3I`, `A3I`), *Boktai 2: Solar Boy Django* (`U32`), *Shin Bokura no Taiyou: Gyakushuu no Sabata* (`U33`) (9 titles across USA, Europe, and Japan releases).

---

## 4. Tilt & Gyro Motion Sensors (6 Titles)

Motion detection is implemented across two distinct physical sensor architectures:

### Architecture A: Memory-Mapped Tilt Accelerometer (ROHM BU3668K / ADXL202)
Used in *Yoshi's Universal Gravitation / Yoshi Topsy-Turvy* (`KYG`) and *Koro Koro Puzzle Happy Panechu!* (`KHP`). Mapped into the cartridge SRAM bus at addresses `0x0E008000..0x0E008500`:
- `0x0E008000`: Write `0x55` (Latch conversion trigger phase 1)
- `0x0E008100`: Write `0xAA` (Latch conversion trigger phase 2)
- `0x0E008200`: Read X-axis low byte (Bits 0..7)
- `0x0E008300`: Read X-axis high nibble (Bits 8..11) + Bit 7 Data Ready flag (`1` = sample ready)
- `0x0E008400`: Read Y-axis low byte (Bits 0..7)
- `0x0E008500`: Read Y-axis high nibble (Bits 8..11)

### Architecture B: Piezoelectric Gyroscope + AD7466 ADC (NEC/TOKIN Angular Rate Sensor)
Used in *WarioWare: Twisted! / Mawaru - Made in Wario* (`RZW`).
- **Sensor:** NEC/TOKIN ceramic piezoelectric angular rate sensor detecting rotational speed (yaw).
- **Digitizer:** Analog Devices AD7466 12-bit SPI ADC connected via Cartridge GPIO registers (`0x080000C4..0x080000C8`).
- **Protocol:** High-speed bit-banged SPI protocol reads 12-bit angular velocity samples, enabling high-precision rotational minigame controls.
- **Header Signatures:** `"WARIOTWISTED"`, `"MAWARUWARIO"`.

---

## 5. Force-Feedback Rumble Motors (9 Titles)

- **Cartridge Vibration Motor:** Actuated via Cartridge GPIO Data register `0x080000C6` bit 3 (`0x08`), with Direction register `0x080000C4` bit 3 set to output. Writing `1` starts vibration; writing `0` stops. *Drill Dozer* (`V49`) features an enlarged cartridge casing with an internal AAA battery compartment to power the motor independently of the GBA console. *WarioWare: Twisted!* (`RZW`) includes an internal vibration motor providing tactile click feedback when rotating.
- **Game Boy Player Joybus Rumble:** Actuated over the GBA Serial Link Port in Joybus mode via register `0x04000134` (`RCNT = 0xC000`). When played on Nintendo GameCube via the Game Boy Player peripheral, communicates with the GameCube hardware to vibrate the GameCube controller. Verified in *Pokémon Pinball: Ruby & Sapphire* (`BPP`, 4 regional titles).

---

## 6. Complete Verified Titles Master Directory (78 Titles)

| Title | Code | Family | Hardware Capabilities | Bus / Registers | Evidence / Notes |
| --- | --- | --- | --- | --- | --- |
| `91402c881595a39b` | `—` | `UNK` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Boktai - The Sun Is in Your Hand](Boktai-The-Sun-Is-in-Your-Hand-U3IP) | `U3IP` | `U3I` | ⏰ Real-Time Clock (RTC), ☀️ Solar Sensor | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` · Photodiode ADC on GPIO bit 3 |
| [Boktai - The Sun Is in Your Hand](Boktai-The-Sun-Is-in-Your-Hand-U3IE) | `U3IE` | `U3I` | ⏰ Real-Time Clock (RTC), ☀️ Solar Sensor | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` · Photodiode ADC on GPIO bit 3 |
| [Boktai - The Sun Is in Your Hand](Boktai-The-Sun-Is-in-Your-Hand) | `A3IJ` | `A3I` | ⏰ Real-Time Clock (RTC), ☀️ Solar Sensor | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` · Photodiode ADC on GPIO bit 3 |
| [Boktai 2 - Solar Boy Django](Boktai-2-Solar-Boy-Django-U32P) | `U32P` | `U32` | ⏰ Real-Time Clock (RTC), ☀️ Solar Sensor | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` · Photodiode ADC on GPIO bit 3 |
| [Boktai 2 - Solar Boy Django](Boktai-2-Solar-Boy-Django) | `U32E` | `U32` | ⏰ Real-Time Clock (RTC), ☀️ Solar Sensor | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` · Photodiode ADC on GPIO bit 3 |
| [Bokura no Taiyou - Taiyou Action RPG](Bokura-no-Taiyou-Taiyou-Action-RPG) | `U3IJ` | `U3I` | ⏰ Real-Time Clock (RTC), ☀️ Solar Sensor | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` · Photodiode ADC on GPIO bit 3 |
| [Drill Dozer](Drill-Dozer-V49P) | `V49P` | `V49` | 📳 Rumble Motor | `0x080000C4`, `0x080000C6` | Cartridge vibration motor (GPIO bit 3) |
| [Drill Dozer](Drill-Dozer) | `V49E` | `V49` | 📳 Rumble Motor | `0x080000C4`, `0x080000C6` | Cartridge vibration motor (GPIO bit 3) |
| [Korokoro Puzzle - Happy Panecchu!](Korokoro-Puzzle-Happy-Panecchu) | `KHPJ` | `KHP` | 🎯 Tilt / Gyro Sensor | `0x0E008000`, `0x0E008100`, `0x0E008200`, `0x0E008300`, `0x0E008400`, `0x0E008500` | ROHM BU3668K 12-bit accelerometer |
| [Legendz - Buhwarhaneun Siryeonyi Seom](Legendz-Buhwarhaneun-Siryeonyi-Seom) | `BLJK` | `BLJ` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Legendz - Sign of Nekuromu](Legendz-Sign-of-Nekuromu) | `BLVJ` | `BLV` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Legendz - Yomigaeru Shiren no Shima](Legendz-Yomigaeru-Shiren-no-Shima) | `BLJJ` | `BLJ` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Mawaru - Made in Wario](Mawaru-Made-in-Wario) | `RZWJ` | `RZW` | 📳 Rumble Motor, 🎯 Tilt / Gyro Sensor | `0x080000C4`, `0x080000C6`, `0x080000C8` | Cartridge vibration motor (GPIO bit 3) · NEC/TOKIN piezo gyro + AD7466 ADC |
| [Pocket Monsters - Emerald](Pocket-Monsters-Emerald) | `BPEJ` | `BPE` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pocket Monsters - Ruby](Pocket-Monsters-Ruby-AXVJ) | `AXVJ` | `AXV` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pocket Monsters - Ruby](Pocket-Monsters-Ruby) | `AXVJ` | `AXV` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pocket Monsters - Ruby](Pocket-Monsters-Ruby-AXVJ-2) | `AXVJ` | `AXV` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pocket Monsters - Sapphire](Pocket-Monsters-Sapphire) | `AXPJ` | `AXP` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pocket Monsters - Sapphire](Pocket-Monsters-Sapphire-AXPJ) | `AXPJ` | `AXP` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pocket Monsters - Sapphire](Pocket-Monsters-Sapphire-AXPJ-2) | `AXPJ` | `AXP` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - 10th Anniversary Distribution](Pokemon-10th-Anniversary-Distribution) | `BUUJ` | `BUU` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - 10th Anniversary Distribution](Pokemon-10th-Anniversary-Distribution-BUUJ) | `BUUJ` | `BUU` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - 10th Anniversary Distribution](Pokemon-10th-Anniversary-Distribution-BUUJ-2) | `BUUJ` | `BUU` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - 10th Anniversary Distribution](Pokemon-10th-Anniversary-Distribution-BUUJ-4) | `BUUJ` | `BUU` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - 10th Anniversary Distribution](Pokemon-10th-Anniversary-Distribution-BUUJ-3) | `BUUJ` | `BUU` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Aura Mew Distribution](Pokemon-Aura-Mew-Distribution) | `BUUJ` | `BUU` | ⏰ Real-Time Clock (RTC) | — | — |
| [Pokemon - Aura Mew Distribution](Pokemon-Aura-Mew-Distribution-BUUJ-3) | `BUUJ` | `BUU` | ⏰ Real-Time Clock (RTC) | — | — |
| [Pokemon - Aura Mew Distribution](Pokemon-Aura-Mew-Distribution-BUUJ-2) | `BUUJ` | `BUU` | ⏰ Real-Time Clock (RTC) | — | — |
| [Pokemon - Aura Mew Distribution](Pokemon-Aura-Mew-Distribution-BUUJ) | `BUUJ` | `BUU` | ⏰ Real-Time Clock (RTC) | — | — |
| [Pokemon - Aura Mew Distribution](Pokemon-Aura-Mew-Distribution-BUUJ-4) | `BUUJ` | `BUU` | ⏰ Real-Time Clock (RTC) | — | — |
| [Pokemon - Aurora Ticket Distribution](Pokemon-Aurora-Ticket-Distribution) | `JPAJ` | `JPA` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Doel Deoxys Distribution](Pokemon-Doel-Deoxys-Distribution) | `BUUJ` | `BUU` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Edicion Esmeralda](Pokemon-Edicion-Esmeralda) | `BPES` | `BPE` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Edicion Rubi](Pokemon-Edicion-Rubi) | `AXVS` | `AXV` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Edicion Rubi](Pokemon-Edicion-Rubi-AXVS) | `AXVS` | `AXV` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Edicion Zafiro](Pokemon-Edicion-Zafiro) | `AXPS` | `AXP` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Edicion Zafiro](Pokemon-Edicion-Zafiro-AXPS) | `AXPS` | `AXP` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Emerald Version](Pokemon-Emerald-Version) | `BPEE` | `BPE` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Rubin-Edition](Pokemon-Rubin-Edition) | `AXVD` | `AXV` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Rubin-Edition](Pokemon-Rubin-Edition-AXVD) | `AXVD` | `AXV` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Rubin-Edition](Pokemon-Rubin-Edition-AXVD-2) | `AXVD` | `AXV` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Ruby Version](Pokemon-Ruby-Version) | `AXVE` | `AXV` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Ruby Version](Pokemon-Ruby-Version-AXVE) | `AXVE` | `AXV` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Ruby Version](Pokemon-Ruby-Version-AXVE-2) | `AXVE` | `AXV` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Saphir-Edition](Pokemon-Saphir-Edition) | `AXPD` | `AXP` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Saphir-Edition](Pokemon-Saphir-Edition-AXPD) | `AXPD` | `AXP` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Sapphire Version](Pokemon-Sapphire-Version) | `AXPE` | `AXP` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Sapphire Version](Pokemon-Sapphire-Version-AXPE) | `AXPE` | `AXP` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Sapphire Version](Pokemon-Sapphire-Version-AXPE-2) | `AXPE` | `AXP` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Smaragd-Edition](Pokemon-Smaragd-Edition) | `BPED` | `BPE` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Version Emeraude](Pokemon-Version-Emeraude) | `BPEF` | `BPE` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Version Rubis](Pokemon-Version-Rubis) | `AXVF` | `AXV` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Version Rubis](Pokemon-Version-Rubis-AXVF) | `AXVF` | `AXV` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Version Saphir](Pokemon-Version-Saphir) | `AXPF` | `AXP` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Version Saphir](Pokemon-Version-Saphir-AXPF) | `AXPF` | `AXP` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Versione Rubino](Pokemon-Versione-Rubino) | `AXVI` | `AXV` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Versione Rubino](Pokemon-Versione-Rubino-AXVI) | `AXVI` | `AXV` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Versione Smeraldo](Pokemon-Versione-Smeraldo) | `BPEI` | `BPE` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Versione Zaffiro](Pokemon-Versione-Zaffiro) | `AXPI` | `AXP` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Versione Zaffiro](Pokemon-Versione-Zaffiro-AXPI) | `AXPI` | `AXP` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon Pinball - Ruby & Sapphire](Pokemon-Pinball-Ruby-and-Sapphire-BPPP) | `BPPP` | `BPP` | 📳 Rumble Motor | `0x04000134` | Game Boy Player Joybus rumble (RCNT 0xC000) |
| [Pokemon Pinball - Ruby & Sapphire](Pokemon-Pinball-Ruby-and-Sapphire-BPPJ) | `BPPJ` | `BPP` | 📳 Rumble Motor | `0x04000134` | Game Boy Player Joybus rumble (RCNT 0xC000) |
| [Pokemon Pinball - Ruby & Sapphire](Pokemon-Pinball-Ruby-and-Sapphire-BPPJ-2) | `BPPJ` | `BPP` | 📳 Rumble Motor | `0x04000134` | Game Boy Player Joybus rumble (RCNT 0xC000) |
| [Pokemon Pinball - Ruby & Sapphire](Pokemon-Pinball-Ruby-and-Sapphire) | `BPPE` | `BPP` | 📳 Rumble Motor | `0x04000134` | Game Boy Player Joybus rumble (RCNT 0xC000) |
| [Rockman EXE 4.5 - Real Operation](Rockman-EXE-4-5-Real-Operation) | `BR4J` | `BR4` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Rockman EXE 4.5 - Real Operation](Rockman-EXE-4-5-Real-Operation-BR4J) | `BR4J` | `BR4` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Screw Breaker - Goushin DoriRureRo](Screw-Breaker-Goushin-DoriRureRo) | `V49J` | `V49` | 📳 Rumble Motor | `0x080000C4`, `0x080000C6` | Cartridge vibration motor (GPIO bit 3) |
| [Sennen Kazoku](Sennen-Kazoku) | `BKAJ` | `BKA` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Sennen Kazoku](Sennen-Kazoku-BKAJ) | `BKAJ` | `BKA` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Sennen Kazoku](Sennen-Kazoku-BKAJ-2) | `BKAJ` | `BKA` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Shin Bokura no Taiyou - Gyakushuu no Sabata](Shin-Bokura-no-Taiyou-Gyakushuu-no-Sabata) | `U33J` | `U33` | ⏰ Real-Time Clock (RTC), ☀️ Solar Sensor | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` · Photodiode ADC on GPIO bit 3 |
| [WarioWare - Twisted!](WarioWare-Twisted) | `RZWE` | `RZW` | 📳 Rumble Motor, 🎯 Tilt / Gyro Sensor | `0x080000C4`, `0x080000C6`, `0x080000C8` | Cartridge vibration motor (GPIO bit 3) · NEC/TOKIN piezo gyro + AD7466 ADC |
| [Yoshi no Banyuuinryoku](Yoshi-no-Banyuuinryoku) | `KYGJ` | `KYG` | 🎯 Tilt / Gyro Sensor | `0x0E008000`, `0x0E008100`, `0x0E008200`, `0x0E008300`, `0x0E008400`, `0x0E008500` | ROHM BU3668K 12-bit accelerometer |
| [Yoshi Topsy-Turvy](Yoshi-Topsy-Turvy) | `KYGE` | `KYG` | 🎯 Tilt / Gyro Sensor | `0x0E008000`, `0x0E008100`, `0x0E008200`, `0x0E008300`, `0x0E008400`, `0x0E008500` | ROHM BU3668K 12-bit accelerometer |
| [Yoshi's Universal Gravitation](Yoshis-Universal-Gravitation) | `KYGP` | `KYG` | 🎯 Tilt / Gyro Sensor | `0x0E008000`, `0x0E008100`, `0x0E008200`, `0x0E008300`, `0x0E008400`, `0x0E008500` | ROHM BU3668K 12-bit accelerometer |
| [Zoku Bokura no Taiyou - Taiyou Shounen Django](Zoku-Bokura-no-Taiyou-Taiyou-Shounen-Django) | `U32J` | `U32` | ⏰ Real-Time Clock (RTC), ☀️ Solar Sensor | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` · Photodiode ADC on GPIO bit 3 |
| [Zoku Bokura no Taiyou - Taiyou Shounen Django](Zoku-Bokura-no-Taiyou-Taiyou-Shounen-Django-U32J) | `U32J` | `U32` | ⏰ Real-Time Clock (RTC), ☀️ Solar Sensor | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` · Photodiode ADC on GPIO bit 3 |

---

## Niche and Rare Accessories (343 ROMs)

Empirical binary survey of all **3,409 unique GBA ROMs** (`data/niche-accessories-index.json`) for rare and niche peripherals beyond the 78 cartridge-PCB sensor titles above (**56 ROMs** overlap both catalogs, such as *Drill Dozer* with both cartridge GPIO rumble and Game Boy Player SIO rumble).

| Accessory Category | ROMs | Unique Families | Primary Binary / Protocol Signature |
| --- | ---: | ---: | --- |
| **Game Boy Player (`DOL-017`)** | 87 | 32 | `libgbp` SIO 32-bit rumble SDK (`0x00008002` + `SIODATA32` + `"NINTENDO"` ptr) and/or 18,176-byte RGB555 GBP boot logo |
| **Wireless Adapter (`AGB-015` / `RFU`)** | 123 | 52 | `RFU_V1014`–`RFU_V1028` SDK tags + `RFU-MBOOT` wireless multiboot |
| **e-Reader Ecosystem (`PEAJ`/`PSAJ`/`PSAE` + Hooks)** | 119 | 17 | 3 firmware carts (`vpk0`), 13 Netcard protos, 26 `e-Reader` string hooks, 94 e-Reader Link titles |
| **Link-Port Toy Adapters** | 43 | 9 | 40 Capcom Battle/Progress/Beast Chip Gate + 3 Bandai Legendz Soul Doll Adapter |
| **Utility, Cheat, TV Tuner, DS-Exp & Dev Carts** | 37 | 7 | 18 cheat devices, 10 factory/dev tools, 4 media/PDA, 3 TV/AV, 1 DS Slot-2, 1 Joy Carry |
| **Mobile Adapter GB (`CGB-005`)** | 22 | 17 | `gameboy.datacenter.ne.jp/cgb/*`, `application/x-cgb`, `WWW-Authenticate: GB00`, HTTP/1.0 + SMTP/POP3 |
| **Play-Yan / Play-Yan Micro / Nintendo MP3 Player** | 7 | 5 | `ZMAJ` Play-Yan, `ZMBJ` Play-Yan Micro, `ZMDE` Nintendo MP3 Player, `ZMPJ`/`ZMPE` Kemco MP3, 2 iQue media carts |
| **SIO UART Peripheral (`SIO_UART`)** | 1 | 1 | Sole corpus ROM with `SIO_UART` SDK string (*Diddy Kong Pilot (Proto) (2001)*) |

### A. Game Boy Player (`DOL-017`) — 87 ROMs / 32 Families

Nintendo's Game Boy Player runs AGB silicon inside a GameCube attachment. Cartridges display the official **18,176-byte RGB555 GBP boot logo**, prompting the GBP FPGA to assert all four D-pad bits simultaneously (`KEYINPUT = 0x030F`). Titles linking **`libgbp`** then perform a 32-bit SIO Normal handshake (`SIODATA32` at `0x04000120`, `"NINTENDO"` bitwise-complement echoes, final ACK `0x00008002`) and drive GameCube controller rumble via `0x40000026` (on) / `0x40000004` (off) / `0x40000015` (hard brake).

- **`libgbp` SIO Rumble (51 ROMs, 14 families):** Includes *Mario & Luigi: Superstar Saga*, *Super Mario Advance 4*, *Pokémon Pinball: Ruby & Sapphire*, *Drill Dozer* (dual Cart GPIO + GBP SIO rumble), *Kirby & The Amazing Mirror*, and **5 Dimps shared-engine titles** (*Sonic Advance 3*, *Dragon Ball: Advanced Adventure*, *One Piece*, *Konjiki no Gashbell!! Dream Tag Tournament*, *Ueki no Housoku*).
- **GBP Logo-Only Enhancements (32 ROMs, 14 families):** Embed the official GBP boot logo for GBP-tuned palettes/features (*Mother 3*, *Mario Golf: Advance Tour*, *Kingdom Hearts: Chain of Memories*, *Summon Night*, *Hamtaro*, *bit Generations*).
- **Pokémon GBA Video Anti-Capture DRM (4 ROMs, 4 families):** *Game Boy Advance Video: Pokémon Volumes 1–4* (`MPAE`, `MPBE`, `MPCE`, `MPDE`) embed the GBP boot logo specifically to trigger `KEYINPUT = 0x030F` and **block playback on GameCube** to prevent analog video capture.

| Family | Representative Title | ROMs | Detection Tier | Notes |
| --- | --- | ---: | --- | --- |
| `A3U` | [Mother 3](Mother-3) | 2 | GBP Logo-Only | Official 18 KB GBP boot logo / palette enhancement |
| `A84` | [Hamtaro - Rainbow Rescue](Hamtaro-Rainbow-Rescue) | 3 | GBP Logo-Only | Official 18 KB GBP boot logo / palette enhancement |
| `A88` | [Mario & Luigi - Superstar Saga](Mario-and-Luigi-Superstar-Saga-A88E) | 7 | `libgbp` SIO Rumble | Official `libgbp` 32-bit SIO rumble |
| `A9K` | [Slime Morimori Dragon Quest - Shougeki no Shippo Dan](Slime-Morimori-Dragon-Quest-Shougeki-no-Shippo-Dan) | 1 | GBP Logo-Only | Official 18 KB GBP boot logo / palette enhancement |
| `AX4` | [Super Mario Advance 4 - Super Mario Bros. 3](Super-Mario-Advance-4-Super-Mario-Bros-3-AX4E) | 13 | `libgbp` SIO Rumble | Official `libgbp` 32-bit SIO rumble |
| `B3C` | [Summon Night - Craft Sword Monogatari - Hajimari no Ishi](Summon-Night-Craft-Sword-Monogatari-Hajimari-no-Ishi) | 1 | GBP Logo-Only | Official 18 KB GBP boot logo / palette enhancement |
| `B3S` | [Sonic Advance 3](Sonic-Advance-3-B3SE) | 6 | `libgbp` SIO Rumble | Dimps shared-engine `libgbp` linkage |
| `B4K` | [Shikakui Atama o Maruku Suru. Advance - Kanji, Keisan](Shikakui-Atama-o-Maruku-Suru-Advance-Kanji-Keisan) | 1 | `libgbp` SIO Rumble | Official `libgbp` 32-bit SIO rumble |
| `B4R` | [Shikakui Atama o Maruku Suru. Advance - Kokugo, Sansuu, Shakai, Rika](Shikakui-Atama-o-Maruku-Suru-Advance-Kokugo-Sansuu-Shakai-Rika) | 1 | `libgbp` SIO Rumble | Official `libgbp` 32-bit SIO rumble |
| `B85` | [Hamtaro - Ham-Ham Games](Hamtaro-Ham-Ham-Games) | 3 | GBP Logo-Only | Official 18 KB GBP boot logo / palette enhancement |
| `B88` | [Mario & Luigi - Superstar Saga](Mario-and-Luigi-Superstar-Saga-B88E) | 1 | `libgbp` SIO Rumble | Official `libgbp` 32-bit SIO rumble |
| `B8C` | [Kingdom Hearts - Chain of Memories](Kingdom-Hearts-Chain-of-Memories) | 3 | GBP Logo-Only | Official 18 KB GBP boot logo / palette enhancement |
| `B8K` | [Kirby & The Amazing Mirror](Kirby-and-The-Amazing-Mirror-B8KE-2) | 6 | `libgbp` SIO Rumble | Official `libgbp` 32-bit SIO rumble |
| `BAM` | [Ashita no Joe - Makka ni Moeagare!](Ashita-no-Joe-Makka-ni-Moeagare) | 1 | GBP Logo-Only | Official 18 KB GBP boot logo / palette enhancement |
| `BAX` | [Animal Yokochou - Doki Doki Shinkyuu Shiken! no Maki](Animal-Yokochou-Doki-Doki-Shinkyuu-Shiken-no-Maki) | 1 | GBP Logo-Only | Official 18 KB GBP boot logo / palette enhancement |
| `BDV` | [Dragon Ball - Advanced Adventure](Dragon-Ball-Advanced-Adventure) | 5 | `libgbp` SIO Rumble | Dimps shared-engine `libgbp` linkage |
| `BEJ` | [Erementar Gerad - Tozasareshi Uta](Erementar-Gerad-Tozasareshi-Uta) | 1 | GBP Logo-Only | Official 18 KB GBP boot logo / palette enhancement |
| `BGN` | [Kidou Senshi Gundam Seed - Tomo to Kimi to Koko de.](Kidou-Senshi-Gundam-Seed-Tomo-to-Kimi-to-Koko-de) | 1 | GBP Logo-Only | Official 18 KB GBP boot logo / palette enhancement |
| `BMG` | [Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGE) | 11 | GBP Logo-Only | Official 18 KB GBP boot logo / palette enhancement |
| `BON` | [One Piece](One-Piece) | 1 | `libgbp` SIO Rumble | Dimps shared-engine `libgbp` linkage |
| `BPP` | [Pokemon Pinball - Ruby & Sapphire](Pokemon-Pinball-Ruby-and-Sapphire) | 4 | `libgbp` SIO Rumble | Official `libgbp` 32-bit SIO rumble |
| `BSK` | [Summon Night - Swordcraft Story 2](Summon-Night-Swordcraft-Story-2) | 2 | GBP Logo-Only | Official 18 KB GBP boot logo / palette enhancement |
| `BUD` | [Konjiki no Gashbell!! Yuujou no Zakeru - Dream Tag Tournament](Konjiki-no-Gashbell-Yuujou-no-Zakeru-Dream-Tag-Tournament) | 1 | `libgbp` SIO Rumble | Dimps shared-engine `libgbp` linkage |
| `BUH` | [Ueki no Housoku - Jingi Sakuretsu! Nouryokusha Battle](Ueki-no-Housoku-Jingi-Sakuretsu-Nouryokusha-Battle) | 1 | `libgbp` SIO Rumble | Dimps shared-engine `libgbp` linkage |
| `BVA` | [bit Generations - Coloris](bit-Generations-Coloris) | 1 | GBP Logo-Only | Official 18 KB GBP boot logo / palette enhancement |
| `BVE` | [bit Generations - Orbital](bit-Generations-Orbital) | 1 | GBP Logo-Only | Official 18 KB GBP boot logo / palette enhancement |
| `MAK` | [Hoshi no Kirby - Kagami no Daimeikyuu](Hoshi-no-Kirby-Kagami-no-Daimeikyuu-MAKO) | 1 | `libgbp` SIO Rumble | Official `libgbp` 32-bit SIO rumble |
| `MPA` | Game Boy Advance Video - Pokemon - Volume 1: A Hot Water Battle! | 1 | Anti-Capture DRM | Blocks GameCube playback via `KEYINPUT = 0x030F` |
| `MPB` | Game Boy Advance Video - Pokemon - Volume 2: Playing with Fire! | 1 | Anti-Capture DRM | Blocks GameCube playback via `KEYINPUT = 0x030F` |
| `MPC` | Game Boy Advance Video - Pokemon - Volume 3: I Choose You! | 1 | Anti-Capture DRM | Blocks GameCube playback via `KEYINPUT = 0x030F` |
| `MPD` | Game Boy Advance Video - Pokemon - Volume 4: Beach Blank-Out Blastoise | 1 | Anti-Capture DRM | Blocks GameCube playback via `KEYINPUT = 0x030F` |
| `V49` | [Drill Dozer](Drill-Dozer) | 3 | `libgbp` SIO Rumble | Dual rumble: Cart GPIO + GBP SIO |

### B. Mobile Adapter GB (`CGB-005`) — 22 ROMs / 17 Families

Linked GBA/GBC consoles via the SIO port to Japanese cellular phones on the DION Mobile System GB network. All 22 ROMs embed Nintendo's official HTTP/1.0 + SMTP/POP3 client library (`gameboy.datacenter.ne.jp/cgb/*`, `WWW-Authenticate: GB00`, `Content-Type: application/x-cgb`). Notably, *L'Aigle de Guerre (France)* (`ANPF`, the French localization of *Napoleon*) retains the entire Japanese Mobile System GB stack intact.

| Title | Code | Family | Notes |
| --- | --- | --- | --- |
| [Aigle de Guerre, L'](Aigle-de-Guerre-L) | `ANPF` | `ANP` | French localization retaining Japanese Mobile System GB stack |
| [Daisenryaku for Game Boy Advance](Daisenryaku-for-Game-Boy-Advance) | `ADSJ` | `ADS` | HTTP/1.0 + SMTP/POP3 (`gameboy.datacenter.ne.jp/cgb/*`) |
| [Doraemon - Midori no Wakusei Dokidoki Daikyuushutsu!](Doraemon-Midori-no-Wakusei-Dokidoki-Daikyuushutsu) | `ADRJ` | `ADR` | HTTP/1.0 + SMTP/POP3 (`gameboy.datacenter.ne.jp/cgb/*`) |
| [EX Monopoly](EX-Monopoly) | `AMOJ` | `AMO` | HTTP/1.0 + SMTP/POP3 (`gameboy.datacenter.ne.jp/cgb/*`) |
| [EX Monopoly](EX-Monopoly-AMOJ) | `AMOJ` | `AMO` | HTTP/1.0 + SMTP/POP3 (`gameboy.datacenter.ne.jp/cgb/*`) |
| [Exciting Bass](Exciting-Bass) | `AMGJ` | `AMG` | HTTP/1.0 + SMTP/POP3 (`gameboy.datacenter.ne.jp/cgb/*`) |
| [JGTO Kounin Golf Master Mobile - Japan Golf Tour Game](JGTO-Kounin-Golf-Master-Mobile-Japan-Golf-Tour-Game) | `AGMJ` | `AGM` | HTTP/1.0 + SMTP/POP3 (`gameboy.datacenter.ne.jp/cgb/*`) |
| [Kinniku Banzuke - Kongou-kun no Daibouken!](Kinniku-Banzuke-Kongou-kun-no-Daibouken) | `AK4J` | `AK4` | HTTP/1.0 + SMTP/POP3 (`gameboy.datacenter.ne.jp/cgb/*`) |
| [Mail de Cute](Mail-de-Cute) | `AMCJ` | `AMC` | HTTP/1.0 + SMTP/POP3 (`gameboy.datacenter.ne.jp/cgb/*`) |
| [Mario Kart Advance](Mario-Kart-Advance-AMKJ) | `AMKJ` | `AMK` | HTTP/1.0 + SMTP/POP3 (`gameboy.datacenter.ne.jp/cgb/*`) |
| [Mario Kart Advance](Mario-Kart-Advance) | `AMKJ` | `AMK` | HTTP/1.0 + SMTP/POP3 (`gameboy.datacenter.ne.jp/cgb/*`) |
| [Mario Kart Advance](Mario-Kart-Advance-AMKJ-2) | `AMKJ` | `AMK` | HTTP/1.0 + SMTP/POP3 (`gameboy.datacenter.ne.jp/cgb/*`) |
| [Mobile Pro Yakyuu - Kantoku no Saihai](Mobile-Pro-Yakyuu-Kantoku-no-Saihai) | `AMBJ` | `AMB` | HTTP/1.0 + SMTP/POP3 (`gameboy.datacenter.ne.jp/cgb/*`) |
| [Monster Guardians](Monster-Guardians) | `AMNJ` | `AMN` | HTTP/1.0 + SMTP/POP3 (`gameboy.datacenter.ne.jp/cgb/*`) |
| [Morita Shougi Advance](Morita-Shougi-Advance) | `AMSJ` | `AMS` | HTTP/1.0 + SMTP/POP3 (`gameboy.datacenter.ne.jp/cgb/*`) |
| [Napoleon](Napoleon) | `ANPJ` | `ANP` | HTTP/1.0 + SMTP/POP3 (`gameboy.datacenter.ne.jp/cgb/*`) |
| [Napoleon](Napoleon-ANPJ) | `ANPJ` | `ANP` | HTTP/1.0 + SMTP/POP3 (`gameboy.datacenter.ne.jp/cgb/*`) |
| [Play Novel - Silent Hill](Play-Novel-Silent-Hill) | `ASHJ` | `ASH` | HTTP/1.0 + SMTP/POP3 (`gameboy.datacenter.ne.jp/cgb/*`) |
| [Sutakomi - Star Communicator](Sutakomi-Star-Communicator) | `ASKJ` | `ASK` | HTTP/1.0 + SMTP/POP3 (`gameboy.datacenter.ne.jp/cgb/*`) |
| [Yu-Gi-Oh! Duel Monsters 5 Expert 1](Yu-Gi-Oh-Duel-Monsters-5-Expert-1) | `AY5J` | `AY5` | HTTP/1.0 + SMTP/POP3 (`gameboy.datacenter.ne.jp/cgb/*`) |
| [Zen-Nihon GT Senshuken](Zen-Nihon-GT-Senshuken) | `AGTJ` | `AGT` | HTTP/1.0 + SMTP/POP3 (`gameboy.datacenter.ne.jp/cgb/*`) |
| [Zero-Tours](Zero-Tours) | `AZTJ` | `AZT` | HTTP/1.0 + SMTP/POP3 (`gameboy.datacenter.ne.jp/cgb/*`) |

### C. Play-Yan / Play-Yan Micro / Nintendo MP3 Player — 7 ROMs / 5 Families

Official Nintendo, Kemco, and iQue SD-card audio/video player cartridges with on-cartridge media DSPs.

| Title | Code | Family | Firmware / Hardware Type |
| --- | --- | --- | --- |
| [GBA Jukebox](GBA-Jukebox) | `ZMPE` | `ZMP` | Nintendo MP3 Player (`OXY-006-EUR`) / Kemco SD-MP3 |
| iQue Reader | `—` | `UNK` | Official iQue China Media Add-on |
| iQue Video & Audio | `—` | `UNK` | Official iQue China Media Add-on |
| [Music Recorder MP3](Music-Recorder-MP3) | `ZMPJ` | `ZMP` | Nintendo MP3 Player (`OXY-006-EUR`) / Kemco SD-MP3 |
| [Nintendo MP3 Player](Nintendo-MP3-Player) | `ZMDE` | `ZMD` | Nintendo MP3 Player (`OXY-006-EUR`) / Kemco SD-MP3 |
| [Play-Yan](Play-Yan) | `ZMAJ` | `ZMA` | Play-Yan (`AGB-006`) — Nucleus RTOS MP3/MPEG-4 |
| [Play-Yan Micro](Play-Yan-Micro) | `ZMBJ` | `ZMB` | Play-Yan Micro (`OXY-006`) — `PLAYYANMICRO` INI |

### D. e-Reader Link & Firmware Ecosystem — 119 ROMs / 17 Families

Covers the 3 official e-Reader optical scanner firmware cartridges (`PEAJ`, `PSAJ`, `PSAE` with `vpk0` payloads), 13 *F-Zero: GP Legend* Nintendo Netcard prototypes, 26 explicit `e-Reader`/`Card-e` string hooks, and 94 game-side e-Reader Link retail releases. Decode, encode, and render DotCode strips directly with `gbakit ereader`.

| Family | Representative Title | ROMs | e-Reader Role |
| --- | --- | ---: | --- |
| `AX4` | [Super Mario Advance 4 - Super Mario Bros. 3](Super-Mario-Advance-4-Super-Mario-Bros-3-AX4E) | 13 | Game-Side e-Reader Link |
| `AXP` | [Pokemon - Sapphire Version](Pokemon-Sapphire-Version-AXPE-2) | 14 | Game-Side e-Reader Link |
| `AXV` | [Pokemon - Ruby Version](Pokemon-Ruby-Version-AXVE) | 15 | Game-Side e-Reader Link |
| `B4B` | [Megaman - Battle Network 4 - Blue Moon](Megaman-Battle-Network-4-Blue-Moon) | 7 | Game-Side e-Reader Link |
| `B4W` | [Megaman - Battle Network 4 - Red Sun](Megaman-Battle-Network-4-Red-Sun-B4WE-2) | 7 | Game-Side e-Reader Link |
| `BFT` | [F-Zero - Climax](F-Zero-Climax-BFTJ) | 2 | Game-Side e-Reader Link |
| `BFZ` | [F-Zero - GP Legend](F-Zero-GP-Legend-BFZE) | 17 | Nintendo Netcard Proto, Explicit `e-Reader` String Hook |
| `BM5` | [Mario vs. Donkey Kong](Mario-vs-Donkey-Kong) | 4 | Explicit `e-Reader` String Hook |
| `BPE` | [Pokemon - Emerald Version](Pokemon-Emerald-Version) | 6 | Game-Side e-Reader Link |
| `BR5` | [Megaman - Battle Network 6 - Cybeast Gregar](Megaman-Battle-Network-6-Cybeast-Gregar) | 6 | Game-Side e-Reader Link |
| `BR6` | [Megaman - Battle Network 6 - Cybeast Falzar](Megaman-Battle-Network-6-Cybeast-Falzar-BR6E) | 6 | Game-Side e-Reader Link |
| `BRB` | [Megaman - Battle Network 5 - Team Protoman](Megaman-Battle-Network-5-Team-Protoman) | 6 | Game-Side e-Reader Link |
| `BRK` | [Megaman - Battle Network 5 - Team Colonel](Megaman-Battle-Network-5-Team-Colonel-BRKE) | 6 | Game-Side e-Reader Link |
| `BZ3` | [Megaman Zero 3](Megaman-Zero-3) | 6 | Game-Side e-Reader Link |
| `MRD` | [Mario vs. Donkey Kong](Mario-vs-Donkey-Kong-MRDK) | 1 | Explicit `e-Reader` String Hook |
| `PEA` | [Card e-Reader](Card-e-Reader) | 1 | Official e-Reader Firmware (`vpk0`) |
| `PSA` | [e-Reader](e-Reader) | 2 | Official e-Reader Firmware (`vpk0`), Explicit `e-Reader` String Hook |

### E. Link-Port Toy Adapters — 43 ROMs / 9 Families

Physical figurine/chip readers attached to the GBA Serial Link Port: **40 Capcom Battle / Progress / Beast Chip Gate** ROMs (7 families) and **3 Bandai Legendz Soul Doll Adapter** ROMs (2 families).

| Family | Representative Title | ROMs | Link-Port Toy Adapter |
| --- | --- | ---: | --- |
| `B4B` | [Megaman - Battle Network 4 - Blue Moon](Megaman-Battle-Network-4-Blue-Moon) | 7 | Capcom Battle / Progress / Beast Chip Gate |
| `B4W` | [Megaman - Battle Network 4 - Red Sun](Megaman-Battle-Network-4-Red-Sun-B4WE-2) | 7 | Capcom Battle / Progress / Beast Chip Gate |
| `BLJ` | [Legendz - Yomigaeru Shiren no Shima](Legendz-Yomigaeru-Shiren-no-Shima) | 2 | Bandai Legendz Soul Doll Adapter |
| `BLV` | [Legendz - Sign of Nekuromu](Legendz-Sign-of-Nekuromu) | 1 | Bandai Legendz Soul Doll Adapter |
| `BR4` | [Rockman EXE 4.5 - Real Operation](Rockman-EXE-4-5-Real-Operation) | 2 | Capcom Battle / Progress / Beast Chip Gate |
| `BR5` | [Megaman - Battle Network 6 - Cybeast Gregar](Megaman-Battle-Network-6-Cybeast-Gregar) | 6 | Capcom Battle / Progress / Beast Chip Gate |
| `BR6` | [Megaman - Battle Network 6 - Cybeast Falzar](Megaman-Battle-Network-6-Cybeast-Falzar-BR6E) | 6 | Capcom Battle / Progress / Beast Chip Gate |
| `BRB` | [Megaman - Battle Network 5 - Team Protoman](Megaman-Battle-Network-5-Team-Protoman) | 6 | Capcom Battle / Progress / Beast Chip Gate |
| `BRK` | [Megaman - Battle Network 5 - Team Colonel](Megaman-Battle-Network-5-Team-Colonel-BRKE) | 6 | Capcom Battle / Progress / Beast Chip Gate |

### F. Wireless Adapter (`AGB-015` / `RFU`) & `SIO_UART` — 123 RFU ROMs + 1 `SIO_UART` Prototype

All **123 Wireless Adapter (`AGB-015`) ROMs** across 52 families embed `RFU-MBOOT` wireless multiboot (see **[Nintendo Wireless Adapter RFU](Wireless-Adapter-RFU)** for full RF frame & command specs, and **[Link & Multiplayer](Link-Multiplayer)** for the live 3-process `gbakit link bridge --mode rfu` verification on *Pokémon FireRed* `RFU_V1024`). In addition, Rare's *Diddy Kong Pilot (Proto) (2001)* is the **sole `SIO_UART` ROM** in all 3,409 scanned images (`SIO_UART` SDK string at `0x70f1ca`).

| RFU SDK Version | ROMs | Notable Titles / Notes |
| --- | ---: | --- |
| `RFU_V1014` | 10 | Earliest third-party RFU SDK (*Digimon Racing*, *LOTR: The Third Age*, *Shrek Super Slam*) |
| `RFU_V1020` | 5 | Launch Japanese *Pokémon FireRed/LeafGreen* (`BPRJ`/`BPGJ`) |
| `RFU_V1021` | 23 | Early Nintendo & third-party RFU releases |
| `RFU_V1023` | 7 | Mid-cycle RFU revision |
| `RFU_V1024` | 47 | Most widespread RFU SDK (Western *Pokémon FR/LG*, *MMBN6*, *Classic NES Series*) |
| `RFU_V1026` | 22 | Late Nintendo RFU revision (*Pokémon Emerald*, *Sennen Kazoku*) |
| `RFU_V1028` | 7 | Final RFU SDK revision (*Mario Tennis: Power Tour*, *Konjiki no Gashbell!! The Card Battle*) |
| `RFU-MBOOT` only | 2 | *Dragon Ball Z: Buu's Fury* (`BG3E`) & *2-in-1 DBZ* (`BUFE`) — multiboot stub without `RFU_Vxxxx` |

---

## 7. Save Geometry Detection & Padding Stripping (`gbakit save`)

Clean-room tools in `gbakit` for identifying discrete cartridge non-volatile storage capacities and stripping flat emulator padding.

### Physical Cartridge Memory vs. Emulator Container Padding

Standard GBA cartridges host discrete non-volatile memory chips:
- `EEPROM_512` (512 bytes / 4 kbit) — e.g. *Super Mario Advance*, *Castlevania: Circle of the Moon*
- `EEPROM_8K` (8,192 bytes / 64 kbit) — e.g. *The Legend of Zelda: The Minish Cap*, *Final Fantasy Tactics Advance*
- `SRAM_32K` (32,768 bytes / 256 kbit) — battery-backed static RAM, e.g. *Metroid Fusion*, *Castlevania: Aria of Sorrow*
- `FLASH_64K` (65,536 bytes / 512 kbit / 64 KiB) — e.g. *Pokémon Ruby / Sapphire*, *Super Mario Advance 4*
- `FLASH_128K` (131,072 bytes / 1 Mbit / 128 KiB) — e.g. *Pokémon Emerald*, *Boktai: The Sun Is in Your Hand*

Many emulators pad all save dumps to a flat 64 KiB (`65,536` bytes) or 128 KiB (`131,072` bytes) container using uniform `0x00` or `0xFF` fill. `gbakit save` inspects this geometry, identifies candidate games without requiring a title code, and strips dead padding bytes with safety checks.

### 1. `gbakit save probe <file.sav> [--json]`
Loose save probing across all embedded `gba-saves` definitions. Evaluates slot magic signatures, active blocks, and checksum algorithms without requiring a game code. Outputs candidate matches, confidence scores, detected canonical geometry, and padding analysis.

```sh
# Loose-probe an unidentified save dump:
gbakit save probe mystery_dump.sav

# Machine-readable output with candidate scores:
gbakit save probe mystery_dump.sav --json
```

### 2. `gbakit save info <file.sav> [--json]`
Inspects save geometry, raw size, canonical chip size, trailing padding status, uniform padding fill byte (`0x00` or `0xFF`), active slots, and checksum validation status per slot.

```sh
# Inspect save geometry and slot integrity:
gbakit save info path/to/save.sav
```

### 3. `gbakit save trim <file.sav> [-o <out.sav>] [--force] [--size <bytes>] [--game <code>]`
Safely trims flat emulator padding down to canonical cartridge hardware capacity with 1:1 hardware fidelity. Built-in safety guards abort if non-padding bytes are detected beyond the canonical boundary unless `--force` is specified.

```sh
# Automatically detect geometry and strip emulator padding:
gbakit save trim padded_dump.sav -o canonical_save.sav

# Specify explicit game code for geometry lookup:
gbakit save trim padded_dump.sav -o canonical_save.sav --game BPEE

# Specify explicit canonical size in bytes (e.g. 512 bytes for EEPROM):
gbakit save trim padded_dump.sav -o canonical_save.sav --size 512
```

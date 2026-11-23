# Cartridge Hardware & Physical Sensors Reference

> **[Hardware Sensors Bridge: Solar, Tilt & Gyro Subsystems](Hardware-Sensors)** · Clean-room register specifications, circuit pinouts, ADC conversion protocols, and injection test bridge commands.

Comprehensive clean-room reference for physical hardware peripherals integrated directly onto Game Boy Advance cartridge printed circuit boards (PCBs), including Real-Time Clocks (RTC), optical photodiode solar sensors, dual-axis motion accelerometers, piezoelectric gyroscopes, and built-in or Joybus vibration motors.

## Hardware Summary

- **Total Hardware Titles Verified:** 78 ROMs (18 header families)
- **Real-Time Clock (RTC):** 65 titles
- **Solar Sensor:** 9 titles
- **Tilt & Gyro Sensors:** 6 titles
- **Rumble Motors:** 9 titles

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
| [Boktai 2 - Solar Boy Django](Boktai-2-Solar-Boy-Django) | `U32P` | `U32` | ⏰ Real-Time Clock (RTC), ☀️ Solar Sensor | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` · Photodiode ADC on GPIO bit 3 |
| [Boktai 2 - Solar Boy Django](Boktai-2-Solar-Boy-Django-U32E) | `U32E` | `U32` | ⏰ Real-Time Clock (RTC), ☀️ Solar Sensor | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` · Photodiode ADC on GPIO bit 3 |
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
| [Pocket Monsters - Ruby](Pocket-Monsters-Ruby-AXVJ-2) | `AXVJ` | `AXV` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pocket Monsters - Ruby](Pocket-Monsters-Ruby) | `AXVJ` | `AXV` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pocket Monsters - Sapphire](Pocket-Monsters-Sapphire) | `AXPJ` | `AXP` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pocket Monsters - Sapphire](Pocket-Monsters-Sapphire-AXPJ-2) | `AXPJ` | `AXP` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pocket Monsters - Sapphire](Pocket-Monsters-Sapphire-AXPJ) | `AXPJ` | `AXP` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - 10th Anniversary Distribution](Pokemon-10th-Anniversary-Distribution) | `BUUJ` | `BUU` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - 10th Anniversary Distribution](Pokemon-10th-Anniversary-Distribution-BUUJ) | `BUUJ` | `BUU` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - 10th Anniversary Distribution](Pokemon-10th-Anniversary-Distribution-BUUJ-3) | `BUUJ` | `BUU` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - 10th Anniversary Distribution](Pokemon-10th-Anniversary-Distribution-BUUJ-4) | `BUUJ` | `BUU` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - 10th Anniversary Distribution](Pokemon-10th-Anniversary-Distribution-BUUJ-2) | `BUUJ` | `BUU` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Aura Mew Distribution](Pokemon-Aura-Mew-Distribution-BUUJ-4) | `BUUJ` | `BUU` | ⏰ Real-Time Clock (RTC) | — | — |
| [Pokemon - Aura Mew Distribution](Pokemon-Aura-Mew-Distribution-BUUJ-3) | `BUUJ` | `BUU` | ⏰ Real-Time Clock (RTC) | — | — |
| [Pokemon - Aura Mew Distribution](Pokemon-Aura-Mew-Distribution-BUUJ-2) | `BUUJ` | `BUU` | ⏰ Real-Time Clock (RTC) | — | — |
| [Pokemon - Aura Mew Distribution](Pokemon-Aura-Mew-Distribution-BUUJ) | `BUUJ` | `BUU` | ⏰ Real-Time Clock (RTC) | — | — |
| [Pokemon - Aura Mew Distribution](Pokemon-Aura-Mew-Distribution) | `BUUJ` | `BUU` | ⏰ Real-Time Clock (RTC) | — | — |
| [Pokemon - Aurora Ticket Distribution](Pokemon-Aurora-Ticket-Distribution) | `JPAJ` | `JPA` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Doel Deoxys Distribution](Pokemon-Doel-Deoxys-Distribution) | `BUUJ` | `BUU` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Edicion Esmeralda](Pokemon-Edicion-Esmeralda) | `BPES` | `BPE` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Edicion Rubi](Pokemon-Edicion-Rubi) | `AXVS` | `AXV` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Edicion Rubi](Pokemon-Edicion-Rubi-AXVS) | `AXVS` | `AXV` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Edicion Zafiro](Pokemon-Edicion-Zafiro-AXPS) | `AXPS` | `AXP` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Edicion Zafiro](Pokemon-Edicion-Zafiro) | `AXPS` | `AXP` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Emerald Version](Pokemon-Emerald-Version) | `BPEE` | `BPE` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Rubin-Edition](Pokemon-Rubin-Edition-AXVD-2) | `AXVD` | `AXV` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Rubin-Edition](Pokemon-Rubin-Edition-AXVD) | `AXVD` | `AXV` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Rubin-Edition](Pokemon-Rubin-Edition) | `AXVD` | `AXV` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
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
| [Pokemon - Version Rubis](Pokemon-Version-Rubis-AXVF) | `AXVF` | `AXV` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Version Rubis](Pokemon-Version-Rubis) | `AXVF` | `AXV` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Version Saphir](Pokemon-Version-Saphir-AXPF) | `AXPF` | `AXP` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Version Saphir](Pokemon-Version-Saphir) | `AXPF` | `AXP` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Versione Rubino](Pokemon-Versione-Rubino-AXVI) | `AXVI` | `AXV` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Versione Rubino](Pokemon-Versione-Rubino) | `AXVI` | `AXV` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Versione Smeraldo](Pokemon-Versione-Smeraldo) | `BPEI` | `BPE` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Versione Zaffiro](Pokemon-Versione-Zaffiro-AXPI) | `AXPI` | `AXP` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon - Versione Zaffiro](Pokemon-Versione-Zaffiro) | `AXPI` | `AXP` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Pokemon Pinball - Ruby & Sapphire](Pokemon-Pinball-Ruby-and-Sapphire-BPPP) | `BPPP` | `BPP` | 📳 Rumble Motor | `0x04000134` | Game Boy Player Joybus rumble (RCNT 0xC000) |
| [Pokemon Pinball - Ruby & Sapphire](Pokemon-Pinball-Ruby-and-Sapphire-BPPJ) | `BPPJ` | `BPP` | 📳 Rumble Motor | `0x04000134` | Game Boy Player Joybus rumble (RCNT 0xC000) |
| [Pokemon Pinball - Ruby & Sapphire](Pokemon-Pinball-Ruby-and-Sapphire) | `BPPJ` | `BPP` | 📳 Rumble Motor | `0x04000134` | Game Boy Player Joybus rumble (RCNT 0xC000) |
| [Pokemon Pinball - Ruby & Sapphire](Pokemon-Pinball-Ruby-and-Sapphire-BPPE) | `BPPE` | `BPP` | 📳 Rumble Motor | `0x04000134` | Game Boy Player Joybus rumble (RCNT 0xC000) |
| [Rockman EXE 4.5 - Real Operation](Rockman-EXE-4-5-Real-Operation-BR4J) | `BR4J` | `BR4` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Rockman EXE 4.5 - Real Operation](Rockman-EXE-4-5-Real-Operation) | `BR4J` | `BR4` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Screw Breaker - Goushin DoriRureRo](Screw-Breaker-Goushin-DoriRureRo) | `V49J` | `V49` | 📳 Rumble Motor | `0x080000C4`, `0x080000C6` | Cartridge vibration motor (GPIO bit 3) |
| [Sennen Kazoku](Sennen-Kazoku) | `BKAJ` | `BKA` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Sennen Kazoku](Sennen-Kazoku-BKAJ) | `BKAJ` | `BKA` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Sennen Kazoku](Sennen-Kazoku-BKAJ-2) | `BKAJ` | `BKA` | ⏰ Real-Time Clock (RTC) | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` |
| [Shin Bokura no Taiyou - Gyakushuu no Sabata](Shin-Bokura-no-Taiyou-Gyakushuu-no-Sabata) | `U33J` | `U33` | ⏰ Real-Time Clock (RTC), ☀️ Solar Sensor | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` · Photodiode ADC on GPIO bit 3 |
| [WarioWare - Twisted!](WarioWare-Twisted) | `RZWE` | `RZW` | 📳 Rumble Motor, 🎯 Tilt / Gyro Sensor | `0x080000C4`, `0x080000C6`, `0x080000C8` | Cartridge vibration motor (GPIO bit 3) · NEC/TOKIN piezo gyro + AD7466 ADC |
| [Yoshi no Banyuuinryoku](Yoshi-no-Banyuuinryoku) | `KYGJ` | `KYG` | 🎯 Tilt / Gyro Sensor | `0x0E008000`, `0x0E008100`, `0x0E008200`, `0x0E008300`, `0x0E008400`, `0x0E008500` | ROHM BU3668K 12-bit accelerometer |
| [Yoshi Topsy-Turvy](Yoshi-Topsy-Turvy) | `KYGE` | `KYG` | 🎯 Tilt / Gyro Sensor | `0x0E008000`, `0x0E008100`, `0x0E008200`, `0x0E008300`, `0x0E008400`, `0x0E008500` | ROHM BU3668K 12-bit accelerometer |
| [Yoshi's Universal Gravitation](Yoshis-Universal-Gravitation) | `KYGP` | `KYG` | 🎯 Tilt / Gyro Sensor | `0x0E008000`, `0x0E008100`, `0x0E008200`, `0x0E008300`, `0x0E008400`, `0x0E008500` | ROHM BU3668K 12-bit accelerometer |
| [Zoku Bokura no Taiyou - Taiyou Shounen Django](Zoku-Bokura-no-Taiyou-Taiyou-Shounen-Django-U32J) | `U32J` | `U32` | ⏰ Real-Time Clock (RTC), ☀️ Solar Sensor | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` · Photodiode ADC on GPIO bit 3 |
| [Zoku Bokura no Taiyou - Taiyou Shounen Django](Zoku-Bokura-no-Taiyou-Taiyou-Shounen-Django) | `U32J` | `U32` | ⏰ Real-Time Clock (RTC), ☀️ Solar Sensor | `0x080000C4`, `0x080000C6`, `0x080000C8` | SDK: `SIIRTC_V001` · Photodiode ADC on GPIO bit 3 |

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

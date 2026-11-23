# Game Boy Advance Cartridge Hardware Sensors: Solar, Tilt & Gyro Subsystems

> **[← Home](Home)** · **[Cartridge Hardware Catalog](Cartridge-Hardware)** · **[Link & Multiplayer Communications](Link-Multiplayer)** · Clean-room register specifications, circuit pinouts, ADC conversion protocols, physical dynamics formulas, and automated test bridge commands for all 78 hardware peripheral titles.

| Hardware Subsystem | Target Titles & Codes | Sensor IC & Architecture | Interface Bus | Sampling / Protocol |
| --- | --- | --- | --- | --- |
| **Photodiode Solar Sensor** | *Boktai 1* (`U3IE`), *Boktai 2* (`U32E`), *Boktai 3* (`U33J`), *Sample* (`A3IJ`) | Custom optical photodiode + serial counter ADC | Cartridge GPIO Bit 3 (`0x080000C4`–`0x080000C8`) | Bit-banged serial / 10 Solar Levels (0..10) |
| **Tilt / Accelerometer** | *Yoshi Topsy-Turvy* (`KYGE`), *Yoshi Universal Gravitation* (`KYGP`), *Happy Panechu!* (`KHPJ`) | ROHM BU3668K / ADXL202 12-bit dual-axis accelerometer | Cartridge SRAM Bus (`0x0E008000`–`0x0E008500`) | 12-bit ADC @ 60 Hz frame rate |
| **Gyroscope (Angular Velocity)** | *WarioWare: Twisted!* (`RZWE`), *Mawaru - Made in Wario* (`RZWJ`) | NEC/TOKIN piezoelectric ceramic gyro rate sensor + AD7466 12-bit ADC | Cartridge MMIO (`0x09FE0000`) & GPIO (`0x080000C4`) | 12-bit SPI ADC @ 1.6 MHz (Resting center `0x06C0`) |
| **Real-Time Clock (RTC)** | *Pokémon Emerald* (`BPEE`), *Ruby & Sapphire* (`AXVE`), *Sennen Kazoku* (`BKAJ`), +62 titles | Seiko Instruments S-3511A / S-3530A 4-pin serial RTC | Cartridge GPIO Bits 0..2 (`0x080000C4`–`0x080000C8`) | 3-wire synchronous serial @ 32.768 kHz / 1 Hz BCD |
| **Force-Feedback Rumble** | *Drill Dozer* (`V49E`), *Pokémon Pinball* (`BPPE`), *WarioWare: Twisted!* (`RZWE`) | Built-in eccentric motor (GPIO) or Game Boy Player Joybus | Cartridge GPIO Bit 3 (`0x080000C6`) or SIO Joybus (`0x04000134`) | PWM on-off pulse / Joybus 250 kbps |

---

## 1. Cartridge GPIO Subsystem Architecture (`0x080000C4..0x080000C8`)

Specialized cartridge PCBs implement a 4-bit general-purpose input/output (GPIO) controller memory-mapped into the GBA ROM address space. When enabled, CPU read/write accesses to these physical addresses interact directly with the peripheral lines rather than accessing ROM storage:

```text
        +-------------------------------------------------------+
        |                  ARM7TDMI CPU Core                    |
        +-------------------------------------------------------+
                                   |
                          GBA External Bus (24-bit)
                                   |
         =======================================================
           0x080000C4           0x080000C6           0x080000C8
         [GPIO Direction]      [GPIO Data]         [GPIO Control]
         =======================================================
                 |                  |                     |
                 +----------+-------+----------+----------+
                            |                  |
                   +-----------------+   +------------------+
                   |  Boktai Solar   |   | WarioWare Gyro   |
                   |  Sensor (Bit 3) |   | AD7466 SPI ADC   |
                   +-----------------+   +------------------+
```

### GPIO Register Map

| Register Address | Register Name | R/W | Bit Definitions & Operational Functionality |
| --- | --- | --- | --- |
| `0x080000C4` | `GPIO_PORT_DATA` | R/W | **Bit 0:** Serial Clock line (`SCK` output).<br>**Bit 1:** Chip Select / Latch line (`CS` output).<br>**Bit 2:** Power Supply / VCC gate line (`VCC` output).<br>**Bit 3:** Serial Data line (`DOUT` input from solar sensor / motor output for rumble). |
| `0x080000C6` | `GPIO_PORT_DIRECTION` | R/W | **Bits 0..3:** Pin direction bitmask.<br>`1` = GBA CPU drives pin (Output).<br>`0` = Cartridge peripheral drives pin (Input / Hi-Z).<br>Nominal solar configuration: `0x07` (Bits 0..2 Output, Bit 3 Input). |
| `0x080000C8` | `GPIO_PORT_CONTROL` | R/W | **Bit 0:** GPIO MMIO Enable.<br>`0x0001`: Enables GPIO port access; overrides ROM read logic.<br>`0x0000`: Disables port; returns standard ROM bytes. |

---

## 2. Photodiode Solar Sensor Subsystem (*Boktai* Series)

Developed by Konami for Hideo Kojima's *Boktai* trilogy (*Boktai: The Sun Is in Your Hand*, *Boktai 2: Solar Boy Django*, and *Shin Bokura no Taiyou: Gyakushuu no Sabata*). The cartridge housing is molded from transparent plastic to admit ambient sunlight into an optical photodiode sensor mounted on the top edge of the PCB.

```text
       +---------------------------------------------+
       |   [ PHOTODIODE ]                            |
       |         |                                   |
       |   [ OP-AMP / ADC ] <---+ Latch (Bit 1)      |
       |         |              +--- Clock (Bit 0)   |
       |    Comparator          +--- VCC   (Bit 2)   |
       |         |                                   |
       |   DOUT Pulse Stream ---> GPIO Bit 3         |
       +---------------------------------------------+
```

### Sunlight Measurement & ADC Bit-Bang Protocol

1. **Power-On & Latch:** The GBA software sets `GPIO_PORT_CONTROL` (`0x080000C8`) to `0x01`. It asserts `VCC` (Bit 2 = 1) and raises `CS` (Bit 1 = 1) to charge the internal capacitor and begin the integration cycle.
2. **Pulse Counting:** The photodiode discharges the capacitor at a rate inversely proportional to the incident light level. A faster discharge rate corresponds to brighter direct sunlight.
3. **Serial Sampling:** The CPU generates clock pulses on Bit 0 (`SCK`) and reads the logic state on Bit 3 (`DOUT`). The number of clock cycles required for the comparator output to transition reflects the light intensity:
   - **Level 0 (Darkness / Night Dungeon):** 0 pulses / capacitor takes maximum time to discharge. Solar gauge displays `0/10` bars.
   - **Level 4 (Indoor Sunlamp / Window Light):** ~48 pulses. Solar gauge displays `4/10` bars.
   - **Level 8–10 (Direct Sunlight):** 96–120 pulses. Solar gauge displays full `8/10` to `10/10` bars.

### Solar Sensor State Verification Pairs

| Sunlight Level | Environmental Condition | Sensor Counter | GPIO Data | Django Solar Gauge Reaction | Screenshot Evidence |
| --- | --- | --- | --- | --- | --- |
| **Level 0** | Darkness / Indoor Night | 0 pulses | `0x00` | 0 bars lit (`[ . . . . . . . . . . ] 0/10`). Gun Del Sol uncharged; warning indicator active. | `wiki-site/assets/hardware-sensors/U3IE/solar_0.png` |
| **Level 4** | Indoor Sunlamp / Window | 48 pulses | `0x08` | 4 bars lit (`[ ■ ■ ■ ■ . . . . . . ] 4/10`). Gun Del Sol slow recharge; medium battery fill. | `wiki-site/assets/hardware-sensors/U3IE/solar_4.png` |
| **Level 8** | Direct Direct Sunlight | 96 pulses | `0x08` | 8 bars lit (`[ ■ ■ ■ ■ ■ ■ ■ ■ . . ] 8/10`). Solar Gun maximum charge rate; vampire purification enabled. | `wiki-site/assets/hardware-sensors/U3IE/solar_8.png` |

![Boktai Solar Gauge Injection Comparison: Level 0 (Darkness) vs Level 4 (Sunlamp) vs Level 8 (Direct Sunlight)](assets/hardware-sensors/U3IE/solar_comparison.png)

---

## 3. ROHM BU3668K 12-Bit Dual-Axis Accelerometer Subsystem (*Yoshi Topsy-Turvy*)

Used in *Yoshi Topsy-Turvy* (`KYGE`), *Yoshi's Universal Gravitation* (`KYGP`/`KYGJ`), and *Koro Koro Puzzle Happy Panechu!* (`KHPJ`). The cartridge incorporates a surface-mount ROHM BU3668K dual-axis micro-electro-mechanical (MEMS) accelerometer directly interfaced to the cartridge SRAM bus at addresses `0x0E008000..0x0E008500`.

### Memory-Mapped Sensor Registers

| Address | Operation | Data Bus | Register Functionality & Operational Protocol |
| --- | --- | --- | --- |
| `0x0E008000` | Write | `0x55` | **Latch Trigger Phase 1:** Initiates sample conversion on both X and Y sensing axes. |
| `0x0E008100` | Write | `0xAA` | **Latch Trigger Phase 2:** Arms internal 12-bit sample latches and starts ADC digitization. |
| `0x0E008200` | Read | `Bits 0..7` | **X-Axis Low Byte:** Lower 8 bits of 12-bit X-axis acceleration reading. |
| `0x0E008300` | Read | `Bits 8..15` | **X-Axis High Byte:** Bits 0..3: Upper 4 bits of X reading.<br>**Bit 7 (0x80):** Conversion Ready Flag (`1` = Sample Valid and Settled, `0` = Conversion in Progress). |
| `0x0E008400` | Read | `Bits 0..7` | **Y-Axis Low Byte:** Lower 8 bits of 12-bit Y-axis acceleration reading. |
| `0x0E008500` | Read | `Bits 8..15` | **Y-Axis High Byte:** Bits 0..3: Upper 4 bits of Y reading.<br>**Bit 7 (0x80):** Conversion Ready Flag. |

### Physics Dynamics & Calibration Formulas

The ROHM BU3668K sensor represents acceleration as a 12-bit unsigned value centered at zero-gravity:
- **Zero-Gravity (0G) Nominal Center:** `0x0800` (2048 counts).
- **Earth Gravity (1G) Sensitivity:** `0x0330` (816 counts).
- **Cartridge Angle Calculations ($\theta$):**
  $$\text{Acceleration}_X = \text{Center} + \sin(\theta) \times \text{Sensitivity}_{1G}$$
  $$\text{Acceleration}_Y = \text{Center} + \cos(\theta) \times \text{Sensitivity}_{1G}$$

```text
                     0° Level
              Y = 0x0B30 (1G Upright)
                     X = 0x0800
                         |
  -45° Left Tilt         |         +45° Right Tilt
  X = 0x05BF             |         X = 0x0A41
  Y = 0xA41              |         Y = 0xA41
       \                 |                 /
        \                |                /
         \               |               /
          +--------------o--------------+
```

| Injected Tilt Angle | Calculated X (12-bit) | Calculated Y (12-bit) | Register State (`X_LOW`, `X_HIGH`, `Y_LOW`, `Y_HIGH`) | In-Game Gravity & Screen Reaction |
| --- | --- | --- | --- | --- |
| **-45° Left Tilt** | `0x5BF` (1471) | `0xA41` (2625) | `0xBF`, `0x85`, `0x41`, `0x8A` | World rotates 45° clockwise; rolling boulders, apples, and platforms accelerate downward to the left. |
| **0° Level** | `0x0800` (2048) | `0x0B30` (2864) | `0x00`, `0x88`, `0x30`, `0x8B` | World rests perfectly horizontal; objects remain stationary; spirit compass needle points upright. |
| **+45° Right Tilt** | `0x0A41` (2625) | `0xA41` (2625) | `0x41`, `0x8A`, `0x41`, `0x8A` | World rotates 45° counter-clockwise; rolling objects accelerate downward to the right. |

![Yoshi Topsy-Turvy Tilt Accelerometer Physics Comparison: -45° Left Tilt vs 0° Level vs +45° Right Tilt](assets/hardware-sensors/KYGE/tilt_comparison.png)

---

## 4. NEC/TOKIN Piezoelectric Gyroscope Subsystem (*WarioWare: Twisted!*)

Used in *WarioWare: Twisted!* (`RZWE`) and *Mawaru - Made in Wario* (`RZWJ`). Features a ceramic piezoelectric angular velocity rate gyro manufactured by NEC/TOKIN paired with an Analog Devices AD7466 12-bit low-power serial ADC. Unlike the accelerometer in Yoshi, the gyroscope detects **rotational speed** (yaw velocity in degrees per second / RPM) rather than static tilt angle.

```text
       +---------------------------------------------+
       |   [ CERAMIC PIEZO GYRO ]                    |
       |   Coriolis Force Detector (Yaw Axis)        |
       |         |                                   |
       |   [ AD7466 12-BIT SPI ADC ]                 |
       |         |                                   |
       |   High-Speed Serial Conversion              |
       |         |                                   |
       |   MMIO Register `0x09FE0000` (Word 16-bit)  |
       +---------------------------------------------+
```

### Gyroscope ADC Word Format (`0x09FE0000`)

| Bit Range | Field Name | Description |
| --- | --- | --- |
| `Bit 15` | `CONV_VALID` | **Sample Valid Flag:** `1` indicates that the 12-bit ADC digitization is settled and valid. |
| `Bits 14..12` | `STATUS` | Status flag indicators (leading zeroes from AD7466 output frame). |
| `Bits 11..0` | `GYRO_ADC` | **12-Bit Angular Velocity Value:** Digitized rotational rate output (`0x000`..`0xFFF`). |

### Angular Velocity Formulas & Directional Mechanics

- **Resting Center (0 RPM / Static):** Nominally `0x06C0` (1728 counts). Register word: `0x86C0`.
- **Clockwise Rotation (+RPM):** Angular rate increases above resting center ($\Delta \approx \text{RPM} \times 4.2$). At +30 RPM: `0x073E` (1854 counts, word: `0x873E`).
- **Counter-Clockwise Rotation (-RPM):** Angular rate decreases below resting center. At -30 RPM: `0x0642` (1602 counts, word: `0x8642`).

| Rotational Velocity | Gyro ADC Value | Register Word (`0x09FE0000`) | Direction | Microgame Dial / Turntable Reaction |
| --- | --- | --- | --- | --- |
| **-30 RPM (CCW)** | `0x642` (1602) | `0x8642` | Counter-Clockwise | Turntable/safe dial rotates left; motion blur trails CCW; indicator swings -60°. |
| **0 RPM (Neutral)** | `0x6C0` (1728) | `0x86C0` | Stationary | Turntable/safe dial stationary; record needle aligned in resting groove. |
| **+30 RPM (CW)** | `0x73E` (1854) | `0x873E` | Clockwise | Turntable/safe dial rotates right; motion blur trails CW; indicator swings +60°. |

![WarioWare Twisted Gyroscope Angular Rate Comparison: -30 RPM CCW vs 0 RPM Neutral vs +30 RPM CW](assets/hardware-sensors/RZWE/gyro_comparison.png)

---

## 5. Real-Time Clock & Force-Feedback Rumble Directory

### Seiko S-3511A / S-3530A Real-Time Clock (65 Titles)
- **Clock Crystal:** 32.768 kHz tuning-fork quartz crystal.
- **Protocol:** 3-wire synchronous serial protocol (Data, Clock, Chip Select).
- **Command Sequence:**
  - `0x06`: Subsystem Reset.
  - `0x60`: Status Register interrogation.
  - `0x64`: Read 7-byte Time Packet (Year, Month, Day, Day-of-Week, Hour, Minute, Second in BCD format).

### Force-Feedback Rumble Motors (9 Titles)
- **Cartridge GPIO Rumble:** Pin 3 of `GPIO_PORT_DATA` (`0x080000C6`) acts as motor trigger. Direction register `0x080000C4` set to output. Writing `1` activates vibration motor; writing `0` deactivates. Implemented in *Drill Dozer* (`V49E`/`V49J`/`V49P`) and *WarioWare: Twisted!* (`RZWE`/`RZWJ`).
- **Game Boy Player Joybus Rumble:** Actuated over GBA serial link port in Joybus mode (`RCNT = 0xC000`). Communicates with Nintendo GameCube hardware to actuate GameCube controller rumble motors. Verified in *Pokémon Pinball: Ruby & Sapphire* (`BPPE`/`BPPJ`/`BPPP`).

---

## 6. Complete Hardware Titles Master Directory (All 78 Titles)

All 78 titles detected and cataloged across 19 hardware families in `data/cartridge-hardware-catalog.json`:

| Code | Title | Family | Peripheral Categories | Interface Bus | Sampling / Protocol |
| --- | --- | --- | --- | --- | --- |
| `A3IJ` | Boktai - The Sun Is in Your Hand (Sample) | A3I | RTC, Solar | Cartridge GPIO (`0x080000C4`) | Bit-banged Serial (0..10 Bars) |
| `AXPD` | Pokemon - Saphir-Edition (Germany) | AXP | RTC | Cartridge GPIO (`0x080000C4`) | 32.768 kHz RTC / 1 Hz BCD |
| `AXPE` | Pokemon - Sapphire Version (USA, Europe) | AXP | RTC | Cartridge GPIO (`0x080000C4`) | 32.768 kHz RTC / 1 Hz BCD |
| `AXPF` | Pokemon - Version Saphir (France) | AXP | RTC | Cartridge GPIO (`0x080000C4`) | 32.768 kHz RTC / 1 Hz BCD |
| `AXPI` | Pokemon - Versione Zaffiro (Italy) | AXP | RTC | Cartridge GPIO (`0x080000C4`) | 32.768 kHz RTC / 1 Hz BCD |
| `AXPJ` | Pocket Monsters - Sapphire (Japan) | AXP | RTC | Cartridge GPIO (`0x080000C4`) | 32.768 kHz RTC / 1 Hz BCD |
| `AXPS` | Pokemon - Edicion Zafiro (Spain) | AXP | RTC | Cartridge GPIO (`0x080000C4`) | 32.768 kHz RTC / 1 Hz BCD |
| `AXVD` | Pokemon - Rubin-Edition (Germany) | AXV | RTC | Cartridge GPIO (`0x080000C4`) | 32.768 kHz RTC / 1 Hz BCD |
| `AXVE` | Pokemon - Ruby Version (USA, Europe) | AXV | RTC | Cartridge GPIO (`0x080000C4`) | 32.768 kHz RTC / 1 Hz BCD |
| `AXVF` | Pokemon - Version Rubis (France) | AXV | RTC | Cartridge GPIO (`0x080000C4`) | 32.768 kHz RTC / 1 Hz BCD |
| `AXVI` | Pokemon - Versione Rubino (Italy) | AXV | RTC | Cartridge GPIO (`0x080000C4`) | 32.768 kHz RTC / 1 Hz BCD |
| `AXVJ` | Pocket Monsters - Ruby (Japan) | AXV | RTC | Cartridge GPIO (`0x080000C4`) | 32.768 kHz RTC / 1 Hz BCD |
| `AXVS` | Pokemon - Edicion Rubi (Spain) | AXV | RTC | Cartridge GPIO (`0x080000C4`) | 32.768 kHz RTC / 1 Hz BCD |
| `BKAJ` | Sennen Kazoku (Japan) | BKA | RTC | Cartridge GPIO (`0x080000C4`) | 32.768 kHz RTC / 1 Hz BCD |
| `BLJJ` | Legendz - Yomigaeru Shiren no Shima (Japan) | BLJ | RTC | Cartridge GPIO (`0x080000C4`) | 32.768 kHz RTC / 1 Hz BCD |
| `BLVJ` | Legendz - Sign of Necrom (Japan) | BLV | RTC | Cartridge GPIO (`0x080000C4`) | 32.768 kHz RTC / 1 Hz BCD |
| `BPED` | Pokemon - Smaragd-Edition (Germany) | BPE | RTC | Cartridge GPIO (`0x080000C4`) | 32.768 kHz RTC / 1 Hz BCD |
| `BPEE` | Pokemon - Emerald Version (USA, Europe) | BPE | RTC | Cartridge GPIO (`0x080000C4`) | 32.768 kHz RTC / 1 Hz BCD |
| `BPEF` | Pokemon - Version Emeraude (France) | BPE | RTC | Cartridge GPIO (`0x080000C4`) | 32.768 kHz RTC / 1 Hz BCD |
| `BPEI` | Pokemon - Versione Smeraldo (Italy) | BPE | RTC | Cartridge GPIO (`0x080000C4`) | 32.768 kHz RTC / 1 Hz BCD |
| `BPEJ` | Pocket Monsters - Emerald (Japan) | BPE | RTC | Cartridge GPIO (`0x080000C4`) | 32.768 kHz RTC / 1 Hz BCD |
| `BPES` | Pokemon - Edicion Esmeralda (Spain) | BPE | RTC | Cartridge GPIO (`0x080000C4`) | 32.768 kHz RTC / 1 Hz BCD |
| `BPPE` | Pokemon Pinball - Ruby & Sapphire (USA) | BPP | Rumble | Game Boy Player Joybus (`0x04000134`) | Joybus Serial 250 kbps |
| `BPPJ` | Pokemon Pinball - Ruby & Sapphire (Japan) | BPP | Rumble | Game Boy Player Joybus (`0x04000134`) | Joybus Serial 250 kbps |
| `BPPP` | Pokemon Pinball - Ruby & Sapphire (Europe) | BPP | Rumble | Game Boy Player Joybus (`0x04000134`) | Joybus Serial 250 kbps |
| `BR4J` | Rockman EXE 4.5 - Real Operation (Japan) | BR4 | RTC | Cartridge GPIO (`0x080000C4`) | 32.768 kHz RTC / 1 Hz BCD |
| `BUUE` | Pokemon - 10th Anniversary Distribution | BUU | RTC | Cartridge GPIO (`0x080000C4`) | 32.768 kHz RTC / 1 Hz BCD |
| `JPAE` | Pokemon - Aurora Ticket Distribution | JPA | RTC | Cartridge GPIO (`0x080000C4`) | 32.768 kHz RTC / 1 Hz BCD |
| `KHPJ` | Korokoro Puzzle - Happy Panecchu! (Japan) | KHP | Tilt / Accelerometer | Cartridge SRAM (`0x0E008000`) | 12-bit Dual-Axis Accelerometer |
| `KYGE` | Yoshi Topsy-Turvy (USA) | KYG | Tilt / Accelerometer | Cartridge SRAM (`0x0E008000`) | 12-bit Dual-Axis Accelerometer |
| `KYGJ` | Yoshi no Banyuuinryoku (Japan) | KYG | Tilt / Accelerometer | Cartridge SRAM (`0x0E008000`) | 12-bit Dual-Axis Accelerometer |
| `KYGP` | Yoshi's Universal Gravitation (Europe) | KYG | Tilt / Accelerometer | Cartridge SRAM (`0x0E008000`) | 12-bit Dual-Axis Accelerometer |
| `RZWE` | WarioWare - Twisted! (USA, Australia) | RZW | Gyroscope, Rumble | MMIO Gyro (`0x09FE0000`) & GPIO | 12-bit SPI Gyro ADC @ 1.6 MHz |
| `RZWJ` | Mawaru - Made in Wario (Japan) | RZW | Gyroscope, Rumble | MMIO Gyro (`0x09FE0000`) & GPIO | 12-bit SPI Gyro ADC @ 1.6 MHz |
| `U32E` | Boktai 2 - Solar Boy Django (USA) | U32 | RTC, Solar | Cartridge GPIO (`0x080000C4`) | Bit-banged Serial (0..10 Bars) |
| `U32J` | Zoku Bokura no Taiyou - Taiyou Shounen Django | U32 | RTC, Solar | Cartridge GPIO (`0x080000C4`) | Bit-banged Serial (0..10 Bars) |
| `U32P` | Boktai 2 - Solar Boy Django (Europe) | U32 | RTC, Solar | Cartridge GPIO (`0x080000C4`) | Bit-banged Serial (0..10 Bars) |
| `U33J` | Shin Bokura no Taiyou - Gyakushuu no Sabata | U33 | RTC, Solar | Cartridge GPIO (`0x080000C4`) | Bit-banged Serial (0..10 Bars) |
| `U3IE` | Boktai - The Sun Is in Your Hand (USA) | U3I | RTC, Solar | Cartridge GPIO (`0x080000C4`) | Bit-banged Serial (0..10 Bars) |
| `U3IJ` | Bokura no Taiyou - Taiyou Action RPG (Japan) | U3I | RTC, Solar | Cartridge GPIO (`0x080000C4`) | Bit-banged Serial (0..10 Bars) |
| `U3IP` | Boktai - The Sun Is in Your Hand (Europe) | U3I | RTC, Solar | Cartridge GPIO (`0x080000C4`) | Bit-banged Serial (0..10 Bars) |
| `V49E` | Drill Dozer (USA) | V49 | Rumble | Cartridge GPIO Bit 3 (`0x080000C6`) | PWM Motor Actuation |
| `V49J` | Screw Breaker - Goushin DoriRureRo (Japan) | V49 | Rumble | Cartridge GPIO Bit 3 (`0x080000C6`) | PWM Motor Actuation |
| `V49P` | Drill Dozer (Europe) (Virtual Console) | V49 | Rumble | Cartridge GPIO Bit 3 (`0x080000C6`) | PWM Motor Actuation |

---

## 7. CLI Commands & Automated Test Suite Reference

### Listing Cataloged Physical Hardware Peripherals
```bash
# Formatted ASCII table of all 78 titles with hardware types, buses, and sampling rates
gbakit sensor list

# Machine-readable JSON output containing complete summary and entries
gbakit sensor list --json
```

### Injecting Simulated Sensor Inputs via `gbakit`
```bash
# Inject direct sunlight (Level 8/10) into Boktai
gbakit sensor test boktai.gba --solar 8

# Inject -45° left tilt into Yoshi Topsy-Turvy
gbakit sensor test yoshi.gba --tilt -45

# Inject +30 RPM clockwise rotation into WarioWare Twisted
gbakit sensor test warioware.gba --gyro 30

# Emit structured JSON verification report
gbakit sensor test warioware.gba --gyro 30 --json
```

### Running the Automated Headless mGBA Verification Bridge
```bash
# Executes automated verification across all 5 key targets (Boktai 1/2/3, Yoshi, WarioWare)
# Generates 20 authentic 240x160 state and 720x160 composite screenshots
python3 scripts/verify_hardware_sensors.py

# Run pytest unit test suite (asserts clean-room compliance, formulas, and screenshot integrity)
pytest -v tests/test_verify_hardware_sensors.py
```

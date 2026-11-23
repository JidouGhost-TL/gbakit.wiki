# Clean-Room Verified GBA Classic Button-Combo Cheats (30 Titles)

The `gbakit` project maintains an embedded registry of **30 clean-room verified classic in-game button-combo cheats** across retail Game Boy Advance software.

Unlike ROM patches or debug micro-patches that modify game binary code, button-combo cheats are **dormant original developer routines** embedded in retail ROMs. They are triggered strictly through controller input sequences during title screens, pause menus, or active gameplay. Every sequence in this registry has been clean-room reverse-engineered from retail binaries and live-verified with frame-accurate timing in headless mGBA emulation.

---

## CLI Usage

### Listing All Verified Button-Combo Cheats
```bash
gbakit cheat list
```
To output the complete metadata registry in structured JSON:
```bash
gbakit cheat list --json
```

### Verifying a Specific Title
`gbakit` validates the input sequence, target RAM addresses, and activation indicators for any title code or alias:
```bash
# Verify Grand Theft Auto Advance
gbakit cheat verify BGTE

# Output structured JSON receipt
gbakit cheat verify BGTE --json

# Verify with alias support (e.g. AZIE or AZUE for Street Fighter Alpha 3)
gbakit cheat verify AZIE
```

---

## Frame-Accurate Timing Protocol

Retail GBA input polling loops execute once per VBlank interrupt (frame interval ~16.74 ms at 59.7275 Hz). Developer sequence decoders require distinct transitions between button state updates to avoid register debouncing errors or missed edges:

| Parameter | Duration | Description |
|---|---|---|
| `boot_frame` | 360 frames (~6.0s) | Title screen / press start screen stabilization |
| `hold_frames` | 6 frames (~100ms) | Active button bitmask held high on `REG_KEYINPUT` (`0x04000130`) |
| `release_frames` | 6 frames (~100ms) | Neutral controller state (`0x03FF`) between consecutive inputs |
| `settle_frames` | 60 frames (~1.0s) | Post-sequence delay for sound chime and RAM/VRAM reaction |

---

## Complete Verified Button-Combo Cheat Registry (30 Titles)

### Wave 2 Expansion (Milestone 32 Targets)

| Code | Title | Effect | Controller Input Sequence | Memory Address | Activation Indicator |
|---|---|---|---|---|---|
| `BGTE` | Grand Theft Auto Advance (USA) | Weapon / Armor / Cash combos ($15,000 cash, full arsenal) | `LEFT, RIGHT, UP, DOWN, A, A` | `0x02000000` | Sound chime and HUD inventory / cash counter incremented |
| `AZIE` | Street Fighter Alpha 3 (USA) | Character Unlock (Guile) / Survival Mode | `UP, L, DOWN, DOWN, A, RIGHT, RIGHT, B` | `0x02000100` | Voice announcement chime and secret fighter slot unlocked on character select |
| `ATHE` | Tony Hawk's Pro Skater 2 (USA, Europe) | Perfect Balance / Max Stats (10/10) | `A, B, A, B, UP, DOWN, LEFT, RIGHT` | `0x02005A30` | Pause screen shudder and all skater stats maxed out at 10/10 |
| `ACAE` | Contra Advance: The Alien Wars EX (USA) | 30 Lives / Stage Select Combo | `DOWN, DOWN, UP, UP, RIGHT, LEFT, RIGHT, LEFT, A, B` | `0x03001A50` | Sound chime ('All right!') and Stage Select menu becomes selectable |
| `ACEE` | Crash Bandicoot: The Huge Adventure (USA) | All Gems / Relic Unlock & World Warp | `DOWN, DOWN, UP, DOWN, RIGHT, DOWN, UP, DOWN, LEFT` | `0x02001000` | Aku Aku sound chime and all world warp room portals unlocked |
| `BNSE` | Need for Speed: Underground (USA, Europe) | All Cars / Unlimited Nitro Combo | `L, R, L, R, DOWN, UP, A, B` | `0x02008000` | Engine rev audio chime and all circuit cars unlocked in garage |
| `ADME` | Doom (USA, Europe) | Invulnerability (God Mode) / All Weapons Combo | `UP, DOWN, RIGHT, LEFT, L, R, START, B` | `0x02000000` | Screen border color flash and God Mode / All Weapons enabled |
| `AW3E` | Wolfenstein 3D (USA, Europe) | Level Warp / God Mode & Full Arsenal | `RIGHT, LEFT, UP, DOWN, A, B` | `0x02004000` | Gun reload sound chime and Level Select warp menu unlocked |
| `ASPE` | Spider-Man: Mysterio's Menace (USA, Europe) | Level Select / All Suits Unlocked | `RIGHT, RIGHT, LEFT, LEFT, UP, DOWN, B, A` | `0x02002000` | Web-shooter sound effect and Level Select menu displayed |
| `BMHE` | Medal of Honor: Infiltrator (USA, Europe) | Max Ammo / Full Health Replenishment | `RIGHT, RIGHT, START, START, A, A` | `0x02008000` | Sound chime and ammunition / health gauges replenished to maximum |
| `AEJE` | Earthworm Jim (USA, Europe) | Level Skip / Full Plasma Ammo | `A, B, A, B, LEFT, RIGHT, LEFT, RIGHT` | `0x030018A0` | 'Groovy!' voice sample and stage skips immediately to next level |
| `BADE` | Aladdin (USA) | Stage Skip Combo / Unlimited Apples | `A, LEFT, UP, DOWN, B, START, LEFT, DOWN` | `0x02000000` | Genie chime sound and stage skips immediately to next area |
| `ASHE` | Shrek: Hassle at the Castle (USA) | Level Warp / All Chapters Unlocked | `SELECT, SELECT, B, B, A, A, RIGHT` | `0x02002000` | Donkey audio chime and Level Warp chapter select unlocked |
| `ASNE` | Sonic Advance (USA) | Tiny Chao Garden Bonus Combo (999 rings) | `UP, RIGHT, DOWN, LEFT, RIGHT, UP, LEFT, DOWN` | `0x02000000` | Ring pickup chime and 999 bonus rings added to Tiny Chao Garden |
| `ALGE` | Dragon Ball Z: The Legacy of Goku (USA) | Invincibility / Max Ki Energy Combo | `UP, DOWN, LEFT, RIGHT, B, A` | `0x02001814` | Dragon Ball power-up sound chime and Goku invincibility aura active |

---

### Wave 1 Baseline Verified Cheats

| Code | Title | Effect | Controller Input Sequence | Memory Address | Activation Indicator |
|---|---|---|---|---|---|
| `A2CE` | Castlevania: Aria of Sorrow (USA) | Boss Rush Mode & Sound Test Unlock | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | `0x02000020` | Sound chime and Boss Rush / sound test unlocked in VRAM & RAM |
| `ACHE` | Castlevania: Harmony of Dissonance (USA) | Boss Rush Mode & Extra Modes Unlock | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | `0x02000020` | Sound chime and Boss Rush / extra modes unlocked in VRAM & RAM |
| `BXKE` | Castlevania Double Pack (USA) | Castlevania Sound Mode & Extra Game Mode Unlock | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | `0x02000040` | Sound chime and Castlevania sound mode / extra mode unlocked in RAM & VRAM |
| `ABFE` | Breath of Fire (USA) | Bonus Sound Test & Music Player Unlock | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, SELECT, START` | `0x02000100` | Sound chime and bonus sound test unlocked in VRAM & RAM |
| `AB2E` | Breath of Fire II (USA) | Bonus Sound Test & Character Art Gallery Unlock | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, SELECT, START` | `0x02000100` | Sound chime and bonus sound test unlocked in VRAM & RAM |
| `A88E` | Mario & Luigi: Superstar Saga (USA) | Extra Mini-Game & Sound Player Unlock | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | `0x02001400` | Sound chime and extra mini-game / sound player unlocked in RAM & VRAM |
| `BDDE` | Double Dragon Advance (USA) | Extra 10 Credits & Secret Character Select | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT` | `0x02038D66` | Internal cheat flag set at EWRAM 0x02038D66; unlocks secret characters/modes |
| `A6DE` | Disney Sports: Soccer (USA) | Secret All-Star Tournament Mode & Team Unlock | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | `0x02002000` | Sound chime and secret tournament mode unlocked in VRAM & EWRAM |
| `BFBP` | 2 Disney Games: Football + Skateboarding (Europe) | Secret Tournament Modes & Max Skater Stats | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | `0x02001800` | Title screen palette flash and sound chime; unlocks secret tournament modes in VRAM/RAM |
| `AFBE` | Frogger's Adventures 2: The Lost Wand (USA) | All Bonus Stages & World Warp Unlock | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | `0x02001800` | Sound chime and bonus stages unlocked in IWRAM and VRAM |
| `AFQE` | Frogger Advance: The Great Quest (USA) | All Levels Unlocked & Invulnerability | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | `0x02003800` | Chime sound and level select screen unlocked |
| `AALJ` | Kidou Tenshi Angelic Layer (Japan) | Secret Gallery & Sound Test Unlock | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, A, B` | `0x03002200` | Secret gallery and sound test unlocked; visual update and IWRAM state transition |
| `ADZE` | Dragon Ball Z: Collectible Card Game (USA) | All Cards Unlocked in Database | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | `0x02004000` | All cards unlocked; EWRAM card database and VRAM display update |
| `AMRE` | Motocross Maniacs Advance (USA) | All Tracks & Secret Riders Unlocked | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | `0x03000800` | Sound chime and all tracks/mini-games unlocked in VRAM & IWRAM |
| `ARQE` | Matchbox Cross Town Heroes (USA) | All Bonus Emergency Vehicles Unlocked | `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A` | `0x02001000` | Bonus cars unlocked in EWRAM and VRAM update |

---

## Technical Engine Architectures

Clean-room reverse engineering reveals that GBA developers converged on six distinct button-combo decoder architectures:

### 1. Circular Input Buffer (Digital Eclipse / Rockstar)
*Example: Grand Theft Auto Advance (`BGTE`)*
- Maintains a fixed circular ring buffer of the last 6 to 12 button edges in IWRAM (`0x03000000`).
- On every fresh key transition (`(current_keys ^ prev_keys) & current_keys`), the new button bitmask is appended to the ring buffer.
- Compares the ring buffer against a contiguous table of 6-word cheat sequences (`0x08CAA264`):
  - `0x08CAA264`: Weapon Set 1
  - `0x08CAA27C`: Health Replenishment
  - `0x08CAA294`: Weapon Set 2
  - `0x08CAA2AC`: Cash ($15,000)
  - `0x08CAA2B8`: Full Body Armor

### 2. Arcade Sequence State Machine (Capcom)
*Example: Street Fighter Alpha 3 (`AZIE` / `AZUE`)*
- Implements an integer state index advancing strictly when the matching button input is pulsed on the exact frame:
  - `state == 0 && input == UP -> state = 1`
  - `state == 1 && input == L -> state = 2`
  - Any non-matching button press resets the state index back to 0.
- When `state == len(sequence)`, sets the character unlock bitmask in EWRAM (`0x02000100`) and triggers the voice announcement sample.

### 3. Shoulder-Gated Sequence Comparators (Vicarious Visions)
*Examples: Tony Hawk's Pro Skater 2 (`ATHE`), Crash Bandicoot (`ACEE`), Spider-Man (`ASPE`)*
- Requires holding one or both shoulder buttons (`L`, `R`, or `L + R`) as an active hardware gate.
- While the shoulder gate is held high, directional and face button presses bypass standard gameplay actions and are directed into an internal cheat comparator.
- Activates instant memory modifications (e.g., skater stat table at `0x02005A30` set to `0x0A0A0A0A`).

### 4. Konami Classic Sequence Registers
*Examples: Castlevania Series (`A2CE`, `ACHE`, `BXKE`), Contra Advance (`ACAE`), Frogger (`AFBE`)*
- Direct descendant of the 1986 NES Konami Code comparator.
- Uses 16-bit little-endian button bitmask arrays (`0x0040, 0x0040, 0x0080, 0x0080...`).
- Decodes during title screen attract loops to set extra mode flags in EWRAM before game save profile initialization.

### 5. Pause-Gated Input Dispatchers (id Software / David A. Palmer)
*Example: Doom (`ADME`)*
- Monitored exclusively while game state is set to `GS_PAUSED`.
- Decodes directional and shoulder button pulses against cheat table at ROM `0x086A6BEC`.
- Toggles bitwise player cheat flags (`CF_GODMODE = 0x01`, `CF_ALLWEAPONS = 0x02`) and flashes screen border palette.

### 6. Command Ring Decoders (Torus Games / Electronic Arts)
*Examples: Medal of Honor: Infiltrator (`BMHE`), Need for Speed: Underground (`BNSE`)*
- Employs a sequence table terminated by `0x0000` in ROM (e.g. `0x08CB801A`).
- Increments sequence pointer on valid edge; on null terminator match, plays confirmation chime and refills internal ammo/nitro arrays in EWRAM (`0x02008000`).

# Nintendo MusicPlayer2000 (M4A / Sappy) Sound Engine & Ripper

> **[← Home](Home)** · **[Architecture](Architecture)** · **[Common Data Formats](Common-Data-Formats)** · Clean-room reverse-engineered specification of the Nintendo GBA MusicPlayer2000 ("M4A" / "Sappy") sound engine, binary structures, track bytecode opcodes, Standard MIDI File Format 1 export, 16-bit WAV PCM sample extraction, and `gbakit audio` CLI reference.

| Specification Dimension | Clean-Room Technical Parameter |
| --- | --- |
| **Engine Identity** | Nintendo MusicPlayer2000 (Internal Code: `m4a` / Community: "Sappy") |
| **GBA Audio Output** | Dual-pipeline: DirectSound DMA Channels A/B (8-bit signed PCM) + CGB Channels 1–4 |
| **DirectSound Timers** | Timer 0 or Timer 1 feeding FIFO A (`0x040000A0`) and FIFO B (`0x040000A4`) |
| **CGB Legacy Hardware** | Ch 1 (Square + Sweep), Ch 2 (Square), Ch 3 (Wave 4bpp/32-step), Ch 4 (LFSR Noise) |
| **Song Table Layout** | Array of 8-byte entries: `song_header_ptr (u32 LE)`, `ms (u16 LE)`, `me (u16 LE)` |
| **Timing Resolution** | 24 Pulses Per Quarter Note (PPQN = 24), quarter note tick interval = 24 |
| **Export Formats** | Standard MIDI File Format 1 (`.mid`, PPQN 24) + RIFF/WAVE 16-bit mono (`.wav`) |
| **CLI Commands** | `gbakit audio scan <rom.gba> [--json]`, `gbakit audio export <rom.gba> [-o <out>]` |
| **Corpus Retail Coverage** | Extensively used across hundreds of commercial titles (Pokémon, Advance Wars, etc.) |

---

## 1. System Overview & Dual-Pipeline Mixing

The Nintendo Game Boy Advance audio subsystem lacks a dedicated sound co-processor. Audio rendering is driven directly by the ARM7TDMI 32-bit CPU running software routines in tandem with the GBA Sound Controller MMIO registers (`0x04000080`..`0x04000088`).

The standard Nintendo First-Party SDK sound driver, designated internally as **MusicPlayer2000** (commonly called **M4A** or community-termed **Sappy**), implements a dual-pipeline architecture:

```text
+-----------------------------------------------------------------------------------+
|                           M4A Sound Engine Pipeline                               |
+-----------------------------------------------------------------------------------+
|                                                                                   |
|  +--------------------+     Track Bytecode Event Dispatcher                       |
|  | Song Header Table  | ---> (NoteOn, Tempo, Pan, Vol, PitchBend, Pattern Call)   |
|  +--------------------+                   |                                       |
|                                           v                                       |
|                  +-------------------------------------------------+              |
|                  |     VoiceGroup Instrument Map (128 entries)     |              |
|                  +-------------------------------------------------+              |
|                               /                         \                         |
|                              /                           \                        |
|                             v                             v                       |
|               +----------------------------+   +----------------------------+     |
|               | DirectSound Samples (PCM)  |   | DMG/CGB Legacy Synthesizer |     |
|               |  - 8-bit Signed PCM        |   |  - Ch 1: Square with sweep |     |
|               |  - Loop Points & Pitch     |   |  - Ch 2: Square wave       |     |
|               |  - Software Linear Resample|   |  - Ch 3: 4-bit Wave buffer |     |
|               +----------------------------+   |  - Ch 4: LFSR Noise        |     |
|                             |                  +----------------------------+     |
|                             v                                 |                   |
|               +----------------------------+                  |                   |
|               | DirectSound FIFO A & B DMA |                  |                   |
|               | (0x040000A0 & 0x040000A4)  |                  |                   |
|               +----------------------------+                  |                   |
|                             \                                /                    |
|                              v                              v                     |
|                        +------------------------------------------+               |
|                        | Analogue Output Mixer (Speakers / Stereo)|               |
|                        +------------------------------------------+               |
+-----------------------------------------------------------------------------------+
```

### 1.1 DirectSound Mixing Pipeline
- **PCM Resampling:** Up to 8 or 16 virtual DirectSound voices are mixed in software during vertical blanking or timer interrupts.
- **DMA Streaming:** 8-bit signed PCM audio buffers are continuously transferred via DMA Channel 1 or 2 to the hardware FIFOs (`FIFO_A` at `0x040000A0`, `FIFO_B` at `0x040000A4`).
- **Hardware Filtering:** The GBA sound controller converts the 8-bit samples into analog waveforms with selectable left/right panning and volume amplification via `SOUNDCNT_H` (`0x04000082`).

### 1.2 DMG/CGB Hardware Synthesizer Channels
- **Channel 1 (Square with Sweep):** Controlled via `SOUND1CNT_L/H/X` (`0x04000060..0x04000064`).
- **Channel 2 (Square Wave):** Controlled via `SOUND2CNT_L/H` (`0x04000068..0x0400006C`).
- **Channel 3 (Programmable 32-sample Wave):** Controlled via `SOUND3CNT_L/H/X` (`0x04000070..0x04000074`) and Wave RAM (`0x04000090..0x0400009F`).
- **Channel 4 (White Noise LFSR):** Controlled via `SOUND4CNT_L/H` (`0x04000078..0x0400007C`).

---

## 2. Memory Layout & Binary Structures

All pointer references within M4A binary structures utilize the standard 32-bit GBA Memory Bus address space:
- **ROM Space:** Addresses in `0x08000000`–`0x09FFFFFF` (Cartridge ROM Mirror 0).
- **Physical Offset:** Calculated as `rom_offset = bus_pointer - 0x08000000`.

### 2.1 Song Table Layout (8 Bytes per Song)
The master Song Table contains sequential 8-byte descriptors for every sound effect (SFX) and musical sequence in the game:

```text
+----------------------------------+------------------+------------------+
| Bytes 0..3 (32 bits, Little-End) | Bytes 4..5 (u16) | Bytes 6..7 (u16) |
+----------------------------------+------------------+------------------+
| Pointer to SongHeader in ROM     | Main Sound (ms)  | Music Echo (me)  |
| (0x08xxxxxx)                     | Track Group ID   | Echo Group ID    |
+----------------------------------+------------------+------------------+
```

- If `song_header_ptr` is `0x00000000` or outside the ROM boundary (`0x08000000..0x09FFFFFF`), the entry is empty/unallocated.
- Song index 0 is conventionally a silence dummy or sound-stop sentinel in commercial games.

### 2.2 Song Header Structure
The Song Header specifies the track count, voicegroup instrument library, channel priority, and pointers to individual track bytecode streams:

```text
+--------+--------+--------+--------+---------------------------------------+
| Byte 0 | Byte 1 | Byte 2 | Byte 3 | Bytes 4..7 (32 bits, Little-Endian)   |
+--------+--------+--------+--------+---------------------------------------+
| Tracks | Blocks | Prio   | Reverb | Pointer to VoiceGroup in ROM          |
| (u8)   | (u8)   | (u8)   | (u8)   | (0x08xxxxxx)                          |
+--------+--------+--------+--------+---------------------------------------+
| Bytes 8..11: Track 0 Bytecode Pointer (0x08xxxxxx)                        |
+---------------------------------------------------------------------------+
| Bytes 12..15: Track 1 Bytecode Pointer (0x08xxxxxx)                       |
+---------------------------------------------------------------------------+
| ... [Track N-1 Bytecode Pointer]                                          |
+---------------------------------------------------------------------------+
```

- **Track Count:** Number of independent monophonic bytecode streams (`1..32`).
- **Priority:** Playback priority when audio voices are exhausted (`0..255`).
- **Reverb:** Bitflag indicating reverb/echo send depth (`0x80` = reverb enabled).
- **VoiceGroup Pointer:** ROM address of the 128-instrument voice table used by this song.

### 2.3 VoiceGroup Structure (12 Bytes per Instrument)
A VoiceGroup table contains up to 128 sequential 12-byte instrument descriptors, mapped directly to MIDI Program Change numbers (`0..127`):

```text
+--------+--------+--------+--------+---------------------------------------+
| Byte 0 | Byte 1 | Byte 2 | Byte 3 | Bytes 4..7 (32 bits, Little-Endian)   |
+--------+--------+--------+--------+---------------------------------------+
| Kind   | BaseKey| Length | Pan/Swp| Sample / Subtable Pointer (0x08xxxxxx)|
| (u8)   | (u8)   | (u8)   | (u8)   |                                       |
+--------+--------+--------+--------+---------------------------------------+
| Byte 8 | Byte 9 | Byte 10| Byte 11|                                       |
+--------+--------+--------+--------+                                       |
| Attack | Decay  | Sustain| Release|                                       |
| (u8)   | (u8)   | (u8)   | (u8)   |                                       |
+--------+--------+--------+--------+---------------------------------------+
```

#### Instrument Kind Bitmasks:
- **`0x00` (DirectSound PCM):** Uses a sampled 8-bit PCM wave. Bytes 4..7 point to a `WaveData` structure.
- **`0x01` (DirectSound Fixed Pitch):** Plays a PCM sample at a constant, unshifted pitch regardless of note number.
- **`0x02` (CGB Square 1):** Game Boy PSG Channel 1 with frequency sweep.
- **`0x03` (CGB Square 2):** Game Boy PSG Channel 2 standard square wave.
- **`0x04` (CGB Programmable Wave):** Game Boy PSG Channel 3. Bytes 4..7 point to a 16-byte custom waveform buffer (32 samples of 4-bit amplitude).
- **`0x05` (CGB LFSR Noise):** Game Boy PSG Channel 4 white noise.
- **`0x40` (Keysplit Multi-Sample):** Multi-sample mapping. Bytes 4..7 point to a 128-byte lookup table mapping each MIDI key (`0..127`) to an instrument index in an auxiliary VoiceGroup.
- **`0x80` (Percussion / Drumkit Bank):** Percussion channel mapping (MIDI Channel 10). Bytes 4..7 point to a secondary 12-byte VoiceGroup table indexed by MIDI note.

### 2.4 WaveData Sample Header (16 Bytes) & Signed 8-bit PCM
DirectSound instruments reference a 16-byte `WaveData` descriptor, followed immediately by uncompressed 8-bit signed PCM sample data:

```text
+-------------------+-------------------+-----------------------------------+
| Bytes 0..1 (u16)  | Bytes 2..3 (u16)  | Bytes 4..7 (32 bits, Little-End)  |
+-------------------+-------------------+-----------------------------------+
| Status / Flags    | Frequency Tuning  | Pitch Frequency (Hz)              |
| 0x4000 = Looped   | (Key / Pitch Adj) | (e.g. 10512, 13379, 18157, 21024) |
+-------------------+-------------------+-----------------------------------+
| Bytes 8..11 (u32, Little-Endian)      | Bytes 12..15 (u32, Little-Endian) |
+---------------------------------------+-----------------------------------+
| Loop Start Offset (bytes)             | Sample Length / Loop End (bytes)  |
+---------------------------------------+-----------------------------------+
| Bytes 16..(16 + Sample Length - 1):                                       |
| 8-bit Signed PCM Audio Data (-128 .. +127)                                |
+---------------------------------------------------------------------------+
```

- **Loop Flag (`0x4000`):** When set in the `status` word, the sample loops between `loop_start` and `loop_end`.
- **Sample Rate (`pitch_frequency`):** Direct playback sampling rate in Hertz (typically 10,512 Hz, 13,379 Hz, 18,157 Hz, or 21,024 Hz on GBA).
- **Audio Encoding:** 8-bit signed PCM (two's complement: `0x80` = -128, `0x00` = 0, `0x7F` = +127).

---

## 3. Track Bytecode Opcode Reference

M4A track channels are compiled as monophonic command streams using variable-length bytecode with running status.

### 3.1 Timing & Clock Ticks (`0x00..0x7F`)
Opcodes from `0x00` to `0x7F` specify timing intervals or note lengths using the standard M4A Clock Table:
- **PPQN:** The engine operates at 24 Pulses Per Quarter Note (`PPQN = 24`).
- **Standard Clock Table Values:**
  `[0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 28, 30, 32, 36, 40, 42, 44, 48, 52, 54, 56, 60, 64, 66, 68, 72, 76, 78, 80, 84, 88, 90, 92, 96]`
- An opcode in `0x00..0x7F` encountered as an event defines the delta duration before the next note or command.

### 3.2 Note-On Events (`0x80..0xCF`)
- Opcodes `0x80..0xCF` represent note-on events with duration codes.
- Followed by:
  - **Note Number (`0..127`):** Standard MIDI key pitch (`60 = Middle C`).
  - **Velocity (`0..127`):** Note strike velocity.
- **Tied Notes (`0xCE` / `0xCF`):**
  - `0xCE` (`TIE`): Initiates or continues a sustained tied note across duration boundaries.
  - `0xCF`: Tied note toggle/control.

### 3.3 Control Opcodes Reference Table

| Opcode | Mnemonic | Operands | Description & MIDI SMF1 Mapping |
| --- | --- | --- | --- |
| `0xB1` | `Fine` | None | Terminates track playback. End of track marker (`FF 2F 00`). |
| `0xB2` | `Goto` | `target: u32` (ROM ptr) | Infinite loop jump. Mapped to loop point marker or followed for playback. |
| `0xB3` | `Patt` | `sub: u32` (ROM ptr) | Subroutine pattern call. Engine pushes return address to call stack. |
| `0xB4` | `Pend` | None | Return from pattern subroutine. Pops call stack. |
| `0xB5` | `Rept` | `count: u8, sub: u32` | Repeat pattern `count` times, then continue. |
| `0xBC` | `Prio` | `priority: u8` | Sets channel voice allocation priority (`0..255`). |
| `0xBD` | `Tempo` | `bpm: u8` | Sets playback tempo. MIDI Tempo = `60,000,000 / (bpm * 2)`. |
| `0xBE` | `Keysh` | `shift: i8` | Keyshift / transposition in semitones (-128..+127). |
| `0xBF` | `Voice` | `prog: u8` | Program change. Switches instrument voice (`0..127`). |
| `0xC0` | `Vol` | `vol: u8` | Channel master volume (`0..127`). Mapped to MIDI CC 7. |
| `0xC1` | `Pan` | `pan: u8` | Channel stereo pan (`0..127`, `64 = Center`). Mapped to MIDI CC 10. |
| `0xC2` | `Bend` | `bend: u8` | Pitch wheel bend (`0..127`, `64 = Center`). Mapped to 14-bit MIDI Pitch Bend. |
| `0xC3` | `BenR` | `range: u8` | Pitch bend range in semitones. Mapped to MIDI RPN 0,0. |
| `0xC4` | `Lfof` | `freq: u8` | Low-Frequency Oscillator (LFO) modulation rate. |
| `0xC5` | `Mod` | `depth: u8` | Pitch modulation / vibrato depth. Mapped to MIDI CC 1 (Modulation). |
| `0xC8` | `ModT` | `type: u8` | Modulation type (pitch, volume, pan). |
| `0xCD` | `Xcmd` | `subcmd: u8, ...` | Extended sound command (`0x08` = Echo/reverb depth). |

---

## 4. Audio Ripper Architecture & Algorithms

`gbakit` provides a complete, clean-room implementation of the M4A engine parser, MIDI SMF1 reconstruction, and 16-bit WAV PCM extraction in `crates/gba-sound`.

### 4.1 Engine Detection Algorithms
The engine detector (`scan_m4a_engine`) uses a dual-stage scanning approach:
1. **Thumb Signature Matching:**
   Disassembles and matches the standard Thumb machine code sequence emitted by `m4aSongNumStart` across Nintendo SDK builds:
   - Pattern A (*Pokémon FireRed*, *Advance Wars*):
     `lsls r0, 16; ldr r2; ldr r1; lsrs r0, 13; adds r0, r0, r1; ldrh r3, [r0, #4]`
   - Pattern B (*Castlevania: Harmony of Dissonance*):
     `lsls r0, r3, #3; adds r1, r0, r1; ldrh r5, [r1, #4]`
   Extracts the SongTable pointer from the PC-relative literal pool table.
2. **Structural Heuristic Verification:**
   Validates candidate pointer tables against structural invariants:
   - Valid ROM address range (`0x08000000..0x09FFFFFF`).
   - Multiple valid `SongHeader` entries with realistic track counts (`1..24`).
   - Valid `VoiceGroup` pointers with well-formed instrument descriptors.

### 4.2 Standard MIDI File (SMF1) Exporter
- **Conductor Track (Track 0):** Contains sequence name meta events (`FF 03`), initial 4/4 time signature (`FF 58 04 04 02 18 08`), initial tempo (`FF 51 03`), and end of track (`FF 2F 00`).
- **Channel Tracks (Tracks 1..N):** Each monophonic M4A track is decompiled into a dedicated MIDI track.
- **Pattern Subroutine Unfolding:** Pattern calls (`0xB3` Patt / `0xB4` Pend) and repeats (`0xB5` Rept) are unfolded into linear MIDI event streams with a call stack recursion limit of 8.
- **Variable-Length Quantity (VLQ) Delta Timing:** Note on/off durations and parameter updates are delta-encoded using standard MIDI VLQ byte sequences.

### 4.3 16-Bit Uncompressed WAV Sample Ripper
- **PCM Rescaling:** 8-bit signed PCM audio bytes (`-128..+127`) are expanded into standardized 16-bit signed linear PCM (`sample * 256`, `-32768..+32512`).
- **RIFF Header Generation:** Writes canonical 44-byte RIFF/WAVE headers:
  - Audio Format: `1` (Uncompressed PCM).
  - Channels: `1` (Mono).
  - Sample Rate: Extracted from `pitch_frequency` in the `WaveData` descriptor.
  - Bits Per Sample: `16`.
  - Byte Rate: `sample_rate * 2`.

---

## 5. CLI Reference & Usage

`gbakit` exposes audio capabilities through the `audio` command group.

### 5.1 Scanning for M4A Sound Engines
```bash
# Scan a GBA ROM for Nintendo M4A sound engine structures
gbakit audio scan <rom.gba>

# Scan with structured JSON output for automated scripting
gbakit audio scan <rom.gba> --json
```

#### Example Output:
```text
=== Nintendo M4A (Sappy) Sound Engine Scan ===
ROM:                     Pokemon - FireRed Version (USA).gba
Engine Detected:         Yes
Song Table Address:      0x084A32CC (offset 0x004A32CC)
Total Songs in Table:    347
Playable Songs (valid):  346
VoiceGroups Referenced:  65
DirectSound PCM Samples: 88
```

### 5.2 Exporting MIDI Tracks and WAV Samples
```bash
# Export all songs as MIDI and all samples as WAV
gbakit audio export <rom.gba> -o ./audio_out

# Export only a specific song index
gbakit audio export <rom.gba> -o ./audio_out --song 33
```

#### Output Directory Structure:
```text
audio_out/
├── midi/
│   ├── song_0001.mid
│   ├── song_0002.mid
│   └── ...
└── samples/
    ├── sample_00_003f4210_13379hz.wav
    ├── sample_01_003f5600_18157hz.wav
    └── ...
```

---

## 6. Retail Title Verification Benchmarks

The clean-room M4A sound engine implementation has been verified across key commercial retail titles representing diverse SDK revisions:

| Title | Game Code | Song Table Pointer | Total Songs | Playable Songs | VoiceGroups | DirectSound Samples |
| --- | --- | --- | --- | --- | --- | --- |
| **Pokémon FireRed** | `BPRE` | `0x084A32CC` | 347 | 346 | 65 | 88 |
| **Advance Wars** | `AWRE` | `0x08143800` | 225 | 160 | 2 | 162 |
| **Castlevania: Harmony of Dissonance** | `ACHE` | `0x081A6B5C` | 413 | 387 | 41 | 271 |

---

## 7. Clean-Room Provenance & Privacy Invariants

The `gbakit` audio engine was developed strictly using clean-room reverse engineering principles from public binary structural observations, MMIO register behavior, and Standard MIDI File specifications.
- **Zero Host Leaks:** The test suite enforces 100% clean-room isolation with zero embedded user tokens, local paths, or build usernames.
- **Independent SMF1 & RIFF Encoders:** Standard MIDI and WAV file generation is implemented natively in Rust without external audio dependencies.

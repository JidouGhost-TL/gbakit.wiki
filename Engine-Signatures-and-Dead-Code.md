# GBA Developer Engine Signatures & Dead Code Analysis

This document provides a clean-room architectural reference and corpus-wide quantitative analysis of **developer library signatures**, **SDK frameworks**, and **unreached dead code** across **3,091 analyzed Game Boy Advance cartridge ROMs**.

---

## 1. Executive Summary & Corpus Ledger

Using clean-room binary signature analysis and Ghidra trace-guided callgraph deconstruction (`data/ghidra-trace-summary.json`), all 3,091 retail and promotional titles in the GBA corpus were scanned for authentic SDK routines and reachability metrics.

| Metric | Corpus Total | Notes |
|---|---|---|
| **Analyzed ROMs** | **3,091** | Retail, regional variants, and kiosk demo binaries |
| **Callgraph Nodes** | **176,240,255** | Discovered function entry points and jump table targets |
| **Callgraph Edges** | **34,956,772** | Directed calls (`BL`), branches (`B`), and jump table dispatches |
| **Dynamic Reached Functions** | **521,417** | Directly confirmed executed during cold boot emulation traces |
| **Dynamic Unreached Functions** | **175,718,838** | Functions unreached during cold boot sequences |
| **Uncalled Leaf Routines** | **141,285,101** | Subroutines with in-degree 0 (no incoming call/branch edges) |
| **Median Dead-Code Ratio** | **99.48%** | $p_{25}=99.32\%$, $p_{50}=99.48\%$, $p_{75}=99.74\%$ |
| **M4A Sound Player Adoption** | **2,188 / 3,091 (70.8%)** | Authentic MusicPlayer2000 / AGB Sound Player driver |
| **MultiBoot Master Adoption** | **2,696 / 3,091 (87.2%)** | BIOS SWI 0x25 single-cartridge download play master |
| **BIOS Soft-Math Adoption** | **3,066 / 3,091 (99.2%)** | Hardware-assisted BIOS arithmetic (division, square root, arc-tangent) |
| **Graphics Decompressors** | **3,083 / 3,091 (99.7%)** | Hardware BIOS LZ77, RLE, Huffman, and BitUnPack decoders |
| **SIO Multi-Play Serial Drivers** | **1,734 / 3,091 (56.1%)** | Multi-Player link cable drivers and arbitration loops |

---

## 2. Authentic SDK & Engine Library Signatures

```mermaid
flowchart TD
    ROM["GBA Cartridge ROM (0x08000000)"] --> Audio["Audio Subsystem"]
    ROM --> Link["Serial & Multi-Play"]
    ROM --> Decomp["BIOS Decompression"]
    ROM --> Math["BIOS Soft-Math"]
    ROM --> Dispatch["Reset & Scene Dispatcher"]

    Audio --> M4A["Nintendo AGB Sound Player (M4A)
49-byte Clock Table, m4aSoundInit"]
    Link --> MB["MultiBoot Master (SWI 0x25)
0x02000000 EWRAM Payload Staging"]
    Link --> SIO["SIO Multi-Play
0x04000128 SIOCNT, 0x04000120 SIOMULTI0"]
    Decomp --> SWI11["SWI 0x11 / 0x12 (LZ77)
SWI 0x14 / 0x15 (RLE)"]
    Math --> SWI06["SWI 0x06 / 0x07 (Div)
SWI 0x08 (Sqrt), 0x09 (ArcTan)"]
    Dispatch --> DeadCode["Unreached Code & Leaf Routines
(Dead code / uncalled subroutines)"]
```

### A. Nintendo AGB Sound Player (M4A / MusicPlayer2000)

The standard sound driver across commercial GBA games is the Nintendo AGB Sound Player (internally known as **M4A** or **MusicPlayer2000**), authored by Nintendo/Ambrella.

* **Heuristic 1: The 49-Byte Tick/Clock Table (`CLOCK_TABLE`)**
  The driver contains an invariant 49-byte table used for variable-length track bytecode delays (`0x80..=0xB0`) and note lengths (`0xD0..=0xFF`):
  ```
  0x00, 0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 0x08, 0x09, 0x0A, 0x0B, 0x0C, 0x0D, 0x0E, 0x0F,
  0x10, 0x11, 0x12, 0x13, 0x14, 0x15, 0x16, 0x17, 0x18, 0x1C, 0x1E, 0x20, 0x24, 0x28, 0x2A, 0x2C,
  0x30, 0x34, 0x36, 0x38, 0x3C, 0x40, 0x42, 0x44, 0x48, 0x4C, 0x4E, 0x50, 0x54, 0x58, 0x5A, 0x5C,
  0x60
  ```
  Presence of this exact byte sequence confirms authentic M4A integration with 100% precision.
* **Heuristic 2: Driver Symbol Strings**
  Developer builds frequently retain canonical SDK symbol strings:
  `m4aSoundInit`, `m4aSongNumStart`, `MPlayMain`, `MPlayOpen`, `MusicPlayer2000`, `m4aSoundMode`, `m4aSoundVSync`, `SoundMainRAM`.
* **Heuristic 3: Hardware Register Literals**
  Access to `SOUNDCNT_H` (`0x04000082`), `SOUNDCNT_X` (`0x04000084`), `SOUNDBIAS` (`0x04000088`), DirectSound FIFO DMA buffers (`0x040000A0` / `0x040000A4`), and Timer 0/1 sample rate timers (`0x04000100` / `0x04000102`).

**Corpus Presence:** **2,188 titles (70.8%)**. Major non-M4A titles include Capcom custom drivers (e.g., *Mega Man Battle Network*), Shin'en GAX sound engine (*Iridion II*), and Factor 5 MusyX driver (*Star Wars*).

---

### B. MultiBoot Master Transfer Routine

MultiBoot enables single-cartridge multiplayer by transmitting a small executable (< 256 KiB) into a client GBA's EWRAM (`0x02000000`) over the link cable.

* **Heuristic 1: BIOS SWI `0x25` (`MultiBoot`) Invocations**
  * Thumb mode: opcode `0xDF25` (`25 df` in little-endian, 2-byte aligned).
  * ARM mode: opcode `0xEF000025` (`25 00 00 ef` in little-endian, 4-byte aligned).
* **Heuristic 2: Payload Staging Address**
  Master routines stage the payload header and master boot code into GBA EWRAM at `0x02000000` (detected via literal `\x00\x00\x00\x02`).
* **Heuristic 3: SDK Header & Struct Layout**
  Passing `MultiBootParam` at `r0`:
  * `0x14`: handshake byte (`0x11` or `0x88`)
  * `0x1A`: `boot_srcp` (ROM payload source address `0x08xxxxxx`)
  * `0x1E`: `boot_endp` (ROM payload end address)
  * `0x22`: `masterp` (master communication loop pointer)
* **Heuristic 4: Embedded MultiBoot Images**
  Cartridges containing embedded MultiBoot binaries (such as *Mario Bros.* in *Super Mario Advance*, *Sonic Tiny Chao Garden*, or *Kirby & The Amazing Mirror* mini-games) cataloged in `data/corpus-multiboot-catalog.json`.

**Corpus Presence:** **2,696 titles (87.2%)**. Over 87% of all GBA titles include the official Nintendo MultiBoot master handshake routine, even when the retail cartridge only utilized standard multi-cartridge link cables.

---

### C. BIOS Soft-Math Routines

GBA ARM7TDMI lacks hardware division or floating point. The official Nintendo GBA SDK directs arithmetic through BIOS software interrupts:

| Routine | SWI | Thumb Opcode | ARM Opcode | Function |
|---|---|---|---|---|
| **`Div`** | `0x06` | `0xDF06` | `0x0F000006` | Signed division: `r0 = r0 / r1`, `r1 = r0 % r1`, `r3 = abs(r0 / r1)` |
| **`DivArm`** | `0x07` | `0xDF07` | `0x0F000007` | Reversed division: `r0 = r1 / r0`, `r1 = r1 % r0` |
| **`Sqrt`** | `0x08` | `0xDF08` | `0x0F000008` | Integer square root: `r0 = sqrt(r0)` |
| **`ArcTan`** | `0x09` | `0xDF09` | `0x0F000009` | Trigonometric arc-tangent: `r0 = atan(r0)` |
| **`ArcTan2`** | `0x0A` | `0xDF0A` | `0x0F00000A` | 2-coordinate arc-tangent: `r0 = atan2(x, y)` |

**Corpus Presence:** **3,066 titles (99.2%)**. Nearly 100% of all commercial titles invoke GBA BIOS soft-math routines. Titles avoiding BIOS Soft-Math are almost exclusively demoscene homebrew or early launch titles compiling custom GCC soft-float library wrappers.

---

### D. GBA Graphics Decompressors

The GBA BIOS provides high-speed hardware decompressors executed in 32-bit ARM mode:

| Decompressor | SWI | Target Bus | Framing Header |
|---|---|---|---|
| **`LZ77UnCompWram`** | `0x11` | WRAM / EWRAM | `0x10` + 24-bit decompressed size |
| **`LZ77UnCompVram`** | `0x12` | VRAM (16-bit halfwords) | `0x10` + 24-bit decompressed size |
| **`HuffUnComp`** | `0x13` | WRAM / VRAM | `0x24` / `0x28` + bit-tree depth |
| **`RLUnCompWram`** | `0x14` | WRAM / EWRAM | `0x30` + 24-bit decompressed size |
| **`RLUnCompVram`** | `0x15` | VRAM (16-bit halfwords) | `0x30` + 24-bit decompressed size |
| **`BitUnPack`** | `0x10` | WRAM / VRAM | Struct with source/dest bit widths |

**Corpus Presence:** **3,083 titles (99.7%)**. The standard for sprite, background, and level streaming across virtually the entire platform.

---

### E. Nintendo SIO Multi-Play / Serial Driver Routines

Multiplayer communication relies on the GBA Serial Input/Output (SIO) hardware registers:

* **Hardware Literals:**
  * `SIOCNT` (`0x04000128`): SIO Control register
  * `SIODATA32` / `SIOMULTI0` (`0x04000120`): 32-bit transfer / Master Multi-Play data
  * `RCNT` (`0x04000134`): SIO Mode select (Multi-Play ring vs UART vs Joy Bus)
* **SDK Signatures:**
  `NINTENDOSio32ID`, `RFU-MBOOT`, `MultiPlay`, `MultiSio`, `Sio32Multi`.

**Corpus Presence:** **1,734 titles (56.1%)**. Over half of all GBA titles contain active 16-bit Multi-Play token ring drivers.

---

## 3. Corpus-Wide Dead Code & Reachability Analysis

```mermaid
pie title Corpus-Wide Function Reachability (3,091 Titles)
    "Dynamic Reached Functions (521,417)" : 0.3
    "Uncalled Leaf Routines (141,285,101)" : 80.2
    "Unreached Internal Routines (34,433,737)" : 19.5
```

### Quantitative Metrics Across 3,091 Titles

Deconstructing the static callgraphs against dynamic emulation traces reveals significant uncalled code:

1. **Cold-Boot Reachability Concentration:**
   In typical commercial titles, cold boot into the title screen only exercises between **0.2% and 6.5%** of all detected functions in the ROM binary. The vast majority of engine routines (later stage runners, ending cinematics, sound test dispatchers, minigames, and developer menus) remain unreached.
2. **Uncalled Leaf Routines:**
   Over **141.2 million subroutines** across the corpus have an in-degree of 0 (no incoming `BL` or `B` instructions). These represent:
   * Stripped or unreferenced library functions linked in from the SDK (e.g. unused math or decompression variants).
   * Developer debug menus and test routines removed from primary menus but left in the binary.
   * Isolated scene dispatchers triggered exclusively through RAM function pointers or interrupt handlers.

### Top Engine Families: Dead Code & SDK Profiles

| Family | Community | Dominant Maker | ROMs | Callgraph Nodes | Mean Dead Code % | SDK Adoption (M4A / MB / Math / Gfx / SIO) |
|---|---|---|---|---|---|---|
| **BFZ** | `comm-011` | Nintendo (`01`) | 17 | 420,222 | **99.36%** | 100% / 100% / 100% / 100% / 100% |
| **AX4** | `comm-001` | Nintendo (`01`) | 13 | 393,072 | **99.38%** | 0% / 100% / 100% / 100% / 100% |
| **BMG** | `comm-046` | Nintendo (`01`) | 11 | 683,269 | **99.61%** | 100% / 100% / 100% / 100% / 100% |
| **BUU** | — | Nintendo (`01`) | 11 | 56,399 | **99.34%** | 0% / 100% / 100% / 100% / 100% |
| **AAM** | — | Konami (`A4`) | 10 | 473,083 | **99.61%** | 100% / 100% / 100% / 100% / 0% |
| **AZW** | — | Nintendo (`01`) | 9 | 505,638 | **99.31%** | 67% / 100% / 100% / 100% / 0% |
| **BMX** | `comm-047` | Nintendo (`01`) | 9 | 291,051 | **99.50%** | 100% / 100% / 100% / 100% / 100% |
| **AGF** | `comm-046` | Nintendo (`01`) | 8 | 454,939 | **99.55%** | 100% / 100% / 100% / 100% / 100% |
| **AMK** | — | Nintendo (`01`) | 8 | 247,562 | **99.48%** | 100% / 100% / 100% / 100% / 100% |

---

## 4. `gbakit` Callgraph Visualization Tool

Milestone 30 introduced callgraph visualization directly into the `gbakit` CLI:

```bash
# Output Graphviz DOT callgraph visualization
gbakit analyze callgraph <rom.gba> [--dot]

# Output structured JSON representation of reachable/uncalled nodes and edges
gbakit analyze callgraph <rom.gba> --json
```

### Visual Features in DOT Graphs

* **Reset Vector / Entry Point (`0x080000C0`):** Highlighted as a green `doubleoctagon` (`#2e7d32`).
* **Reachable Functions:** Rendered in blue (`#1e66f5`) with runtime mode (ARM/Thumb) and in/out degrees.
* **Uncalled Leaf Routines (Dead Code):** Rendered with dashed red borders (`#e64553`).
* **Developer Jump Tables:** Clustered in a dedicated subgraph with purple hexagons (`#45475a` / `#b4befe`) and keywords (e.g. `DEBUG`, `TEST`, `MENU`).
* **Call Edges:** Colored by type:
  * Solid blue for direct calls (`BL`)
  * Dotted gray for direct branches (`B`)
  * Dashed teal for literal pool pointers (`LDR rN, [pc, #imm]`)
  * Dashed purple for jump table dispatch transitions.

---

## 5. Artifact Summary

The complete data ledgers generated by the corpus mapper are maintained in `gba-research`:
* `data/corpus-engine-signatures.json`: Full SDK signature inventory across all 3,091 ROMs.
* `data/corpus-dead-code-analysis.json`: Quantitative reachability, edge densities, and dead-code quantiles per game, per engine family, and per community.

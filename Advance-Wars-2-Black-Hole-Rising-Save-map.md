> **[← Back to Advance Wars 2 - Black Hole Rising](Advance-Wars-2-Black-Hole-Rising)** · **[Save Data Index](Save-Data)** · Release Key: `AW2E-r0-ef3cc89273f9df88` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/advance-wars-2-black-hole-rising/advance-wars-2-black-hole-rising.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/advance-wars-2-black-hole-rising/save-format.json) (`gbakit-save-research/1`).

# Clean-Room Save Format Report: Advance Wars 2 - Black Hole Rising (USA)

- **Release Key:** `AW2E-r0-ef3cc89273f9df88`
- **Game Code / Header Family:** `AW2E` / `AW2`
- **ROM SHA-256:** `ef3cc89273f9df88020f07751ea6306b25c39df01893822fe431550eedf9b134`
- **Sample analyzed:** `saves/cap-00-future-0.sav` (65536 bytes, `sha256=8b3943cb2ab71539a3510c0834658c397af2d2745ec60f3a7bc3b7e8e7426338`)
- **Verification script:** `verify_save.py` (run with `python3 verify_save.py` from the workspace root; output reproduced in §4 and §3)

All findings below are derived exclusively from `ghidra/decompiled.c`, `ghidra/callgraph.json`, `ghidra/save_related_functions.c`, the raw bytes of `saves/cap-00-future-0.sav`, and standard public GBA hardware facts (cartridge Flash/SRAM at `0x0E000000`, EEPROM at `0x0D000000` via DMA3, EWRAM `0x02000000`, IWRAM `0x03000000`). No third-party game-specific wiki, decompilation project, or save-editor table was consulted.

## 1. Executive Summary & Overall Confidence

**Overall Confidence: MEDIUM-LOW.**

What is **proven** (code + byte evidence agree):
- The save media is a parallel **Flash chip organized as 16 sectors of 4096 bytes each (64KB / 512Kbit total)**, matched both by the sector-index bounds check in the erase routine (`FUN_0808b0e8`, guards `sector < 0x10`) and by the fact that every non-fill byte in the sample `.sav` falls inside a single 4096-byte window, `0xF000-0xFFFF` (sector 15 of 15), with sectors 0-14 entirely `0xFF` (erased).
- The low-level driver uses the textbook JEDEC/CFI-style command sequences (`0xAA`/`0x55` unlock + `0x90` autoselect, `0xAA`/`0x55` + `0xF0` reset, `0xAA`/`0x55` + `0x80`,`0xAA`/`0x55` + `0x30` sector erase, `0xAA`/`0x55` + `0xA0` byte program) written to the standard GBA cartridge bus window at `0x0E000000`. This is generic GBA/Flash-cartridge hardware behavior, not game-specific research.
- A 4-byte printable-ASCII tag `"2ars"` sits at the very first byte of the active sector (`0xF000`), immediately followed by two 16-bit words.

What remains **open / unresolved** with the files provided:
- **No checksum, CRC, or integrity-sum routine exists anywhere in the 290 decompiled functions.** An exhaustive search for accumulate/XOR loops in `ghidra/decompiled.c` found none, and a brute-force test of `sum8/sum16/xor8/xor16/sum32` over every plausible byte range failed to reproduce either 16-bit word following the `"2ars"` tag (see §4). The integrity mechanism, if any, is **UNKNOWN**.
- **The static caller chain from game logic down to the Flash driver is incomplete.** Of the 8 functions seeded as "save-bus/EEPROM/DMA3" candidates, only two caller edges exist *inside the provided 290-function corpus* (`FUN_0808ab8c -> FUN_0808aaf4` and `FUN_0808b0e8 -> FUN_0808ad6c`). Every actual read/write/erase entry point (`FUN_0808ae54`, `FUN_0808af00`, `FUN_0808b0e8`, `FUN_0808b184`) has **zero traced callers** in `ghidra/callgraph.json`/`ghidra/decompiled.c`. Each of those four functions ends in an `UNRECOVERED_JUMPTABLE` indirect call/return, and Ghidra's own comments ("Could not recover jumptable... Too many branches") confirm the call sites that reach them are indirect (function-pointer dispatch), not visible as direct `BL` instructions anywhere in this corpus. The serialization code that builds the in-RAM save struct and decides *when* to write is simply **not present in the supplied decompilation** — it cannot be honestly claimed to exist "in code" from these files.
- Two of the eight originally-flagged "MMIO-seed" functions (`FUN_0808bcd4`, `FUN_0808be1c`) turn out, on inspection, to be plain **ARM/Thumb compiler runtime division helpers** (restoring-division algorithms, no MMIO access, no `0x0E000000`/`0x0D000000` reference at all). They are very likely false positives of the seeding heuristic and are documented as such rather than silently treated as save I/O.
- Only **one** `.sav` sample is present in `saves/` even though the packet metadata (`total_sav_files: 6`) implies more were captured elsewhere; `distinct_hashes: 1` / `mutated_byte_count: 0` in that metadata is consistent with having only one unique byte pattern to work from. **No before/after diff exists in this workspace**, so every field's *semantic* meaning (vs. its mere position/size) is a hypothesis awaiting a mutation-and-reload experiment.

Given the above, every entry in §5 is graded individually; nothing above `CONFIRMED_STATIC` for *semantics* is claimed, while sector geometry and command-sequence facts reach `CONFIRMED_VERIFIED` because both code and byte evidence independently agree.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media type | Parallel Flash, 64KB (512Kbit) | `.sav` file size = 65536 bytes; driver command bytes (`0xAA/0x55/0x90`, `.../0xF0`, `.../0x80.../0x30`, `.../0xA0`) match standard GBA Flash chip protocol, written at cartridge bus base `0x0E000000` (`ghidra/decompiled.c:7944-7963`, `8176-8215`, `8222-8239`) |
| Total sectors | 16 × 4096 bytes | `FUN_0808b0e8` (`ghidra/decompiled.c:8176`) guards `(param_1 & 0xffff) < 0x10` before erasing — i.e. only sector indices `0..15` are valid, and `16 * 4096 = 65536` exactly matches the file size |
| SDK save tag in ROM | none detected | packet metadata §1; no `AGB_FLASH`/library tag string found in `ghidra/decompiled.c` |
| Active byte ranges (sample) | `0xF000-0xF061`, `0xF063`, `0xF068`, `0xF06B`, `0xF06D-0xF06E`, `0xF071`, `0xF074-0xF075`, `0xF07C-0xF55D`, `0xF560-0xF61D`, `0xFFFE-0xFFFF` | direct byte scan of `saves/cap-00-future-0.sav`, reproduced by `verify_save.py` (§3); exactly matches packet §1 `active_ranges_hex` |
| Slot / sector occupied | Sector 15 only (`0xF000-0xFFFF`) | `0xF000 // 4096 == 15`; every non-`0xFF` byte in the sample lies in `[0xF000, 0xFFFF]` inclusive; sectors 0-14 (`0x0000-0xEFFF`) are uniformly `0xFF` (erased/blank) |
| Redundancy / mirroring | **No second copy observed** in the one available sample | With only one `.sav` file, we cannot rule out that a sibling save (e.g. a second 16KB/32KB "slot") exists elsewhere in sectors 0-14 and simply wasn't written yet in this capture; sectors 0-14 being blank is equally consistent with "never-used backup slot" and "single-slot game." **HYPOTHESIS**, not ruled in or out |
| Generation / sequence counter | Unconfirmed candidate: `u32` @ `0xF04C` = `1`, `u32` @ `0xF050` = `1484` (`0x5CC`) | raw bytes only; no corroborating code path found that writes these specific offsets (see §3) |
| Selection rule | Unknown — no multi-slot selection code found in corpus | n/a |

Because the entire active payload fits inside one 4KB sector, and the erase routine operates on whole sectors, a single `SaveWrite` cycle for this title most plausibly erases sector 15 (`0xF000-0xFFFF`) and reprograms all bytes in it via repeated calls to the byte-program routine (`FUN_0808b184`) or the buffer-write routine (`FUN_0808ae54`). This is a structural inference from the driver's granularity, not a traced call sequence (see §3 caveats).

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Low-level hardware I/O driver functions

All addresses are ARM9-era GBA ROM addresses (`0x08xxxxxx`), Thumb-mode (`mode=thumb candidate only` per Ghidra). Line numbers refer to `ghidra/decompiled.c`.

| Addr | Lines | Role (best-supported reading) | Confidence | Why |
|---|---|---|---|---|
| `0x0808aaf4` | 7932-7964 | **ReadFlashChipID** — issues autoselect command (`0xAA`@`_DAT_0808ab1c`, `0x55`@`_DAT_0808ab20`, `0x90` at base), busy-waits a software delay loop, reads two ID bytes via `func_0x0808bbd0`, then issues reset (`0xAA/0x55/0xF0`) and tail-calls an unrecovered jump table with the packed 16-bit ID | CONFIRMED_STATIC | Command byte literals match JEDEC Flash autoselect/reset exactly; no `.sav`-byte correlate exists for a chip-ID read (it never touches cartridge RAM) |
| `0x0808ab8c` | 7971-8003 | **IdentifyFlashChip / SelectFlashType** — calls `FUN_0808aaf4` for the ID word, then linearly scans a device table (`_DAT_0808abb4`, entries of size `0x2C`, chip-ID field at `+0x28`) and copies 5 `undefined4` fields + 1 pointer from the matching (or default/first) entry into globals `_DAT_0808ac08.._0808ac1c` before tail-calling an unrecovered jump table | CONFIRMED_STATIC | Matches the well-documented generic AGB-SDK pattern of probing cartridge Flash and loading per-chip timing/geometry constants; no caller found anywhere in this corpus (only known caller edge is none — this function is itself a leaf w.r.t. callers) |
| `0x0808ad6c` | 8067-8091 | **Masked buffer copy** — call-only helper: computes a toggled buffer pointer (`_DAT_0808ad88 ^ 1`, i.e. double-buffer flip) and copies 2-byte units into the caller's stack buffer in a loop bounded by `(_DAT_0808ad8c - _DAT_0808ad88) * 0x8000` | CONFIRMED_STATIC | Pure data-movement helper; its only known caller in this corpus is `FUN_0808b0e8` |
| `0x0808ae54` | 8114-8144 | **WriteFlashBuffer(bank,offset,src,len)** (hypothesis on arg roles) — disables interrupts (`*_DAT_0808ae84 \|= 3`), copies a double-buffered table into a stack buffer, then calls `func_0x0808bbc8(flash_dest_addr, src=param_3, len=param_4, buf)` where `flash_dest_addr = ((bank & 0xffff) << shift) + offset + 0x0E000000` | HYPOTHESIS (role direction); CONFIRMED_STATIC (mechanics) | The destination-first argument order and the `0x0E000000`-based address being the *first* argument to the generic trampoline is the basis for calling this "write"; no caller exists in this corpus to confirm direction behaviorally |
| `0x0808af00` | 8145-8175 | **ReadFlashBuffer(bank,dest)** (hypothesis on arg roles) — same preamble as `0x0808ae54`, but calls `func_0x0808bbc8(dest=param_2, flash_src_addr, size_from_chip_table, buf)`, i.e. the `0x0E000000`-based address is the *source* (2nd) argument, dest is the caller-supplied `param_2` | HYPOTHESIS (role direction); CONFIRMED_STATIC (mechanics) | Argument order is reversed vs. `0x0808ae54`; no caller exists in this corpus |
| `0x0808b0e8` | 8176-8215 | **EraseSectorAndStage(sector)** — guards `sector < 16`, issues the 4-command sector-erase sequence (`0xAA/0x55/0x80`, `0xAA/0x55/0x30`) at `((sector & 0xffff) << shift) + 0x0E000000`, calls the masked-copy helper `FUN_0808ad6c`, then calls `func_0x0808bbc8(mode=2, addr, 0xff, ...)` (plausibly "wait-for-erase-complete, poll toggle bit") | CONFIRMED_VERIFIED (geometry only) / CONFIRMED_STATIC (rest) | The `< 0x10` (16) bound is independently corroborated by the `.sav` byte evidence that all 16 possible 4KB sectors exist and only sector 15 is non-blank |
| `0x0808b184` | 8222-8239 | **WriteFlashByte(dest,value)** — issues byte-program command (`0xAA/0x55/0xA0`) then writes `*dest = *value` directly, calls `func_0x0808bbc8(mode=1, value_ptr, *value, ...)` ("wait-for-program-complete") | CONFIRMED_STATIC | Matches standard single-byte Flash program sequence; no caller found in this corpus |
| `0x0808bcd4` | 8400-8468 | **NOT save I/O.** Signed integer division (restoring-division algorithm, no memory-mapped I/O, no `0x0E`/`0x0D` address reference) | CONFIRMED_VERIFIED (negative finding) | Full read of the function body (`ghidra/decompiled.c:8400-8468`) shows only shift/subtract arithmetic; flagged as an MMIO-seed by the extraction heuristic but is a compiler runtime helper (`__divsi3`-class) |
| `0x0808be1c` | 8469-8538 | **NOT save I/O.** Unsigned integer division, same shape as above | CONFIRMED_VERIFIED (negative finding) | Same reasoning as `0x0808bcd4` |

Supporting trampolines referenced above (`func_0x0808bbc8` at `ghidra/decompiled.c:8301-8310`, `func_0x0808bbd0` at `8315-8324`) are themselves bodiless tail-calls to an `UNRECOVERED_JUMPTABLE` — Ghidra could not resolve the indirect target. Their *behavior* (wait-for-flash-ready / read-ID-byte) is inferred only from calling convention and argument shape, not proven.

### 3.2 Caller-chain mapping method and result

Caller/callee edges were extracted mechanically from `ghidra/callgraph.json` (combined static-C + runtime `direct-calls.json` graph) and cross-checked by `grep`-ing `ghidra/decompiled.c` for literal `FUN_0808xxxx(` call sites (reproduced in this session's shell history; every seed address was checked individually). Result for the 8 save-bus seed functions:

```
0x0808aaf4  callers: [0x0808ab8c]          callees: []
0x0808ab8c  callers: []                    callees: [0x0808aaf4]
0x0808ad6c  callers: [0x0808b0e8]          callees: []
0x0808ae54  callers: []                    callees: []
0x0808af00  callers: []                    callees: []
0x0808b0e8  callers: []                    callees: [0x0808ad6c]
0x0808bcd4  callers: []                    callees: []   (division helper, not save I/O)
0x0808be1c  callers: []                    callees: []   (division helper, not save I/O)
```

**Honest conclusion:** within the 290-function trace-guided corpus supplied for this packet, there is **no traceable path** from any higher-level game-logic function down to `FUN_0808ae54`, `FUN_0808af00`, `FUN_0808b0e8`, or `FUN_0808b184`. Every one of those four is reached only through an `UNRECOVERED_JUMPTABLE` at its *own* exit (tail dispatch out, not in), and grep of the entire file for each address as a call target (`FUN_0808ae54(`, etc.) returns zero hits outside the function's own definition. The game code that (a) serializes gameplay state into the pre-flash buffer, (b) decides when a save is triggered, and (c) picks which of these four entry points to call is **not present in `ghidra/decompiled.c`**. This must not be papered over: claiming a "complete" caller chain here would be fabricating evidence this workspace does not contain. A future packet with a wider trace radius (or BIOS/IRQ-vector-table resolution of the unrecovered jump tables) is required to close this gap.

What *can* be said with the current evidence is the narrow, fully-local relationship: `FUN_0808ab8c` (chip identification) calls `FUN_0808aaf4` (chip ID read) to decide which Flash-geometry table row to load, and `FUN_0808b0e8` (sector erase) calls `FUN_0808ad6c` (masked buffer copy) to stage data into a local buffer before writing the erase-unlock sequence.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signature

- **Offset:** `0xF000` (sector 15, byte 0 of the active sector)
- **Bytes:** `32 61 72 73`
- **ASCII:** `"2ars"`
- **Verified in `.sav`:** YES — directly observed in `saves/cap-00-future-0.sav`
- **Verified in code:** NO — the byte sequence `0x73726132` (little-endian 4-byte load) and `0x32617273` (big-endian) were both searched for in `ghidra/decompiled.c`, `ghidra/save_related_functions.c`, and `ghidra/callgraph.json`; **no match**. The function that writes this literal is not present in the supplied decompilation.
- **Confidence:** **HYPOTHESIS** that this is a format/magic tag (strong positional evidence: fixed printable ASCII at the very first byte of the only written sector, immediately preceded by 4KB of blank `0xFF`), but unconfirmed by any decompiled writer.

### 4.2 Checksum / integrity algorithm

**No checksum, CRC, or additive-integrity routine was found anywhere in the 290 decompiled functions.** A structural search of `ghidra/decompiled.c` for accumulate-style (`+=`) or XOR-accumulate (`^=`) patterns returned zero hits, and manual review of every `for`/`while` loop in the file found none that walks a byte range summing or XOR-folding it (the only loops that exist are either delay-spin loops, the masked buffer copy in §3, or data-table scans).

As a second check, the two 16-bit words immediately following the `"2ars"` magic (`0xF004` = `0x0FAA` LE, `0xF006` = `0x609F` LE) were tested as *candidate stored checksums* against `sum8`, `sum16` (LE pairs), `xor8`, `xor16`, and `sum32` computed over four plausible covered ranges. **Reproduced verification output (`python3 verify_save.py`):**

```
[4] negative checksum search over candidate stored fields 0x0FAA / 0x609F:
    range 0xf008..0xf61e: {'sum8': 250, 'sum16': 30608, 'xor8': 24, 'xor16': 31330, 'sum32': 6650}
    range 0xf008..0xf07c: {'sum8': 219, 'sum16': 28026, 'xor8': 5, 'xor16': 36746, 'sum32': 6107}
    range 0xf07c..0xf55d: {'sum8': 33, 'sum16': 2583, 'xor8': 29, 'xor16': 2583, 'sum32': 33}
    range 0xf000..0x10000: {'sum8': 159, 'sum16': 3213, 'xor8': 69, 'xor16': 21015, 'sum32': 652191}
    any checksum algorithm matched a candidate field: False
```

None of the tested algorithm/range combinations reproduce either candidate word. With only one `.sav` sample (no second sample with a deliberately mutated byte to observe a checksum delta), a definitive statement is impossible either way.

**Conclusion: Checksum algorithm = UNKNOWN.** The two words at `0xF004`/`0xF006` remain unexplained 16-bit values — candidates are "version/revision pair," "unrelated counters," or "a checksum computed with an algorithm/seed/range not tried above (e.g. CRC-16, or covering the ROM header, or seeded with a non-zero initial value)." This must be resolved experimentally (§6), not assumed.

The trailing bytes at `0xFFFE-0xFFFF` (`00 55`, the very last two bytes of the active sector and of the file) are likewise unexplained — flagged only because they are non-`0xFF` and sit at a structurally notable boundary (last 2 bytes of the sector / file). **UNKNOWN.**

## 5. Complete Field Map Table

All offsets are absolute byte offsets into `saves/cap-00-future-0.sav`. "RAM Mirror Addr" is `null` everywhere: no EWRAM/IWRAM struct address could be tied to any of these fields because the serialization code that would reveal it is outside the supplied corpus (§3.2).

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in `.sav` | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0xF000` | 4 | ASCII | null | unknown (not in corpus) | unknown | `"2ars"` | HYPOTHESIS | Byte scan of sample; printable ASCII at sector-0 offset, preceded by 4KB blank — classic magic-tag position |
| `0xF004` | 2 | u16, LE (candidate) | null | unknown | unknown | `0x0FAA` (4010) | HYPOTHESIS | Positional only; ruled out as a simple sum/xor checksum over 4 candidate ranges (§4.2) |
| `0xF006` | 2 | u16, LE (candidate) | null | unknown | unknown | `0x609F` (24735) | HYPOTHESIS | Same as above |
| `0xF008`-`0xF04B` | 68 | bytes (all zero) | null | unknown | unknown | all `0x00` | HYPOTHESIS | Byte scan; contiguous zero run, likely reserved/padding or an unused struct region |
| `0xF04C` | 4 | u32, LE (candidate) | null | unknown | unknown | `0x00000001` (1) | HYPOTHESIS | Positional; small integer value, candidate flag/counter/version |
| `0xF050` | 4 | u32, LE (candidate) | null | unknown | unknown | `0x000005CC` (1484) | HYPOTHESIS | Positional; candidate counter (e.g. frame/step/turn count) — no corroborating code |
| `0xF054`-`0xF062` | 15 | bytes (all zero) | null | unknown | unknown | all `0x00` | HYPOTHESIS | Byte scan; zero run |
| `0xF063` | 1 | u8 / bitflags (candidate) | null | unknown | unknown | `0x01` | HYPOTHESIS | Single non-`0xFF` byte isolated in an otherwise-blank span; candidate single-bit flag |
| `0xF068` | 1 | u8 / bitflags (candidate) | null | unknown | unknown | `0xBF` (`1011 1111`) | HYPOTHESIS | Isolated non-fill byte; bit pattern suggestive of a progressive-unlock bitmask (1 cleared bit), unconfirmed |
| `0xF06B` | 1 | u8 / bitflags (candidate) | null | unknown | unknown | `0xF8` (`1111 1000`) | HYPOTHESIS | Same reasoning; 3 low bits cleared |
| `0xF06D`-`0xF06E` | 2 | bytes / bitflags (candidate) | null | unknown | unknown | `0x7F`, `0xF8` | HYPOTHESIS | Isolated non-fill pair |
| `0xF071` | 1 | u8 / bitflags (candidate) | null | unknown | unknown | `0xF0` (`1111 0000`) | HYPOTHESIS | Isolated non-fill byte; 4 low bits cleared |
| `0xF074`-`0xF075` | 2 | bytes (candidate) | null | unknown | unknown | `0x00`, `0xFC` | HYPOTHESIS | Isolated non-fill pair |
| `0xF07C`-`0xF07F` | 4 | bytes (candidate header/count) | null | unknown | unknown | `16 08 00 02` | HYPOTHESIS | First 4 bytes of the large `0xF07C-0xF55D` active span; positioned like a small header/count for the array that follows |
| `0xF080`-`0xF44F` | 976 | bytes (all zero) | null | unknown | unknown | all `0x00` | HYPOTHESIS | Large zero-filled span; candidate array body (e.g. per-slot/per-entity flags) with nothing set in this sample |
| `0xF450` | 1 | u8 (candidate array element) | null | unknown | unknown | `0x01` | HYPOTHESIS | Single set byte deep inside the otherwise-zero `0xF07C-0xF55D` span; candidate "one array/bitmap entry is non-default" |
| `0xF451`-`0xF55D` | 269 | bytes (all zero) | null | unknown | unknown | all `0x00` | HYPOTHESIS | Zero continuation of the same span |
| `0xF560`-`0xF61D` | 190 | bytes (all zero) | null | unknown | unknown | all `0x00` | HYPOTHESIS | Second contiguous "active" (non-`0xFF`) span per packet metadata; entirely zero in this sample |
| `0xFFFE`-`0xFFFF` | 2 | bytes | null | unknown | unknown | `00 55` | UNKNOWN | Last 2 bytes of the active sector / file; non-fill but no interpretation possible from available evidence |
| sectors `0x0000`-`0xEFFF` (sectors 0-14) | 61440 | bytes (all `0xFF`) | n/a | `FUN_0808b0e8` (erase, if ever targeted) | n/a | all `0xFF` | CONFIRMED_VERIFIED | Direct byte scan: uniformly blank/erased, consistent with "unused" or "never-written backup slot" |

No field above offset `0xF07F` has any corroborating code reference; every "candidate" label in the Type column reflects a structural reading of isolated non-fill bytes, not a confirmed field boundary.

## 6. Save Fuzzing & Counterfactual Verification Plan

Because `states/` contains **zero** paired save states for this release in the current workspace, none of the mutations below have been executed yet — they are the concrete next steps, each with a falsifiable, observable prediction, to run once paired pre/post `.ss` states are captured per the project's mandatory-pairing rule.

1. **Magic-tag mutation.** Flip one byte of `"2ars"` at `0xF000` (e.g. `0x32 -> 0x33`) in the `.sav`, reload from `gameplay.ss`. *Prediction:* if this is a real validity tag, the game either (a) treats the save as corrupt/new-game on next load, or (b) silently ignores the change (ruling out a magic check). Either outcome falsifies or confirms "HYPOTHESIS: magic tag" in §5.
2. **Header-word mutation independent of payload.** Flip a single bit in `0xF004` or `0xF006` *without* touching any other byte, reload. *Prediction:* if either word is a checksum/CRC of the payload, the game should reject or re-derive the save; if it's an unrelated counter, the save loads fine with a possibly-visible change (e.g. different displayed "turns played" if `0xF050`/`1484` is a turn counter). This directly tests the two still-`UNKNOWN` checksum candidates from §4.2.
3. **Payload mutation with header untouched.** Flip one byte inside `0xF07C-0xF55D` (the large array span, e.g. toggle `0xF450` from `0x01` back to `0x00`) and reload *without* recomputing `0xF004`/`0xF006`. *Prediction:* if those header words really are an integrity checksum over this span, the save should now fail to validate; if the load still succeeds, checksum coverage excludes this range (or there is no checksum at all, consistent with §4.2's negative result).
4. **Counter-field isolation.** Independently increment `0xF04C` (currently `1`) and `0xF050` (currently `1484`) by a known delta, reload, and diff visible UI state (turn count, playtime, etc.) against the delta. *Prediction:* a linear, visible relationship confirms one of them as a turn/frame/step counter; no visible effect suggests an internal-only flag or unused field.
5. **Sector-boundary erase check.** Using a debugger/trace harness (not gameplay), attempt to force a save write while corrupting/forcing `sector` outside `0..15` at the `FUN_0808b0e8` call site (requires a code patch or breakpoint-and-register-edit, since no caller exists to pass an out-of-range value naturally). *Prediction:* the `< 0x10` guard (§2) should prevent any erase; this is a code-only confirmation of the sector-count bound, not something a normal playthrough can trigger.
6. **Backup-slot existence probe.** Force a save under conditions most likely to use a second slot if one exists (e.g. explicit "new game" + "continue" save-slot UI actions, if present), and diff sectors `0x0000-0xEFFF` before/after. *Prediction:* any sector among 0-14 becoming non-blank confirms a second redundant/backup slot exists; continued blankness after exhausting all in-game save actions is evidence (not proof) of a single-slot format.

All mutation+reload tests must preserve the original `cap-00-future-0.sav` (copy before editing), and each test's pre-mutation and post-reload state must be captured as a paired `.ss` state per the project's save-state retention rule, bounded to the aggregate screenshot/state caps already in force.

## Appendix: Reproducing this report

Run `python3 verify_save.py` from this workspace root. It independently re-derives: the sample's SHA-256, the header byte layout, the sector-15 confinement of all active bytes, and the negative checksum search in §4.2.

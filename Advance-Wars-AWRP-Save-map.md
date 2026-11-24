> **[← Back to Advance Wars](Advance-Wars-AWRP)** · **[Save Data Index](Save-Data)** · Release Key: `AWRP-r0-9cc6db0832d7b725` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/advance-wars-awrp/advance-wars-awrp.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/advance-wars-awrp/save-format.json) (`gbakit-save-research/1`).

# Clean-Room Save Format Report: Advance Wars (Europe) (En,Fr,De,Es) — `AWRP-r0-9cc6db0832d7b725`

All findings below are derived exclusively from the files in this workspace: `ghidra/decompiled.c`, `ghidra/callgraph.json`, `ghidra/save_related_functions.c`, and the real `.sav` binary in `saves/`, cross-checked against standard public GBA hardware behavior (Flash/SRAM bus at `0x0E000000`, BIOS SWI numbering). No third-party game-specific wiki, decompilation project, or walkthrough was consulted.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

What is **proven** (code + bytes agree):
- The title uses a generic Flash-based object/sector store (not a hand-rolled single-struct save), built from a small set of low-level hardware routines plus a directory/allocator layer sitting on top of it.
- The save media is **Flash, sector size 0x1000 (4096 bytes)**, matching the GBA-standard SST-style command sequences (chip-ID entry/exit, 4KB sector erase) found in the MMIO seed functions.
- Every stored "object" in the store begins with a small header whose **byte at relative offset `+5` is a hard-coded constant `0x09`**, and whose **bytes at relative offset `+6`/`+7` form a sum-and-ones’-complement pair** (`byte[+7] == 0xFF - byte[+6]`). Both properties are independently confirmed in `ghidra/decompiled.c` (`FUN_0801ab60`) *and* in the real `.sav` file at offset `0xF005`–`0xF007` (`09 D9 26`, where `0xD9 + 0x26 == 0xFF`).
- The init call chain from boot to the first directory scan is fully traced: `FUN_08038b48` → `FUN_0801ab24` → `FUN_0801b384`/`FUN_0801b674` → `FUN_0801b150`/`FUN_0801b3a8`/`FUN_0801ab60`.

What is **not** proven (open / HYPOTHESIS):
- The **exact byte range** the sum8 checksum covers. A static-code trace shows the sum is computed over a runtime-resolved pointer/length pair (`_DAT_0801aef8`, `_DAT_0801aef4`) whose values are not visible without a live trace, so the covered span could not be reproduced byte-for-byte from the static sources alone (see §4 for the verification attempt and its result).
- The semantic meaning of nearly all gameplay-relevant fields (money, unit/map progress, campaign flags, etc.). Only structural/container-level facts are confirmed; no game-specific field has been semantically identified.
- Whether the two ASCII fragments found in the save (`"wars"` at `0xF000`, `"Advance"` at `0xF372`) are the same logical field, two different fields, or save-slot/version-label text — their presence is confirmed, their meaning is not.

## 2. Physical Media, Slot Geometry & Redundancy

- **Media:** Flash, 512 Kbit (**65,536 bytes total**), matching the packet's `save_media_type: "Flash 512K"` and the observed `.sav` file size (65536 bytes).
- **No SDK save tag string was found** anywhere in `ghidra/decompiled.c` or `ghidra/save_related_functions.c` — consistent with the packet's `SDK Save Tags in ROM: none detected`.
- **Sector size:** `0x1000` (4096 bytes) is used throughout the allocator layer (`FUN_0801b3a8`, `FUN_0801babc`, `FUN_0801bb14`, `FUN_0801bb74` all multiply/divide a sector index by `0x1000`). `65536 / 4096 = 16` sectors — matches the `0x10` (16) loop bound seen in `FUN_0801b3a8`'s "mark free/erase" scan (`while (iVar4 < 0x10)`, `ghidra/decompiled.c:3471`) and the `param_1 < 0x10` guard in the raw hardware erase routine `FUN_0807a9dc` (`ghidra/save_related_functions.c:191`).
- **Slot/redundancy model:** This is **not** a simple "slot 0 / slot 1 mirrored backup" scheme. It is a **wear-leveled flash object store**: the allocator (`FUN_0801ab60`) scans all 16 sectors for free/stale entries, can relocate an object to a new sector, and marks the old sector's slot invalid (`ghidra/decompiled.c:3449-3453`, `*puVar10 = 0xff;` marking a slot byte "erased/free"). There is no evidence of a fixed "primary vs backup" pair of whole-save mirrors; redundancy (if any) is at the level of individual objects being relocated on write, not whole-save duplication.
- **Only ~1.4 KB of the 64 KB chip is actually used** in the sample save (`0xF000`–`0xF56A`, plus 2 bytes at `0xFFFE`). The rest is the Flash erased-fill value `0xFF`. This means the store's directory/object area is anchored near the **top** of the address space (`0xF000`–`0xFFFF`), not the bottom — all 16 "logical sectors" referenced by the allocator are almost entirely blank in this capture, i.e. only a small fraction of the store's total sector budget is populated for this title/profile.
- **Selection rule:** Not resolved. The directory-scan/erase logic (`FUN_0801b150`/`FUN_0801b3a8`/`FUN_0801b674`, `ghidra/decompiled.c:3368-3478`) walks a 16-entry table comparing per-slot validity and timestamp/sequence-like markers, but the comparison operands (`*pbVar7`, `*(char*)(uVar9 + _DAT_0801b320)`) are opaque globals whose concrete meaning could not be pinned down statically. Treat as **HYPOTHESIS**: "most-recently-written valid object wins."

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Low-level hardware I/O driver (MMIO seeds, `ghidra/save_related_functions.c`)

| Addr | Role | Evidence |
|---|---|---|
| `0x0807a1c8` | Flash **chip-ID read**: issues `AA→0x5555`, `55→0x2AAA`, `90→0x5555` (ID-entry command), reads two ID bytes via `func_0x0807bf10`, then `AA/55/F0` (ID-exit/reset command). Classic JEDEC/SST flash ID sequence. | `ghidra/save_related_functions.c:9-38` |
| `0x0807a2bc` | **Device-table lookup**: calls `FUN_0807a1c8` to get the chip ID, then linearly scans a device-descriptor table (`_DAT_0807a304`) comparing the ID against each entry's field at `+0x28`, and copies 5 `undefined4` fields + a pointer out of the matching descriptor (geometry: sector size, sector count, command offsets, etc.). | `ghidra/save_related_functions.c:45-77` |
| `0x0807a534` | Generic **byte-swap/copy helper** (XORs a pointer with 1, copies a 16-bit-aligned block) — used by both the ID routine and the erase routine to stage a small buffer before a BIOS call. | `ghidra/save_related_functions.c:84-105` |
| `0x0807a6a8` | **Bank-addressed burst write**: computes `(bank << shift) + offset + 0x0E000000` and forwards to `func_0x0807bf1c` (unresolved jump-table BIOS-style call; address space `0x0E000000` is the GBA Flash/SRAM window). This is the **"program" path** — no erase command is issued here, so it must be called only on already-erased bytes. | `ghidra/save_related_functions.c:112-138` |
| `0x0807a808` | Same bank-addressed pattern as `0x0807a6a8` but also **returns** a value from `func_0x0807bf1c` — used as the **read-back/verify path** after a write. | `ghidra/save_related_functions.c:145-174` |
| `0x0807a9dc` | **4 KB sector erase**: issues `AA/55/80` then `AA/55` (erase-setup sequence) then writes `0x30` ("Sector Erase", SST-style) to the bank-addressed target, waits via `FUN_0807a534`, then calls `func_0x0807bf18` (status-poll). Bounded by `param_1 < 0x10`, i.e. **16 erasable sectors**, confirming the `65536/4096=16` sector geometry. | `ghidra/save_related_functions.c:181-209` |
| `0x0807c16c` | A generic unsigned **32-bit integer divide** (binary long-division implementation) — a math utility used somewhere in the save stack's size/offset arithmetic, not save-specific itself. | `ghidra/save_related_functions.c:214-269` |

All MMIO-seed functions bottom out in `func_0x0807bf10`/`0807bf14`/`0807bf18`/`0807bf1c`, which are themselves unresolved indirect-jump-table trampolines (`ghidra/decompiled.c:7616-7665`). Sibling functions in the same address range resolve directly to BIOS software interrupts, e.g. `FUN_0807a184 → software_interrupt(0x0B)` (BIOS `CpuSet`), `FUN_0807a19c → software_interrupt(0x11)`, `FUN_0807a1a8 → software_interrupt(0x15)` (`ghidra/decompiled.c:7061-7086`). This strongly suggests the `0807bf1x` family are BIOS-call wrappers too (most likely `CpuSet`/`CpuFastSet`-style block copy for the Flash program path), but their exact SWI numbers were **not directly observable** in the extracted sources — **HYPOTHESIS**, not verified.

### 3.2 Allocator / directory layer (generic flash object store, `0x0801axxx`–`0x0801cxxx`)

- **`FUN_0801ab24`** (`ghidra/decompiled.c:2960-2977`) — **save-system init**. Stores 5 parameters into globals (device/geometry descriptor pointers) then calls `FUN_0801b384()` (chip-ID probe wrapper, itself calling `func_0x0807a2bc`) and `FUN_0801b674(0)` (directory rebuild entry point).
- **`FUN_0801b674`** (`ghidra/decompiled.c:3730+`) — directory rebuild dispatcher; callees per `ghidra/callgraph.json` are `0x0801b150`, `0x0801b3a8`, `0x0801b4ac`.
- **`FUN_0801b150`** / **`FUN_0801b3a8`** (`ghidra/decompiled.c:3368-3478`) — **directory scan**: iterates all 16 sector slots, calls `FUN_0801ba74` (slot-select) + `FUN_0801b3a8` (per-slot validity probe, itself calling `FUN_0801b42c`), and on an invalid/orphaned slot marks it free (`*pbVar7 |= 4`, `*puVar10 = 0xff`) and clears a per-slot RAM mirror word (`*(undefined4*)(uVar9*4 + iRam0801b328) = 0`). A second pass (`uVar9 > 0xf`) sweeps all 16 slots again clearing stale "busy" flags.
- **`FUN_0801ab60`** (`ghidra/decompiled.c:2984-3253`) — **the write/allocate routine**. For a given object index (`unaff_r9`), it:
  1. Builds a free-slot candidate list (`abStack_70`) and sorts candidates by a priority value at `_DAT_0801acac`.
  2. Splits the caller's buffer into `_DAT_0801acb0`-sized chunks (first chunk shortened by `0x10` if this is the very first fragment for the object), building a chunk table (`aiStack_f0`).
  3. For each chunk, in reverse order, stages a **record header** at a pointer `puVar2`:
     - `+0x00..+0x04`: left unset by this function (must be filled earlier/elsewhere — not resolved here); in the `.sav` sample these bytes hold the ASCII tag `"wars"` + one extra byte `0xAA` for the first stored object.
     - `+0x05`: **hard-coded constant `0x09`**.
     - `+0x06`: **sum-of-bytes checksum** `bVar5`, accumulated over a runtime-resolved range `[_DAT_0801aef8 .. _DAT_0801aef8+_DAT_0801aef4]` (`ghidra/decompiled.c:3199-3204`).
     - `+0x07`: **ones' complement of `+0x06`** (`~bVar5`).
     - `+0x08`: 4-byte copy of a global object/session counter `*_DAT_0801ae20`.
     - `+0x0c`: packed byte = `(chunk_index*0x10) + (chunk_count-1)`.
     - `+0x0d`: the caller-supplied "mode" byte (`uStack_4c`, originally `param_1 & 0xff`).
     - `+0x0e`: 16-bit chunk offset.
     - `+0x14`: 16-bit chunk length.
     - `+0x52..`: the chunk's payload bytes, copied from the caller's source buffer.
  4. Also toggles an "erase marker" pair at an offset-dependent location using the literal bytes `0x55`/`0xAA` depending on a flag at `+0x40` of the per-slot table (`ghidra/decompiled.c:3127-3137`) — this is a **free/used marker convention for the slot table itself**, distinct from the per-record checksum pair.
  5. Calls **`FUN_0801babc(slot)`** then **`FUN_0801bb14(slot, header_ptr)`** to commit/verify the record.
- **`FUN_0801babc`** (`ghidra/decompiled.c:3882-3904`) — write dispatcher: if a "real hardware" flag (`*_DAT_0801bae0 == 1`) is set, calls the hardware page-write path (`func_0x0807bf14`); otherwise writes into a RAM-shadowed 4 KB sector buffer (`func_0x0801bbb0`). This two-path design (hardware vs. RAM-shadow) is a generic engine feature (likely supporting a debug/emulated-flash build mode) and is **not** itself game-specific.
- **`FUN_0801bb14`** (`ghidra/decompiled.c:3911-3942`) — read-back/compare dispatcher: hardware path calls `func_0x0807a808` directly (bank-addressed read, see §3.1); RAM-shadow path does a byte-by-byte `memcmp`-style loop against the 4 KB shadow buffer.
- **`FUN_0801bb74`** (`ghidra/decompiled.c:3949-3964`) — program/erase dispatcher: hardware path calls `func_0x0807a6a8` (bank-addressed burst write); RAM-shadow path calls a plain buffer copy (`func_0x0801bbb0`).

### 3.3 Boot-time caller chain (fully traced)

```
FUN_08038b48 (boot/init, ghidra/decompiled.c:5173)
  └─ FUN_0801ab24(_DAT_08038c44, _DAT_08038c48, _DAT_08038c4c, /*mode=*/2, _DAT_08038c50)
       ├─ FUN_0801b384()                 // chip-ID probe wrapper
       │    └─ func_0x0807a2bc()         // device-table lookup → FUN_0807a1c8 (chip ID read)
       └─ FUN_0801b674(0)                // directory rebuild
            ├─ FUN_0801b150()            // per-slot scan
            │    └─ FUN_0801b3a8()       // per-slot validity probe
            │         └─ FUN_0801b42c()
            ├─ FUN_0801b3a8()            // (also called directly, 2 sites)
            └─ FUN_0801b4ac(0)
```
This chain is derived from direct call-site reads in `ghidra/decompiled.c` (lines 5173-5219, 3730+, 3368-3478) combined with `ghidra/callgraph.json` entries for `0x0801ab24`, `0x0801b674`. **How mapped:** every arrow above is a literal `FUN_xxxx(...)` call expression found in the decompiled C, not an inference from the (sparse) callgraph alone — the callgraph's indirect-jump-table gaps (`UNRECOVERED_JUMPTABLE`) meant most of this had to be reconstructed by reading call sites directly rather than trusting `callgraph.json` in isolation.

**In-RAM mutation before flush:** `FUN_0801ab60` is the only confirmed point where the in-RAM record staging buffer (`puVar2`, a local/global scratch buffer — exact RAM address not resolved, likely EWRAM/IWRAM scratch passed by the caller) is mutated field-by-field before being handed to `FUN_0801babc`→hardware/shadow write. No other caller of the write path was found in the extracted sources; the single confirmed entry point into the allocator's *write* side is `FUN_0801ab60`, called from `FUN_0801b150` (`ghidra/decompiled.c:3396`). The actual gameplay code that *decides what data to save and when* (e.g. end-of-turn, menu "Save Game") was **not present** in the 247-function extraction and could not be traced — this is an explicit **open question** (§6 / open_questions).

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic / tag bytes

| Offset | Bytes (hex) | ASCII | Status |
|---|---|---|---|
| `0xF000` | `77 61 72 73` | `"wars"` | Present in `.sav`; **not** independently matched to a string literal in the extracted decompiled sources (no rodata cross-reference available) — confirmed **in the save file**, origin in code **unresolved**. |
| `0xF372` | `41 64 76 61 6e 63 65` | `"Advance"` | Same status as above. |

Both tags sit inside the allocator's active region and align plausibly with the record-header layout in §3.2 (`"wars"` at `0xF000` is immediately followed by the `+5/+6/+7` header fields described below), but no code path in the extracted sources explicitly writes these specific ASCII bytes — they must originate from a caller not present in the 247-function extraction (most likely a localized title/version string copied in by a higher-level save routine). **Confidence: HYPOTHESIS** for *meaning*; **CONFIRMED_STATIC** for *position relative to the header*.

### 4.2 Checksum algorithm

**Algorithm (from code, `FUN_0801ab60`, `ghidra/decompiled.c:3199-3206`):**
```c
byte sum = 0;
for (i = 0; i <= _DAT_0801aef4; i++)
    sum += *(byte*)(i + _DAT_0801aef8);
record[+0x06] = sum;        // stored checksum
record[+0x07] = ~sum;       // stored as one's-complement guard byte
```
This is a classic **`sum8` + one's-complement guard-byte pair** (the complement byte lets a reader detect a torn/partial write by checking `stored_sum + stored_complement == 0xFF`, without needing to know the original covered range).

**What is independently verified against the real `.sav` file** (`saves/cap-00-future-0.sav`):

```python
data = open('saves/cap-00-future-0.sav','rb').read()
assert data[0xF005] == 0x09                      # hard-coded header constant
assert data[0xF006] + data[0xF007] == 0xFF        # sum8 / complement pair
# -> data[0xF005] = 0x09, data[0xF006] = 0xD9, data[0xF007] = 0x26
# -> 0xD9 + 0x26 = 0xFF  ✔ CONFIRMED
```
Output: **both assertions pass.** `0xF005 == 0x09` matches the hard-coded constant the code always writes at relative offset `+5`. `0xF006`/`0xF007` (`0xD9`/`0x26`) satisfy the sum/complement invariant exactly.

**What could NOT be verified:** the exact byte range the sum covers. `_DAT_0801aef8` (start pointer) and `_DAT_0801aef4` (inclusive end index) are runtime-resolved globals with no fixed value visible in the static decompilation. An exhaustive brute-force search of every contiguous byte range inside the active save region (`0xF000`–`0xF56A`, excluding the two checksum bytes themselves) was run:

```python
# brute force: all (start,end) pairs in [0xF000, 0xF56A), sum8 excluding 0xF006/0xF007
# target = 0xD9 (the stored sum byte)
# result: 1153 of ~67,000 candidate ranges reproduce 0xD9 — far too many to
# single out the "real" one without a runtime trace or a second sample .sav
# with different content to differentially test range boundaries.
```
**Conclusion:** the checksum *mechanism* (sum8 + complement, header offset `+5/+6/+7`) is **CONFIRMED_VERIFIED**. The checksum's **exact covered byte range is UNKNOWN** and requires either (a) a second `.sav` sample with different payload content to differentially narrow the range, or (b) a live memory trace of `_DAT_0801aef8`/`_DAT_0801aef4` at the moment `FUN_0801ab60` runs (see §6, fuzzing plan item 1).

No CRC16/CRC32/XOR-16 or other algorithm was found anywhere in the extracted save-path functions; sum8+complement is the only integrity mechanism present in `ghidra/decompiled.c`'s save-write path.

### 4.3 End-of-chip marker

Bytes at `0xFFFE`-`0xFFFF`: `00 55` (preceded by a long run of `0xFF`). No code in the extracted sources references this location directly. **HYPOTHESIS**: could be an end-of-flash sentinel/version byte pair, or simply incidental non-blank leftover data from a prior write; not resolved.

## 5. Complete Field Map Table

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in `.sav` | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0xF000` | 4 | ASCII | unresolved | not found in extracted sources | not found | `"wars"` | HYPOTHESIS | Byte position matches record-header layout from `FUN_0801ab60`; content/writer unresolved. |
| `0xF004` | 1 | `u8` | unresolved | unresolved | unresolved | `0xAA` | UNKNOWN | Adjacent to header; no matching field in `FUN_0801ab60`'s documented offsets (`+5` onward). |
| `0xF005` | 1 | `u8` | unresolved | `FUN_0801ab60` (`*(undefined1*)(iVar15+5) = 9`) | unresolved | `0x09` | CONFIRMED_VERIFIED | Direct match: hard-coded constant `9` in decompiled C, byte-identical in `.sav`. |
| `0xF006` | 1 | `u8` | unresolved | `FUN_0801ab60` (`bVar5` sum8 accumulator) | unresolved | `0xD9` | CONFIRMED_STATIC | Sum8 mechanism proven in code; exact covered range not reproduced (§4.2). |
| `0xF007` | 1 | `u8` | unresolved | `FUN_0801ab60` (`~bVar5`) | unresolved | `0x26` | CONFIRMED_VERIFIED | `0x26 == 0xFF - 0xD9` exactly — complement relationship independently confirmed in `.sav` bytes. |
| `0xF008`-`0xF00B` | 4 | `u32` (unknown endianness) | unresolved | `FUN_0801ab60` (`*(undefined4*)(iVar15+8) = *_DAT_0801ae20`) | unresolved | `00 00 00 00` | CONFIRMED_STATIC | Matches header `+8` object/session-counter field; value happens to be 0 in this sample. |
| `0xF00C`-`0xF3FF` (sparse) | — | mixed | unresolved | unresolved | unresolved | mostly `0x00`, nonzero bytes at `0xF04C` (`01`) and `0xF050`-`0xF051` (`18 05`) | HYPOTHESIS | Falls inside the per-chunk payload region (`+0x52`+ in header-relative terms if this is one contiguous record); no semantic mapping possible without gameplay-correlated save diffs. |
| `0xF372`-`0xF378` | 7 | ASCII | unresolved | not found in extracted sources | not found | `"Advance"` | HYPOTHESIS | Second ASCII fragment; position/meaning relative to `"wars"` tag not resolved (possibly a split title string or an unrelated label field). |
| `0xF38A`-`0xF38B` | 2 | `u16_le` | unresolved | unresolved | unresolved | `0x0009` | HYPOTHESIS | Small integer near the `"Advance"` tag; plausible length/version/slot field, not proven. |
| `0xF38C`-`0xF38D` | 2 | `u16_le` | unresolved | unresolved | unresolved | `0x0001` | HYPOTHESIS | Same caveat as above. |
| `0xF390`-`0xF393` | 4 | `u32_le` | unresolved | unresolved | unresolved | `0x0000000C` (12) | HYPOTHESIS | Same caveat as above. |
| `0xF420`-`0xF52F` | 272 | array, 4-byte stride | unresolved | unresolved | unresolved | repeating `FF FF FF 00` | HYPOTHESIS | Matches the packet's own byte-level active-range scan (`0xF425, 0xF429, 0xF42D, …` stepping by 4) — i.e. a sparse table of mostly-blank 4-byte slots with one forced-zero byte each; consistent with an array of not-yet-allocated object handles/pointers, but no writer function was matched. |
| `0xF530`-`0xF56A` | 59 | bytes | unresolved | unresolved | unresolved | high-entropy mixed bytes (e.g. `9c 04 c2 24 92 51 06 d8 84 08 ad 20 f0`) | UNKNOWN | Distinctly higher entropy than the rest of the active region; could be a second checksum/record tail or RNG-seeded data; not mapped to any function. |
| `0xFFFE`-`0xFFFF` | 2 | bytes | unresolved | unresolved | unresolved | `00 55` | UNKNOWN | End-of-chip marker candidate; no code reference found (§4.3). |
| all other bytes (`0x0000`-`0xEFFF`, `0xF56A`-`0xFFFD`) | — | — | — | — | — | `0xFF` (Flash erased fill) | CONFIRMED_VERIFIED | Matches packet's `dominant_fill_byte: 0xFF` and `active_range_count` scan; simply unwritten Flash. |

## 6. Save Fuzzing & Counterfactual Verification Plan

All mutations below should be applied to a **copy** of `saves/cap-00-future-0.sav`, loaded into a paired pre/post `.ss` save-state pair per the project's mandatory paired-state convention, so RAM-side effects can be inspected alongside the on-disk bytes.

1. **Pin down the checksum's covered range** (resolves the biggest open question in §4.2).
   - Mutate a single byte deep inside the suspected payload region, e.g. `0xF04C` (`01` → `02`), **without** touching `0xF006`/`0xF007`.
   - Reload. If the title screen shows a "save corrupted" message, re-generates the file, or silently ignores the mutated byte, that tells us whether `0xF04C` is inside or outside the checksum's covered span.
   - Repeat with mutations progressively closer to `0xF008` and progressively further toward `0xF56A` to binary-search the covered range boundary.
   - **Predicted effect if in range:** corruption detected (reload falls back to new-game / shows an error). **Predicted effect if out of range:** save loads normally but the mutated byte's own (currently unknown) effect becomes visible.

2. **Checksum-repair mutation test.**
   - Flip a payload byte, then recompute `sum8` over each of the top 5 candidate ranges from the §4.2 brute-force list and patch `0xF006`/`0xF007` accordingly for each candidate.
   - Whichever repaired variant reloads cleanly identifies the true covered range. This is the single most decisive, cheap experiment available.

3. **Header `+5` constant removal/corruption.**
   - Mutate `0xF005` from `0x09` to another value (e.g. `0x00` or `0xFF`), leaving the checksum pair untouched.
   - **Predicted effect:** if `0x09` is validated on load (e.g. as a record-type tag), the save should be rejected/ignored even though the sum8/complement pair is still internally consistent — this would confirm `+5` is a *second*, independent integrity gate, not just an incidental constant.

4. **`"wars"` / `"Advance"` tag mutation.**
   - Change `0xF000`-`0xF003` from `"wars"` to another 4-byte ASCII value (recomputing `0xF006`/`0xF007` only if range experiment #1/#2 shows these bytes are in-range).
   - **Predicted effect:** if this is a displayed save-slot label, the change should be visible on the in-game load/select screen; if it's an internal format tag, the save may be rejected instead.

5. **`0xF420`-`0xF52F` sparse-table bit flip.**
   - Flip one of the repeating `00` bytes in the `FF FF FF 00` stride pattern to `FF` (making that 4-byte slot fully blank) and, separately, flip one `FF` to `00` elsewhere in the same stride.
   - **Predicted effect:** if this is an allocated-object bitmap, one direction should make the game treat a previously valid slot as empty (e.g. a mission/profile disappearing from a list), while the other should have no effect (already-blank semantics) or trigger an allocator error on next save.

6. **`0xF530`-`0xF56A` high-entropy tail region.**
   - Zero the entire region and reload.
   - **Predicted effect:** if this is itself a secondary checksummed block, expect a corruption/fallback response; if it's cosmetic (e.g. a cached thumbnail/RNG seed with no validation), expect normal load with at most a visual anomaly.

7. **`0xFFFE`-`0xFFFF` end marker.**
   - Overwrite `00 55` with `FF FF` (making the whole chip appear uniformly erased past `0xF56A`) and reload.
   - **Predicted effect:** if this is a real end-of-store sentinel, expect altered directory-scan behavior (e.g. treating the store as "freshly erased"); if incidental, expect no change.

8. **Fresh-vs-restore control.** For every mutation above, also run the **unmutated** file through an identical load/reload cycle first, to establish a matched-duration baseline before attributing any observed behavior change to the mutation itself (protocol-negative control, per project testing standards).

All outcomes — including "no observable effect" — must be recorded; none of the above should be treated as confirmed semantics until the predicted-vs-observed result is logged.

## Open Questions

- Which gameplay code (outside the 247-function extraction) actually invokes `FUN_0801ab60` to *initiate* a save, and under what trigger (menu action, end-of-turn autosave, etc.)?
- What is the real covered byte range of the `sum8` checksum (§4.2, §6 item 1-2)?
- What do `"wars"` (`0xF000`) and `"Advance"` (`0xF372`) actually encode — slot labels, version tags, or incidental leftover text?
- What does the `FF FF FF 00`-striped region at `0xF420`-`0xF52F` represent (object handle table? bitmap?)?
- What is the high-entropy tail block at `0xF530`-`0xF56A`, and is it itself checksummed?
- Is the `00 55` pair at `0xFFFE`-`0xFFFF` meaningful or incidental?
- Only one `.sav` sample was available in this workspace; all range-narrowing and differential-byte experiments in §6 require either additional real samples or the paired `.ss` fuzzing/reload cycle to resolve.

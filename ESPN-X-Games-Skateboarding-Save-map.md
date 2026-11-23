> **[← Back to ESPN X-Games Skateboarding](ESPN-X-Games-Skateboarding)** · **[Save Data Index](Save-Data)** · Release Key: `AXSP-r0-48a6a7bf74872ba1` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/espn-x-games-skateboarding/espn-x-games-skateboarding.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/espn-x-games-skateboarding/save-format.json) (`gbakit-save-research/1`).

# Clean-Room Save Format Report — ESPN X-Games Skateboarding (Europe) (En,Fr,De,Es,It)

- **Release key:** `AXSP-r0-48a6a7bf74872ba1`
- **Game code / header family:** `AXSP` / `AXS`
- **ROM SHA-256:** `48a6a7bf74872ba16439864dcfc6fee4a8ec774c677f260f4468656afc303688`
- **Save media (observed):** EEPROM, DMA3 serial bitstream at `0x0D000000`
- **Workspace evidence used:** `ghidra/decompiled.c` (154 functions), `ghidra/save_related_functions.c` (seed set), `ghidra/callgraph.json`, `saves/cap-00-future-0.sav`, `saves/cap-01-future-1.sav`, `saves/hexdump_and_diffs.txt`.

All findings below are derived exclusively from the files in this workspace: the trace-guided Ghidra decompilation, the static call graph, and the two real `.sav` binaries. No third-party documentation, decompilation project, or wiki was consulted.

---

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

What is **proven** (code + byte evidence agree):

- The save medium is **EEPROM**, accessed through a DMA3 serial-bitstream driver at `0x0D000000` (standard GBA EEPROM protocol: read/write opcode bits shifted out via 16-bit DMA transfers), not SRAM/Flash. The driver functions, their 8-byte block looping wrappers, and their unique call sites were fully traced.
- The save image is built from a single **476-byte (`0x1DC`) primary structure** that is read wholesale on load and written wholesale (with per-8-byte-block write+verify) on save. This constant appears identically in both the loader and the writer and matches the packet's independently-measured `mutated_byte_count: 476` almost exactly (472 contiguous bytes `0x000-0x1D7` + a disjoint 4-byte span `0x1DC-0x1DF`, see §4).
- A **10-entry record table** (stride `0x2C` = 44 bytes) is built/reset by a dedicated routine, with two further sub-fields per record: a packed 2-bit array (52 slots across 13 bytes) and a mixed-radix packed byte (three 0–6 values packed as `a + b*6 + c*36`). This exactly matches the periodicity (`~0x28`–`0x30`) that the packet's own `active_ranges_hex` scan already observed empirically in the raw bytes.
- A **5-entry, 4-byte-stride "slot" table** at struct offset `0x1C8` is written by a dedicated routine, each entry encoded as `base_value*10 + (index % 10)`. This matches the exact byte offsets (`0x1C8, 0x1CC, 0x1D0, 0x1D4, 0x1D8`) the packet's hexdump shows, and the encoding model is independently confirmed against the real `.sav` bytes (see §4).
- The candidate checksum span the packet flagged (`0x1DC-0x1DF`) is **outside** the 476-byte block that the traced loader reads and the traced writer writes. This is a concrete, code-proven explanation for why the packet's own mutation probe at that offset found `integrity_check_confirmed: false` / no revert / no rewrite — the mutated byte is simply never touched by the only read/write path this trace covers.

What remains **open / unproven**:

- The exact absolute file offset of the 10-record table's start, and the per-record internal byte layout beyond the two sub-fields above, because the record-array base pointer is an unresolved `_DAT_*` RAM symbol in the decompilation (no memory map was supplied).
- Whether struct offset `0x08` (a 4-byte field written from a routine that sums a 116-entry ROM table, and checked on load against the same sum) is a true per-save corruption checksum or a build/version compatibility stamp — we cannot evaluate the ROM constant table contents from this workspace, so the "formula" is proven in code but its *expected value* is not independently verifiable from the `.sav` bytes alone.
- Whether the apparent magic string `"imanoK"` (bytes `0x02-0x07`, which read backward as `"Konami"`) is actually enforced by the traced `strcmp`-style check, because that check is called with a pointer to byte **offset 0** of the struct (which is `0x00 0x00`), not offset 2 — see §4 for the exact ambiguity and why it may make the check a no-op in practice.
- All concrete field *meanings* (what the 10 records and 5 slots represent in gameplay terms — e.g. per-course best times/scores) are **not asserted**; only their mechanical shape (offsets, stride, encoding) is backed by code, and the two available `.sav` samples look like synthetic/mutated test fixtures (`classification: multi_state_mutated_save`) rather than organic gameplay saves, so no field has been observed cycling through plausible real gameplay values.

---

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media type | EEPROM (serial, DMA3-driven) | `FUN_0803ab1c`/`FUN_0803abd4` issue EEPROM read/write command nibbles (`0x030000`, `0x430000`) to `0x0D000000` via helper `FUN_0803aa9c`, which busy-polls a DMA/status register — this is the canonical GBA EEPROM bit-serial protocol, not SRAM/Flash byte or sector I/O. |
| SDK save tags in ROM | none detected | Per packet metadata; no header string identifying a save SDK. |
| Backing file size | 512 bytes | Both `.sav` files in `saves/` are exactly 512 bytes. |
| Primary structure size | **476 bytes** (`0x1DC`) | Literal constant `0x1dc` passed to both `FUN_08002b7c` (read) in `FUN_08018bd4` and `FUN_08002be4` (write) in `FUN_08018c2c`. |
| Trailer / unused tail | 36 bytes (`0x1DC`–`0x1FF`) | Never touched by the traced read/write calls; bytes `0x1E0`-`0x1FF` are `0xFF` (EEPROM erased-state fill) in the sample, consistent with "never written." |
| Slot count | **1** active structure per the traced read/write pair | Both `FUN_08018bd4` (load) and `FUN_08018c2c` (write) operate on a single fixed EEPROM offset `0` with no slot index parameter. No second copy, mirror, or backup region is read or written anywhere in the traced call set. |
| Redundancy / mirroring | **None observed** in the traced code | No second `FUN_08002b7c`/`FUN_08002be4` call pair exists elsewhere in `decompiled.c`/`callgraph.json` targeting a different EEPROM offset. The only redundancy present is **write-then-verify per 8-byte block** inside the writer (`FUN_08002be4` calls `FUN_0803abd4` write, then `FUN_0803acb8` read-back-compare, per block), which is an I/O-robustness measure, not a save-slot mirror. |
| Generation / sequence counter | Not found | No monotonic counter or generation field was identified; the 4-byte field at struct `+0x08` is a content-derived checksum/stamp (see §4), not a sequence number. |
| Selection rule | N/A (single slot) | Not applicable — only one structure is ever addressed. |

**Caveat:** this conclusion is bounded by what the 154-function trace-guided decompilation actually captured. A true "slot 2" or title-screen global config block could exist in code paths outside the traced set; the packet's own `active_range_count: 1` scan over the sample `.sav` is consistent with single-slot usage, but is not proof that no second slot layout exists in the ROM.

---

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Hardware I/O driver layer (EEPROM, DMA3 bitstream)

All of these are in `ghidra/save_related_functions.c`, the pre-extracted MMIO seed set, cross-referenced against `ghidra/decompiled.c` for their real call sites.

| Addr | Role | How identified |
|---|---|---|
| `0x0803aa9c` (`FUN_0803aa9c`) | Low-level DMA3 kickoff primitive: programs a DMA control word (`param_3 | 0x80000000`, i.e. DMA-enable bit) targeting `0x0D000000` (EEPROM MMIO base) and busy-polls a status half-word until the high bit clears. | Direct literal `0xd000000` operand; classic GBA DMA-enable/busy-wait shape. |
| `0x0803a9f4` (`FUN_0803a9f4`) | Companion helper invoked only from the write path (`FUN_0803abd4`); manipulates the same DMA control globals (`_DAT_0803aa3c..aa54`) immediately before/after a transfer — consistent with programming DMA source/dest/count registers for the EEPROM write burst. | Only caller is `FUN_0803abd4` (see callgraph). |
| `0x0803aa58` (`FUN_0803aa58`) | DMA teardown/restore helper; clears the enable bit pattern (`&= ~(8<<n)`) that `FUN_0803a9f4` had set. | Only caller is `FUN_0803abd4`; mirror-image bit op of `FUN_0803a9f4`. |
| `0x0803ab1c` (`FUN_0803ab1c`) **[EEPROM READ, per 8-byte block]** | Builds a 6-bit read-opcode header (`0b11` read command + 6-bit address, serialized MSB-first into a bit array), DMA's it out via `FUN_0803aa9c` with length nibble `0x030000`, then DMA's in 64 response bits and packs them MSB-first into 4×16-bit words at `param_2[0..3]` (an 8-byte output block). | Command constant `0x30000` = EEPROM "read" start-bit pattern; output is exactly one 8-byte EEPROM block. |
| `0x0803abd4` (`FUN_0803abd4`) **[EEPROM WRITE, per 8-byte block]** | Builds a write-opcode bitstream (`0b10` write command + 6-bit address + the 64 data bits from `param_2`), DMA's it out with length nibble `0x430000`, then polls `uRam0d000000` bit 0 (EEPROM busy flag) until the chip finishes the internal write cycle. | Command constant `0x430000`; explicit busy-poll loop on the EEPROM data-ready bit is the documented GBA EEPROM write-completion idiom. |
| `0x0803acb8` (`FUN_0803acb8`) **[WRITE VERIFY, per 8-byte block]** | Calls `FUN_0803ab1c` to re-read the just-written 8-byte block into a stack buffer, then compares it word-by-word against the caller-supplied expected data; returns `0` on full match or `0x8000` on first mismatch. | Direct call to `FUN_0803ab1c` immediately followed by a 4-word compare loop. |

### 3.2 Multi-block wrappers (whole-structure read/write)

| Addr | Role |
|---|---|
| `0x08002b7c` (`FUN_08002b7c`) | **Bulk EEPROM reader.** Computes how many 8-byte blocks are needed to cover `[param_2, param_2+param_3)` (rounding up), bounds-checks against a size field in a device-descriptor struct (`*_DAT_08002bb8+4`), then loops calling `func_0x0803ab1c(block_index, dest)` once per 8-byte block, advancing `dest` by 8 and aborting on first nonzero (error) return. |
| `0x08002be4` (`FUN_08002be4`) | **Bulk EEPROM writer.** Same block-count/bounds-check shape as `FUN_08002b7c`, but per block calls `func_0x0803abd4(block_index, src)` (write) **then** `func_0x0803acb8(block_index, src)` (verify-readback) before advancing; aborts on the first failure of either. |

### 3.3 Save-level reader/validator and writer, and their callers

**Caller-chain mapping method:** `ghidra/callgraph.json` gives static caller/callee edges for every address; I walked from the four MMIO seeds outward (1–2 hops) to find `FUN_08002b7c`/`FUN_08002be4`, then from those to their sole statically-known callers, `FUN_08018bd4` and `FUN_08018c2c`. I then grepped `decompiled.c` directly for every remaining literal/`func_0x…` reference to each address to catch any indirect-call site the static graph might have missed (none were found beyond the graph's edges). Neither `FUN_08018bd4` nor `FUN_08018c2c` has a *statically resolved* caller in `callgraph.json` — both are reached only through `UNRECOVERED_JUMPTABLE` indirect calls (Ghidra's marker for an unrecovered function-pointer dispatch), the same pattern seen on every function in this trace set. This is consistent with a save task being invoked through an engine-level event/task dispatcher rather than a direct call, but it means **the in-game trigger condition for load/save (title screen, pause menu, end-of-run, etc.) could not be identified from this workspace** — only the mechanics of the load/save routines themselves.

#### `FUN_08018bd4` — **Save LOADER / validator**

```
FUN_08018bd4():
    func_0x0803b100()                       // reentrancy/lock guard (increments a counter at *piVar1+0xbb; generic engine lock, not save-specific)
    uVar2_err = FUN_08002b7c(dest=_DAT_08018c24, src_offset=0, len=0x1DC)   // bulk EEPROM read of the 476-byte struct into RAM
    uVar2_err = sign-extend(uVar2_err != 0)                                 // 0 or 0xFFFFFFFF error mask
    if FUN_08018b98(dest, _DAT_08018c28) != 0:   err |= 4   // "magic" compare (see 3.4 — strcmp-shaped)
    if *(dest+8) != FUN_08018bb4():              err |= 8   // checksum/version field mismatch (see 3.4)
    if err != 0:
        FUN_08018ae0()                       // reset entire struct to ROM defaults (see below)
    func_0x0803b100()  // NOTE: decompiled source shows the SAME lock-increment call used symmetrically at entry of both loader and writer, and FUN_08002738() as the matching unlock/cleanup — see next line
    FUN_08002738()                           // cleanup: restores sound/DMA channel state (unrelated to save correctness; generic engine post-I/O cleanup)
```

- **How it mutates in-RAM state:** it DMA-reads directly into `_DAT_08018c24` (an EWRAM/IWRAM-resident struct, address not resolvable from this trace) — i.e., the EEPROM bytes become the live gameplay struct with no intermediate staging buffer. If either sanity check fails, `FUN_08018ae0` overwrites that same struct in place with hardcoded defaults (it does **not** immediately write that default struct back to EEPROM — the next real `FUN_08018c2c` call will persist it).

#### `FUN_08018c2c` — **Save WRITER**

```
FUN_08018c2c():
    for i in 0..9:                                   // 10 records
        v[0..2] = clamp(FUN_08018950(i, 0..2), 0..5)  // derive 3 inputs per record (reads back existing per-record stat, mod-reduces it)
        FUN_08018908(i, v0, v1, v2)                   // pack into record+0x1D as v0 + v2*36 + v1*6  (mixed-radix 0..6 pack)
        *(u32*)(i*0x2C + record_table_base) = 0       // zero a 4-byte sub-field at record offset 0
        for each of up to 0x34 (52) sub-slots:
            FUN_08018884(i, slot, clamp(rom_default,0..3))  // pack a 2-bit value into record+0x10..0x1C
        clamp two groups of 3 bytes within the record to max 99     // caps some per-record counters at 99
    // after the 10-record loop:
    struct[0..3]   = *_DAT_08018d0c            // 4-byte copy from a ROM/RAM source into struct offset 0
    struct[4..5]   = *(u16*)(src+1)             // 2-byte copy into struct offset 4
    struct[6]      = *(u8*)(src+6)              // 1-byte copy into struct offset 6
    struct[8..11]  = FUN_08018bb4()             // checksum/version stamp (sum of a 116×4-byte ROM table) written into offset 8
    func_0x0803b100()                           // lock guard
    err = FUN_08002be4(struct, 0, 0x1DC)        // bulk EEPROM WRITE of the 476-byte struct, with per-8-byte-block write+verify
    FUN_08002738()                              // cleanup
    return err
```

- **How it mutates in-RAM state before flushing:** it does NOT read fresh gameplay state from elsewhere in this trace — every value written into the struct in this function is either (a) a ROM-default constant re-derived through `FUN_08018950`/`FUN_08018908`/`FUN_08018884`, or (b) a copy from another already-resident struct (`_DAT_08018d0c`/`_DAT_08018d04`-family pointers). This means **the specific call site(s) that update the struct during actual gameplay (scoring a trick, finishing a run, etc.) were not found in this 154-function trace** — only the "rebuild + flush" path was. The per-record clamps (`max 99`, `max 5/6`) are the only concrete evidence of what ranges the real fields can take.

#### `FUN_08018ae0` — **Reset-to-defaults** (called only from the loader on integrity failure)

```
FUN_08018ae0():
    memset(struct, 0, 0x1DC)              // func_0x08042b20 == standard GBA memset-shaped loop (word-fill then tail)
    struct[0xF] = 1; struct[0xD] = 0; struct[0xC] = 0; struct[0xE] = 0
    for i in 0..9:
        FUN_08018908(i, rom_default_triplet[i])      // same mixed-radix pack as writer
        *(u32*)(i*0x2C + record_table_base) = 0
        for sub in 0..0x33:
            FUN_08018884(i, sub, rom_default_byte)   // same 2-bit pack as writer
    for i in 0..4:
        FUN_080189b0(i, i, running_total)            // writes struct[0x1C8 + i*4] = running_total*10 + (i % 10); running_total += step
```

This function is the single strongest piece of **CONFIRMED_STATIC** evidence for the record-table geometry (10 records × `0x2C` stride, 5 slots × 4 bytes at `0x1C8`), because it is the only place in the trace that initializes the *entire* structure from scratch with literal, enumerable constants rather than copying unknown runtime state.

### 3.4 Checksum/magic comparison helpers

| Addr | Role |
|---|---|
| `0x08018b98` (`FUN_08018b98`) | Byte-for-byte compare loop that returns `1` on first mismatch, `0` if it runs to a matching `'\0'` terminator — i.e., this is a **plain `strcmp`**, not a hash/CRC. |
| `0x08018bb4` (`FUN_08018bb4`) | Sums **116 (`0x74`) consecutive 4-byte signed integers** starting at a fixed ROM/RAM address `_DAT_08018bd0` and returns the 32-bit sum. This is **not a function of the save bytes at all** — it sums a constant table, so (barring undiscovered aliasing) it produces the *same* value every time it's called in a given ROM build. It therefore behaves as a **build/content version stamp**, compared against the previously-stored stamp at struct `+0x08`, rather than a classic per-save corruption checksum. |

---

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 The `"imanoK"` / `"Konami"` string (struct offset `0x02`–`0x07`)

`cap-01-future-1.sav` bytes `0x00`–`0x07`: `00 00 69 6d 61 6e 6f 4b` → ASCII `"\x00\x00imanoK"`.
`"imanoK"` read **backward** spells `"Konami"` — purely a byte-level observation about this sample, stated without importing any external research.

The loader's only string-shaped check is `FUN_08018b98(dest, _DAT_08018c28)`, called with `dest` = the exact same pointer used as the destination of the 476-byte bulk read (i.e., struct **offset 0**, not offset 2). Two readings are possible from the static trace alone, and the workspace does not contain enough information to pick one with certainty:

1. **If `_DAT_08018c28` (the ROM-resident expected string) also begins with `0x00`:** the `strcmp` loop's first comparison (`*param_1 != *param_2`) succeeds trivially, and its second check (`*param_1 == '\0'`) is also immediately true, so the function returns `0` ("match") **without ever inspecting bytes 2–7**. Under this reading, the `"imanoK"` bytes are present in the struct but are **not actually enforced** as a magic signature by this check — any save with a leading `0x00` byte passes.
2. **If `_DAT_08018c28` resolves to a string that does *not* start with `0x00`** (e.g., the pointer is bound at link time to the literal `"imanoK"` and the two leading `0x00` bytes are a *separate* 2-byte field that merely precedes it in the struct, with the `strcmp` pointer arithmetic not shown in this trace being `dest+2`): the check would be a real magic-string gate.

**Confidence: CONFIRMED_STATIC for the code shape (a plain `strcmp`), HYPOTHESIS for which reading is correct.** We could not resolve `_DAT_08018c28`'s pointee bytes from this workspace (it is an external/ROM data symbol with no accompanying `.rodata` dump), so Python verification against the `.sav` bytes can only confirm *what is stored*, not what the ROM expects:

```
stored bytes[0:8] = 00 00 69 6d 61 6e 6f 4b
```

### 4.2 The `struct+0x08` field — checksum/version stamp

- **Algorithm:** `sum32(table[0..115])` where `table` is a fixed, 116-entry, 4-byte-signed-int ROM array at address `_DAT_08018bd0` (`FUN_08018bb4`). This is a **sum32, not XOR/CRC**, with no explicit endianness swap (native ARM little-endian accumulation).
- **Covered range:** the ROM constant table — **not** any range of the save file itself. This is the most important and most falsifiable claim in this report: the "checksum" the loader checks is independent of what's in EEPROM except at the single comparison point.
- **Stored offset:** struct byte offset `0x08`, size 4 bytes, little-endian (confirmed by `*(int*)(struct+8) = FUN_08018bb4()` in the writer and `*(int*)(iVar1+8) != FUN_08018bb4()` in the loader — both use a 4-byte `int` dereference at `+8`).
- **Decompiled C proof:** `ghidra/decompiled.c` lines 2999-3021 (`FUN_08018bb4`), line 3045 (loader comparison), line 3126-3127 (writer store).
- **Python verification against the real `.sav`:**

```
stored value @ struct+0x08 (cap-01-future-1.sav) = 1  (bytes: 01 00 00 00, little-endian)
```

  We **cannot** independently recompute the expected sum, because the 116-entry ROM table (`_DAT_08018bd0`) lives in ROM code/data this workspace does not expose as raw bytes (only as an unresolved symbol in the decompilation). **Confidence: CONFIRMED_STATIC** for the formula and storage location; **UNKNOWN** for whether `1` is a value that formula can actually produce — this is explicitly flagged as an open question rather than asserted either way.

### 4.3 The packet's flagged candidate span `0x1DC`–`0x1DF`

- **Finding: this span is proven, by direct constant-matching against the decompiled code, to lie outside both the 476-byte (`0x1DC`) read performed by `FUN_08018bd4` and the 476-byte write performed by `FUN_08018c2c`.** Both operations cover byte range `[0x000, 0x1DC)` — i.e., bytes `0x000`–`0x1DB` inclusive — and neither touches `0x1DC`–`0x1DF`.
- **Python verification:**

```python
>>> len(open("saves/cap-01-future-1.sav","rb").read()[0x0:0x1DC])
476            # == 0x1DC, matches FUN_08018bd4 / FUN_08018c2c literal exactly
>>> d[0x1DC:0x1E0].hex()
'000186a4'
>>> int.from_bytes(d[0x1DC:0x1E0], 'big')
100004
```

- **This is a code-grounded explanation for the packet's own cold-reload mutation probe result** (`probe_offset_hex: 0x1DC`, `integrity_check_confirmed: false`, `reverted_to_blank_on_mutation: false`, `save_rewritten_after_mutation: false`): mutating a byte at `0x1DC` cannot trigger the loader's integrity-failure path (which can only fire from the magic compare or the `+0x08` stamp compare, both inside `[0,0x1DC)`), and cannot be clobbered by the writer's next flush (which only touches `[0,0x1DC)` too) — both observed behaviors are exactly what the traced code predicts for a mutation at that specific offset. **Confidence: CONFIRMED_STATIC** (the offset arithmetic is exact and literal-for-literal) combined with **CONFIRMED_VERIFIED for the packet's independently-collected runtime behavior matching this prediction.**
- What `0x1DC`–`0x1DF` (and the rest of the `0x1D8`–`0x1FF` tail) actually *is* remains **UNKNOWN** — it is read by neither of the two traced I/O paths, so nothing in this workspace writes or validates it either. It may be dead EEPROM space, or written by a code path outside the 154-function trace.

### 4.4 Checksum/magic summary table

| Name | Algorithm | Covered range | Stored @ | Verified in code | Verified against `.sav` | Confidence |
|---|---|---|---|---|---|---|
| Identity/magic | `strcmp`-shaped compare | struct offset 0 (ambiguous: may short-circuit on leading `0x00`) | struct `+0x00` (string data at `+0x02..+0x07`) | Yes (`FUN_08018b98`) | Bytes present (`69 6d 61 6e 6f 4b` = `"imanoK"`), enforcement ambiguous | HYPOTHESIS |
| Content/version stamp | `sum32` of 116×4-byte ROM constants | ROM table (not save bytes) | struct `+0x08`, 4 bytes LE | Yes (`FUN_08018bb4`, loader compare, writer store) | Stored value = `1`; expected value not independently computable here | CONFIRMED_STATIC |
| `0x1DC-0x1DF` span | Not covered by any traced read/write | N/A | N/A | N/A — proven absent from both I/O paths | Mutation-probe behavior matches "not checked" prediction | CONFIRMED_VERIFIED (for "not covered"); UNKNOWN (for what it actually is) |

---

## 5. Complete Field Map Table

Offsets are byte offsets into the 512-byte `.sav` file, which is identical to byte offsets into the 476-byte (`0x1DC`) primary structure for everything before `0x1DC`.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in `.sav` | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00`–`0x01` | 2 | `bytes` | unresolved (struct base) | `FUN_08018ae0` (memset 0), `FUN_08018c2c` (copies from `_DAT_08018d0c`) | `FUN_08018b98` (magic compare start byte) | `00 00` | CONFIRMED_STATIC | memset-to-0 on reset; overwritten by a 4-byte ROM/RAM copy in the writer's post-loop header assembly (`*puVar1 = *_DAT_08018d0c`). |
| `0x02`–`0x07` | 6 | `ascii` | struct base `+2` | same copy as above (`+0x04..+0x06` portion) / reset path's zero-fill only for the parts not explicitly reassigned | `FUN_08018b98` (if pointer offset is actually `+2`, see §4.1) | `69 6d 61 6e 6f 4b` = `"imanoK"` | HYPOTHESIS | Byte content observed directly; whether this is *the* enforced magic depends on the unresolved `strcmp` base-pointer ambiguity in §4.1. |
| `0x08`–`0x0B` | 4 | `u32_le` | struct base `+8` | `FUN_08018c2c` line 3126-3127 (`puVar1[2] = FUN_08018bb4()`) | `FUN_08018bd4` line 3045 (`*(int*)(iVar1+8) != FUN_08018bb4()`) | `01 00 00 00` (=1) | CONFIRMED_STATIC | Sum of a 116-entry ROM table (`FUN_08018bb4`); written on every save, checked on every load; see §4.2. |
| `0x0C` | 1 | `u8` (flag) | struct base `+0xC` | `FUN_08018ae0` sets to `0` on reset | not independently read in traced code | `cd` | CONFIRMED_STATIC (reset value), HYPOTHESIS (runtime meaning) | Reset routine literal; non-default value in sample proves this save was not freshly reset. |
| `0x0D` | 1 | `u8` (flag) | struct base `+0xD` | `FUN_08018ae0` sets to `0` on reset | not independently read in traced code | `fb` | CONFIRMED_STATIC (reset value), HYPOTHESIS (runtime meaning) | Same as above. |
| `0x0E` | 1 | `u8` (flag) | struct base `+0xE` | `FUN_08018ae0` sets to `0` on reset | not independently read in traced code | `04` | CONFIRMED_STATIC (reset value), HYPOTHESIS (runtime meaning) | Same as above. |
| `0x0F` | 1 | `u8` (flag) | struct base `+0xF` | `FUN_08018ae0` sets to `1` on reset | not independently read in traced code | `ba` | CONFIRMED_STATIC (reset value), HYPOTHESIS (runtime meaning) | Same as above; default is `1`, observed `0xba` confirms this save diverged from a fresh reset. |
| `0x10`–`0x1C7` (bounds not independently pinned; see below) | 10 × `0x2C` (440) | `bytes` (packed sub-fields) | record table base (unresolved) | `FUN_08018908`, `FUN_08018884`, `FUN_08018ae0`/`FUN_08018c2c` | `FUN_08018950` (reads back one packed field per record) | repeating ~40–48-byte periodic blocks (packet's own `active_ranges_hex` scan already shows this) | CONFIRMED_STATIC (stride/shape), HYPOTHESIS (exact start offset within file) | Record stride `0x2C` and per-record sub-field shape are literal constants in `FUN_08018ae0`/`FUN_08018884`/`FUN_08018908`; absolute base offset not resolvable without the `_DAT_*` RAM symbol's placement, which is outside this trace's data. |
| record `+0x10`..`+0x1C` (relative) | 13 | `bitflags` (52 × 2-bit fields) | record base `+0x10` | `FUN_08018884` | not found in trace | n/a | CONFIRMED_STATIC | 2-bit field, value range 0–3 (`func_0x0804125c(v,3)` = `v mod 3`... function body shows remainder after dividing by 3, i.e. effectively clamps to `0..2`; combined with the `<0x34` sub-index bound this yields 52 2-bit slots). |
| record `+0x1D` (relative) | 1 | `u8` (mixed-radix pack: `a + b*6 + c*36`, each 0–6, clamped to 0–5 on overflow) | record base `+0x1D` | `FUN_08018908` | `FUN_08018950` | n/a | CONFIRMED_STATIC | Literal multiply constants `6` and `0x24`(=36) in `FUN_08018908`; clamp `if (v>6) v=5` in the same function. |
| `0x1C8` | 4 | `u32_be`-shaped composite (`base*10 + (idx mod 10)`) | struct base `+0x1C8` | `FUN_080189b0` (slot 0) | not found in trace | `00 06 1a 81` → decodes as `400001` | HYPOTHESIS (value meaning), CONFIRMED_STATIC (encoding shape) | `FUN_08018ae0` writes 5 of these in a loop `i=0..4`; this sample's slot ordering does **not** match the pure reset-seed prediction (expected remainder == loop index; observed remainders are `1,0,3,2,∅` instead of `0,1,2,3,4`), so this save is **not** a fresh default — see §4.3/§6. |
| `0x1CC` | 4 | same as `0x1C8` | struct base `+0x1CC` | `FUN_080189b0` (slot 1) | not found in trace | `00 07 a1 20` → `500000` | HYPOTHESIS / CONFIRMED_STATIC (as above) | As above. |
| `0x1D0` | 4 | same | struct base `+0x1D0` | `FUN_080189b0` (slot 2) | not found in trace | `00 03 0d 43` → `200003` | HYPOTHESIS / CONFIRMED_STATIC | As above. |
| `0x1D4` | 4 | same | struct base `+0x1D4` | `FUN_080189b0` (slot 3) | not found in trace | `00 04 93 e2` → `300002` | HYPOTHESIS / CONFIRMED_STATIC | As above. |
| `0x1D8` | 4 | same (sentinel `0xFFFFFFFF` observed = unset) | struct base `+0x1D8` | `FUN_080189b0` (slot 4) | not found in trace | `ff ff ff ff` | HYPOTHESIS / CONFIRMED_STATIC | `0xFFFFFFFF` is consistent with "no value written yet" (EEPROM erased-state fill never overwritten), i.e. this slot is empty, not zero. |
| `0x1DC`–`0x1DF` | 4 | `bytes`/`u32` (packet-flagged candidate span) | unknown | **none found** in traced read/write paths | **none found** | `00 01 86 a4` (BE) = `100004` | UNKNOWN | Proven to be outside `FUN_08018bd4`/`FUN_08018c2c`'s `[0,0x1DC)` I/O range; see §4.3. Not written or checked by any function this trace covers. |
| `0x1E0`–`0x1FF` | 32 | `bytes` | n/a | none found | none found | all `0xFF` | UNKNOWN | Untouched tail; consistent with EEPROM's erased-state fill byte, i.e. genuinely never written rather than deliberately zero-filled. |
| `0x200`–`0x1FF` of the 512-byte file beyond offset `0x200` | n/a | n/a | n/a | n/a | n/a | n/a | N/A | The file is exactly 512 bytes and the structure analysis above covers all of it (`0x000`-`0x1FF`); there is no region beyond `0x200`. |

---

## 6. Save Fuzzing & Counterfactual Verification Plan

All mutations below should be applied to a copy of a *known-loadable* `.sav`, loaded via the paired pre/post `.ss` save-state harness per repo convention (`sav-XX-pre.ss` / `sav-XX-post.ss`), observing boot behavior over a fixed frame window (the packet's own methodology used 600 frames / 2.84s — reuse that budget for comparability).

| # | Target offset(s) | Mutation | Checksum repair needed? | Predicted observable effect | Falsifies / confirms |
|---|---|---|---|---|---|
| F1 | `0x02`–`0x07` (`"imanoK"` region) | Flip one byte, e.g. `0x02`: `69`→`00` | Recompute struct `+0x08` stamp is **not** required if §4.1 reading (1) is correct (the check short-circuits on byte 0, which is untouched) | **If reading (1) is correct:** no integrity failure, no reset-to-default. **If reading (2) is correct:** integrity failure fires, `FUN_08018ae0` resets the whole struct on next load. | Directly resolves the §4.1 ambiguity — this is the single highest-value experiment in this plan. |
| F2 | `0x00`–`0x01` | Change from `00 00` to `01 00` | n/a | Under reading (1), this *would* break the short-circuit (first byte no longer `0x00`) and could trigger a full reset even though bytes `0x02`+ are untouched. | Independently cross-checks F1's conclusion from the opposite direction. |
| F3 | `0x08`–`0x0B` (stamp field) | Set to `0xFFFFFFFF` | No — this is the field under test | Loader's `*(iVar1+8) != FUN_08018bb4()` comparison should fail (mismatch), triggering `FUN_08018ae0` full reset on next load (all 10 records, flags, and 5 slots revert to ROM defaults, magic/header fields get reassembled by the next save). | Confirms struct `+0x08` is actually load-enforced, and confirms `FUN_08018ae0`'s full reset behavior (predicts flags `0x0C-0x0F` become `00 00 00 01`, slot `0x1C8..0x1D8` become monotonic `base*10+idx` sequence instead of the scrambled pattern in the current sample). |
| F4 | `0x0C`–`0x0F` (flag nibble) | Set all 4 bytes to `00 00 00 01` (the documented reset default) | No | No predicted change if these bytes are inert outside the traced reset path (no reader was found in-trace); if any un-traced code reads them, behavior would diverge from "no visible effect," which would itself be a discovery. | Tests whether `0x0C-0x0F` has any live consumer at all. |
| F5 | `0x1C8`–`0x1DB` (5-slot table) | Overwrite slot 4 (`0xFFFFFFFF` sentinel) with `00 06 1a 84` (`BE=400004`, matching the predicted `base*10+idx` pattern for idx=4) | No | No predicted crash/rejection, since no reader was found for this region in-trace; if gameplay UI suddenly displays a 5th score/record where none showed before, that is strong evidence this region is live and read by untraced UI code. | Probes whether the "5-slot" table is actually consumed anywhere, since the write-only evidence in §3.3/§5 could not locate a reader. |
| F6 | `0x1DC`–`0x1DF` (packet's flagged span) | Any byte value, e.g. invert all 4 bytes | No | **Predicted: zero observable effect of any kind** — no reset, no rewrite-on-next-save (since the writer's `[0,0x1DC)` range doesn't touch it either, the mutated bytes should persist unchanged through a save/reload cycle). | Directly re-runs and should reproduce the packet's own `integrity_check_confirmed: false` result; a *different* result here would mean an un-traced code path does consume this span, overturning §4.3. |
| F7 | Entire struct `0x000`–`0x1DB` | Zero-fill | Will naturally fail the `+0x08` stamp check (sum of a 116-entry ROM table is essentially never `0`) | Predicted: `FUN_08018ae0` full reset fires on load; resulting struct should exactly match the reset routine's literal constants (flags `00 00 00 01`, all 10 records built from ROM per-record defaults, slots `0x1C8+` populated with the `base*10+idx` sequence in order `0,1,2,3,4` — unlike the scrambled order seen in the current sample). | Validates the entire §3.3 reset-routine reconstruction in one combined test; also indirectly validates whether `base*10+idx`'s ordering assumption (currently contradicted by the sample, see §5) is only violated when the save is *not* freshly reset. |
| F8 | Record 0 sub-byte at relative `+0x1D` | Set to `0xFF` (invalid mixed-radix encoding, `>252` not reachable but `0xFF` decodes to out-of-range `a,b,c`) | No | Since no in-trace reader for the decoded triplet was found beyond `FUN_08018950` (which itself clamps via `mod 6`/`mod 3`-style helpers before use), predicted effect is a silently-clamped read rather than a crash. | Tests whether out-of-range packed values are defensively clamped on read (as the write-side clamps suggest) or trusted as-is. |

**Save-load/mutation control baseline (required before trusting any result above):** first reload the **unmodified** `cap-01-future-1.sav` through the same harness and frame budget, to confirm the harness itself reproduces the packet's documented baseline (`save_preserved_on_load: true`, `visual_delta_on_load: false`) before attributing any F1–F8 result to the mutation itself rather than harness variance.

---

## Open Questions (carried into `save-format.json`)

1. Does the `strcmp`-shaped magic check at `FUN_08018b98` actually gate on `"imanoK"`, or does it short-circuit on the leading `0x00 0x00` bytes and never inspect the string? (§4.1, test F1/F2)
2. What is the absolute file offset of the 10-record table's start? (bounded only by stride `0x2C` and count `10`, not by a resolved base address)
3. Is struct `+0x08` a meaningful per-save integrity checksum, or does the 116-entry ROM table it sums make it a constant "build stamp" that will hold the same value across every valid save from this ROM build? (§4.2)
4. What does any code path outside this 154-function trace do with bytes `0x1DC`–`0x1FF` — are they genuinely dead, or consumed by an untraced reader? (§4.3, test F6)
5. What gameplay event(s) actually invoke `FUN_08018bd4`/`FUN_08018c2c` — the static call graph shows no resolved caller for either, only `UNRECOVERED_JUMPTABLE` indirect dispatch.
6. What do the 10 records and 5 score slots represent in gameplay terms (which course/trick/stat)? No semantic label was derivable from this workspace; both available `.sav` samples are classified `multi_state_mutated_save` and do not look like organic gameplay progressions.

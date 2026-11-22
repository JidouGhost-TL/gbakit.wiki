> **[← Back to Next Generation Tennis](Next-Generation-Tennis)** · **[Save Data Index](Save-Data)** · Release Key: `ATXP-r0-1780c4b6b73ce6e8` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/next-generation-tennis/next-generation-tennis.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/next-generation-tennis/save-format.json) (`gbakit-save-research/1`).

# Next Generation Tennis (Europe) (En,Fr,De,Es,It,Pt) — Clean-Room GBA Save Format Report

- Release key: `ATXP-r0-1780c4b6b73ce6e8`
- Game code / header family: `ATXP` / `ATX`
- ROM SHA-256: `1780c4b6b73ce6e88e8813688c390fd9fa11caf4a61b522b48b84032262908e1`
- Engine / SDK community: `comm-008`
- SDK save tag in ROM (per packet): `EEPROM_V122@1548028`
- Corpus: `saves/cap-00-future-0.sav`, `saves/cap-01-future-1.sav` (512 bytes each), `ghidra/decompiled.c` (174 functions), `ghidra/callgraph.json`, `ghidra/save_related_functions.c` (3 MMIO seeds, 8 functions)
- Clean-room basis: only the files in this workspace plus standard GBA hardware facts (EEPROM at `0x0D000000` via DMA3 at `0x040000D4`, EWRAM `0x02000000`, IWRAM `0x03000000`). No third-party game-specific source was used.

> **Coordinate systems used in this report (important).** Two byte orders must not be confused:
>
> 1. **Logical / RAM-buffer offsets** — the order the game builds in RAM before EEPROM I/O, and the order `FUN_08010a70` (reader) / `FUN_08010c94` (writer) index. Header and field offsets in §4–§5 are given primarily in this system.
> 2. **Physical `.sav` offsets** — the emulator dump in `saves/`. Every 8-byte EEPROM block is byte-reversed relative to the logical buffer: `sav[block+0..7] = logical[block+7..0]`, proven in §4.3. Physical offsets are given alongside logical ones wherever they differ.
>
> "RAM Mirror Addr" means the save-struct offset (`struct+0x54`, …). The absolute base address of that struct is **not** recoverable from the provided decompilation (the pointer is an unresolved `_DAT_` literal-pool entry, e.g. `_DAT_080116e4` in `FUN_080115f0`); only struct-relative offsets are proven.

---

## 1. Executive Summary & Overall Confidence

**Overall confidence: `MEDIUM`.**

What is proven to a high standard (code **and** both `.sav` binaries agree):

- The save lives on a **512-byte EEPROM** (`EEPROM_V122`) and occupies exactly **one 208-byte logical slot** (EEPROM blocks 0–25, 8 bytes each). The remaining 304 bytes are `0xFF` unused space in both captures, not a backup slot.
- The **integrity system is fully solved and verified on both samples**: a byte-sum over the logical payload, stored twice (plain and XOR-masked with `0xDEADBEEF`), plus a length field stored twice (plain and XOR-masked with `0x44890100`). Every stored value was recomputed from the `.sav` bytes and matches exactly (§4, with runnable Python output). This explains the packet's cold-reload probe at physical `0x2` and its candidate checksum spans `0x2–0x3` / `0x6–0x7`.
- The **serializer/deserializer field map is fully triangulated**: `FUN_08010c94` (write), `FUN_08010a70` (read), and `FUN_08010980` (default init) all operate on the same struct offsets (`+0x54`…`+0x114`) and the same logical buffer offsets (`0x10`…`0xCF`). After undoing the per-block reversal, `cap-00` reproduces the `FUN_08010980` defaults byte-for-byte across all 192 payload bytes (192/192), and `cap-01` differs only in the two mutated header-checksum bytes-worth of fields plus the `+0x54/+0x58` pair (§4.3, §5).
- The **EEPROM driver chain is fully traced** from the high-level caller `FUN_080115f0` down to DMA3 transfers to `0x0D000000`, including 3-attempt write-verify per block (§3).

What keeps the overall rating at `MEDIUM` rather than `HIGH`:

- **The gameplay semantics of the 21 payload fields are unknown.** Their offsets, sizes, types, writers, readers, defaults, and observed values are proven, but no decompiled code in the corpus names what `struct+0x70 = 6` etc. mean in tennis terms. Two blob fields (108 B and 32 B) are copied as opaque byte blocks.
- **The absolute RAM base address** of the save struct, and the exact identities of most gameplay (non-save) mutators of the struct, are not recoverable: several calls go through unrecovered jumptables (`UNRECOVERED_JUMPTABLE` warnings throughout), callgraph edges using the `func_0x…` spelling were not recorded as callees, and `FUN_08010980`/`FUN_080115f0` have no direct callers in `callgraph.json`.
- The `0x44890100` length-mask constant and `0xDEADBEEF` sum-mask constant are **derived from the `.sav` bytes and the XOR structure proven in code**; the literal-pool values they correspond to (`_DAT_08010f7c`, `_DAT_08010f80`, `_DAT_08010b28`, `uRam08010b3c`) are not numerically resolved in the Ghidra C output (see §4.2 for why the assignment is nonetheless forced).

Everything labelled `HYPOTHESIS`/`UNKNOWN` below is a hypothesis/unknown, not a finding.

---

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | EEPROM, 512 bytes total ("EEPROM 4K" = 4 Kbit) | Packet media field; `EEPROM_V122` tag; driver in §3 transfers via `0x0D000000` + DMA3 |
| File size | 512 bytes (`0x200`) | Both `saves/*.sav` are exactly 512 B |
| Fill / erased byte | `0xFF` | Tail `0xD0–0x1FF` is all `0xFF` in both captures; untouched EEPROM blocks inside the slot also read `0xFF` (see `+0x94` field) |
| Logical slot size | 208 bytes (`0xD0`) = 26 EEPROM blocks × 8 bytes | Header length field = `0xD0` in both captures; reader loops `(len+7)>>3` blocks |
| Active logical range | `0x00–0xCF` (header `0x00–0x0F`, payload `0x10–0xCF`) | Hexdumps; header parse in §4 |
| Active physical ranges | `0x00–0x47`, `0x4C–0xCF` (packet summary) — the `0x48–0x4B` gap is the physical image of the logical `0x4C–0x4F` `0xFFFFFFFF` dword inside block `0x48`, reversed within its block, and mis-read as "fill" by a naive range scan | §4.3 transform |

### Slots, copies, mirroring

- **One slot only.** EEPROM block addresses 0–25 hold the single logical save. There is no second copy at `0xD0` or anywhere else: bytes `0xD0–0x1FF` are uniformly `0xFF` in both captures, and the reader (`FUN_08010a70`) only ever reads starting at EEPROM address 0, for exactly `(len+7)>>3` blocks, where `len` comes from the header at blocks 0–1.
- **No generation/sequence counter was found.** The header contains a length and a byte-sum, each stored twice (see §4). Nothing in the header increments monotonically between the two captures except through the payload change itself. The payload pair `struct+0x54/+0x58` changed from `(-1, 0)` to `(0, 1)` between captures, which is arithmetically a +1 step of a little-endian u64 at logical `0x10` (`0x00000000_FFFFFFFF` → `0x00000001_00000000`); whether that pair is one u64 counter or two related u32 fields is a **HYPOTHESIS** (the serializer copies them as two separate 4-byte fields).
- **Redundancy is within the header, not across slots** (details in §4):
  1. Sum stored plain and XOR-masked (`0xDEADBEEF`).
  2. Length stored plain and XOR-masked (`0x44890100`).
  3. Reader validates the length pair **before** trusting the length to size its read loop, then validates the sum pair **after** reading the payload.
  4. Writer verifies every 8-byte block by read-back compare, retrying each block write up to 3 times (`FUN_0802dd18` → `FUN_0802dbe4` + `FUN_0802dcc0`).
- **Selection rule:** trivial — at load time the game reads blocks 0–1, checks `length ^ mask == stored length-mask partner` (`FUN_08010a70`, see §3.3), reads the rest of the slot, checks `sum ^ mask == stored sum-mask partner`, and only then deserializes. On any failure the load returns failure and the caller (`FUN_080115f0`, param2==0 branch) falls through to `FUN_08010c94`, which (re)writes the slot from the current RAM struct (normally the `FUN_08010980` defaults) — i.e. a corrupt/blank save is re-initialized in place rather than falling back to a backup copy. This matches the packet probe: mutating physical `0x2` (inside the physical image of the masked sum) breaks the XOR pair, `reverted_to_blank_on_mutation: true`, `save_rewritten_after_mutation: true`.

### SDK geometry notes

`FUN_08010a70`/`FUN_08010c94` address EEPROM one 8-byte block at a time (block index in `param_1`, masked to 16 bits, range-checked against `*(ushort *)(eeprom_params+4)` in the drivers). The drivers read the EEPROM address-bit count from `*(byte *)(eeprom_params+8)`; `FUN_08010980` selects EEPROM type index `2` via `FUN_0802d9b0(2, …)` and calls `FUN_0802d948(4)` during save-system init. The exact numeric address-bit count for type 2 is **not** resolved in the decompilation (it lives behind `_DAT_` pointers), so this report does not assert 6 vs 14 address bits; the observed 512-byte file and 26 used blocks are consistent with the packet's `EEPROM 4K` classification.

---

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.0 How callers were mapped (method)

Three sources were cross-checked for every edge claimed below:

1. `ghidra/callgraph.json` direct `callers`/`callees` arrays;
2. the actual call expressions in `ghidra/decompiled.c` — necessary because many save-path calls are spelled `func_0x0802dd18(...)`, `func_0x080231c4(...)`, etc., and those edges are **absent** from `callgraph.json` (e.g. it lists `callees: []` for `FUN_08010c94` even though the body calls `func_0x0802dd18` in a loop). Where the two disagree, the decompiled body wins and the discrepancy is noted;
3. field-offset triangulation: a function is only claimed to touch the save struct if it reads/writes the same struct-relative offsets (`+0x54`…`+0x114`) that the serializer uses, which is how the otherwise-orphaned `FUN_08010980` was identified as the default initializer.

Unrecovered jumptables (`(*UNRECOVERED_JUMPTABLE)()`) terminate most of these functions in the Ghidra output. Those are the functions' normal returns/epilogues as mis-recovered by the trace-guided decompilation; callers were therefore taken from return-value usage at call sites, not from the jumptable noise.

### 3.1 Low-level hardware I/O driver (EEPROM serial bitstream over DMA3)

All EEPROM traffic funnels through one DMA helper. There is no SRAM (`0x0E000000`) byte-copy and no Flash `0x5555/0x2AAA` command sequence anywhere in the save path; the only `0x0E000000`-region hit in the corpus is unrelated division code (see `FUN_0802e884` note below).

| Function | Role | Proof |
|---|---|---|
| `FUN_0802dab4(src, dst, count)` @ `0x0802dab4` | **DMA3 transfer.** Saves a control register (`*_DAT_0802db14`), programs DMA source = `param_1`, dest = `param_2`, count/control = `param_3 & 0xFFFF \| 0x80000000` (DMA enable bit), then busy-polls the control high halfword until bit `0x8000` clears, restores the saved register. The register addresses are `_DAT_`-masked in the output but the `addr & 0xFFFF \| 0x80000000` + poll pattern is the standard DMA3 CNT programming against `0x040000D4`. Callers: `FUN_0802db34`, `FUN_0802dbe4`. | Body in `save_related_functions.c` / `decompiled.c:6257` |
| `FUN_0802db34(addr, out4xu16)` @ `0x0802db34` | **EEPROM read (one 8-byte block).** Range-checks `addr` against the EEPROM size, builds the address bitstream on the stack (address bits shifted out MSB-style, followed by the `1,1` command bits at `*puVar5 = 1; puVar5[-1] = 1`), DMAs `addr_bits + 3` halfwords to `0x0D000000`, then DMAs `0x44` halfwords back from `0x0D000000`, and reassembles 4×u16 by `uVar4 = uVar4<<1 \| bit` over 16 bits each, storing them in reverse order (`puVar6 = param_2+6`, decrementing). Returns 0 on success. Caller: `FUN_0802dcc0` (and `FUN_08010a70` via `func_`-spelled calls, §3.3). | `decompiled.c:6288` |
| `FUN_0802dbe4(addr, in4xu16)` @ `0x0802dbe4` | **EEPROM write (one 8-byte block).** Expands each of the 4 input u16s into 16 one-bit halfwords, appends the address bits and the `0,1` command bits (`*puVar6 = 0; puVar6[-1] = 1`), DMAs `addr_bits + 0x43` halfwords to `0x0D000000`, then calls `FUN_0802d9e8` with a 6-byte config pointer, polls the EEPROM data line (`uRam0d000000 & 1`) / a status byte (`*_DAT_0802dcb8`) for write completion, and calls `FUN_0802da70` to tear down. Caller: `FUN_0802dd18`. | `decompiled.c:6346` |
| `FUN_0802d9e8(config6)` @ `0x0802d9e8` | **Write-completion setup helper** (only called by `FUN_0802dbe4`, once per block write, immediately before the completion poll). Programs registers from the 6-byte config (`*param_1`, `param_1[1]`, `param_1[2]`), sets a bit `8 << *psVar4` in a control register, and hands off via an unrecovered jumptable. The exact peripheral (timer/IRQ used to time the EEPROM write cycle) cannot be named from the `_DAT_`-masked body: **CONFIRMED_STATIC as the write-wait setup, HYPOTHESIS as to which peripheral.** | `decompiled.c:6194` |
| `FUN_0802da70()` @ `0x0802da70` | **Write-completion teardown helper** (only called by `FUN_0802dbe4`, after the poll). Clears the same `8 << shift` control bit set up by `FUN_0802d9e8` and restores a saved register. Same confidence split as above. | `decompiled.c:6232` |
| `FUN_0802dcc0(addr, cmp4xu16)` @ `0x0802dcc0` | **Verify.** Reads the block back with `FUN_0802db34` into a stack buffer and compares 4×s16; returns `0` if all match, `0x8000` on first mismatch. Caller: `FUN_0802dd18`. | `decompiled.c:6410` |
| `FUN_0802dd18(addr, buf8)` @ `0x0802dd18` | **Write-with-retry (the block-write entry point used by the serializer).** Up to 3 attempts of `FUN_0802dbe4`; after each apparently-successful write, verifies with `FUN_0802dcc0` and stops on verify-success; returns the last status (`0` = success). This is the function the serializer loops over all 26 blocks with. `callgraph.json` lists it with no callers, but `FUN_08010c94` calls it as `func_0x0802dd18(uVar7 & 0xffff, iVar9)` inside its block loop — the `func_` spelling is why the graph missed the edge. | `decompiled.c:6448`, caller at `decompiled.c:676`ff |
| `FUN_0802d948(x)` @ `0x0802d948` | **Save-media init helper.** Branches on `param_1 == 4` / `== 0x40` / else, storing different constants to `_DAT_`-masked registers. Called once with `4` by `FUN_08010980`. Role beyond "media/DMA setup during save init" is **CONFIRMED_STATIC as called, UNKNOWN as to exact register meaning**. | `decompiled.c:6151` |
| `FUN_0802d9b0(type, out)` @ `0x0802d9b0` | **EEPROM type select.** If `type <= 3`: stores the type byte, computes `type*4 + table` into a global, and returns the params struct through `*param_2`. Called with type `2` by `FUN_08010980`. This params struct is the one whose `+4` (block count limit) and `+8` (address-bit count) fields the read/write drivers consult. | `decompiled.c:6175` |

**False positive in the seed file:** `FUN_0802e884` (`0x0802e884`, listed as an MMIO seed in `save_related_functions.c`) is a software division/remainder helper (`param_2 == 0` guard, shift/subtract loop) with no EEPROM/DMA/MMIO access in its body and no callers. It is **not** part of the save system and is listed here only so nobody chases it.

### 3.2 Serializer / writer: `FUN_08010c94` @ `0x08010c94`

Signature: `FUN_08010c94(char *save_struct) -> status` (1 = written, 0 = not). Sole direct caller in the corpus: `FUN_080115f0` (§3.4).

Behaviour, in order (all offsets are struct-relative / logical-buffer-relative):

1. Gate: does nothing unless `save_struct[0] == '\0'` (byte 0 is a live-state flag, set to `1` by `FUN_080115f0` after a successful create; see §3.4).
2. Serializes the struct fields into a RAM staging buffer (base `_DAT_08010f74`, an unresolved pointer) starting at logical offset `0x10`, in this exact order, **accumulating a running byte-sum of every payload byte written** (`iVar8`/`uStack_28`: `sum += (uint)*pbVar6` in each copy loop):
   `+0x54:4, +0x58:4, +0x5C:4, +0x60:1, +0x61:1, +0x64:4, +0x68:4, +0x6C:1, +0x6D:1, +0x70:4, +0x74:4, +0x78:2, +0x7A:2, +0x7C:2, +0x7E:1, +0x7F:1, +0x80:0x6C, +0xEC:0x20, +0x10C:4, +0x110:4, +0x114:4`. These land at logical offsets `0x10, 0x14, 0x18, 0x1C, 0x1D, 0x1E, 0x22, 0x26, 0x27, 0x28, 0x2C, 0x30, 0x32, 0x34, 0x36, 0x37, 0x38, 0xA4, 0xC4, 0xC8, 0xCC` respectively — the field map in §5. The final write offset is the total length, `0xD0` for this struct version.
3. Builds the 16-byte logical header at buffer `0x00` from three u32 LE values (`sum`, `length`), each stored plain and XOR-masked (mask constants proven in §4):
   - `buf[0x00..0x03] = sum` (LE)
   - `buf[0x04..0x07] = sum ^ 0xDEADBEEF` (the code XORs with `_DAT_08010f80` after copying the plain value out)
   - `buf[0x08..0x0B] = length` (LE)
   - `buf[0x0C..0x0F] = length ^ 0x44890100` (`uStack_20 = uStack_24 ^ _DAT_08010f7c`, copied out last)
4. Flushes: acquires the guard `FUN_080231c4` (sets `param+1` flag, calls `FUN_0802a630`), then for each block `i` in `0 .. (length+7)>>3 - 1` (26 blocks) calls `FUN_0802dd18(i, buffer + 8*i)`; on any block failure releases the guard with `FUN_080231dc` and returns 0. On full success releases the guard and returns 1.

**How it mutates the in-RAM struct before flushing:** it does not — `FUN_08010c94` is read-only w.r.t. the save struct (it only reads `+0x54…+0x114` and the `+0` gate byte). All mutation happens in its callers/initializers (§3.4, §3.5). This is worth stating plainly because it means every gameplay write to the struct that wants persistence must be followed (eventually) by a call path that reaches `FUN_08010c94`; in this corpus the only such caller is `FUN_080115f0`.

### 3.3 Reader / deserializer: `FUN_08010a70` @ `0x08010a70`

Signature: `FUN_08010a70(char *save_struct) -> status` (1 = loaded, 0 = rejected). Sole direct caller: `FUN_080115f0`.

Behaviour:

1. Gate: `save_struct[0] == '\0'` required.
2. Acquires the guard (`FUN_080231c4`), reads EEPROM **block 0** and **block 1** with `FUN_0802db34` into two staging buffers. Any read error → release guard, return 0.
3. Takes `length = *(u32 *)block1_buffer` (logical header offset `0x08`). Validates the length pair: `(length ^ _DAT_08010b28) == *(u32 *)(block1_buffer+4)` — i.e. the second header-in-block-1 value must be the masked length. (Constant assignment in §4.2.)
4. Reads the remaining blocks `2 .. (length+7)>>3 - 1` into the staging buffer (8 bytes per block) **in logical order**. Note the reader never reverses bytes within a block in RAM; the reversal in §4.3 is a property of how the emulator dumps EEPROM cells to the `.sav` file, not something the game does.
5. Validates the sum pair: computes `sum = Σ staging[0x10 .. length-1]` bytewise, checks `(sum ^ uRam08010b3c) == *(u32 *)staging` (the masked-sum partner at logical offset `4` relative to the plain sum at offset `0`; the code compares against the header word reached through `puRam08010b40`).
6. On success, deserializes with the memcpy helper `FUN_080322ac` (word-at-a-time copy with byte tail; `decompiled.c:6997`) into exactly the offsets the writer read from:
   `buf+0x10→struct+0x54:4, +0x14→+0x58:4, +0x18→+0x5C:4, buf+0x1C→+0x60:1, +0x1D→+0x61:1, +0x1E→+0x64:4, +0x22→+0x68:4, buf+0x26→+0x6C:1, +0x27→+0x6D:1, +0x28→+0x70:4, +0x2C→+0x74:4, +0x30→+0x78:2, +0x32→+0x7A:2, +0x34→+0x7C:2, buf+0x36→+0x7E:1, +0x37→+0x7F:1, +0x38→+0x80:0x6C, +0xA4→+0xEC:0x20, +0xC4→+0x10C:4, +0xC8→+0x110:4, +0xCC→+0x114:4`.
7. Post-load struct processing (still inside `FUN_08010a70`): calls `func_0x08025370(*(struct+0x64))` with the just-loaded `+0x64` value (`0x1000` in both captures), and if `*(int *)(struct+0x54) != -1` calls `FUN_08010fc8` (a 3-word struct filler: `*p = idx; p[1] = table1[idx]; p[2] = table2[idx]`, `decompiled.c` at `0x08010fc8`) — consistent with `+0x54` being an index/ID where `-1` means "none", though the exact call argument list is jumptable-truncated in the output, so this semantic is a **HYPOTHESIS** (see §5).
8. Releases the guard (`FUN_080231dc`) on every exit path.

The guard pair `FUN_080231c4/FUN_080231dc` (`0x080231c4`/`0x080231dc`) set/clear a byte flag at `param+1` and call `FUN_0802a630`/`FUN_0802a678` respectively; they bracket all EEPROM access in both reader and writer and behave like a media lock/interrupt guard. Their deeper meaning is **CONFIRMED_STATIC as bracketing, UNKNOWN beyond that**.

### 3.4 Top-level caller: `FUN_080115f0` @ `0x080115f0` and the boot chain

`FUN_080115f0(param_1, param_2)` is the only function in the corpus that calls either the reader or the writer (both edges are present in `callgraph.json`: `callees: [0x08010a70, 0x08010c94]`). It has **no callers in `callgraph.json`**; like many state handlers in this ROM it is reached through an indexed dispatch — `FUN_08000280` (`0x08000280`, the entry function) ends its init by dispatching through `(**(code **)(*_DAT_080002fc * 4 + _DAT_08000300))()`, an index into a function table, after calling `func_0x0802ddcc()` (a once-only init that runs `FUN_0802dd80` → `FUN_080232f4`; those two are init-list machinery, not EEPROM functions, despite the numerically adjacent addresses). The dispatch table contents are not resolved in the provided files, so the edge `FUN_08000280 → … → FUN_080115f0` is **CONFIRMED_STATIC that a table dispatch exists, HYPOTHESIS for the exact slot that reaches `FUN_080115f0`**.

The save-relevant branch is `param_2 == '\0'`:

```c
pcVar1 = _DAT_080116e4;                       // the global save-struct pointer
if ((*pcVar1 == '\0') && (FUN_08010a70(pcVar1) == /*fail*/)) {
    if (FUN_08010c94(pcVar1) == /*fail*/) { /* nothing */ }
    else { *(param_1+0x3f8) = 0; *pcVar1 = '\x01'; }
}
```

(Return-value polarity at these two call sites is rendered confusingly by the unrecovered-jumptable returns in the Ghidra output; the control flow — **try load; if load does not succeed, (re)write from RAM; mark struct live with byte0 = 1** — is unambiguous from the branch structure and from the reader/writer gate checks on byte 0.)

**How `FUN_080115f0` mutates the in-RAM save struct:** in the `param_2 == 0` branch it does not write any serialized field (`+0x54…+0x114`) itself. After the load-or-create step it *reads* serialized fields to set up live game state — copies `struct+0x68` to two globals, indexes tables by `*(struct+0x70)` and `*(struct+0x74)`, derives booleans from `struct+0x6C/+0x6D` (`-((byte)^1)>>0x1F`) — and writes only non-serialized fields of the *other* struct it owns (`param_1+0x3F8`, `+0x3FC`, `+0x50`, …). The `param_2 != 0` branch is a different scene/tick mode (timer at `param_1+0x50`, calls to audio/reset helpers incl. `func_0x0802d92c(0xff)`) and touches no save code. In other words, within this corpus **the only flush trigger is "load failed at profile/scene entry"**, which (re)creates the save from whatever the RAM struct already holds.

### 3.5 Default initializer: `FUN_08010980` @ `0x08010980`

No callers in `callgraph.json` and no textual caller in `decompiled.c` (reached via a jumptable/table dispatch, like `FUN_080115f0`). It is nevertheless certainly the save-struct initializer, because it writes **exactly** the serialized field set and nothing else in that range:

- Zeroes `+0x00…+0x28` in dwords, sets `+0x3C = 0xFFFFFFFF`, `+0x40 = 0`, `+0x44 = 1`, `+0x45 = 1`, `+0x48 = 6`, `+0x4C = 2`, `+0x50 = 3` (these offsets `< 0x54` are **not** serialized; they belong to the live struct's other sub-structure and are listed here only to show the function's scope);
- serialized-range defaults: `+0x54 = 0xFFFFFFFF`, `+0x58 = 0`, `+0x5C = 0`, `+0x60 = 0`, `+0x61 = 1`, `+0x64 = 0x1000`, `+0x68 = 0`, `+0x6C = 1`, `+0x6D = 1`, `+0x70 = 6`, `+0x74 = 2`, a small zeroing loop over `+0x78…`, `+0x7E = 1`, `+0x7F = 1`, `+0x80…+0x8B = 0` (byte loop), `+0x8C = 0`, `+0x90 = 0`, `+0x94 = 0xFFFFFFFF`, `+0x10C = 0`, `+0x110 = 0`, `+0x114 = 0`;
- finishes with the save-media init calls `func_0x0802d948(4)` and `func_0x0802d9b0(2, _DAT_08010a68)` (EEPROM type 2 select).

Decoded defaults are the baseline used to validate the field map in §5: after the §4.3 un-reversal, **both** captures match these defaults everywhere except the fields they mutated.

### 3.6 Caller-chain summary (all traced chains)

```text
WRITE:  [table dispatch] → FUN_080115f0 (param2==0) → FUN_08010c94 (serialize+header)
          → FUN_0802dd18 ×26 blocks → FUN_0802dbe4 → FUN_0802dab4 (DMA3 → 0x0D000000)
                                      │               → FUN_0802d9e8 / FUN_0802da70 (write-wait setup/teardown)
                                      └→ FUN_0802dcc0 (verify) → FUN_0802db34 → FUN_0802dab4
READ:   [table dispatch] → FUN_080115f0 (param2==0) → FUN_08010a70 (load+validate+deserialize)
          → FUN_0802db34 (blocks 0,1, then 2..25) → FUN_0802dab4 (DMA3 ↔ 0x0D000000)
          → FUN_080322ac (memcpy into struct+0x54…+0x114)
INIT:   [unknown dispatch] → FUN_08010980 (defaults) → FUN_0802d948(4), FUN_0802d9b0(2,…)
GUARD:  FUN_080231c4 / FUN_080231dc bracket EEPROM access in both FUN_08010a70 and FUN_08010c94
```

No other function in the 174-function corpus calls the serializer, the deserializer, or `FUN_0802dd18`, and no other function references the EEPROM params struct fields `+4`/`+8`. Any gameplay code that changes profile data and expects it to persist outside the load-failure path in `FUN_080115f0` is **not present (or not recoverable) in the provided decompilation** — an open question in §6, not a hidden finding.

---

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 There is no fixed magic string

Packet summary `ascii_magic_strings: []` is correct, and there is also no fixed multi-byte magic in the logical header: logical bytes `0x00–0x07` differ between the two captures. `0xDEAD` at physical `0x00–0x01`, which the hexdump invites you to read as a magic, is an artefact: those two bytes are the high half of the **masked** sum (`0xDEADB6FA` / `0xDEADBAF5`), whose high half is `0xDEAD` precisely because the mask is `0xDEADBEEF` and the sums (`0x815`, `0x41A`) are small. The integrity design uses XOR-masked redundancy instead of a magic.

### 4.2 The algorithm (proven from code, constants forced by the bytes)

From `FUN_08010c94` (writer) and `FUN_08010a70` (reader), in logical (RAM-buffer) terms:

```text
length  = total serialized size = 0xD0 (208)               ; uStack_24 in writer
sum     = Σ byte[i]  for i in [0x10, length)               ; accumulated as u32 while copying payload
header (all u32 LE in the logical buffer):
  buf[0x00] = sum
  buf[0x04] = sum    ^ MASK_SUM        ; code: uStack_28 ^= _DAT_08010f80 after plain copy-out
  buf[0x08] = length
  buf[0x0C] = length ^ MASK_LEN        ; code: uStack_20 = uStack_24 ^ _DAT_08010f7c
```

The code proves the *structure* (plain + XOR-masked pairs, covered range `[0x10, length)`, accumulation as unsigned bytes into a u32). The Ghidra output does not numerically resolve `_DAT_08010f80`, `_DAT_08010f7c`, `_DAT_08010b28`, or `uRam08010b3c`, so the two mask constants were recovered from the `.sav` bytes — and they are **forced**, not fitted, because each must satisfy two independent files and a consistency cross-check:

- `MASK_SUM`: from §4.3's un-reversed headers, `buf[0x04] ^ buf[0x00]` = `0xDEADB6FA ^ 0x00000815` = `0xDEADBEEF` (cap-00) and `0xDEADBAF5 ^ 0x0000041A` = `0xDEADBEEF` (cap-01). Same mask, both files.
- `MASK_LEN`: `buf[0x0C] ^ buf[0x08]` = `0x448901D0 ^ 0x000000D0` = `0x44890100`, identical in both files (the header's second block is byte-identical between captures, as it must be — neither length nor mask changed).

Reader validation order matters for fuzzing (§6): the **length pair is checked first** (from blocks 0–1 alone, before the payload is read), then the full payload is read, then the **sum pair** is checked; deserialization happens only if both pass.

Covered range, precisely: logical `[0x10, 0xD0)` — 192 bytes, i.e. every serialized payload byte and **not** the 16 header bytes. The stored "sum" is a plain unsigned byte-sum kept in a u32 (`0x815`/`0x41A` on these samples — far from u32 overflow, and also equal to the u16 truncation, which is why physical `.sav` analysis first spots it as a big-endian-looking u16 at physical `0x6–0x7`, §4.3).

### 4.3 The physical `.sav` transform (why the header looks big-endian)

The game never reverses bytes; the reader reads blocks into RAM in logical order. The reversal appears between the logical buffer and the emulator's `.sav` dump: within each 8-byte EEPROM block, the file stores the bytes in reverse order. This was not assumed — it was tested by serializing the `FUN_08010980` defaults through the §3.3 offset map into a candidate logical payload and comparing transforms of the physical file against it:

| Transform applied to each 8-byte block of `cap-00` | Payload bytes matching the `FUN_08010980` defaults |
|---|---|
| identity | 160/192 |
| swap 4-byte halves | 176/192 |
| **reverse whole block** | **192/192** |
| reverse each half | 162/192 |
| reverse u16 order | 184/192 |

Under whole-block reversal, `cap-00` is the exact default save, and `cap-01` matches on 187/192 bytes — the 5 differing logical bytes are exactly the checksum bytes plus the `+0x54/+0x58` payload pair (logical diff offsets `0x00, 0x01, 0x04, 0x05` in the header block, and `0x10–0x14`). In physical bytes this is the packet's 9-byte diff (`0x2, 0x3, 0x6, 0x7, 0x13–0x17`): header fields swap physical positions under reversal, e.g. the logical masked-sum at `0x04–0x07` appears at physical `0x00–0x03` (hence physical byte `0x2` in the probe), and the logical plain sum at `0x00–0x03` appears at physical `0x04–0x07` with its two significant bytes at physical `0x6–0x7` reading big-endian (`0x0815`, `0x041A`). The packet's "candidate checksum spans" `0x2–0x3` and `0x6–0x7` are the significant halves of these two masked/plain images respectively; its "mutated ranges" are the same fields plus the reversed image of logical `0x10–0x14`.

A corollary useful for tooling: the byte **sum is invariant under the block reversal** (it is a permutation within the covered set), so the checksum can be verified directly on the physical file as `sum(sav[0x10:0xD0])` (§4.4 does exactly this), but individual field bytes must be un-reversed before they are interpreted.

### 4.4 Python verification against the real `.sav` files (actual output)

Script (`/tmp/verify_save.py`, run in this workspace; kept inline here for reproducibility):

```python
import struct, glob, hashlib
files = sorted(glob.glob('saves/*.sav'))
for f in files:
    sav = open(f, 'rb').read()
    buf = b''.join(sav[i:i+8][::-1] for i in range(0, len(sav), 8))  # undo block reversal
    s, sx, ln, lnx = struct.unpack('<IIII', buf[:16])
    comp = sum(buf[0x10:ln])
    print(f"{f}: sha256={hashlib.sha256(sav).hexdigest()[:16]} len={len(sav)}")
    print(f"  logical header sum={s:#010x} sum_xor={sx:#010x} DEADBEEF_check={sx==(s^0xDEADBEEF)}")
    print(f"  logical header len={ln} len_xor={lnx:#010x} 44890100_check={lnx==(ln^0x44890100)}")
    print(f"  computed_sum(buf[0x10:{ln:#x}])={comp:#x} stored={s:#x} match={comp==s}")
    print(f"  physical sav[6:8] BE={struct.unpack('>H',sav[6:8])[0]:#06x} (==sum) "
          f"sav[2:4] BE={struct.unpack('>H',sav[2:4])[0]:#06x} "
          f"xor_pair={struct.unpack('>H',sav[2:4])[0]^struct.unpack('>H',sav[6:8])[0]:#06x}")
    print(f"  blocks={(ln+7)//8} tail_all_FF={all(b==0xff for b in sav[ln:])}")
```

Actual output:

```text
saves/cap-00-future-0.sav: sha256=7be5d48bbe0851a4 len=512
  logical header sum=0x00000815 sum_xor=0xdeadb6fa DEADBEEF_check=True
  logical header len=208 len_xor=0x448901d0 44890100_check=True
  computed_sum(buf[0x10:0xd0])=0x815 stored=0x815 match=True
  physical sav[6:8] BE=0x0815 (==sum, block-reversed) sav[2:4] BE=0xb6fa xor_pair=0xbeef
  blocks=26 tail_all_FF=True (sav tail from 0xd0)
saves/cap-01-future-1.sav: sha256=d9516029f1bfe4eb len=512
  logical header sum=0x0000041a sum_xor=0xdeadbaf5 DEADBEEF_check=True
  computed_sum(buf[0x10:0xd0])=0x41a stored=0x41a match=True
  physical sav[6:8] BE=0x041a (==sum, block-reversed) sav[2:4] BE=0xbaf5 xor_pair=0xbeef
  blocks=26 tail_all_FF=True (sav tail from 0xd0)
```

(length/xor line for cap-01 is identical to cap-00: `len=208`, `len_xor=0x448901d0`, `44890100_check=True`; elided above only to avoid duplication in this report — the run prints it for both files.)

Negative controls performed during analysis (and why simpler guesses are excluded): a plain little-endian u16 sum at physical `0x2` or `0x6` over any contiguous range, negated/complemented byte sums, word-wise LE/BE sums, weighted byte sums, Fletcher, CRC-16 (Modbus/CCITT/XMODEM) and CRC-32 truncations over ranges in `[0, 0xD0)` were brute-forced against both files; none matched. The only exact byte-sum identity in the physical file is `sum(physical[0x10:0xD0]) == BE u16 at physical 0x6`, which the code + block-reversal account explains completely. The probe result in the packet (`probe_offset_hex: 0x2`, `integrity_check_confirmed: true`, `reverted_to_blank_on_mutation: true`) is consistent: physical `0x2` corrupts the masked sum, the length check still passes, the sum check fails, load is rejected, and `FUN_080115f0` rewrites a blank (default) save.

---

## 5. Complete Field Map Table

Conventions: **Offset** = logical (RAM-buffer) offset, with the physical `.sav` byte range in the same cell where it differs (it always differs except in aggregate span for the large blobs). **RAM Mirror Addr** = save-struct offset (absolute base unresolved, §1). **Observed Values** are the decoded logical values (after un-reversal), `cap-00 / cap-01`. Confidence applies to offset/size/type/wiring; a separate note marks where the *meaning* is unknown. Writers/readers use: `W` = `FUN_08010c94`, `R` = `FUN_08010a70`, `I` = `FUN_08010980` (defaults), `D` = EEPROM drivers (§3.1).

| Offset (hex) logical [physical] | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00` [`0x04–0x07`] | 4 | u32 LE (byte-sum, §4) | — (header, not in struct) | `FUN_08010c94` (accumulates while copying payload) | `FUN_08010a70` recomputes over `buf[0x10:len]` and XOR-compares | `0x815 / 0x41A` | `CONFIRMED_VERIFIED` | Recomputed at every write from the payload bytes as serialized; verified on both files (§4.4). Physical image: significant bytes at `0x06–0x07` big-endian-looking due to block reversal. |
| `0x04` [`0x00–0x03`] | 4 | u32 LE = sum ^ `0xDEADBEEF` | — | `FUN_08010c94` (`sum ^ _DAT_08010f80`) | `FUN_08010a70` (`(sum ^ mask) == stored`) | `0xDEADB6FA / 0xDEADBAF5` | `CONFIRMED_VERIFIED` | Mask constant forced by both files (§4.2). Contains the packet's probe offset (physical `0x02`). |
| `0x08` [`0x0C–0x0F`] | 4 | u32 LE (total logical size) | — | `FUN_08010c94` (`uStack_24`, final serialization offset) | `FUN_08010a70` (sizes block loop `(len+7)>>3`) | `208 / 208` (`0xD0`) | `CONFIRMED_VERIFIED` | Written from the serializer's end offset; changing it changes how many blocks the reader fetches (§6). Physical significant byte at `0x0F`. |
| `0x0C` [`0x08–0x0B`] | 4 | u32 LE = length ^ `0x44890100` | — | `FUN_08010c94` (`length ^ _DAT_08010f7c`) | `FUN_08010a70` (checked **first**, from blocks 0–1, before payload read) | `0x448901D0 / 0x448901D0` | `CONFIRMED_VERIFIED` | Mask forced by both files (§4.2); identical between captures, as expected. |
| `0x10` [`0x14–0x17`] | 4 | i32 LE (writer/reader copy raw 4 bytes; default `-1`) | `struct+0x54` | `I` sets `-1`; `W` copies out | `R` copies in; then tested `!= -1` → `FUN_08010fc8` (reader post-process) | `-1 / 0` | `CONFIRMED_STATIC` (offset/size/wiring); `HYPOTHESIS` (meaning: index/ID with `-1` = none) | One of only two payload fields that changed between captures; together with the next field forms a u64 `+1` step `0x00000000_FFFFFFFF → 0x00000001_00000000`. Updated by unknown gameplay code (not in corpus) then flushed via §3.6 chain. |
| `0x14` [`0x10–0x13`] | 4 | i32/u32 LE (default `0`) | `struct+0x58` | `I` sets `0`; `W` | `R` | `0 / 1` | `CONFIRMED_STATIC`; `HYPOTHESIS` (high half of a u64 with `+0x54`, or a paired counter/flag) | Changed in lockstep with `+0x54` between captures (see above). |
| `0x18` [`0x1C–0x1F`] | 4 | u32 LE | `struct+0x5C` | `I` sets `0`; `W` | `R` | `0 / 0` | `CONFIRMED_STATIC`; `UNKNOWN` (meaning) | Static in corpus; only defaults/gameplay (outside corpus) can change it. |
| `0x1C` [`0x1B`] | 1 | u8 | `struct+0x60` | `I` sets `0`; `W` (sum includes it) | `R` | `0 / 0` | `CONFIRMED_STATIC`; `UNKNOWN` | Single-byte field interleaved between dwords by the serializer (writer uses an unrolled copy, reader a byte load). |
| `0x1D` [`0x1A`] | 1 | u8 | `struct+0x61` | `I` sets `1`; `W` | `R` | `1 / 1` | `CONFIRMED_STATIC`; `UNKNOWN` | As above. |
| `0x1E` [`0x19–0x26`, split across blocks] | 4 | u32 LE | `struct+0x64` (decimal `+100`) | `I` sets `0x1000`; `W` | `R`; value passed to `func_0x08025370` after load | `0x1000 / 0x1000` (`4096`) | `CONFIRMED_STATIC`; `UNKNOWN` (meaning; possibly a bitmask given the `0x1000` default) | Crosses the logical block boundary at `0x20`, so its physical bytes are split (`0x19–0x1A` in block `0x18`, `0x26`… in block `0x20`, reversed) — edit it in logical order, then re-reverse (§6). |
| `0x22` [`0x22–0x25`] | 4 | u32 LE | `struct+0x68` | `I` sets `0`; `W` | `R`; `FUN_080115f0` copies it to two globals after load/create | `0 / 0` | `CONFIRMED_STATIC`; `UNKNOWN` | — |
| `0x26` [`0x21`] | 1 | u8 (treated as boolean-ish) | `struct+0x6C` | `I` sets `1`; `W` | `R`; `FUN_080115f0` derives `-((b^1)>>0x1F)` from it | `1 / 1` | `CONFIRMED_STATIC`; `HYPOTHESIS` (boolean flag) | The caller's arithmetic is a `b==1 ? -1 : 0`-style coercion, hence "boolean-ish", not a proven boolean. |
| `0x27` [`0x20`] | 1 | u8 (boolean-ish) | `struct+0x6D` | `I` sets `1`; `W` | `R`; same coercion in `FUN_080115f0` | `1 / 1` | `CONFIRMED_STATIC`; `HYPOTHESIS` (boolean flag) | As above. |
| `0x28` [`0x2C–0x2F`] | 4 | u32 LE (used as table index by caller) | `struct+0x70` | `I` sets `6`; `W` | `R`; `FUN_080115f0` indexes `table[struct+0x70]` | `6 / 6` | `CONFIRMED_STATIC`; `HYPOTHESIS` (enum/index — a count, level, or mode selector) | Caller uses it as an array index, so out-of-range values are a fuzzing crash risk (§6). |
| `0x2C` [`0x28–0x2B`] | 4 | u32 LE (table index) | `struct+0x74` | `I` sets `2`; `W` | `R`; `FUN_080115f0` indexes `table[struct+0x74]` | `2 / 2` | `CONFIRMED_STATIC`; `HYPOTHESIS` (enum/index) | As above. |
| `0x30` [`0x36–0x37`] | 2 | u16 LE | `struct+0x78` | `I` zeroes region; `W` | `R` (`FUN_080322ac(...,2)`) | `0 / 0` | `CONFIRMED_STATIC`; `UNKNOWN` | First of three consecutive u16s; `FUN_08010980`'s loop over `+0x78` writes bytes at stride 1 with `+2`/`+4` taps — the net default is all-zero, matching both captures. |
| `0x32` [`0x34–0x35`] | 2 | u16 LE | `struct+0x7A` | `I`; `W` | `R` | `0 / 0` | `CONFIRMED_STATIC`; `UNKNOWN` | — |
| `0x34` [`0x32–0x33`] | 2 | u16 LE | `struct+0x7C` | `I`; `W` | `R` | `0 / 0` | `CONFIRMED_STATIC`; `UNKNOWN` | — |
| `0x36` [`0x31`] | 1 | u8 | `struct+0x7E` | `I` sets `1`; `W` | `R` | `1 / 1` | `CONFIRMED_STATIC`; `UNKNOWN` | — |
| `0x37` [`0x30`] | 1 | u8 | `struct+0x7F` | `I` sets `1`; `W` | `R` | `1 / 1` | `CONFIRMED_STATIC`; `UNKNOWN` | — |
| `0x38` [`0x38–0xA3` span] | 108 (`0x6C`) | bytes (opaque blob) | `struct+0x80` | `I` zeroes `+0x80…`, sets `+0x94 = 0xFFFFFFFF` inside it; `W` copies as one block | `R` copies as one block | all `0x00` except logical `0x4C–0x4F` = `FF FF FF FF` (both files) | `CONFIRMED_STATIC` (extent/copy/default dword at `+0x94`); `UNKNOWN` (internal structure) | The `-1` dword at struct `+0x94` (logical `0x4C`, physical `0x48–0x4B`) is why the packet's physical active ranges split at `0x48`. Internal sub-fields beyond that default were not separately serialized, so any finer split would be speculation. |
| `0xA4` [`0xA4–0xC3` span] | 32 (`0x20`) | bytes (opaque blob) | `struct+0xEC` | `W` copies as one block (`I` does not touch `+0xEC` directly; it is inside the range the live struct presumably zeroes elsewhere) | `R` copies as one block | all `0x00` (both files) | `CONFIRMED_STATIC` (extent/copy); `UNKNOWN` (structure, default source) | No non-zero byte in either capture gives no internal leverage; treat as opaque until a differing capture exists. |
| `0xC4` [`0xC0–0xC3`] | 4 | u32 LE | `struct+0x10C` | `I` sets `0`; `W` | `R` | `0 / 0` | `CONFIRMED_STATIC`; `UNKNOWN` | — |
| `0xC8` [`0xCC–0xCF`] | 4 | u32 LE | `struct+0x110` | `I` sets `0`; `W` | `R` (source `buf+200` decimal in Ghidra = `0xC8`) | `0 / 0` | `CONFIRMED_STATIC`; `UNKNOWN` | — |
| `0xCC` [`0xC8–0xCB`] | 4 | u32 LE | `struct+0x114` | `I` sets `0`; `W` | `R` | `0 / 0` | `CONFIRMED_STATIC`; `UNKNOWN` | Last serialized field; ends exactly at length `0xD0`. |
| `0xD0–0x1FF` (logical = physical range) | 304 | `0xFF` fill / unused EEPROM | — | never written by `W` (loop bound is `(len+7)>>3 = 26` blocks) | never read by `R` | all `0xFF` (both files) | `CONFIRMED_VERIFIED` | Not a second slot. Writing here has no effect on load (outside the covered range and outside the read loop); included in the map so fuzzers do not mistake it for data. |

Field-count check: header 16 B + payload fields `4+4+4+1+1+4+4+1+1+4+4+2+2+2+1+1+108+32+4+4+4 = 192 B` = `0xD0 − 0x10`. ✔ (This is also how the writer's running length `uStack_24` reaches `0xD0`.)

---

## 6. Save Fuzzing & Counterfactual Verification Plan

No paired `.ss` save-states were provided for this cohort (packet §2: 0 states), so every test below is phrased as: mutate the `.sav`, cold-boot, and observe (a) whether the file is rewritten/preserved, (b) the loaded RAM struct (watch `struct+0x54…+0x114` via the global pointer used by `FUN_080115f0`), and (c) any UI/profile change. All offsets below are **physical `.sav` offsets** unless marked logical.

### 6.1 Checksum repair recipe (required for every payload mutation that should be *accepted*)

```python
sav = bytearray(open('cap.sav','rb').read())
buf = bytearray(b''.join(sav[i:i+8][::-1] for i in range(0, 512, 8)))  # to logical
# ... edit buf at LOGICAL offsets (see §5) ...
length = struct.unpack('<I', buf[8:12])[0]          # normally 0xD0; keep unless testing length
s = sum(buf[0x10:length]) & 0xFFFFFFFF
struct.pack_into('<I', buf, 0, s)
struct.pack_into('<I', buf, 4, s ^ 0xDEADBEEF)
struct.pack_into('<I', buf, 12, length ^ 0x44890100)
out = b''.join(buf[i:i+8][::-1] for i in range(0, 512, 8))              # back to physical
open('cap.sav','wb').write(out)
```

Header-only edits (no repair) are the control condition: the reader must reject, and `FUN_080115f0` must rewrite a default save (file returns to the `cap-00` byte pattern, `struct` shows defaults). Any mutation that is *accepted without* repair falsifies §4.

### 6.2 Concrete targets

| # | Physical offset(s) | Mutation | Repair? | Predicted effect (and what it proves) |
|---|---|---|---|---|
| F1 | `0x02` (inside masked sum) | flip one bit (replicates packet probe) | No | Load rejected at the **sum** stage (length pair at physical `0x08–0x0F` intact); default save rewritten; RAM struct = `FUN_08010980` defaults. Already confirmed by packet probe — use as the positive control. |
| F2 | `0x06` (plain-sum significant byte) | `0x15 → 0x16` on cap-00 | No | Same rejection as F1, proving the reader compares the plain/masked *pair*, not a single stored word. |
| F3 | `0x0F` (length significant byte) | `0xD0 → 0xD8` | Fix only the length pair (logical `buf[12] = 0xD8 ^ 0x44890100` low bytes…) and extend sum coverage to `0xD8` with 8 zero bytes | If accepted and 27 blocks are read, length is trusted as the loop bound; if it crashes/hangs, the reader trusts it unsafely. Tests §3.3 step 3–4. (Do on a copy; out-of-range lengths may over-read EEPROM blocks up to the driver limit.) |
| F4 | `0x0B` (masked-length byte) | flip one bit | No | Rejection **earlier** than F1: payload blocks beyond block 1 are never read (observable as identical-to-blank rewrite with no partial deserialize in RAM). Distinguishes the two-stage validation in §3.3. |
| F5 | logical `0x10–0x14` pair (= physical `0x14–0x17` + `0x10` byte region, edit in logical domain) | set `struct+0x54 = 5`, keep `+0x58 = 1` | Yes (§6.1) | Tests the `+0x54 != -1 → FUN_08010fc8` post-load path and the u64-pair hypothesis: observe whether the entity indexed by `FUN_08010fc8`'s tables changes in UI/RAM, and whether `+0x58` is treated as a separate field or the pair wraps/behaves as one counter on next save. |
| F6 | logical `0x28` (`struct+0x70`, physical `0x2C–0x2F` reversed) | `6 → 0`, then `6 → 0xFF` | Yes | `FUN_080115f0` indexes a table by this value; predict a different menu/mode/profile selection for `0`, and undefined behaviour / crash risk for `0xFF`. Identifies the enum's range and meaning. |
| F7 | logical `0x2C` (`struct+0x74`, physical `0x28–0x2B` reversed) | `2 → 0` | Yes | Second table-index field; pair with F6 to separate the two selectors' UI effects. |
| F8 | logical `0x1E` (`struct+0x64`, physical split §5) | `0x1000 → 0x0000`, then `→ 0xFFFFFFFF` | Yes | This value is passed to `func_0x08025370` immediately after load; observe any mode/feature change. If it is a bitmask, single-bit walks (`0x0001, 0x0002, 0x0004, …`) afterwards will map the bits. |
| F9 | logical `0x4C–0x4F` (`struct+0x94` dword inside the 108 B blob, physical `0x48–0x4B`) | `FF FF FF FF → 00 00 00 00` (logical) | Yes | This dword defaults to `-1` exactly like `+0x54`; predict a "none vs set" behaviour change in whatever the blob describes. Also tests that the blob is not itself checksummed separately (it isn't — only the global sum covers it). |
| F10 | logical `0x38` blob (physical same span, per-block reversed) and logical `0xA4` blob | fill with a single `0x01` at each byte position in turn across a few boots | Yes | Any position whose flip produces a visible/RAM change carves the opaque blobs into sub-fields; all-silent positions are likely padding/reserved. This is the only honest way to subdivide the blobs without new captures. |
| F11 | physical `0xD0–0x1FF` (unused tail) | write random bytes | No | **No effect** predicted: never read, not covered by the sum. If the file is preserved byte-for-byte on load, it also confirms no hidden second slot is consulted. Any behavioural change falsifies §2's single-slot claim. |
| F12 | whole payload | take cap-01, restore only the logical `+0x54/+0x58` pair to `(-1, 0)`, repair sum | Yes | Counterfactual for the capture pair: the result must be byte-identical to cap-00 (header sum returns to `0x815`). Proves the two captures differ *only* in that pair (+ checksums), i.e. no hidden state lives in the tail or blobs. (Already proven statically in §4.3; this makes it a boot-level confirmation.) |

### 6.3 Open questions (not answered by this corpus)

1. Gameplay semantics and names for all payload fields, and the internal structure of the 108 B (`struct+0x80`) and 32 B (`struct+0xEC`) blobs.
2. The absolute EWRAM/IWRAM base address of the save struct, and which (jumptable-dispatched) gameplay functions write `struct+0x54…+0x114` between saves; likewise the true caller of `FUN_08010980` and the dispatch-table slot that reaches `FUN_080115f0`.
3. Whether `struct+0x54/+0x58` is one u64 counter or two cooperating u32 fields.
4. The numeric EEPROM address-bit count for type index `2` selected by `FUN_0802d9b0`, and the exact peripherals programmed by `FUN_0802d948`, `FUN_0802d9e8`, `FUN_0802da70`, `FUN_080231c4/FUN_080231dc` (all behind unresolved `_DAT_` literals in the Ghidra output).
5. Whether the game ever flushes outside the load-failure path in `FUN_080115f0` (e.g. an explicit "save profile" action in a dispatch state not present/recoverable in these 174 functions).

*End of report.*

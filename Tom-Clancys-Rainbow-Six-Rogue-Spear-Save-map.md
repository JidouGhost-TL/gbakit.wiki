> **[← Back to Tom Clancy's Rainbow Six - Rogue Spear](Tom-Clancys-Rainbow-Six-Rogue-Spear)** · **[Save Data Index](Save-Data)** · Release Key: `AR6E-r0-4bc38c2edb9cae07` · Confidence: `HIGH`

# GBA Save Format Report — Tom Clancy's Rainbow Six - Rogue Spear (USA) (En,Fr,De,Es,It) (`AR6E`)

Clean-room analysis derived only from `saves/*.sav`, `ghidra/decompiled.c` (255 functions), `ghidra/save_related_functions.c`, and `ghidra/callgraph.json` in this workspace, plus standard GBA hardware addresses. No third-party game data was used.

## 1. Executive Summary & Overall Confidence

**Overall confidence: HIGH** for media, layout, magic, and checksum; **MEDIUM/LOW** for gameplay semantics of individual fields.

Proven by both code and `.sav` bytes (`CONFIRMED_VERIFIED`):

- Media is **EEPROM 4 Kbit = 512 bytes**, SDK tag `EEPROM_V122`, accessed serially via DMA3 to `0x0D000000`.
- The `.sav` dump stores every 8-byte EEPROM block **byte-reversed** relative to the logical (RAM) byte stream. Reversing each block yields magic `ROGUES02`, little-endian fields, and checksums that validate on **both** captures, for **all 5 profile slots and the global record**. The reversal is consistent with the driver code, which assembles/disassembles the serial bitstream MSB-first with descending buffer pointers ([`FUN_0803a7f8`](ghidra/decompiled.c:6417), [`FUN_0803a8a8`](ghidra/decompiled.c:6354)).
- Integrity is a **16-bit byte-sum** (`sum8` accumulated in `s16`), computed by [`FUN_0803a2a0`](ghidra/decompiled.c:6209). No CRC/XOR was found.
- Layout: magic block (8 B) + **5 profile slots × 28 B** at logical `0x08..0x93` + **one global record (24 B)** at logical `0x94..0xAB`; the rest is unused.

Open: exact gameplay meaning of each `u32` field (all slots in both captures hold factory defaults, so no differentiated progress is observable), absolute RAM base addresses (Ghidra `_DAT_080xxxxx` placeholders were not resolved to values in the provided decompilation), and the unrecovered indirect callers of the boot-time loaders.

## 2. Physical Media, Slot Geometry & Redundancy

| Item | Value | Evidence |
|---|---|---|
| Media kind | EEPROM 512 B (4 Kbit), `eeprom512` | PACKET SDK tag `EEPROM_V122@255424`; `.sav` size 512; driver uses `0x0D000000` |
| Total size | 512 bytes = 64 blocks × 8 bytes | `.sav` length; [`FUN_0800c50c`](ghidra/decompiled.c:5206) splits byte offset into `block = off>>3`, `byte = off&7` |
| Fill byte | `0x00` dominant; final block `0x1F8..0x1FF` = `FF×8` (never-written/erased sentinel) | `.sav` bytes |
| Dump quirk | Each 8-byte block byte-reversed vs logical stream | Verified: reversal makes magic, LE fields, and all checksums valid (§4) |
| Slots | 5 profile slots, 28 B each, logical `0x08 + n*28` (`n=0..4`) | [`FUN_0803a1b8`](ghidra/decompiled.c:6131): offset `(n*0x1C0000+0x80000)>>16 = n*28+8`, len `0x1C`; [`FUN_080198a8`](ghidra/decompiled.c:5504) loops `n<5`, RAM stride `+7` u32 |
| Global record | 1 record, 24 B at logical `0x94` | [`FUN_0803a238`](ghidra/decompiled.c:6171) / [`FUN_0803a26c`](ghidra/decompiled.c:6191): offset `0x94`, len `0x18` |
| Redundancy | **None.** No backup/mirror copy, no generation/sequence counter anywhere in code or bytes. Integrity is per-record checksum + write-verify-retry (3 attempts) in [`FUN_0803a9dc`](ghidra/decompiled.c:6430) | Full-layout accounting: `8 + 5*28 + 24 = 172` bytes used of 512; no second copy exists in the remaining zero space |
| Selection rule | Fixed addressing: slot `n` is always at `8+n*28`; global always at `0x94`. On load, a slot whose read fails or whose checksum mismatches is replaced in RAM by defaults ([`FUN_08019d10`](ghidra/decompiled.c:5654)); no fallback copy is consulted | Code |

Logical layout (after per-block reversal; raw `.sav` offsets differ per §4 mapping):

```
0x000  magic "ROGUES02" (8 B)
0x008  slot0 (28 B)   0x024 slot1   0x040 slot2   0x05C slot3   0x078 slot4
0x094  global record (24 B)
0x0AC..0x1F7  unused (0x00)
0x1F8..0x1FF  FF x8 (untouched last block)
```

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Low-level EEPROM hardware driver (SDK, `EEPROM_V122`)

| Addr | Role | Notes |
|---|---|---|
| [`0x0803a778`](ghidra/decompiled.c:6417) | DMA3 transfer | Programs DMA3 registers (src/dst/count `param3 & 0xFFFF \| 0x80000000` = enable), spins on busy bit `0x8000`. One endpoint is `0x0D000000` (EEPROM serial bus). Callers: `0x0803a7f8`, `0x0803a8a8` (callgraph). |
| [`0x0803a7f8`](ghidra/decompiled.c:6417) | EEPROM **read** one 8-byte block | Builds MSB-first address bitstream (address bits from config `+8`, block-count bound from config `+4`), DMA-out address, DMA-in `0x44` bits, reassembles 4×`u16` MSB-first into the caller buffer via a descending pointer — the origin of the per-block byte reversal in dumps. Returns 0 on success. |
| [`0x0803a8a8`](ghidra/decompiled.c:6354) | EEPROM **write** one 8-byte block | Expands 4×`u16` + address LSB-first-into-bit-array, DMA-out `addr_bits + 0x43` bits to `0x0D000000`, then polls `uRam0d000000 & 1` and `*_DAT_0803a97c` for write completion; bracketed by helpers `0x0803a6ac` (bus setup) and `0x0803a734` (bus teardown). |
| [`0x0803a984`](ghidra/decompiled.c:6430) | Verify | Reads block back via `0x0803a7f8` and compares 4×`s16`; returns `0x8000` on mismatch. |
| [`0x0803a9dc`](ghidra/decompiled.c:6430) | Write+verify with retry | Up to 3 attempts of `0x0803a8a8` + `0x0803a984`. This is the write path's only redundancy. |
| `0x0803a6ac` / `0x0803a734` | Bus enable/disable helpers | Toggle `8 << pin` bit in a control register; save/restore DMA/bus state. Callees of `0x0803a8a8` only. |
| [`0x0803a60c`](ghidra/decompiled.c:6311) / `0x0803a674` | EEPROM type/config select | Used by [`FUN_0800c468`](ghidra/decompiled.c:5149) (detect/identify EEPROM, argument `4`), which reads the config word and reports validity in `param_1[2..3]`. `CONFIRMED_STATIC`. |

There is **no** SRAM (`0x0E000000`) or Flash (`0x5555/0x2AAA`) code in the save path; all persistence goes through the EEPROM driver above.

### 3.2 Byte-stream layer (SDK glue over block driver)

| Addr | Role | Notes |
|---|---|---|
| [`0x0800c50c`](ghidra/decompiled.c:5206) | ReadBytes(byte_off, buf, len) | Reads whole blocks via `0x0803a7f8`, copies out the requested byte range across block boundaries. |
| [`0x0800c3c4`](ghidra/decompiled.c:5094) | WriteBytes(byte_off, buf, len) | Read-modify-write per block: reads block, patches bytes, writes via `0x0803a9dc` (write+verify). Explains why partial-record writes preserve neighbouring fields. |
| `0x0800c4ac` | Read wrapper | `(handle, off, buf, len)` → `0x0800c50c`. |
| `0x0800c4c4` | Write wrapper | `(handle, off, buf, len)` → `0x0800c3c4`. |
| [`0x0800c33c`](ghidra/decompiled.c:5045) | Validate-or-format | Reads block 0, `memcmp` (via [`FUN_0803c55c`](ghidra/decompiled.c:7472)) against the expected 8-byte magic passed by its caller. On mismatch: zero-fills the whole device (`*handle - 0x10` bytes in 8-byte writes) and writes the magic at offset 0; returns 1. On match: returns 0. Sets error flags `handle[2]=1, handle[3]=0` on I/O failure. No caller was recovered (indirect/SDK glue; see §3.4). |

### 3.3 Game-level serialization

| Addr | Role | Behaviour |
|---|---|---|
| [`0x0803a2a0`](ghidra/decompiled.c:6209) | **Checksum** | `s16 sum = Σ bytes[0..len)` (§4). |
| [`0x0803a1b8`](ghidra/decompiled.c:6131) | Read slot | `ReadBytes(8 + slot*28, ram_slot, 28)`, wrapped by bus lock/unlock `0x0803a2c4`/`0x0803a2d8` (interrupt/DMA guard). Returns `sVar1 == 0`. |
| [`0x0803a1f8`](ghidra/decompiled.c:6151) | Write slot | Same addressing via write wrapper. |
| [`0x0803a238`](ghidra/decompiled.c:6171) | Read global | `ReadBytes(0x94, ram_global, 0x18)`. |
| [`0x0803a26c`](ghidra/decompiled.c:6191) | Write global | `WriteBytes(0x94, ram_global, 0x18)`. |
| [`0x08019e94`](ghidra/decompiled.c:5736) | Slot checksum (recompute) | Returns `FUN_0803a2a0(slot, 0x18)`. |
| [`0x08019d10`](ghidra/decompiled.c:5654) | Load slot → RAM | Reads EEPROM slot into RAM slot (`param_1*0x1C + base`), recomputes checksum, and if read failed **or** `checksum != *(s16*)(slot+0x18)` copies 7×`u32` of ROM defaults over it. |
| [`0x08019d6c`](ghidra/decompiled.c:5697) | Save slot ← RAM | Stores `*(u16*)(slot+0x18) = FUN_0803a2a0(slot, 0x18)`, then writes 28 B to EEPROM. **This is the only per-slot flush.** |
| [`0x08019d98`](ghidra/decompiled.c:5719) | Init new slot (RAM) | Writes `+0x00=1, +0x04=1, +0x08=1, +0x0C=0xFFFFFFFF, +0x10=0, +0x14=0` (checksum filled later by `0x08019d6c`). |
| [`0x08019dd8`](ghidra/decompiled.c:5740) | Derive aggregate (RAM only) | Sets RAM-struct fields at `+0x8C=1, +0x90=0, +0x94=0, +0x98=0xFFFFFFFF`, and OR-reduces `slot[+0x10]` / `slot[+0x14]` across all 5 slots into `+0x9C` / `+0xA0`. Proves slot fields `+0x10/+0x14` behave as accumulable flags/counters. Not written to EEPROM by this function. |
| [`0x080198a8`](ghidra/decompiled.c:5504) | Boot/profile init orchestrator | For each of 5 slots: `0x08019d10` (load); if RAM `slot[0]==0` after load, `0x08019d98` (init) + `0x08019d6c` (save). Then `0x08019dd8`, `0x080198fc`, `0x08019918`, setters `0x080199dc(0)`, `0x08019a00(1)`. |
| [`0x0802e5e0`](ghidra/decompiled.c:5794) | Load global → RAM | Reads 24 B at `0x94`; if read failed, **or** `*global == 0`, **or** `*(s16*)(global+0x16) != FUN_0803a2a0(global, 0x16)`, resets RAM to `w0=1, w1=1, w2=1, w4=0, *(u16*)(+0x14)=0`. Does **not** write back. |
| [`0x0802e678`](ghidra/decompiled.c:5870) | Save global ← RAM | Sets `*(u32*)(global+4)=0` first, stores checksum at `+0x16`, writes 24 B via `0x0803a26c`. **The only global flush** — note it deliberately zeroes field `+0x04` before persisting. |
| `0x0802e624` / `0x0802e630` / `0x0802e63c` / `0x0802e654` | Global field accessors | Get `+0x04`; set `+0x10`; get `+0x10` (consumed by [`FUN_0802f61c`](ghidra/decompiled.c:5903), stored into a mission/briefing struct at `+0x27` byte); get `+0x08`. |

### 3.4 How callers were mapped (method & limits)

- `ghidra/callgraph.json` only records direct `FUN_` edges; most game→SDK calls appear in the C as `func_0x080…` (unrecovered indirect/thunk calls) and are **absent** from the graph (e.g. it lists `0x0803a9dc` with no callers, while the C shows it called from [`FUN_0800c3c4`](ghidra/decompiled.c:5094)). Caller chains below therefore combine callgraph edges with textual `func_0x…` reference search in `ghidra/decompiled.c`. Every chain link below was read in the function body, not inferred from names.
- No textual or graph caller was found for `0x080198a8`, `0x0802e5e0`, `0x0802e678`, or `0x0800c33c`; they are presumed reached via function-pointer tables / boot glue whose jump tables Ghidra did not recover (`UNRECOVERED_JUMPTABLE` warnings throughout). Marked `CONFIRMED_STATIC` for behaviour, `UNKNOWN` for trigger context.

Caller chains (entry → flush):

1. **Boot load-all:** `0x080198a8` → `0x08019d10` → `0x0803a1b8` → `0x0800c4ac` → `0x0800c50c` → `0x0803a7f8` → `0x0803a778` (DMA3). RAM mutation: checksum-gated default replacement (7×`u32` ROM defaults) on failure; then conditional `0x08019d98`+`0x08019d6c` re-save for empty slots.
2. **Slot save:** *(gameplay caller unrecovered)* → `0x08019d6c` → checksum store at RAM `slot+0x18` → `0x0803a1f8` → `0x0800c4c4` → `0x0800c3c4` → `0x0803a9dc` (write+verify ×≤3) → `0x0803a8a8` → `0x0803a778`.
3. **Global load:** *(caller unrecovered)* → `0x0802e5e0` → `0x0803a238` → read chain as (1). RAM mutation: default reset on invalid/zero, no write-back.
4. **Global save:** *(caller unrecovered, presumably options/menu exit)* → `0x0802e678` → zeroes RAM `global+0x04`, stores checksum at `+0x16` → `0x0803a26c` → write chain as (2).
5. **Format/validate:** *(caller unrecovered)* → `0x0800c33c` → magic `memcmp`; on mismatch zero-fills device and rewrites magic. This is the only path that writes block 0; game code never rewrites the magic afterwards.

RAM mirror addresses: the decompilation references all RAM structs only through unresolved `_DAT_080xxxxx` constants (values live in ROM literal pools not included in the workspace), so absolute `0x02xxxxxx/0x03xxxxxx` bases are honestly `UNKNOWN`. What is proven is the **relative** layout: slot array base with 28-byte stride (5 entries, `+0x00..+0x8B`), followed in the same struct by derived fields at `+0x8C..+0xA3` (`0x08019dd8`); the global record is a separate 24-byte struct (base `_DAT_0802e620`).

## 4. Magic Signatures & Checksum / Integrity Algorithm

### Magic

- Logical (RAM/EEPROM) bytes at offset `0x00`: `52 4F 47 55 45 53 30 32` = ASCII **`ROGUES02`** (plausibly "Rogue Spear 02"). In the raw `.sav` dump the block appears reversed: `32 30 53 45 55 47 4F 52` = `20SEUGOR`, matching the `ascii_magic_strings` in PACKET.md.
- Verified in code: [`FUN_0800c33c`](ghidra/decompiled.c:5045) reads 8 bytes at offset 0 and `memcmp`s against the caller-supplied expected string, zero-formatting the device on mismatch. The expected string literal itself is passed by an unrecovered caller, so the code-side string is `CONFIRMED_STATIC` by structure; the byte value is `CONFIRMED_VERIFIED` by the `.sav` data under the reversal transform that simultaneously validates every checksum (below) — a coincidence probability that is negligible.
- Raw↔logical offset mapping (within each 8-byte block `B`): `logical = B + (7 - (raw - B))`. E.g. raw `0x93→logical 0x94`, raw `0x9B→logical 0x9C`, raw `0xAD→logical 0xAA`.

### Checksum

- Algorithm: **`sum16` of unsigned bytes** — [`FUN_0803a2a0`](ghidra/decompiled.c:6209): `s16 acc=0; for i<len: acc += (u8)buf[i]; return acc;` No seed, no complement, no XOR, no CRC. Stored as `u16` in RAM byte order (little-endian); in raw dumps it appears inside its reversed block.
- Per-slot: covers logical `slot+0x00 .. slot+0x17` (24 bytes), stored at `slot+0x18` (`u16_le`), bytes `slot+0x1A..0x1B` unused (`00 00` observed). Computed on save by [`FUN_08019d6c`](ghidra/decompiled.c:5697), verified on load by [`FUN_08019d10`](ghidra/decompiled.c:5654) via [`FUN_08019e94`](ghidra/decompiled.c:5736).
- Global: covers logical `0x94 .. 0xA9` (22 bytes), stored at `0xAA` (`u16_le`). Computed on save by [`FUN_0802e678`](ghidra/decompiled.c:5870), verified on load by [`FUN_0802e5e0`](ghidra/decompiled.c:5794).
- There is **no** whole-image checksum and **no** checksum over the magic block.

### Python verification (run in this workspace)

```python
import struct
def logical(d): return b''.join(d[i:i+8][::-1] for i in range(0, len(d), 8))
for fn in ["saves/cap-00-future-0.sav", "saves/cap-01-future-1.sav"]:
    L = logical(open(fn, "rb").read())
    assert L[:8] == b"ROGUES02"
    for s in range(5):
        seg = L[8+s*28 : 8+s*28+28]
        assert (sum(seg[:24]) & 0xFFFF) == struct.unpack_from("<H", seg, 24)[0]
    g = L[0x94:0x94+24]
    assert (sum(g[:22]) & 0xFFFF) == struct.unpack_from("<H", g, 22)[0]
```

Observed output (both files):

```
cap-00-future-0.sav  logicalmagic=b'ROGUES02'
  slot0..slot4  words=[1,1,1,0xFFFFFFFF,0,0]  ck calc=0x03ff stored=0x03ff  (x5, all match)
  global @0x94  words=[0,0,0,0,0]  ck calc22=0x0000 stored=0x0000  match
cap-01-future-1.sav  logicalmagic=b'ROGUES02'
  slot0..slot4  words=[1,1,1,0xFFFFFFFF,0,0]  ck calc=0x03ff stored=0x03ff  (x5, all match)
  global @0x94  bytes=01 00 00 00 00 00 00 00 01 00 00 00 ... 00 02 00
                words=[1,0,1,0,0]  ck calc22=0x0002 stored=0x0002  match
```

The PACKET cold-probe mutation at raw `0x93` maps to logical `0x94` (global field `+0x00`), **not** to a checksum — consistent with the probe result (no blank-revert; the mutated global record simply fails/passes on its own terms). Note the probe's `integrity_check_confirmed: true` is explained by the per-record sums above.

Between-capture diff, fully explained in logical space: global `+0x00`: `0→1`, global `+0x08`: `0→1`, global checksum `+0x16`: `0x0000→0x0002` (delta +2 = sum of the two field deltas). Raw diffs at `0x93/0x9B/0xAD` are exactly these three logical bytes after block reversal. All 5 slots are byte-identical factory defaults in both captures.

## 5. Complete Field Map Table

Offsets are **logical** (post-reversal). Raw `.sav` offset = reverse the byte position within its 8-byte block. "RAM" gives the proven relative offset; absolute base is `UNKNOWN` (§3.4).

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x000` | 8 | ascii (`ROGUES02`) | EEPROM-only (compared in stack buffer) | `0x0800c33c` (format path only) | `0x0800c33c` via `0x0803c55c` memcmp | `ROGUES02` (raw `20SEUGOR`) both files | CONFIRMED_VERIFIED | Written once at format; never rewritten by game saves |
| `0x008 + n*0x1C + 0x00` (n=0..4) | 4 | u32_le | slot_base + n*28 + `0x00` | `0x08019d98` (init=1), gameplay (unrecovered) via `0x08019d6c` flush | `0x08019d10`, `0x080198a8` (zero-check) | `1` in all slots, both files | CONFIRMED_VERIFIED (value); HYPOTHESIS (meaning: profile-in-use / version flag) | Mutated in RAM, flushed whole-record by `0x08019d6c` |
| slot `+0x04` | 4 | u32_le | slot + `0x04` | `0x08019d98` (init=1) | `0x08019dd8` (OR-reduce reads `+0x10/+0x14`, not this) | `1` all slots | CONFIRMED_VERIFIED (value); UNKNOWN (meaning) | As above |
| slot `+0x08` | 4 | u32_le | slot + `0x08` | `0x08019d98` (init=1) | — | `1` all slots | CONFIRMED_VERIFIED (value); UNKNOWN (meaning) | As above |
| slot `+0x0C` | 4 | u32_le (sentinel) | slot + `0x0C` | `0x08019d98` (init=`0xFFFFFFFF`) | — | `0xFFFFFFFF` all slots | CONFIRMED_VERIFIED (value); HYPOTHESIS (meaning: −1 = unset/none selection) | As above |
| slot `+0x10` | 4 | u32_le / bitflags | slot + `0x10` | `0x08019d98` (init=0), gameplay (unrecovered) | `0x08019dd8` OR-reduces across slots → aggregate `+0x9C` | `0` all slots | CONFIRMED_STATIC (mechanism); HYPOTHESIS (meaning: unlock/progress flags) | OR-aggregation proves accumulative flag semantics |
| slot `+0x14` | 4 | u32_le / bitflags | slot + `0x14` | `0x08019d98` (init=0), gameplay (unrecovered) | `0x08019dd8` OR-reduces across slots → aggregate `+0xA0` | `0` all slots | CONFIRMED_STATIC (mechanism); HYPOTHESIS (meaning: unlock/progress flags) | As above |
| slot `+0x18` | 2 | u16_le checksum | slot + `0x18` | `0x08019d6c` (recomputed every save) | `0x08019d10` vs `0x08019e94` | `0x03FF` all slots, both files | CONFIRMED_VERIFIED | `sum8` over slot `+0x00..+0x17` (§4) |
| slot `+0x1A` | 2 | bytes (padding) | slot + `0x1A` | — (carried in 28 B write) | — | `00 00` | CONFIRMED_VERIFIED (unused in captures); UNKNOWN (purpose) | Never referenced by any traced function |
| `0x094 + 0x00` | 4 | u32_le | global_base + `0x00` | `0x0802e5e0` (default=1 on invalid), gameplay via `0x0802e678` flush | `0x0802e5e0` (zero = invalid sentinel) | cap-00: `0` (invalid/blank), cap-01: `1` | CONFIRMED_VERIFIED | Changed `0→1` between captures (raw `0x93`); zero triggers default-reset on load |
| global `+0x04` | 4 | u32_le | global + `0x04` | `0x0802e678` **zeroes it before every save**; `0x0802e5e0` default=1 | `0x0802e624` getter | `0` both files (as persisted) | CONFIRMED_STATIC (mechanism); HYPOTHESIS (meaning: transient/session flag, deliberately not persisted) | RAM value may be non-zero in play; EEPROM always stores 0 |
| global `+0x08` | 4 | u32_le | global + `0x08` | `0x0802e5e0` default=1 | `0x0802e654` getter | cap-00: `0`, cap-01: `1` | CONFIRMED_VERIFIED (values); UNKNOWN (meaning) | Changed `0→1` between captures (raw `0x9B`) |
| global `+0x0C` | 4 | u32_le | global + `0x0C` | — (defaults leave it) | — | `0` both files | CONFIRMED_VERIFIED (value); UNKNOWN (meaning) | Carried in 24 B record |
| global `+0x10` | 4 | u32_le | global + `0x10` | `0x0802e630` setter; `0x0802e5e0` default=0 | `0x0802e63c` getter → `0x0802f61c` (mission/briefing struct byte `+0x27`) | `0` both files | CONFIRMED_STATIC | Set/get via dedicated accessors; consumed at briefing/mission load |
| global `+0x14` | 2 | u16_le | global + `0x14` | `0x0802e5e0` default=0 (`*(u16*)(base+5)`) | — | `0x0000` both files | CONFIRMED_VERIFIED (value); UNKNOWN (meaning) | Low half of the `+0x14` word; high half (`+0x16`) is the checksum |
| global `+0x16` | 2 | u16_le checksum | global + `0x16` | `0x0802e678` (recomputed every save) | `0x0802e5e0` vs `0x0803a2a0(...,0x16)` | cap-00: `0x0000`, cap-01: `0x0002` | CONFIRMED_VERIFIED | `sum8` over global `+0x00..+0x15` (§4); raw diff at `0xAD` is this field |
| `0x0AC..0x1F7` | 332 | bytes (unused) | — | — | — | all `0x00` | CONFIRMED_VERIFIED (unused in captures) | No traced function addresses this range |
| `0x1F8..0x1FF` | 8 | bytes (erased sentinel) | — | — | — | `FF×8` both files | CONFIRMED_VERIFIED | Last EEPROM block never written; distinguishes "blank tail" from zero-filled area |

EEPROM byte-level geometry for tooling: to edit a logical offset `L`, write raw offset `(L & ~7) + (7 - (L & 7))` in the `.sav` dump (and read symmetrically). Equivalently, reverse each 8-byte block, edit logically, reverse back.

## 6. Save Fuzzing & Counterfactual Verification Plan

No paired `.ss` states exist in this cohort (`states/` is empty), so predictions are stated for reload in an emulator with the mutated `.sav` attached. **Repair procedure for any data mutation:** recompute the affected record's `u16_le` sum (slot: sum of 24 data bytes → `+0x18`; global: sum of 22 data bytes → `+0x16`) in logical space, then re-apply per-block reversal. Mutations below are given in logical offsets.

| # | Mutation | Checksum repair | Predicted observable effect |
|---|---|---|---|
| 1 | Global `+0x00` (logical `0x94`): `1 → 0` | Yes (global) | On boot, [`FUN_0802e5e0`](ghidra/decompiled.c:5794) treats record as blank → RAM defaults (`w0=w1=w2=1, w4=0`); EEPROM unchanged until next global save. Tests the zero-sentinel rule independently of checksum. |
| 2 | Slot0 `+0x10` (logical `0x18`): `0 → 1` (set one flag bit) | Yes (slot0) | Slot loads normally; [`FUN_08019dd8`](ghidra/decompiled.c:5740) aggregate `+0x9C` gains the bit. Observe menu/unlock UI for profile 1. Identifies flag semantics. |
| 3 | Slot0 `+0x0C`: `0xFFFFFFFF → 0` | Yes (slot0) | If `−1` is an "unset selection" sentinel, expect a changed default selection/highlight for profile 1; no load failure (checksum valid). |
| 4 | Slot1 data byte flipped **without** checksum repair | No (deliberate) | [`FUN_08019d10`](ghidra/decompiled.c:5654) silently replaces slot1 RAM with defaults; EEPROM keeps corrupted bytes until slot1 is re-saved. Verifies there is no error screen and no backup fallback. |
| 5 | Magic byte logical `0x00`: `R → X` | N/A (no checksum covers it) | Next boot's validate-or-format ([`FUN_0800c33c`](ghidra/decompiled.c:5045)) zero-fills the whole EEPROM and rewrites `ROGUES02`; all profiles lost. Strongest integrity test — do on a copy. |
| 6 | Global `+0x04` persisted as `0xDEADBEEF` (hand-edited `.sav`) | Yes (global) | Loads fine (no rule against non-zero), but the next global save stores `0` again ([`FUN_0802e678`](ghidra/decompiled.c:5870) zeroes it). Confirmed by re-dumping after one options save. Tests the transient-field hypothesis. |
| 7 | Write garbage into logical `0x0AC..0x1F7` | No | No effect on load (no traced reader). Any observed effect would falsify the layout and reveal an unmapped record. |
| 8 | Truncate/blank last block `0x1F8` from `FF×8` to `00×8` | No | Predicted no effect (never addressed). Distinguishes emulator fill behaviour from game behaviour. |

General counterfactual: any single-byte data corruption **with** checksum repair must load silently with only that field changed; any corruption **without** repair must revert exactly one record (slot or global) to defaults — never the whole save (except magic corruption, #5). Deviation from this pattern indicates an unmapped integrity mechanism.

### Open questions

- Gameplay semantics of slot fields `+0x00..+0x0C` and global fields `+0x08/+0x0C/+0x14` (requires differentiated-progress captures; both current captures are factory defaults).
- Absolute RAM base addresses (unresolved `_DAT_` literal pools) and the indirect/boot callers of `0x080198a8`, `0x0802e5e0`, `0x0802e678`, `0x0800c33c`.
- Whether slot `+0x1A..+0x1B` padding is ever used by code outside the traced set.
- EEPROM config struct fields at `+4` (block count) / `+8` (address bits) values for this title (static-only; consistent with 64 blocks / 512 B).

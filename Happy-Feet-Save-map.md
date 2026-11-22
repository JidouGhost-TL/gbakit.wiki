> **[← Back to Happy Feet](Happy-Feet)** · **[Save Data Index](Save-Data)** · Release Key: `BH3P-r0-486e6f7427252adc` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/happy-feet/happy-feet.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/happy-feet/save-format.json) (`gbakit-save-research/1`).

# GBA Save Format Reverse-Engineering Report — Happy Feet (Europe) (En,Fr,De,Es,It)

- **Release Key:** `BH3P-r0-486e6f7427252adc`
- **Game Code / Header Family:** `BH3P` / `BH3`
- **ROM SHA-256:** `486e6f7427252adc53d0506578c6607c0f3156496cb4f38b437540299753ae50`
- **Engine / SDK Community:** `comm-015`
- **Method:** Clean-room analysis strictly from `saves/*.sav`, `ghidra/decompiled.c` (237 functions), `ghidra/callgraph.json`, `ghidra/save_related_functions.c`, and standard GBA hardware specifications. No third-party game-specific sources were used.

---

## 1. Executive Summary & Overall Confidence

**Overall Confidence: MEDIUM**

### Proven (verified by both decompiled code AND `.sav` bytes)

- The save medium is **EEPROM, 512 bytes total** (EEPROM 4Kbit), accessed in 8-byte blocks through a serial DMA3 bitstream driver. Only the first **0x138 (312) bytes** are used; the remaining 200 bytes (`0x138–0x1FF`) are erased `0xFF` and are never read or written by any traced code path.
- The used region is a single linear structure: a **0x78-byte global header** at offset `0x00`, followed by **three independent 0x40-byte slots** at offsets `0x78`, `0xB8`, and `0xF8`. There is no backup copy, no mirroring, and no generation/sequence counter used for slot selection.
- The integrity algorithm is an additive **sum16 checksum** (`FUN_080193b4` at `0x080193b4`): each byte is zero-extended to `ushort` and accumulated into a 16-bit `short`. Four instances exist and **all four verify numerically on both sample saves**:
  - Three per-slot checksums stored big-endian at header offsets `0x00`, `0x02`, `0x04`.
  - One header checksum stored big-endian at header offset `0x06`, covering header bytes `0x00–0x77` with its own two bytes treated as zero.
- The 4-byte ASCII magic **`1M2A`** (`31 4D 32 41`) sits at file offset `0x6C` in both saves. A 4-byte signature field is compared byte-by-byte on load (`FUN_08019364`, `0x08019364`) and copied into the struct on factory reset (`FUN_08019420`, `0x08019420`).
- The full boot/load/validate/reset/flush architecture was traced (Section 3), including the low-level EEPROM DMA driver (`0x08037274`, `0x080372f4`, `0x080373c8`, `0x08037558`), the block I/O wrappers (`0x08021fb4` read, `0x080220c0` write), and the EWRAM heap allocator used for staging buffers (`0x0801f474` / `0x0801f550`).
- The pack-provided cold-reload probe independently confirms the integrity design: mutating offset `0x7` (the low byte of the stored header checksum) caused the save to be rejected and rewritten — exactly what `FUN_080192c8` + `FUN_08019364` + `FUN_08019420` predict.

### Static-only (proven in code, not directly observable in the two samples)

- Slot-internal initialization writes (slot index byte, two default `u32` copies, cleared sub-regions in `FUN_080190d4` / `FUN_08019078`), most of which are subsequently erased by a `memset` in the reset path, leaving the near-empty slot images seen in the samples.
- The header-only flush entry point `FUN_080192a0` has **no caller** in `callgraph.json` and no textual caller in `decompiled.c`; it is presumably reached through an unrecovered indirect/tail jump.
- EEPROM configuration selection via `FUN_08021fa4` → `FUN_0803722c(4)`.

### Hypotheses / unknowns

- The semantics of almost all payload bytes. Both samples are near-blank (factory-reset) images: every slot contains exactly one non-zero byte (`0x20` marker), and the header contains exactly one gameplay-variable byte (offset `0x68`, `0x00` → `0xAB` between captures). No progressed save exists in the corpus, so field meanings beyond structure cannot be confirmed.
- The gameplay caller(s) that mutate the in-RAM struct during play and trigger a flush were **not found**: the only EEPROM write call sites in the entire decompilation are the header flush (`FUN_080192a0`) and the factory-reset flush (`FUN_08019420`). Either slot writes reuse the header-flush path after in-RAM slot edits plus an untraced write, or the relevant call is hidden behind an unrecovered jumptable.
- Exact RAM mirror addresses are **not recoverable** from the supplied files: `decompiled.c` references all save globals through `_DAT_080xxxxx` literal-pool symbols whose *values* are not included. Only the EWRAM heap base (`0x02000000`, visible in the allocator) is known.
- Several code-side byte offsets diverge from file offsets by small amounts (signature field: code `+0x68` vs. file `+0x6C`; flag bytes: code `+0x70/+0x71` vs. file `+0x76/+0x77`; slot marker: code `+0x19` vs. file `+0x1E`; header-checksum store: code struct offset `+0` vs. file `+0x06`). No single constant shift explains all of them, so each function's `_DAT_` base most likely points at a different sub-struct, and/or the EEPROM bitstream staging permutes bytes within 8-byte blocks. File offsets in this report are the ground truth (verified against checksums); code offsets are quoted as-is and flagged where they diverge.

---

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | EEPROM (`eeprom512`) | `FUN_080372f4`/`FUN_080373c8` build a serial address+data bitstream and transfer it with DMA3 (`FUN_08037274` writes SAD/DAD/CNT and polls the busy bit); block count / address-bit width come from an EEPROM info struct (`*(ushort*)(info+4)`, `*(byte*)(info+8)`); `PACKET.md` observes `EEPROM 4K` |
| Total size | 512 bytes (64 blocks × 8 bytes) | Both `.sav` files are 512 bytes; read/write loops index blocks as `offset >> 3` and step buffers by 8 |
| SDK save tags in ROM | none detected | `PACKET.md` corpus metadata |
| Used range | `0x000–0x137` (312 bytes = `0x138`) | `FUN_080192c8` reads exactly `0x138` bytes; `FUN_08019420` writes exactly `0x138` bytes; `FUN_080192a0` writes the `0x78`-byte header |
| Unused / erased range | `0x138–0x1FF` (200 bytes), all `0xFF` in both samples | Direct byte inspection; no traced function addresses blocks ≥ 39 |
| Fill byte (used region) | `0x00` (dominant) | Byte census; reset path memsets header (`0x78`) and each slot (`0x40`) to zero |
| Erased-state byte | `0xFF` (unused tail; also the two header flag bytes at `0x76–0x77`) | Byte inspection; `FUN_08019420` explicitly stores `0xFF` flag bytes on reset |

### Slot geometry

| Region | File offset | Size | Role |
|---|---|---|---|
| Global header | `0x00` | `0x78` (120 B) | Slot-checksum table, header checksum, signature, global fields |
| Slot 0 | `0x78` | `0x40` (64 B) | Independent profile/record slot 0 |
| Slot 1 | `0xB8` | `0x40` (64 B) | Independent profile/record slot 1 |
| Slot 2 | `0xF8` | `0x40` (64 B) | Independent profile/record slot 2 |
| (unused) | `0x138` | `0xC8` (200 B) | Never addressed; erased `0xFF` |

Geometry proof from code: `FUN_08019420` memsets a `0x78`-byte header, then loops `uVar3 = 0..2` over slot pointers computed as `uVar3 * 0x40 + slot_base`, calling the slot initializer `FUN_080190d4` and the slot-checksum storer `FUN_080193e0` for each, then flushes `0x138` bytes total (`0x78 + 3 × 0x40 = 0x138`). `FUN_080192c8` mirrors this on load: after reading `0x138` bytes it validates each slot with a stepping pointer (`psVar3 = base + 0x3C` shorts = `+0x78` bytes, then `+= 0x20` shorts = `+0x40` bytes per slot).

### Redundancy, counters, selection rule

- **Copies:** exactly one. There is no primary/backup pair, no mirrored header, and no A/B generation scheme anywhere in the traced code or the byte layout.
- **Generation/sequence counters:** none found. No field increments by one between the two captures; the only changed data byte (`0x68`) moved `0x00 → 0xAB` (+171), which is also exactly the header-checksum delta, i.e. it is payload, not a counter maintained by the save layer.
- **Selection rule:** none. All three slots are always loaded, always validated, and (on reset) always re-initialized together. Slot validity is per-slot (own checksum), but a single invalid slot — or a bad header signature/checksum — triggers a **full factory reset of everything** in `FUN_080192c8`; there is no per-slot fallback to a backup.

---

## 3. Save Writer, Reader & Caller-Chain Architecture

All addresses are ROM addresses (`0x08xxxxxx`). "How mapped" describes the evidence used: direct call in `decompiled.c` text, `callgraph.json` edge, size/offset constants, or `.sav` byte verification. Note that `decompiled.c` contains many `UNRECOVERED_JUMPTABLE` tail-calls, so `callgraph.json` (direct calls only) under-reports edges; textual references in `decompiled.c` were used to complete the chains, and every discrepancy is noted.

### 3.1 Low-level hardware I/O driver (EEPROM serial bitstream over DMA3)

#### `FUN_08037274` (`0x08037274`) — DMA3 transfer primitive
- Saves/restores an interrupt-enable global, programs three globals with `param_1` (source), `param_2` (destination), and `param_3 & 0xFFFF | 0x80000000` (count with DMA-enable bit), then spins while the control register's `0x8000` busy bit is set. This is the classic GBA DMA3 register block at `0x040000D4` (SAD/DAD/CNT); the literal-pool values are not in the supplied files, so the MMIO addresses themselves are identified by register semantics, not by a printed constant.
- Callers: `FUN_080372f4`, `FUN_080373c8` (textual). Callees: none.

#### `FUN_080372f4` (`0x080372f4`) — EEPROM read one 8-byte block
- Signature: `(block_index, dst)`. Rejects `block_index ≥ *(ushort*)(eeprom_info + 4)` (block count; 64 for a 512-byte device).
- Builds the read command bitstream on the stack: start bits plus the block address, one bit per `ushort`, LSB-first into descending stack slots, using the address-bit width from `*(byte*)(eeprom_info + 8)`.
- DMAs the command out (`FUN_08037274(..., addr_bits + 3)`), DMAs the response back (`FUN_08037274(..., 0x44)` halfwords), then unpacks 64 data bits MSB-first (`uVar5 = uVar5 << 1 | bit`) into four `ushort`s stored **descending** from `dst + 6`. This descending/bit-reversed unpacking is the likely source of the small code↔file offset divergences noted in Section 1.
- Callers: `FUN_08021fb4` (read path), `FUN_08037558` (verify path). Callees: `FUN_08037274`.

#### `FUN_080373c8` (`0x080373c8`) — EEPROM write one 8-byte block (via wrapper `FUN_080373b4`, `0x080373b4`)
- Packs four source `ushort`s bit-by-bit (descending stack slots), appends the block address bits and start/stop bits, DMAs the bitstream out with length `addr_bits + 0x43`, then polls the EEPROM/DMA status with a bounded wait (accumulated timeout `0x88`) to detect write completion.
- Callers: `FUN_080373b4` ← `FUN_080220c0`. Callees: `FUN_08037274`.

#### `FUN_08037558` (`0x08037558`) — EEPROM verify one block
- Re-reads the block into a stack buffer via `FUN_080372f4` and compares four `ushort`s against the expected buffer; returns `0` on match, `0x8000` on mismatch.
- Callers: `FUN_08021fb4` (post-read verify), `FUN_080220c0` (post-write verify). This read-back-verify is why both I/O wrappers loop over every block twice.

#### `FUN_0803722c` (`0x0803722c`) + `FUN_08021fa4` (`0x08021fa4`) — EEPROM type/size select
- `FUN_08021fa4` calls `FUN_0803722c(4)`; `FUN_0803722c` selects among three configuration structs by argument (`4`, `0x40`, other), i.e. it installs the EEPROM geometry (block count + address-bit width) used by the read/write drivers. Called once at the start of the load path (`FUN_080192c8`).

### 3.2 Block I/O wrappers (staged through the EWRAM heap)

#### `FUN_0801f474` (`0x0801f474`) / `FUN_0801f550` (`0x0801f550`) — EWRAM heap alloc/free
- Not save-specific: a first-fit allocator over EWRAM (pointers encoded as `(addr − 0x02000000) / 4`, explicit `+ 0x2000000` rebasing). Nine/ten other game functions also call them. The save wrappers use them to stage EEPROM transfers in RAM before byte-copying to/from the save struct.

#### `FUN_08021fb4` (`0x08021fb4`) — EEPROM read N bytes
- Signature: `(dst, length)`. Converts length to blocks (`length >> 3`), traps in an infinite loop if the request exceeds the device block count, disables a DMA/interrupt resource, allocates `length + 7` bytes, reads every block with `FUN_080372f4`, re-verifies every block with `FUN_08037558`, then byte-copies the staging buffer to `dst` and frees it. Returns `0` on success.
- Callers: `FUN_080192c8` only (with `length = 0x138`). Callees: `FUN_0801f474`, `FUN_0801f550`, `FUN_080372f4`, `FUN_08037558`.

#### `FUN_080220c0` (`0x080220c0`) — EEPROM write N bytes at an offset
- Signature: `(src, start_offset, length)`. Converts start/length to block indices (`>> 3`), allocates and zeroes a staging buffer, byte-copies `src` in, writes every block with `FUN_080373b4` → `FUN_080373c8`, re-verifies every block with `FUN_08037558`, frees the buffer. Returns `0` on success.
- Callers: `FUN_080192a0` (header only: offset `0`, length `0x78`), `FUN_08019420` (full image: offset `0`, length `0x138`). These are the **only two EEPROM-write call sites in the whole decompilation** (verified by textual search for `080220c0`).

### 3.3 Serialization, checksum, validation & (re)initialization

#### `FUN_080193b4` (`0x080193b4`) — the checksum primitive (sum16)
```c
short FUN_080193b4(int param_1, uint param_2) {
  short sVar1 = 0; uint uVar2 = 0;
  if ((param_2 & 0xffff) != 0) {
    do {
      sVar1 = sVar1 + (ushort)*(byte *)(param_1 + uVar2);
      uVar2 = uVar2 + 1 & 0xffff;
    } while (uVar2 < (param_2 & 0xffff));
  }
  return sVar1;
}
```
Plain additive sum of bytes, each zero-extended, accumulated modulo 2^16. No seed, no complement, no final XOR. Callers: `FUN_080193e0`, `FUN_08019404`, `FUN_08019364`, `FUN_080192c8`.

#### `FUN_08019404` (`0x08019404`) — recompute & store header checksum
- Zeroes the stored header-checksum `ushort`, computes `FUN_080193b4(base, 0x78)`, stores the result back. In file coordinates the stored field is at `+0x06` and the covered range is `0x00–0x77` (verified numerically, Section 4); the decompiled pointer is a single `_DAT_0801941c` base, so the code-side struct offset reads as `+0` — see the offset-divergence note in Section 1.
- Callers: `FUN_080192a0`, `FUN_08019420`.

#### `FUN_080193e0` (`0x080193e0`) — recompute & store one slot checksum
- Computes `FUN_080193b4(slot_ptr, 0x40)` and stores it into the header checksum table at `(slot_index & 0xFF) * 2 + table_base + 2`. In file coordinates the three entries sit at `+0x00`, `+0x02`, `+0x04` (verified numerically), so the table base used at runtime is two bytes before the header-checksum field's frame; the supplied literal values would be needed to pin the exact RAM expression.
- Callers: `FUN_08019420` only.

#### `FUN_08019364` (`0x08019364`) — validate header signature + header checksum
- Compares four bytes at struct offset `+0x68` (file: the `1M2A` magic at `+0x6C`; see divergence note) byte-by-byte against a second buffer (`_DAT_080193b0`, presumably a ROM-resident copy of the signature), setting a failure flag on any mismatch.
- Then reads the stored header checksum, zeroes it in place, recomputes `FUN_080193b4(base, 0x78)`, and flags failure if different. Returns the flag (`1` = invalid) through the tail-jump.
- Callers: `FUN_080192c8` only.

#### `FUN_080192c8` (`0x080192c8`) — load & validate (the reader entry point)
- Flow: `FUN_08021fa4()` (EEPROM config select) → if OK, `FUN_08021fb4(save_base, 0x138)` (read full used image) → if OK, `FUN_08019364()` (signature + header checksum) → on failure, `FUN_08019420()` (factory reset + flush). Then, regardless, it validates each slot: `checksum(slot_ptr, 0x3C)` compared against the stored `ushort` table entry (stepping `psVar4` one `short` per slot from the header base, `psVar3` by `0x20` shorts = `0x40` bytes per slot from `base + 0x78`). Any slot mismatch → `FUN_08019420()` and stop. Any EEPROM read failure → `FUN_08019420()`.
- Note the length discrepancy: write-side slot checksums are computed over `0x40` bytes (`FUN_080193e0`) but load-side validation sums only `0x3C` bytes. Bytes `+0x3C–+0x3F` of each slot are therefore covered when stored but not when checked (both sample slots have zeros there, so the samples cannot distinguish the two lengths).
- Callers: `FUN_0801909c` only (textual + callgraph). Callees: `FUN_08021fa4`, `FUN_08021fb4`, `FUN_08019364`, `FUN_080193b4`, `FUN_08019420`.

#### `FUN_08019420` (`0x08019420`) — factory reset & full flush (the destructive writer)
- Memsets the header (`0x78` bytes) to zero; copies 4 bytes from `_DAT_08019494` into the signature field (code offset `+0x68`, file `+0x6C` `1M2A`); stores `0xFF` into two flag bytes (code `+0x70/+0x71`, file `+0x76/+0x77`).
- For each slot `0..2`: memsets the `0x40`-byte slot, calls `FUN_080190d4(slot, index)` (slot initializer), then `FUN_080193e0(index, slot)` (store slot checksum).
- Calls `FUN_08019404()` (store header checksum), then flushes the entire used image: `FUN_080220c0(struct_base, 0, 0x138)`.
- Callers: `FUN_080192c8` only (three sites: EEPROM-read failure, header validation failure, slot validation failure). This is the function that produces blank saves exactly like the two samples — and it is what the pack's mutation probe observed ("reverted to blank", "save rewritten after mutation").

#### `FUN_080192a0` (`0x080192a0`) — header-only flush
- `FUN_08019404()` (refresh header checksum) then `FUN_080220c0(header_base, 0, 0x78)`; returns `success == 0` through the tail-jump.
- Callers: **none** in `callgraph.json`, none textual in `decompiled.c`. How mapped: identified by its body (checksum + `0x78`-byte write at offset 0). Its real caller is hidden behind an unrecovered indirect/tail jump; it is the only plausible "settings/global data changed" save path, since it rewrites exactly the header (which contains the slot-checksum table, the mutable byte at `0x68`, and the flag bytes) without touching slot blocks.

#### `FUN_080190d4` (`0x080190d4`) + `FUN_08019078` (`0x08019078`) — slot (re)initializers
- `FUN_080190d4(slot_ptr, slot_index)` writes: slot-index byte at code offset `+0x18` (`*(byte*)((undefined4*)slot + 6)`), zeroes the first `u32`, copies two default `u32`s from a table (`+0x28/+0x2C` of `_DAT_08019118`) into slot offsets `+12/+16`, memsets slot bytes `+28..+59` (`param_1 + 7`, `0x20` bytes), memsets two unrelated globals (`0x70` and `0x20` bytes), then delegates to `FUN_08019078`.
- `FUN_08019078(slot_ptr)` memsets the first `0x3C` slot bytes to zero — **erasing the index byte and default copies just written** — then stores the marker byte `0x20` at code offset `+0x19` (file: slot `+0x1E`, the only non-zero byte in every sample slot), and memsets another `0x20`-byte global.
- Net effect in the reset path: each slot ends as all-zero except the `0x20` marker, matching both samples byte-for-byte. The pre-erase writes in `FUN_080190d4` only make sense if `FUN_080190d4` is also called from gameplay code with a live slot (where `FUN_08019078`'s memset would be destructive — so more likely `FUN_08019078` operates on a sub-struct, or the reset path intentionally reuses a "clear sub-record" helper). No other caller of either function exists in the decompilation besides `FUN_08019420`, `FUN_0801909c`, and each other.
- Callers: `FUN_080190d4` ← `FUN_08019420`, `FUN_0801909c`; `FUN_08019078` ← `FUN_080190d4`.

#### `FUN_0801909c` (`0x0801909c`) — boot-time save bootstrap
- Calls `FUN_080190d4(working_slot, 0)` (initialize a standalone working slot struct), then `FUN_080192c8()` (load & validate the real save), then copies the two header flag bytes (code offsets `+0x70/+0x71`, file `+0x76/+0x77`, both `0xFF` in the samples) into two one-byte globals (`_DAT_080190c8`, `_DAT_080190d0`) — i.e. two global settings are restored from the header at boot.
- Callers: `FUN_08024c60` (textual + callgraph). Callees: `FUN_080190d4`, `FUN_080192c8`.

#### `FUN_08024c60` (`0x08024c60`) — main initialization (top traced caller)
- A long boot sequence (display, heap init `FUN_0801f5f4`, sound, input, etc.) that calls `FUN_0801909c()` roughly two-thirds through, after which the game proper starts. This is the root of every save-read chain found.

### 3.4 Complete caller chains

1. **Boot / load:** `FUN_08024c60` → `FUN_0801909c` → `FUN_080192c8` → `FUN_08021fa4` → `FUN_0803722c(4)`; → `FUN_08021fb4(base, 0x138)` → `FUN_080372f4` (per block) → `FUN_08037274` (DMA3), `FUN_08037558` (verify) → `FUN_080372f4`; → `FUN_08019364` → `FUN_080193b4`; → per-slot `FUN_080193b4`. On any failure → chain 2.
2. **Factory reset / blank-save creation:** `FUN_080192c8` → `FUN_08019420` → `FUN_080190d4` → `FUN_08019078`; → `FUN_080193e0` → `FUN_080193b4`; → `FUN_08019404` → `FUN_080193b4`; → `FUN_080220c0(base, 0, 0x138)` → `FUN_080373b4` → `FUN_080373c8` → `FUN_08037274`, `FUN_08037558` → `FUN_080372f4`.
3. **Header flush (settings/global save):** *(caller unrecovered)* → `FUN_080192a0` → `FUN_08019404` → `FUN_080193b4`; → `FUN_080220c0(base, 0, 0x78)` → write/verify chain as in chain 2.
4. **Boot settings restore:** `FUN_0801909c` (after chain 1) copies header flag bytes `+0x76/+0x77` (file offsets) into two global bytes. No flush follows; it is a pure reader-side mutation of RAM globals.

### 3.5 How each caller mutates the in-RAM struct before flushing

| Caller | RAM mutation before flush | Flush |
|---|---|---|
| `FUN_08019420` (reset) | Zeroes header; writes signature; sets flag bytes to `0xFF`; re-initializes all 3 slots (zero + `0x20` marker); recomputes all 3 slot checksums, then header checksum | Full `0x138` write |
| `FUN_080192a0` (header flush) | None of its own — it only recomputes the header checksum over whatever the (untraced) gameplay caller already changed in the header (e.g. byte `0x68`, flag bytes), then writes | Header `0x78` write |
| `FUN_080190d4` (slot init, reset path) | Writes slot index, default `u32`s, clears sub-regions; immediately superseded by `FUN_08019078` (memset `0x3C` + `0x20` marker) in the reset path | None itself (flushed by `FUN_08019420`) |
| `FUN_0801909c` (bootstrap) | Initializes a separate working slot struct via `FUN_080190d4`; after load, copies header flag bytes into 2 globals | None |
| Gameplay mutator of byte `0x68` | **Not found.** Between the two captures exactly one header data byte changed (`0x68`: `0x00→0xAB`) with the header checksum following (+171 both). The mutating function is outside the traced save cluster (no textual/callgraph caller), and the subsequent flush is consistent with chain 3 (`FUN_080192a0`, header-only) | Presumed header `0x78` write |

The pre-extracted seed file `ghidra/save_related_functions.c` is a false positive: its single seed `FUN_080380a0` is an unsigned-modulo helper used by the software floating-point/division routines (`FUN_08037c50` family), with no MMIO, DMA, or EEPROM involvement. All save functions above were found by tracing size constants (`0x78`/`0x138`/`0x40`), the checksum loop, and the DMA busy-wait driver — not from the seed file.

---

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signature

| Property | Value |
|---|---|
| Bytes | `31 4D 32 41` — ASCII `1M2A` |
| File offset | `0x6C` (108), inside the header (`+0x6C`) |
| Present in | Both samples, identical |
| Code evidence | `FUN_08019364` compares 4 bytes byte-by-byte against a reference buffer and flags the save invalid on mismatch; `FUN_08019420` copies 4 bytes from a reference pointer into the field on reset. Code-side struct offset is printed as `+0x68` (see divergence note, Section 1) |
| Failure effect | Full factory reset (`FUN_08019420`) and rewrite of a blank save |

No SDK save tag (e.g. `EEPROM_Vnnn`) was detected in the ROM metadata, and no other ASCII magic exists in either save (the only ASCII string in the active ranges is `1M2A`).

### 4.2 Checksum algorithm (exact)

- **Primitive:** `FUN_080193b4` (`0x080193b4`) — `sum16`: `acc = (acc + (ushort)byte) mod 2^16` over each byte in order. No seed, no complement, no XOR-out, no reflection. Equivalent Python: `sum(data) & 0xFFFF`.
- **Byte order of stored values:** big-endian in the file (stored byte pair = `[sum >> 8, sum & 0xFF]`). The RAM-side stores are native `ushort` stores; the byte swap is attributed to the EEPROM serial serialization (bits are packed/unpacked MSB-first per `ushort` in `FUN_080372f4`/`FUN_080373c8`). This attribution is static inference; the file-level big-endian fact is verified on all 8 checksum instances (4 per file × 2 files).
- **Instances:**

| # | Name | Stored offset (file) | Size | Covered range (file) | Stored-field treatment | Computing function |
|---|---|---|---|---|---|---|
| 1 | Slot 0 checksum | `0x00` | 2 B, BE | Slot 0 block `0x78–0xB7` (`0x40` B write-side; `0x3C` B load-side) | n/a (outside covered range) | `FUN_080193e0` / validated in `FUN_080192c8` |
| 2 | Slot 1 checksum | `0x02` | 2 B, BE | Slot 1 block `0xB8–0xF7` (same length note) | n/a | same |
| 3 | Slot 2 checksum | `0x04` | 2 B, BE | Slot 2 block `0xF8–0x137` (same length note) | n/a | same |
| 4 | Header checksum | `0x06` | 2 B, BE | Header `0x00–0x77` (`0x78` B) | Both stored bytes counted as `0x00` during computation (`FUN_08019404` zeroes the field, sums, stores; `FUN_08019364` does the same when validating) | `FUN_08019404` / validated in `FUN_08019364` |

- **Validation order on load** (`FUN_080192c8`): signature + header checksum first (`FUN_08019364`), then slot checksums in order 0, 1, 2. Any failure → full reset. Because the header checksum covers the slot-checksum table, corrupting a stored slot checksum is detected by the header check even before the slot check runs.
- **Probe corroboration:** the pack's mutation probe flipped offset `0x7` — the low byte of the stored header checksum — and observed rejection + blank rewrite, matching this algorithm and validation order exactly.

### 4.3 Python verification against the real `.sav` files

Script (run in the workspace; identical logic to `/tmp/verify_save.py` used during analysis):

```python
import struct
files = ['saves/cap-00-future-0.sav', 'saves/cap-01-future-1.sav']
for fn in files:
    d = open(fn, 'rb').read()
    print(f"== {fn} len={len(d)} ==")
    print(f" magic @0x6C: {d[0x6c:0x70]} hex={d[0x6c:0x70].hex()}")
    h = bytearray(d[0:0x78]); stored = struct.unpack_from('>H', h, 6)[0]
    h[6] = 0; h[7] = 0
    comp = sum(h) & 0xFFFF
    print(f" header cksum stored@0x06 BE=0x{stored:04x} computed=0x{comp:04x} match={stored==comp}")
    for i in range(3):
        blk = d[0x78 + i*0x40 : 0x78 + (i+1)*0x40]
        st = struct.unpack_from('>H', d, i*2)[0]
        print(f" slot{i} cksum stored@0x{i*2:02x} BE=0x{st:04x} sum40=0x{sum(blk)&0xFFFF:04x} sum3c=0x{sum(blk[:0x3c])&0xFFFF:04x}")
    print(f" byte@0x68=0x{d[0x68]:02x} flags@0x76..77={d[0x76]:02x} {d[0x77]:02x} tail_all_ff={all(b==0xFF for b in d[0x138:])}")
```

Actual output:

```
== saves/cap-00-future-0.sav len=512 ==
 magic @0x6C: b'1M2A' hex=314d3241
 header cksum stored@0x06 BE=0x034f computed=0x034f match=True
 slot0 cksum stored@0x00 BE=0x0020 sum40=0x0020 sum3c=0x0020
 slot1 cksum stored@0x02 BE=0x0020 sum40=0x0020 sum3c=0x0020
 slot2 cksum stored@0x04 BE=0x0020 sum40=0x0020 sum3c=0x0020
 byte@0x68=0x00 flags@0x76..77=ff ff tail_all_ff=True
== saves/cap-01-future-1.sav len=512 ==
 magic @0x6C: b'1M2A' hex=314d3241
 header cksum stored@0x06 BE=0x03fa computed=0x03fa match=True
 slot0 cksum stored@0x00 BE=0x0020 sum40=0x0020 sum3c=0x0020
 slot1 cksum stored@0x02 BE=0x0020 sum40=0x0020 sum3c=0x0020
 slot2 cksum stored@0x04 BE=0x0020 sum40=0x0020 sum3c=0x0020
 byte@0x68=0xab flags@0x76..77=ff ff tail_all_ff=True
```

All 8 checksum instances match. Cross-check: the only data difference between the files is byte `0x68` (`0x00→0xAB`, Δ +171), and the header checksum moves `0x034F→0x03FA` (Δ +171) — the exact behavior of an additive sum covering that byte. Slot sums cannot distinguish the `0x40` (write-side) from the `0x3C` (load-side) covered length because slot bytes `+0x3C–+0x3F` are zero in both samples (see Section 6, target F5, for the discriminating test).

**Checksum repair recipe (for fuzzing):** after mutating any header byte, recompute `sum16(header[0x00..0x78])` with bytes `0x06–0x07` zeroed and store big-endian at `0x06`. After mutating any slot byte, first recompute that slot's `sum16` and store big-endian at header `0x00`/`0x02`/`0x04`, then recompute the header checksum as above (it covers the table).

---

## 5. Complete Field Map Table

File offsets are ground truth (checksum-verified where applicable). "RAM Mirror Addr" is `null` throughout: the supplied decompilation names all save globals via unresolved `_DAT_080xxxxx` literal-pool symbols, so absolute RAM addresses cannot be honestly stated; the struct is staged through an EWRAM (`0x02000000`-based) heap buffer during I/O. Confidence levels: `CONFIRMED_VERIFIED` = code + bytes both prove it; `CONFIRMED_STATIC` = code proves it, bytes cannot (or bytes are trivially consistent); `HYPOTHESIS` = inferred; `UNKNOWN` = no semantic evidence.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00` | 2 | u16 BE (sum16) | null | `FUN_080193e0` (slot 0) via `FUN_08019420` | `FUN_080192c8`, `FUN_08019364` (indirectly, via header sum) | `00 20` (= `0x0020`) in both files | CONFIRMED_VERIFIED | Stored slot-0 checksum; recomputed on reset from slot block sum; covered by header checksum. Verified: sum of slot 0 = `0x0020` on both files |
| `0x02` | 2 | u16 BE (sum16) | null | `FUN_080193e0` (slot 1) via `FUN_08019420` | `FUN_080192c8` | `00 20` in both files | CONFIRMED_VERIFIED | Same mechanism for slot 1 |
| `0x04` | 2 | u16 BE (sum16) | null | `FUN_080193e0` (slot 2) via `FUN_08019420` | `FUN_080192c8` | `00 20` in both files | CONFIRMED_VERIFIED | Same mechanism for slot 2 |
| `0x06` | 2 | u16 BE (sum16) | null | `FUN_08019404` via `FUN_080192a0`, `FUN_08019420` | `FUN_08019364` | `03 4F` (cap-00), `03 FA` (cap-01) | CONFIRMED_VERIFIED | Header checksum over `0x00–0x77` with this field zeroed; recomputed on every flush. Verified numerically on both files (Section 4.3) |
| `0x08` | `0x60` (96) | bytes (unknown payload/reserved) | null | reset: memset 0 (`FUN_08019420`); gameplay writer(s) untraced | load: only via header checksum (`FUN_08019364`) | All `0x00` in both files | UNKNOWN | Header payload area with no traced field writes; any byte here is integrity-protected but semantically unmapped. No basis to subdivide further |
| `0x68` | 1 (low byte of a 4-byte field at `0x68–0x6B`) | u8 / u32 LE low byte | null | reset: 4-byte copy from `_DAT_08019494` at code offset `+0x68` (`FUN_08019420`); gameplay mutator untraced | `FUN_08019364` (as part of header sum; the 4-byte compare at code `+0x68` may or may not be this field — see note) | `0x00` (cap-00) → `0xAB` (cap-01); bytes `0x69–0x6B` = `0x00` in both | HYPOTHESIS | The sole gameplay-mutated header byte; header checksum delta (+171) equals its delta (+171), proving it is ordinary checksummed payload. Guessed to be a progress/score/counter low byte written by untraced gameplay code and flushed via the header-only path (`FUN_080192a0`). File-vs-code offset caveat applies to the reset copy |
| `0x6C` | 4 | ASCII magic | null | reset: 4-byte copy (`FUN_08019420`, code offset `+0x68`) | `FUN_08019364` 4-byte compare (code offset `+0x68`) | `31 4D 32 41` = `1M2A` in both files | CONFIRMED_VERIFIED (in .sav); CONFIRMED_STATIC (in code, with offset caveat) | Written only on factory reset; compared on every load; mismatch → full reset. Code prints the field at struct `+0x68` while the file places it at `+0x6C` — a 4-byte divergence attributed to per-function `_DAT_` bases / EEPROM staging (Section 1) |
| `0x70` | 6 | bytes (unknown/reserved) | null | reset: memset 0 (`FUN_08019420`) | load: only via header checksum | All `0x00` in both files | UNKNOWN | Reserved header tail before the flag bytes; no traced semantics |
| `0x76` | 1 | u8 flag/settings byte | null | reset: set to `0xFF` (`FUN_08019420`, code offset `+0x70`) | `FUN_0801909c` copies it to a 1-byte global at boot (code offset `+0x70`) | `0xFF` in both files | CONFIRMED_STATIC | One of two global settings restored from the header at boot; `0xFF` is the reset/unset value. Meaning (e.g. volume, language, difficulty) unknown — no progressed sample |
| `0x77` | 1 | u8 flag/settings byte | null | reset: set to `0xFF` (`FUN_08019420`, code offset `+0x71`) | `FUN_0801909c` copies it to a second 1-byte global at boot (code offset `+0x71`) | `0xFF` in both files | CONFIRMED_STATIC | Second boot-restored global setting; same caveats as `0x76` |
| `0x78` (slot 0 base) `+0x00` | `0x1E` (30) | bytes (slot payload, unknown) | null | reset: memset 0 (`FUN_08019420` + `FUN_08019078` memset `0x3C`); `FUN_080190d4` transient writes (u32 at `+0`, defaults at `+12/+16`, cleared region `+28..`) erased in reset path | load: only via slot checksum (`FUN_080192c8`) | All `0x00` in both files | UNKNOWN | Slot payload head; code-side transient init writes prove the region is structured in live play, but both samples show the post-reset (erased) state |
| slot `+0x18` (file `0x90`/`0xD0`/`0x110`) | 1 | u8 slot index | null | `FUN_080190d4` writes the slot index (0/1/2), then `FUN_08019078` memsets it away in the reset path | none traced | `0x00` in all slots, both files (no `0x01`/`0x02` anywhere) | CONFIRMED_STATIC | Index write is real in code but unobservable in post-reset samples; whether live (non-reset) slot saves retain it cannot be determined from this corpus |
| slot `+0x1E` (file `0x96`/`0xD6`/`0x116`) | 1 | u8 marker (`0x20`) | null | `FUN_08019078` (code offset `+0x19`; file offset `+0x1E` — divergence noted) | load: only via slot checksum | `0x20` in all 3 slots, both files; the **only** non-zero slot byte | CONFIRMED_VERIFIED (value/position in file); CONFIRMED_STATIC (writer) | Set on every slot (re)initialization; its sum16 contribution is exactly why every stored slot checksum is `0x0020`. Semantics (initialized/empty-slot marker? fixed-point default?) unknown |
| slot `+0x1F` | `0x1D` (29) | bytes (slot payload, unknown) | null | reset: memset 0 (`FUN_08019078` to `+0x3B`; `FUN_08019420` full `0x40`) | load: via slot checksum (first `0x1D` bytes of this span are inside the load-side `0x3C` sum) | All `0x00` in both files | UNKNOWN | Slot payload tail (first part) |
| slot `+0x3C` (file `0xB4`/`0xF4`/`0x134`) | 4 | bytes (slot payload tail) | null | reset: memset 0 (`FUN_08019420` only) | write-side: inside `FUN_080193e0`'s `0x40` sum; load-side: **outside** `FUN_080192c8`'s `0x3C` sum | All `0x00` in both files | HYPOTHESIS | The write/load covered-length discrepancy (`0x40` vs `0x3C`) makes these 4 bytes per slot stored-checksummed but not load-validated; semantics unknown. Discriminated by fuzz target F5 |
| `0x138` | `0xC8` (200) | bytes (unused, erased) | null | none (never addressed; reset writes stop at `0x138`) | none | All `0xFF` in both files | CONFIRMED_VERIFIED | Erased EEPROM tail beyond the used image; mutating it should have no effect (fuzz target F6) |

Notes on the table: (a) Subdividing the zero-filled header span `0x08–0x67` or slot payload spans further would be fabrication — no code or byte evidence distinguishes fields inside them, so they are honestly reported as single unknown spans. (b) Every `_DAT_`-based RAM address is unrecoverable from the supplied files; claiming an `0x02xxxxxx`/`0x03xxxxxx` mirror address would be guessing.

---

## 6. Save Fuzzing & Counterfactual Verification Plan

General repair rule for every target below (except F6): after the mutation, repair checksums **in this order** — (1) if a slot byte changed, store `BE16(sum16(slot_block))` at the slot's header entry (`0x00`/`0x02`/`0x04`); (2) store `BE16(sum16(header[0x00..0x78] with bytes 0x06–0x07 zeroed))` at `0x06`. Without repair, the prediction for **every** target inside `0x00–0x137` is identical and already probe-confirmed: load validation fails in `FUN_080192c8` and the game factory-resets and rewrites a blank save (observable: save file returns to the cap-00-like blank image, boot behaves as first-run). Predictions below assume repair is applied, so they isolate the field's own effect. No paired `.ss` save states exist in this workspace (`states/` is empty), so each test is: patch `.sav` → cold-boot the ROM with the patched save → compare boot/UI/RAM behavior against the unpatched blank save.

| ID | Offset(s) | Mutation | Checksum repair | Predicted observable effect |
|---|---|---|---|---|
| F1 | `0x68` | Set to `0x01`, then `0xFF`, then `0xAB` (reproduce cap-01) | Header only | If the byte is gameplay progress (score/level/counter low byte), the corresponding HUD/menu value changes while slots stay blank; `0xAB` must reproduce cap-01 behavior exactly. No change at all → the byte is inert padding that happened to be rewritten, downgrading it to UNKNOWN |
| F2 | `0x06–0x07` | Flip low byte (`0x4F→0x4E` in cap-00) with **no** repair (negative control; replicates the pack probe at `0x7`) | None (by design) | Header validation fails in `FUN_08019364` → full factory reset → blank save rewritten. Already confirmed by the pack probe; re-running validates the test harness itself |
| F3 | `0x6C–0x6F` (`1M2A`) | Change one letter (`1M2B`), with header-checksum repair | Header only | Signature compare in `FUN_08019364` fails despite a valid checksum → full factory reset. Proves the magic is checked independently of the checksum (and, combined with F2, proves both gates exist) |
| F4 | `0x96` (slot 0 marker) | Set `0x20→0x00`, then `0x20→0x21` | Slot 0 entry, then header | If `0x20` is an initialized/empty marker, clearing it may make slot 0 present itself as absent/corrupt or alter a menu slot indicator, while the (repaired) checksum still passes — distinguishing "marker semantics" from "arbitrary payload". A crash or reset would instead mean the byte feeds a pointer/scale computation |
| F5 | `0xB4` (slot 0 `+0x3C`) | Set `0x00→0x01` **without** slot-checksum repair, header repaired only if needed (this byte is outside the header, so no header repair is strictly required) | None for the slot; none for the header | Discriminates the `0x40` vs `0x3C` covered-length discrepancy: if the save still loads, load-side validation really sums only `0x3C` bytes (`FUN_080192c8`) and these 4 bytes/slot are unvalidated; if it resets, the runtime length is effectively `0x40` and the decompiled `0x3C` is an artifact. Either outcome pins down a real code question |
| F6 | `0x138` (first unused byte) | Set `0xFF→0x00` | None | No observable effect whatsoever (never read/written). Any effect falsifies the used-range model (`0x138`) |
| F7 | `0x76`, `0x77` (flag bytes) | Set each in turn to `0x00`, `0x01`, `0x7F` (from `0xFF`) | Header only | Each byte is copied to a distinct global at boot (`FUN_0801909c`); watch for a changed default setting (e.g. sound on/off, language, difficulty, vibration) on first boot screen. One byte changing a setting identifies it; both inert → they are spare flags, downgrade to UNKNOWN |
| F8 | `0x78` (slot 0 payload head) | Set `0x00→0x01` | Slot 0 entry, then header | First payload byte of a slot: if slots are player profiles, expect slot 0 to become "occupied"/non-default in a select screen (name/level icon), or a RAM-visible change in the slot struct after load. No UI/RAM delta → payload head is unused in blank-profile logic |
| F9 | `0x00` (stored slot-0 checksum) | Flip one bit with **no** repair | None (by design) | Header checksum (which covers the table) fails first → factory reset. Confirms the table is header-covered and that validation order is header-before-slots; a slot-only rejection without reset would falsify the traced order |
| F10 | Whole header `0x08–0x67` | Fill with `0x01` bytes | Header only | Stress test for unmapped header payload: any boot/UI/RAM delta localizes live fields inside the reserved span (bisect afterwards); total inertness supports "reserved/zero" status for the whole span in blank-save logic |

RAM-side predictions to check alongside the UI (via emulator debugger on the EWRAM save-struct image after boot): F1 should show the mutated value at header `+0x68` in the loaded struct before any flush; F7 should show the two boot globals (written by `FUN_0801909c`) tracking `0x76`/`0x77`; F4/F8 should show the slot image loaded verbatim when checksums are repaired, proving the reader performs no additional per-field sanitization beyond the sums and the signature.

---

## Appendix: Corpus & Tooling Notes

- Samples: `saves/cap-00-future-0.sav` and `saves/cap-01-future-1.sav`, 512 bytes each, differing in exactly 2 bytes (`0x07`, `0x68`). `saves/hexdump_and_diffs.txt` agrees with the independent Python census performed for this report.
- The pre-extracted `ghidra/save_related_functions.c` seed (`FUN_080380a0`, modulo helper) is unrelated to saving; the real save cluster (`0x08019078`–`0x08019420`, I/O wrappers `0x08021fb4`/`0x080220c0`, EEPROM drivers `0x0803722c`–`0x08037558`) was located via size constants and the DMA busy-wait, then cross-checked against `callgraph.json` (which omits tail-jump edges; textual calls in `decompiled.c` complete the chains — e.g. `FUN_080193e0` shows no callgraph caller but is called in `FUN_08019420`'s body).
- Unrecoverable from the supplied files (stated plainly rather than guessed): absolute RAM mirror addresses (literal-pool values absent), the gameplay mutator of byte `0x68`, the caller of `FUN_080192a0`, and the semantics of all payload bytes that are zero/`0xFF` in both near-blank samples.

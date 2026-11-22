> **[← Back to Pirates of the Caribbean - Dead Man's Chest](Pirates-of-the-Caribbean-Dead-Mans-Chest)** · **[Save Data Index](Save-Data)** · Release Key: `B8QE-r0-55c61cd0ab12c4c8` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/pirates-of-the-caribbean-dead-mans-chest/pirates-of-the-caribbean-dead-mans-chest.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pirates-of-the-caribbean-dead-mans-chest/save-format.json) (`gbakit-save-research/1`).

# GBA Clean-Room Save Format Report — Pirates of the Caribbean: Dead Man's Chest (B8QE)

Release key `B8QE-r0-55c61cd0ab12c4c8` · Game code `B8QE` / header family `B8Q` · ROM SHA-256 `55c61cd0ab12c4c8e1cd4f7888f8f54e0f977816b17b789ef0706b319c495cae` · Community `comm-006`

All findings below derive only from the workspace corpus: `PACKET.md`, the two binaries in `saves/`, `decompiled.c`, `save_related_functions.c`, and `callgraph.json`, plus standard GBA hardware addresses supplied in the packet. No third-party game-specific source was used.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

Proven by both decompiled code and the real `.sav` bytes (`CONFIRMED_VERIFIED`):

- The medium is a 512-byte (4 Kbit) EEPROM, SDK tag `EEPROM_V124`, erased/fill byte `0xFF`.
- The file is one 24-byte global header at `0x00–0x17` followed by two independent 240-byte slots at `0x18–0x107` and `0x108–0x1F7`, with 8 unused trailing bytes at `0x1F8–0x1FF`.
- The header starts with the 8-byte ASCII magic `1100ABGP`. The code compares exactly those 8 bytes on load.
- The integrity algorithm is a negated 16-bit additive checksum: the sum (mod 2^16) of all twelve `u16` words in a block, including the stored checksum word, must be zero. The stored word is at the last two bytes of the block and equals `(-sum_of_all_preceding_words) & 0xFFFF`. On the physical EEPROM image the words must be read big-endian (MSB first), which is the serial EEPROM representation; both sample files verify exactly, and the natural little-endian reading is rejected (it yields `0x01FE`, not zero). See §4 for the reproduction output.
- Both captured slots are blank/invalid: each contains only its 8-byte zeroed clear marker and `0xFF` elsewhere, and each fails the same sum-to-zero test (`0xFF8C`). There is therefore no populated gameplay payload in this corpus to map.

Static-only (`CONFIRMED_STATIC`, from code but not observable in a populated sample):

- The full EEPROM driver stack (DMA3 serial transfer, read, write, verify, retry, type identification) and the header/slot manager functions and their caller chains (§3).
- The slot checksum uses the identical sum-to-zero primitive over 120 `u16` words, stored at slot offset `+0xEE`.
- The boot init path rewrites a default header and clears both slots when the header fails validation.

Hypotheses / unknowns (`HYPOTHESIS` / `UNKNOWN`):

- The semantics of header bytes `0x08–0x15` (except that `0x0C` and `0x10` are the only bytes that changed between captures, in a checksum-preserving `+1/−1` pair). No populated slot exists, so all slot payload fields at offsets `0x20` onward are unknown.
- Exact RAM mirror addresses: Ghidra left every global as an unresolved `_DAT_…`/`iRam…` symbol, so no `0x02xxxxxx`/`0x03xxxxxx` address can be stated honestly. The RAM structures are identified by the functions that own them (§3, §5).
- The direct caller of the boot entry `FUN_0802b82c`: no direct call exists in the 288-function corpus or callgraph; it is reached indirectly (every function ends in an `UNRECOVERED_JUMPTABLE`, so indirect/state-table dispatch is invisible to this corpus).

Why not HIGH: the header, geometry, driver, and checksum are verified, but there is no valid populated slot sample, so the actual gameplay payload layout is completely unobserved.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | EEPROM, 512 bytes (4 Kbit, `eeprom512`) | Packet metadata `EEPROM 4K`; both `.sav` files are 512 bytes; `FUN_080127e0` calls `FUN_080410d8(4)` (EEPROM type 4) before every access |
| SDK tag | `EEPROM_V124` (ROM string `EEPROM_V124@15258152`) | Packet §1 |
| Fill / erased byte | `0xFF` | 472 of 512 bytes in each sample are `0xFF`; erased EEPROM reads as all-ones |
| Access method | Serial bitstream via DMA3 to the EEPROM port at `0x0D000000` | `FUN_08041264`/`FUN_080411a0` pass `0xd000000` to the DMA helper `FUN_08041120` |
| Block unit | 8 bytes (64 bits) | `FUN_08012700`/`FUN_08012768` shift byte offsets and lengths right by 3; read/write drivers move 4 `u16` per block |

Layout (offsets are EEPROM byte offsets, identical to `.sav` file offsets):

```
0x000 ┌────────────────────────────────────────────┐
      │ Global header, 24 bytes (0x18)              │  magic + fields + checksum @0x16
0x018 ├────────────────────────────────────────────┤
      │ Slot 0, 240 bytes (0xF0)                    │  clear marker 0x18–0x1F, payload/checksum @0x106
0x108 ├────────────────────────────────────────────┤
      │ Slot 1, 240 bytes (0xF0)                    │  clear marker 0x108–0x10F, payload/checksum @0x1F6
0x1F8 ├────────────────────────────────────────────┤
      │ Unused, 8 bytes (always 0xFF in samples)    │
0x200 └────────────────────────────────────────────┘
```

Geometry proof:

- Header size `0x18`: `FUN_0802b7d0` and `FUN_0802bc4c` read/write exactly `0x18` bytes at EEPROM offset 0 and sum 12 `u16` words (`0xC` iterations).
- Slot size `0xF0` and stride: `FUN_0802bbe0(param)` reads at EEPROM offset `param * 0xF0 + 0x18` for `0xF0` bytes; `FUN_0802b82c` writes the clear marker at `0x18` and then `0x18 + 0xF0 = 0x108`; `FUN_0802b82c` also allocates the slot RAM buffer with `FUN_08025028(0xF0)`.
- Slot count = 2: the loader `FUN_0802bb44` loops slot indices 0 and 1 only (`if (1 < uVar7)` exit after the second iteration). `0x18 + 2*0xF0 = 0x1F8`, leaving exactly the observed 8 trailing bytes; a third slot cannot fit.
- Observed bytes match the geometry exactly: the only non-`0xFF` regions are `0x00–0x1F` (header plus slot 0's 8-byte clear marker; bytes `0x14–0x15` are `0xFF` inside the header's sentinel word) and `0x108–0x10F` (slot 1's clear marker).

Redundancy and selection rules:

- **No mirroring or backup copy exists.** There is a single header and two independent gameplay slots; no duplicate header, no A/B generation pair, and no copy-selection-by-sequence logic anywhere in the traced code.
- The header is protected by rewrite-if-different, not by a backup: `FUN_0802b764` recomputes the header checksum in RAM, compares all 24 bytes (6 `u32` compares) against EEPROM, and rewrites EEPROM only when they differ.
- The two slots are alternative save games, not redundant copies of each other. At boot, `FUN_0802bb44` loads each slot independently, validates its checksum, and marks a per-slot validity flag (descriptor byte at slot-descriptor `+0x2C`); an invalid slot's 8-byte descriptor is zeroed, a valid slot is adopted. Selection is therefore per-slot validity, never newest-wins.
- **Generation/sequence counters: none found.** No field is incremented on each save or compared across copies. The only values that changed between the two captures are header bytes `0x0C` (`0x00 → 0x01`) and `0x10` (`0x10 → 0x0F`), a coupled `+1/−1` pair that preserves the header checksum (see §4); whether either is a counter is a hypothesis, not a generation mechanism (nothing in code compares them across copies).
- Write reliability is provided at the driver level instead of by redundancy: writes are verified by read-back compare (`FUN_080413c4`) with up to 3 additional retries in `FUN_08012768`, and reads likewise retry up to 3 times in `FUN_08012700`.

## 3. Save Writer, Reader & Caller-Chain Architecture

Every function below is Thumb code in the `0x08xxxxxx` ROM image. Two tracing methods were used and are stated per chain: (a) direct `func_0x…`/`FUN_…` call sites in `decompiled.c`, and (b) the `callers`/`callees` edges in `callgraph.json`. Both agree wherever the callgraph has edges. The callgraph is incomplete by construction: every function terminates in an unrecovered jump table, so indirect calls are missing from it; where the two disagree, the decompiled call site wins. RAM globals appear only as unresolved `_DAT_0802xxxx` symbols (the literal pointer values were not recovered), so RAM mirrors are named by their owning function, not by address.

### 3.1 Low-level hardware I/O driver

| Function | Role | Evidence |
|---|---|---|
| `FUN_08041120` | DMA3 transfer primitive: saves a bus/wait control register, programs DMA source (`param_1`), destination (`param_2`), and count `param_3 \| 0x80000000` (DMA enable), then polls the count register's `0x8000` busy bit until clear and restores the saved register. Register identities (DMA3 SAD/DAD/CNT at `0x040000D4/D8/DC`, WAITCNT at `0x04000204`) follow the packet's standard GBA map and the register ordering in the code; the literal `_DAT_08041180–0804119c` values are unresolved, so this is `CONFIRMED_STATIC`. | Callers: `FUN_080411a0`, `FUN_08041264` only |
| `FUN_080410d8` | EEPROM type identification (`IdentifyEEPROM` in the Nintendo library pattern): argument `4` selects the 4-Kbit device descriptor, `0x40` a larger one, anything else returns 1 (unsupported). Sets the descriptor (block count at `+4`, address-bit count at `+8`) consumed by the read/write drivers. | Called by `FUN_080127e0` with argument `4` |
| `FUN_080127e0` | EEPROM access preamble: snapshots two bus registers, calls `FUN_080410d8(4)`, returns whether identification succeeded. Called at the start of every read/write transaction. | Called by `FUN_08012700`, `FUN_08012768` |
| `FUN_08012828` | EEPROM access epilogue: restores the two bus registers saved by `FUN_080127e0`. | Called by `FUN_08012700`, `FUN_08012768` |
| `FUN_080411a0` | **Read one 8-byte EEPROM block.** Rejects block indices ≥ the descriptor's block count. Builds the address bitstream (address bits, MSB first, preceded by the read opcode bits `1,1`) on the stack, DMAs `addr_bits + 3` halfwords to `0x0D000000`, then DMAs `0x44` halfwords back from `0x0D000000`, and reassembles four `u16` words bit by bit (each word shifted left, one received bit at a time), storing them into the destination in reverse word order within the block. Returns 0 on success. | Caller: `FUN_080413c4`, `FUN_08012700` path |
| `FUN_08041264` | **Write one 8-byte EEPROM block.** Expands the address and the four source `u16` words (MSB first) into a stack bitstream, DMAs `addr_bits + 0x43` halfwords to `0x0D000000`, then waits for the EEPROM ready bit (`0x0D000000 & 1`) with a timer-based timeout (accumulated timer deltas against a `0x88` budget, reading the timer register pair behind `_DAT_08041350`). Returns 0 on success, a library error value on timeout. | Caller: via wrapper `FUN_08041250` only |
| `FUN_08041250` | Write wrapper: calls `FUN_08041264(param_1, param_2, 1)` (wait-for-ready enabled) and returns its status. | Caller: `FUN_08012768` |
| `FUN_080413c4` | **Verify one block:** reads the block back with `FUN_080411a0` and compares all four `u16` words against the source; returns `0x8000` on the first mismatch, 0 when identical. | Caller: `FUN_08012768` |

The serial format explains the byte order found in §4: bits and words are clocked MSB-first, and the read path reassembles each `u16` MSB-first, so a `u16` stored in the `.sav` image appears big-endian relative to the little-endian RAM image.

### 3.2 Mid-level EEPROM block transfer (retry layer)

| Function | Role |
|---|---|
| `FUN_08012700` | **Read** `param_2` bytes (converted to 8-byte blocks by `>> 3`) from EEPROM byte offset `param_1` (also `>> 3`) into RAM at `param_3`. Runs the `FUN_080127e0` preamble; if EEPROM identification fails it returns 0 without touching memory. Each block is read with `FUN_080411a0`, retrying a failing block up to 3 more times before giving up. Returns 1 on success. Callers: `FUN_0802b764`, `FUN_0802b7d0`, `FUN_0802bbe0`. |
| `FUN_08012768` | **Write** `param_2` bytes from RAM `param_3` to EEPROM byte offset `param_1`, block by block. Each block is written with `FUN_08041250` and verified with `FUN_080413c4`, retrying the write+verify pair up to 3 more times on mismatch. Returns 1 on success. Callers: `FUN_0802b764`, `FUN_0802b82c`, `FUN_0802bc4c`. Note the decompiler shows the third argument dropped at the `FUN_0802bc4c` call site (a known Ghidra artefact); the callee signature and all other call sites confirm the 3-argument form. |
| `FUN_080126f8` | Empty stub (immediate return) called once by `FUN_0802b82c` before header validation; a no-op in this build. |

### 3.3 Serialization, checksum, and header/slot managers

| Function | Role |
|---|---|
| `FUN_0802bc28` | **Checksum primitive.** Sums `param_2 >> 1` consecutive `u16` words starting at `param_1` into a 16-bit accumulator (natural mod-2^16 wrap) and returns it. Used for both the 24-byte header (`0x18`) and the 240-byte slot (`0xF0`). Callers (textual): `FUN_0802b764`, `FUN_0802bbb4`. |
| `FUN_0802b7d0` | **Load and validate header.** Reads 24 bytes at EEPROM 0 into the header RAM struct via `FUN_08012700(0, 0x18, struct)`, sums all 12 words inline (same primitive, hand-unrolled), and only if the sum is zero compares the first 8 bytes byte-by-byte against the ROM magic template (the `iRam0802b824`/`iRam0802b828` pair). Returns the read status on success, 0 on checksum or magic failure. Caller: `FUN_0802b82c`. |
| `FUN_0802bc4c` | **Initialise and write default header.** Copies a 24-byte ROM template (`FUN_080251f8` memcpy) into the header RAM struct, sums its 12 words, stores the negated sum into word 11 (byte offset `0x16`) so the total is zero, and writes the header with `FUN_08012768(0, 0x18, struct)`. This is the factory/blank header, including the `1100ABGP` magic. Caller: `FUN_0802b82c` (only when validation failed). |
| `FUN_0802b764` | **Validate-or-repair header and flush.** Reads EEPROM header to the stack; zeroes the RAM struct's checksum word, recomputes it as `-FUN_0802bc28(struct, 0x18)`, stores it at `+0x16`, then compares the full 24 bytes against EEPROM. If identical, returns 0 (no write). If different, writes the RAM header via `FUN_08012768(0, 0x18, struct)` and returns 1 on success. This is the only function that persists in-RAM header mutations made by gameplay code. Caller: `FUN_0801d720`. |
| `FUN_0802bbb4` | **Validate loaded slot.** Sets the slot's descriptor validity byte (`descriptor + 0x2C`) to whether `FUN_0802bc28(slot_buffer, 0xF0) == 0`, and returns that boolean. Caller: `FUN_0802bb44`. |
| `FUN_0802bbe0` | **Load one slot.** `FUN_08012700(slot * 0xF0 + 0x18, 0xF0, *(global + 0x18))` — reads slot `param_1` from EEPROM into the shared 240-byte slot RAM buffer whose pointer lives at offset `+0x18` of the save-manager global. Caller: `FUN_0802bb44`. |
| `FUN_0802bb44` | **Load all slots at boot.** For slots 0 and 1: loads the slot (`FUN_0802bbe0`), validates it (`FUN_0802bbb4`, retrying the load once on failure). If invalid, zeroes the slot's 8-byte descriptor (`FUN_0802518c(..., 0, 8)`). If valid, adopts the slot buffer as the active data pointer (global `+0x34 = *(global + 0x18)`, `+0x38 = 0`) and calls `FUN_0801e358` (outside the save corpus; a per-slot post-load hook whose body was not in the decompiled set). Caller: `FUN_0802b82c`. |
| `FUN_0802b894` | **Clear slot RAM buffer:** `FUN_0802518c(*(global + 0x18), 0, 0xF0)` (memset the 240-byte slot buffer to zero). Caller: `FUN_0802b82c`. |
| `FUN_080251f8` / `FUN_0802518c` / `FUN_08025028` | Support library: word-wise memcpy / memset / arena allocator. `FUN_0802b82c` allocates the 240-byte slot buffer with `FUN_08025028(0xF0)` and stores it at `*(manager + 0x18)`; every slot load, clear, and checksum then operates on that buffer. |
| `FUN_0802b82c` | **Boot/save-system initialisation (entry).** Allocates the slot buffer, calls the `FUN_080126f8` stub, validates the header with `FUN_0802b7d0`. On header failure: writes the default header (`FUN_0802bc4c`), clears the slot RAM buffer (`FUN_0802b894`), and writes only the first 8 zero bytes of each slot to EEPROM (`FUN_08012768(0x18, 8, buffer)` and `FUN_08012768(0x108, 8, buffer)`) — exactly the clear markers observed in both samples, leaving the rest `0xFF`. Then calls `FUN_08037570` with the manager's byte `+10` (a mode/language dispatch outside the save corpus) and loads both slots with `FUN_0802bb44`. No direct caller exists in the corpus (indirect dispatch; see §1). |

### 3.4 Caller chains (complete, as traced)

Read path (boot):

```
(indirect entry) FUN_0802b82c
  └─ FUN_0802b7d0                      header validate
  │    └─ FUN_08012700(0, 0x18, hdr)   block read ×3
  │         └─ FUN_080127e0 → FUN_080410d8(4)        EEPROM identify (4 Kbit)
  │         └─ FUN_080411a0(block, dst)              per 8-byte block
  │         │    └─ FUN_08041120(bitstream, 0x0D000000, bits+3)   DMA3 out
  │         │    └─ FUN_08041120(0x0D000000, bits, 0x44)          DMA3 in
  │         └─ FUN_08012828                          bus restore
  ├─ (header invalid) FUN_0802bc4c → memcpy template, checksum, FUN_08012768(0, 0x18, hdr)
  ├─ (header invalid) FUN_0802b894 → memset slot buffer, 0xF0
  ├─ (header invalid) FUN_08012768(0x18, 8, buf) / FUN_08012768(0x108, 8, buf)   slot clear markers
  └─ FUN_0802bb44                      load slots 0,1
       └─ FUN_0802bbe0(slot) → FUN_08012700(slot*0xF0+0x18, 0xF0, buf)
       └─ FUN_0802bbb4(slot) → FUN_0802bc28(buf, 0xF0)     slot checksum
```

Write path (header flush from gameplay):

```
FUN_08022f5c                           caller in callgraph: none (state dispatch)
  └─ FUN_0801d720                      mutates header RAM struct (see below)
       └─ FUN_0802b764                 re-checksum, compare, write-if-different
            └─ FUN_08012700(0, 0x18, stack)        read current EEPROM header
            └─ FUN_0802bc28(struct, 0x18)          checksum primitive
            └─ FUN_08012768(0, 0x18, struct)       block write ×3 (only if changed)
                 └─ FUN_08041250(block, src) → FUN_08041264 → FUN_08041120(…, 0x0D000000, …)
                 └─ FUN_080413c4(block, src) → FUN_080411a0   read-back verify
```

How each caller mutates the in-RAM save struct before flushing:

- `FUN_0801d720` is the only gameplay-side header mutator in the corpus. Before calling `FUN_0802b764`, it copies fields from a second RAM object (behind `_DAT_0801d790`) into the header struct (behind `_DAT_0801d78c`): struct bytes `+8` and `+9` from source `+0x24`/`+0x25`, byte `+10` from source `+0x27`, byte `+11` set to constant `1`, byte `+13` merged as `(old & 0x7F) | (source_byte(+0x26) << 7)`, byte `+17` from source `+0x48`, and the `u16` at `+12` conditionally OR-ed with flag `0x400` when the source word at `+0x14` has bit `0x400` set. It also calls `FUN_08035098`/`FUN_080350a4` around the flush (outside the save corpus). Because the EEPROM image stores each `u16` MSB-first (§4), RAM byte offsets `+12/+13` and `+16/+17` correspond to `.sav` bytes `0x0D/0x0C` and `0x11/0x10` respectively if the pair is treated as one `u16`; treated as individual bytes, the mutated `.sav` bytes `0x0C` and `0x10` are the high bytes of those two words. The exact byte-vs-word correspondence cannot be resolved further from this corpus (the RAM pointer literals are unrecovered), so §5 records both mappings and marks semantics as hypotheses.
- `FUN_08022f5c`, the sole caller of `FUN_0801d720` (callgraph edge and textual call site agree), reaches it on one branch of a state dispatch: it copies a mode byte into the source object (`+0x27`), calls `FUN_08037570` (mode set), and when a status word masked with `0xFFFFFF7F` is not 7 it sets state fields (`+8 = 2`, `+0xC = 0`, `+0x10 = 2`, `+0x14 = 0x10`), calls `FUN_0802551c(2, 0, 0xC)` and `FUN_0802d8f0(0x3F)`, then `FUN_0801d720`. It is a menu/state transition handler; its own caller is not in the corpus.
- No function in the corpus writes a populated slot: the only slot EEPROM writes are the 8-byte clear markers in `FUN_0802b82c`. A gameplay slot-save function either was not traced into this 288-function corpus or dispatches indirectly to `FUN_08012768` with a slot offset; this is stated as an open question rather than guessed.
- Header template initialisation in `FUN_0802bc4c` mutates RAM by memcpy from ROM, then writes the checksum word at `+0x16` (`_DAT_0802bc88[0xB]` in `u16` indexing) before the EEPROM write; `FUN_0802b764` does the same at byte offset `+0x16` after zeroing it first. Both produce the identical sum-to-zero invariant.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### Magic

- Offset `0x00`, 8 bytes, ASCII `1100ABGP` (`31 31 30 30 41 42 47 50`).
- Verified in sav: present identically in both samples.
- Verified in code: `FUN_0802b7d0` compares the first 8 bytes of the loaded header against an 8-byte ROM template, but only after the checksum passes; `FUN_0802bc4c` writes that template (via the ROM default header) when initialising. A header failing either test is treated as blank and reinitialised by `FUN_0802b82c`. This matches the packet's cold-reload probe: mutating byte `0x0C` (checksum-covered) caused the save to be reverted/rewritten as blank.

### Checksum formula

```
covered block      : header 0x00–0x17 (12 words) or one slot (120 words)
word interpretation: u16, big-endian in the .sav image (MSB-first serial EEPROM order);
                     equivalently the little-endian u16 array in RAM
stored field       : last word of the block — header offset 0x16, slot offset +0xEE
formula            : stored = (-(sum of all preceding u16 words)) mod 2^16
validity rule      : (sum of ALL u16 words in the block, including stored) mod 2^16 == 0
```

Decompiled proof:

- Primitive `FUN_0802bc28`: `sVar1 = 0; for (n = param_2 >> 1; n; n--) sVar1 += *param_1++;` — a plain 16-bit additive sum, no seed, no complement step, no CRC polynomial, no XOR.
- Store side, `FUN_0802bc4c`: after copying the template and summing its 12 words, `_DAT_0802bc88[0xB] = -sVar2;` — word index 11 = byte offset `0x16`. `FUN_0802b764` does the same at byte offset `+0x16` after first zeroing that word, then compares the whole block.
- Check side, `FUN_0802b7d0` (header, inline 12-word sum, requires `sVar2 == 0` before the magic compare) and `FUN_0802bbb4` (slot, `FUN_0802bc28(buf, 0xF0) == 0`).

Endianness: the code sums RAM `u16` values (little-endian CPU). In the `.sav` image the same test only passes when the words are read big-endian, because the EEPROM driver clocks data MSB-first (`FUN_080411a0` reassembles each word by shifting received bits in from the LSB side; `FUN_08041264` expands each word MSB-first). Reading the samples little-endian gives `0x01FE` for both headers — a clean rejection of the LE interpretation, not a near miss.

### Python verification output (actual run against `saves/*.sav`)

```
== saves/cap-00-future-0.sav size=512 sha256=934649b671d418362e1c7796142e945e530da32a7d18a2d2c89f7500a05a064e
 header u16BE=['0x3131', '0x3030', '0x4142', '0x4750', '0x0', '0x0', '0x0', '0x509', '0x1005', '0x0', '0xffff', '0x100']
 header sum16BE(all12)=0x0000 stored@0x16=0x0100 computed(-sum first11)=0x0100 match=True
 header sum16LE(all12)=0x01fe (rejected)
 magic=b'1100ABGP' bytes 0x0C=0 0x10=16
 slot0 @0x018-0x107 sum16(all120)=0xff8c stored_last@+0xEE=0xffff computed=0x0073 valid=False ff=232 zero=8
 slot1 @0x108-0x1f7 sum16(all120)=0xff8c stored_last@+0xEE=0xffff computed=0x0073 valid=False ff=232 zero=8
 trailing 0x1F8-0x1FF=ffffffffffffffff
== saves/cap-01-future-1.sav size=512 sha256=86a1a014020211c13bf55f3201cf2ce5391103f14711bbae554ce89ee569878c
 header u16BE=['0x3131', '0x3030', '0x4142', '0x4750', '0x0', '0x0', '0x100', '0x509', '0xf05', '0x0', '0xffff', '0x100']
 header sum16BE(all12)=0x0000 stored@0x16=0x0100 computed(-sum first11)=0x0100 match=True
 header sum16LE(all12)=0x01fe (rejected)
 magic=b'1100ABGP' bytes 0x0C=1 0x10=15
 slot0 @0x018-0x107 sum16(all120)=0xff8c stored_last@+0xEE=0xffff computed=0x0073 valid=False ff=232 zero=8
 slot1 @0x108-0x1f7 sum16(all120)=0xff8c stored_last@+0xEE=0xffff computed=0x0073 valid=False ff=232 zero=8
 trailing 0x1F8-0x1FF=ffffffffffffffff
diff [('0xc', 0, 1), ('0x10', 16, 15)]
mutate 0x0C: sum=0x0100 -> invalid unless stored repaired to 0x0000
```

Interpretation of the inter-sample diff: byte `0x0C` is the high byte of header word 6 (`0x0000 → 0x0100`) and byte `0x10` is the high byte of word 8 (`0x1005 → 0x0F05`). The `+0x0100` and `−0x0100` changes cancel, so the checksum word (`0x0100`) and the sum-to-zero invariant are unchanged between captures. This is precisely why the packet's profile flags `0x0C` and `0x10` as a coupled candidate span: they are two halves of one checksum-preserving update, not two independent checksums. It also confirms the checksum covers the whole header: a lone mutation at `0x0C` (the packet's probe) breaks the sum (`0x0100 ≠ 0`) and the game discards the save.

Slot checksum status: both slots in both files are invalid (`0xFF8C`), consistent with the boot code path that wrote only their 8-byte zero clear markers onto erased (`0xFF`) EEPROM. Their stored last word reads `0xFFFF` (erased), while a valid blank-payload slot would require `0x0073` given the current preceding words.

## 5. Complete Field Map Table

RAM mirror addresses are `null`/unresolved throughout: every global in the decompilation is an unrecovered `_DAT_…` symbol. "Header RAM struct" means the object owned by `FUN_0802b7d0`/`FUN_0802bc4c`/`FUN_0802b764`; "slot RAM buffer" means the 240-byte allocation from `FUN_08025028(0xF0)` stored at save-manager `+0x18`. Writers/readers list EEPROM-side functions; `FUN_08012700` = read, `FUN_08012768` = write.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| 0x00 | 8 | ascii | header RAM struct +0 (unresolved) | `FUN_0802bc4c` via ROM template → `FUN_08012768` | `FUN_0802b7d0` (8-byte compare after checksum) via `FUN_08012700` | `1100ABGP` in both files | CONFIRMED_VERIFIED | Written once at header initialisation; compared on every boot load; never updated by gameplay code in corpus |
| 0x08 | 4 | bytes / 2×u16 BE on media | header RAM struct +8 | `FUN_0801d720` sets bytes +8, +9, +10 from source object and +11 = 1, then `FUN_0802b764` → `FUN_08012768` | `FUN_0802b7d0`, `FUN_0802b764` (full-block compare) | `00 00 00 00` in both files | CONFIRMED_STATIC | RAM bytes copied from a second game object at a state transition (`FUN_08022f5c` → `FUN_0801d720`); observed zero because that transition's values were zero (or the flush had not run) in these captures. Note +11 is forced to 1 in RAM, yet the image shows 0 — the captures predate or bypass that flush, or the byte lands at the paired offset; semantics unknown |
| 0x0C | 2 | u16 BE on media (byte 0x0C is high byte) | header RAM struct +12 (u16) | `FUN_0801d720` conditionally ORs flag `0x400` into the u16 at +12; flushed by `FUN_0802b764` | `FUN_0802b7d0` (via checksum), `FUN_0802b764` | `0x0000` (cap-00) → `0x0100` (cap-01); byte `0x00 → 0x01` | HYPOTHESIS | Only changing word besides 0x10; coupled +0x0100/−0x0100 pair preserves checksum. Byte-level reading: a counter incremented 0→1. Word-level reading: high-byte field. Semantics unknown; integrity-critical because checksum-covered (packet probe at 0x0C reverted the save) |
| 0x0E | 2 | u16 BE on media | header RAM struct +14 | ROM template (`FUN_0802bc4c`); no gameplay writer traced | `FUN_0802b7d0` (via checksum) | `0x0509` in both files | HYPOTHESIS | Constant across captures; candidate version/config pair (bytes `05`, `09` if read as bytes). Part of the default template |
| 0x10 | 2 | u16 BE on media (byte 0x10 is high byte) | header RAM struct +16 (byte +17 written by `FUN_0801d720` from source +0x48) | `FUN_0801d720` byte +17; flushed by `FUN_0802b764` | `FUN_0802b7d0` (via checksum), `FUN_0802b764` | `0x1005` (cap-00) → `0x0F05` (cap-01); byte `0x10: 16 → 15` | HYPOTHESIS | Decrements in lockstep with the 0x0C increment, preserving the checksum. Byte-level reading: a value counting down 16→15 (e.g. lives/credits/level-like quantity); word-level: high-byte field. Semantics unknown |
| 0x12 | 2 | u16 BE on media | header RAM struct +18 | ROM template (`FUN_0802bc4c`) | `FUN_0802b7d0` (via checksum) | `0x0000` in both files | CONFIRMED_STATIC | Template field, never observed non-zero; no gameplay writer traced |
| 0x14 | 2 | u16 BE on media | header RAM struct +20 | ROM template (`FUN_0802bc4c`) | `FUN_0802b7d0` (via checksum) | `0xFFFF` in both files | HYPOTHESIS | Erased-looking sentinel inside an otherwise written header; candidate "unset" marker (e.g. no value recorded). Written as part of the template (header was rewritten by init code, so this is deliberate, not residual erase) |
| 0x16 | 2 | u16 BE on media (checksum) | header RAM struct +22 | `FUN_0802bc4c` (`word[11] = -sum`), `FUN_0802b764` (zero, sum, negate) → `FUN_08012768` | `FUN_0802b7d0` (sum-to-zero) | `0x0100` in both files | CONFIRMED_VERIFIED | Recomputed on every header flush; formula verified on both samples (§4). Stored value unchanged between captures because the 0x0C/0x10 changes cancel |
| 0x18 | 8 | bytes (slot 0 clear marker / payload start) | slot RAM buffer +0 | `FUN_0802b82c` → `FUN_08012768(0x18, 8, zeroed buffer)` on header-invalid boot | `FUN_0802bbe0(0)` → `FUN_08012700` at boot load | `00` ×8 in both files | CONFIRMED_VERIFIED | Zeroed by boot init after `FUN_0802b894` memset; in a populated slot these are the first 8 payload bytes (writers unknown, see open questions) |
| 0x20 | 230 | bytes (slot 0 payload, up to checksum) | slot RAM buffer +8 | none traced (erased state) | `FUN_0802bbe0(0)`, checksum `FUN_0802bbb4` | `0xFF` ×230 in both files | UNKNOWN | Never written in these captures; payload layout unobservable without a valid slot sample |
| 0x106 | 2 | u16 BE on media (slot 0 checksum, slot offset +0xEE) | slot RAM buffer +0xEE | none traced (would be `-FUN_0802bc28(buf, 0xF0)` by analogy with header; no slot-flush function in corpus) | `FUN_0802bbb4` sum-to-zero over 120 words | `0xFFFF` (erased); required value for current content would be `0x0073` | CONFIRMED_STATIC | Static rule proven from `FUN_0802bbb4`/`FUN_0802bc28`; stored value in samples is erased, and the slot correctly fails validation |
| 0x108 | 8 | bytes (slot 1 clear marker / payload start) | slot RAM buffer +0 (shared buffer, loaded per slot) | `FUN_0802b82c` → `FUN_08012768(0x108, 8, zeroed buffer)` | `FUN_0802bbe0(1)` → `FUN_08012700` | `00` ×8 in both files | CONFIRMED_VERIFIED | Same clear-marker mechanism as slot 0 |
| 0x110 | 230 | bytes (slot 1 payload, up to checksum) | slot RAM buffer +8 | none traced (erased state) | `FUN_0802bbe0(1)`, checksum `FUN_0802bbb4` | `0xFF` ×230 in both files | UNKNOWN | As slot 0 payload |
| 0x1F6 | 2 | u16 BE on media (slot 1 checksum, slot offset +0xEE) | slot RAM buffer +0xEE | none traced | `FUN_0802bbb4` sum-to-zero | `0xFFFF` (erased); required `0x0073` for current content | CONFIRMED_STATIC | Same static rule as slot 0 checksum |
| 0x1F8 | 8 | bytes (unused) | none | none | none | `0xFF` ×8 in both files | CONFIRMED_STATIC | Beyond header + 2 slots (`0x18 + 2×0xF0 = 0x1F8`); no function in the corpus addresses EEPROM offsets ≥ 0x1F8 |

## 6. Save Fuzzing & Counterfactual Verification Plan

No emulator save states (`states/` is empty) accompany this corpus, so every test below is specified as: patch the `.sav`, repair the checksum where stated, cold-boot, and observe. "Repair" always means recomputing the negated sum-to-zero word of the affected block: for the header, `stored@0x16 = (-sum of BE u16 words 0..10) & 0xFFFF`, stored big-endian; for a slot, the same over its 119 preceding words at slot offset `+0xEE`. Predictions follow from `FUN_0802b82c`/`FUN_0802b7d0`/`FUN_0802bb44`: a header failing checksum or magic is replaced by the default header and both slots are re-cleared (first 8 bytes zeroed); a slot failing its checksum is marked invalid and its descriptor zeroed while the other slot is unaffected.

| # | Mutation | Checksum repair | Predicted observable effect |
|---|---|---|---|
| 1 | Flip one bit at `0x0C` (e.g. `0x00 → 0x01`) with no repair | No | Header sum becomes `0x0100 ≠ 0`. Save rejected at boot: default header rewritten, both slot clear markers rewritten, game boots as blank/first-run. Already corroborated by the packet's cold-reload probe at `0x0C` (`reverted_to_blank_on_mutation: true`). Control test for the whole plan. |
| 2 | Same flip at `0x0C` | Yes (recompute word at `0x16`) | Header accepted (sum zero, magic intact). If the field is gameplay-visible, the changed quantity appears in the menu/profile UI; if nothing visible changes, the field is internal (flag/counter). Distinguishes field semantics without breaking integrity. |
| 3 | Set byte `0x0C` to `0x02`, `0x10`, `0xFF` in separate runs | Yes each time | Dose-response: a monotonic UI/RAM response identifies a counter/level; a binary response identifies a flag; no response at any value marks it padding-adjacent or a pure high-byte of a wider field (then repeat at `0x0D`). |
| 4 | Decrement/increment byte `0x10` (`0x10 → 0x0F` reproduces cap-01; also try `0x11`, `0x00`) | Yes | Mirrors the natural inter-capture change. A visible quantity (lives, credits, chapter, difficulty) should track the byte; hitting `0x00` tests underflow/boundary handling (clamp, wrap, or new-game trigger). |
| 5 | Apply the coupled pair `0x0C += 1`, `0x10 −= 1` together | Not needed (sum preserved — verify stored word stays `0x0100`) | Reproduces cap-01 from cap-00 byte-for-byte. Boot must accept with no rewrite; any visual delta vs. cap-00 isolates the gameplay meaning of the pair. This is the highest-value single test. |
| 6 | Corrupt one magic byte (`0x00`: `0x31 → 0x32`) | Yes (repair sum so only magic fails) | Header rejected despite valid checksum: proves the magic compare in `FUN_0802b7d0` is a second, independent gate. Expect the same blank-boot as test 1. |
| 7 | Corrupt the stored checksum word only (`0x16–0x17`) | No | Header rejected; blank boot. Confirms no secondary/backup header exists (the game must not recover the old values from anywhere). |
| 8 | Write a synthetic valid slot 0: payload all `0x00` except set word at `+0xEE` to `0x0000` (all-zero 120 words sum to zero), leave slot 1 erased | Slot checksum is self-consistent by construction | `FUN_0802bb44` must mark slot 0 valid and adopt it. Observe whether the game shows an "empty but present" profile, crashes, or sanitises fields — revealing which payload offsets are read first and their valid ranges. Then flip single payload bytes (repairing the slot checksum each time) to bisect field boundaries, starting at `0x18–0x1F` (the clear-marker region, first bytes read). |
| 9 | Copy slot 0's synthetic valid image over slot 1 (and vice versa) | Already valid | Both slots valid with identical content: the loader must present both; any preference/order reveals UI selection. Then invalidate only slot 1's checksum: slot 0 must survive — proving per-slot independence and the absence of cross-slot redundancy. |
| 10 | Set header word `0x14–0x15` from `0xFFFF` to `0x0000` | Yes | Tests the sentinel hypothesis: if `0xFFFF` means "unset", zeroing may create a phantom record/profile or change menu state; no effect marks it as an ordinary template constant. |
| 11 | Write non-`0xFF` bytes into the unused tail `0x1F8–0x1FF` | No (outside all checksums) | Must be a no-op: file preserved byte-for-byte after a boot/save cycle, confirming the region is truly unaddressed. Any rewrite reveals an undocumented third structure. |
| 12 | Truncate/extend the file (256 or 1024 bytes) or flip a bit in the erased slot payload (`0x20`) without repair | No | Slot already invalid: boot behaviour must be identical to the unmutated file (slot stays invalid, header accepted, no blank-reset). Proves erased-region bytes are never interpreted before the checksum gate. |

RAM-side confirmation for tests 2–5 (when a debugger or save state is available): after boot, the header RAM struct (the object read by `FUN_08012700(0, 0x18, …)` in `FUN_0802b7d0`) must contain the patched words in little-endian form — i.e. `.sav` bytes `0x0C–0x0D` appear byte-swapped in RAM. Observing that swap directly would close the one remaining static-only link (the unrecovered `_DAT_` pointer values) and pin the RAM mirror address.

### Open questions

- What are the semantics of header bytes `0x08–0x15`, in particular the coupled `0x0C`/`0x10` pair and the `0xFFFF` word at `0x14`?
- Where is the gameplay slot-write function (populate payload, compute slot checksum at `+0xEE`, call `FUN_08012768` at a slot offset)? It is absent from the 288-function corpus; a valid populated slot sample or a wider trace is required.
- What are the literal RAM addresses behind the `_DAT_0802b7c0`/`_DAT_0802b800`/`_DAT_0802bc88` header struct and the save-manager global (`+0x18` slot buffer, `+0x34` active pointer)? Recovering the pointer literals from ROM would convert every "unresolved" RAM mirror above into an address.
- Who calls `FUN_0802b82c` (boot init) and `FUN_08022f5c` (state dispatch)? Both are reached indirectly; the jump tables were not recovered.
- What does `FUN_0801e358` (per-valid-slot post-load hook, called by `FUN_0802bb44`) do with the adopted slot buffer? Its body is outside the corpus and it likely defines which payload fields are consumed first.

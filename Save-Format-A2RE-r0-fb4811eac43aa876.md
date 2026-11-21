> **[← Back to Save Formats Index](Save-Formats-Index)** | Release Key: `A2RE-r0-fb4811eac43aa876` | Community: `comm-020` | Confidence: `MEDIUM`

# GBA Clean-Room Save Format Report — Bratz (USA) (En,Fr,Es)

Release key: `A2RE-r0-fb4811eac43aa876` · ROM SHA-256: `fb4811eac43aa8763d7ebae1ef8296bcbc71da9623331990a42c6209d1c7e93f` · Game code: `A2RE`

All findings derive only from this workspace: [sav-00-f1402.sav](saves/sav-00-f1402.sav), [decompiled.c](ghidra/decompiled.c), [save_related_functions.c](ghidra/save_related_functions.c), [callgraph.json](ghidra/callgraph.json), and standard GBA hardware addresses given in the packet. No third-party game-specific source was used.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

Proven (code + bytes agree):

- The save medium is a 512-byte EEPROM (packet tag `EEPROM_V122`, file size 512). Only EEPROM **read** paths exist in the traced corpus.
- There are **3 save slots of 32 bytes** at EEPROM offsets `0x00`, `0x20`, `0x40`, plus **one global block of 312 bytes** at EEPROM offset `0x60` (block 12). Total addressed space is 408 of 512 bytes.
- The per-slot integrity algorithm is a seeded byte sum: `sum8` over slot bytes `0x00..0x1B`, stored as `u32_le` at slot offset `0x1C`. This is proven by the reader code in `FUN_08011794`. The global block uses the same shape: `sum8` over 308 bytes, stored `u32_le` at file offset `404` (`FUN_0800a328`).
- The sample save has exactly one non-blank region: slot 0 (`0x00..0x1F`). Slots 1–2, the global block, and the tail are all `0xFF`.

Not proven / open (stated plainly):

- **The checksum seed constants are unresolved.** Readers load the seed from literal-pool words (`_DAT_08011b98` for slots, `_DAT_0800a730` for global) whose values are not present anywhere in this workspace. With seed = 0, the sample slot 0 does **not** verify: computed `0x000001FC` vs stored `0x00000000`. The seed that would make slot 0 verify is `0xFFFFFE04`, but deriving a seed from the sample is fitting, not proof. The checksum is therefore `CONFIRMED_STATIC` for formula/range/storage, **not** `CONFIRMED_VERIFIED`.
- **No EEPROM write function exists in the 237 traced functions.** There is no write-bitstream builder, no serializer, and no checksum-store anywhere in [decompiled.c](ghidra/decompiled.c). The likely writer callees (`func_0x0800cdec`, `func_0x08006d74`) are called from the main state machine but were never traced/decompiled. Every writer claim in this report is marked accordingly.
- **No magic signature is checked by any traced code.** Byte `0x41` at offset 0 is a masked field byte (`& 7` = 1), not a verified magic.
- Two of the three MMIO seeds in [save_related_functions.c](ghidra/save_related_functions.c) (`0x080256ee`, `0x0802fa44`) are false positives: register-block initializers / garbled audio-DMA code with no EEPROM traffic. Only the `0x0802dbb8` / `0x0802dc38` cluster is save I/O.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | EEPROM, 512 bytes (`eeprom512`, 4 Kbit) | Packet SDK tag `EEPROM_V122`; `.sav` size 512; EEPROM window `0x0D000000` used in `FUN_0802dc38` |
| File size | 512 bytes | `sav-00-f1402.sav`, SHA-256 `b636037889c9c8e5d3c902a395298762b20d68f1b98a1a82ee671469aaa1b670` |
| Fill / erased byte | `0xFF` | Bytes `0x20..0x1FF` are `0xFF` except slot 0; blank checksums fail as expected for erased EEPROM |
| Slot count / size | 3 slots × 32 bytes | `FUN_080119a2` loops slot `0..2`; `FUN_08011794` reads `0x20` bytes at EEPROM block `slot << 2` (block = 8 bytes, so byte offset `slot * 32`) |
| Slot offsets | `0x00`, `0x20`, `0x40` | Same computation |
| Global block | 312 bytes (`0x138`) at `0x60` | `FUN_0800a328`: `func_0x0802b9ac(0xC, buf, 0x138)` → block 12 × 8 = byte 96 |
| Addressed total | 408 bytes (`0x00..0x197`) | 96 + 312 = 408 |
| Unused tail | `0x198..0x1FF` (104 bytes), all `0xFF` in sample | Byte scan |
| Copies / mirroring | **None found.** One copy per slot; no backup slot, no A/B ping-pong in any traced code | Exhaustive slot-arithmetic search: only `FUN_08011794` uses `slot * 0x20 + base + 0x44` |
| Generation / sequence counters | **None found.** No counter field is compared or incremented in the readers | Reader logic below |
| Selection rule | Caller supplies the slot index. Load validates each slot independently; an invalid slot is zeroed in RAM and does not poison other slots. The main loop picks the current slot as `(param_1[1] & 0x7FF) >> 9` and tests occupancy by the first blob byte at RAM `base + slot*0x20 + 0x4B` (file offset `slot*32 + 0x07`) | `FUN_080119a2`, `FUN_08011794`, `FUN_080119d2` lines 2129/2157/2267 |
| Retry rule | Each load retries the EEPROM read + checksum up to 3 times, then reports failure | `uStack_18` counter `0..2` in both readers |

RAM layout of the load buffers (base = the game-state struct pointer threaded through `FUN_080145da` → `FUN_080119d2`; in `FUN_080145da` it is the stack array `auStack_340[824]`, so absolute EWRAM/IWRAM addresses are not fixed in this corpus):

- Slot buffers: `base + 0x44 + slot*0x20`, 32 bytes each (slots end at `base + 0xA4`).
- Per-slot "load attempted" flags: `base + 0xA4 + slot*4` (zeroed by `FUN_080119a2`).
- Global buffer: `base + 0xB0`, 312 bytes; its stored checksum is read from `base + 0x1E4` (= buffer + `0x134`).

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 How callers were mapped

[callgraph.json](ghidra/callgraph.json) contains only `FUN_`→`FUN_` direct edges (237 nodes). The decompiled C also calls the same addresses through Ghidra's unresolved thunk spelling `func_0x080XXXXX`. I mapped callers by address equality: `func_0x0802dc38` at a call site **is** `FUN_0802dc38`. This matters because the callgraph lists `FUN_0802b9ac` callees as only `0x08024938`, silently dropping its `func_0x0802dc38` and `func_0x0802fa44` calls; the C text is authoritative. Conversely, several `func_0x…` targets (e.g. `func_0x0802e5a4`, the 9-byte copy) have no `FUN_` body in the corpus at all and are treated as untraced.

### 3.2 Low-level hardware I/O driver

**`FUN_0802dbb8(src, dst, count)` — DMA3 transfer engine** ([decompiled.c:7927](ghidra/decompiled.c:7927)).

```c
*_DAT_0802dc28 = param_1;                       // DMA3 SAD  (inferred 0x040000D4)
*_DAT_0802dc2c = param_2;                       // DMA3 DAD  (inferred 0x040000D8)
*_DAT_0802dc30 = param_3 & 0xffff | 0x80000000; // DMA3 CNT: count + enable bit 31
while ((cnt_high & 0x8000) != 0) { /* poll busy */ }
```

The three literal-pool pointers are not resolved in the corpus; the SAD/DAD/CNT assignment is inferred from the packet's DMA3 base `0x040000D4` and the canonical register order, and from the save/restore of a control word in `*_DAT_0802dc18`. Confidence: `CONFIRMED_STATIC` for "this programs a DMA channel and polls bit 15 of its control high halfword"; the exact `0x040000D4/D8/DC` mapping is a hardware-spec inference.

**`FUN_0802dc38(block, ram_ptr)` — EEPROM read one 8-byte block** ([decompiled.c:7958](ghidra/decompiled.c:7958)).

- Rejects `block >= *(u16*)(type_struct + 4)` (EEPROM block count).
- Builds a bitstream on the stack: address bits MSB-first (count from `*(byte*)(type_struct + 8)`), preceded by two `1` bits (read header), then:
  - `FUN_0802dbb8(bitstream, 0x0D000000, addr_bits + 3)` — DMA **to** the EEPROM window.
  - `FUN_0802dbb8(0x0D000000, bitstream, 0x44)` — DMA **from** the EEPROM window, 68 halfwords (4 dummy + 64 data bits).
- Unpacks 64 bits into 4 `u16`s at `ram_ptr + 6, +4, +2, +0` (descending). Returns 0 on success via the (unrecovered) tail jump; the only caller tests `!= 0` as failure.

**`FUN_0802b9ac(eeprom_block, ram_ptr, byte_len)` — EEPROM bulk read** ([decompiled.c:7775](ghidra/decompiled.c:7775)).

- Calls `func_0x0802da4c(4)` first (bus-config helper; with argument 4 it copies one literal-pool word to another — exact register unresolved, treated as EEPROM bus setup, `HYPOTHESIS`).
- Loops `i` while `byte_len >> 3 > i`: `func_0x0802dc38(eeprom_block + i, ram_ptr + i*8)`. Length is therefore rounded down to whole 8-byte blocks.
- If a sound-context global (`*_DAT_0802ba2c`) is active, it wraps the transfer with `func_0x0802fa44()` / `FUN_08024938()` (audio quiesce/restore; `FUN_08024938` is a display/audio register builder, not save logic).

**There is no EEPROM write, erase, or busy-poll-after-write function in the corpus.** No function builds a write bitstream (header `10`), no function DMAs data *to* `0x0D000000` except the read-address phase inside `FUN_0802dc38`, and no Flash `0x5555/0x2AAA` or SRAM `0x0E000000` sequence exists anywhere (0 occurrences). The writer side is genuinely missing from the traced set — see §3.5.

### 3.3 Serialization / deserialization & checksum routines

**`FUN_08011794(base, slot)` — slot load + validate + unpack** ([decompiled.c:1117](ghidra/decompiled.c:1117)). This is the deserializer.

1. `buf = base + 0x44 + slot*0x20`; `func_0x0802b9ac(slot << 2, buf, 0x20)`.
2. `sum = _DAT_08011b98; for (i = 0; i < 0x1C; i++) sum += buf[i];` (seed unresolved).
3. Valid iff `*(i32*)(base + 0x60 + slot*0x20) == sum` (slot offset `0x1C`).
4. On failure: clear the unpacked RAM fields to defaults (same defaults as `FUN_08010226`), zero the 9-byte field at `base+0x30` and the whole slot buffer (via `FUN_0802e10c`, a zero-fill), then retry (max 3 reads). Returns 1 = valid, 0 = invalid after retries (return value via unrecovered jumptable; callers ignore it).
5. On success: unpack `buf` into the RAM struct (exact bit mapping in §5).

**`FUN_0800a328(base, unused)` — global block load + validate** ([decompiled.c:595](ghidra/decompiled.c:595)).

1. `buf = base + 0xB0`; `func_0x0802b9ac(0xC, buf, 0x138)`.
2. `sum = _DAT_0800a730; for (i = 0; i < 0x134; i++) sum += buf[i];` (seed unresolved).
3. Valid iff `*(i32*)(base + 0x1E4) == sum`. On failure zero the 312-byte buffer and retry (3 attempts). No field unpacking happens here — consumers read `base + 0xB0 …` directly (no such consumer offsets were found in the corpus beyond this reader, so global field semantics are `UNKNOWN`).

**`FUN_08010226(base)` — RAM defaults / "new game" reset** ([decompiled.c:635](ghidra/decompiled.c:635)). Zeroes the same fields the slot unpacker writes and sets `*(u32*)(base+0xC)` fields to constants (`+0x40`, `+0x2E00` after masking, i.e. field values 4 and 0x17=23 in the bits 4–8 and 9–14 lanes). It does **not** touch EEPROM. Note the sample's bytes 3 (=4) and 2 (=0x17) numerically echo these defaults, but they sit in different lanes than the reader's map (reader takes bits 4–8 from file byte 4, bits 9–14 from file byte 5); I do not claim the sample encodes the defaults.

**Zero-fill helpers.** `FUN_0802e10c(ptr, len)` and `FUN_0802e0c4(ptr, len)` ([decompiled.c:8822](ghidra/decompiled.c:8822)) write only zero bytes (word-optimized memset-0). `func_0x0802e5a4(dst, src, n)` is the untraced copy used for the 9-byte field; its (dst, src, 9) shape at [decompiled.c:1198](ghidra/decompiled.c:1198) is the only evidence for direction.

### 3.4 ALL traced callers (complete chains)

Chain A — boot/load (fully traced):

```
FUN_080145da (root, no callers; auStack_340[824] on stack)
 ├─ FUN_0800019c(auStack)            — struct init; also calls func_0x080256ee (non-save register init)
 └─ FUN_080119d2(auStack)            — main state machine
     ├─ FUN_080119a2(base)           [decompiled.c:1317]
     │    └─ FUN_08011794(base, slot) ×3   — load+validate+unpack each slot
     │         └─ func_0x0802b9ac → FUN_0802dc38 → FUN_0802dbb8 (DMA3/EEPROM)
     │    └─ FUN_08010226(base)      — apply RAM defaults after loading
     └─ FUN_0800a328(base)           [decompiled.c:1318] — load+validate global block
          └─ func_0x0802b9ac(0xC, base+0xB0, 0x138) → same EEPROM chain
```

How each caller mutates RAM before/after the flush points: `FUN_080145da` creates the zeroed-ish 824-byte state struct on the stack and passes it down; `FUN_080119d2` calls the two loaders before any gameplay handler, so all save-derived fields are populated before the state machine dispatches. `FUN_080119a2` additionally zeroes `base+0xA4+slot*4` after each slot load. Neither writes EEPROM.

Chain B — gameplay mutation of the save-derived RAM fields (traced handlers, EEPROM flush untraced):

- `FUN_080119d2` itself reads/writes the bitfields at `base+8` / `base+0xC` throughout its switch (e.g. `(param_1[2] & 0x1FFFF) >> 0x10` as a mode index), tests slot occupancy via `base + slot*0x20 + 0x4B`, and in its slot-management branch calls `FUN_08010226(base)` (reset fields), then the **untraced** `func_0x0800cdec(base, slot)` and `func_0x08006d74(base, slot)` ([decompiled.c:2283](ghidra/decompiled.c:2283)). These two are the prime writer candidates: right place (slot context), right arguments (struct + slot index), absent bodies. **Unproven.**
- `func_0x08010770(base)` ([decompiled.c:2239](ghidra/decompiled.c:2239)) runs when at least one slot is occupied; `func_0x08010298(base)` ([decompiled.c:2254](ghidra/decompiled.c:2254)) runs in the "no occupied slot" branch. Either could contain the flush; both are untraced.
- Defined handlers `FUN_080112dc`, `FUN_08006bfe`, `FUN_08006cd8` receive the same base pointer from `FUN_080119d2` (lines 1327–1329) and mutate gameplay fields, but contain no EEPROM, checksum, or slot-buffer (`+0x44`) references. They are **not** writers as far as the corpus shows.

Chain C — non-save seed functions (traced and dismissed):

- `FUN_080256ee` ([decompiled.c:5101](ghidra/decompiled.c:5101)): bitfield init of a register struct; called as `func_0x080256ee` from `FUN_0800019c` only. No DMA/EEPROM.
- `FUN_0802fa44`: decompiler reports "Control flow encountered bad instruction data" and overlapping instructions; its readable fragments touch `0x04000084`, `0x04000100`, `0x040000C4/D0` (audio/timer/DMA status area) and call `FUN_0802c9f4`/`FUN_0802dbb8` with garbage operands. Treated as an audio-DMA routine corrupted in decompilation — **excluded** from the save architecture. `FUN_0802c9f4` / `FUN_0802cae0` (version-string check `param_4 != 0x38`, vtable alloc) belong to the same audio/library cluster.

### 3.5 Writer architecture (what can and cannot be said)

The serializer that packs `base+8`/`base+0xC` bitfields back into the 32-byte slot image, computes the seeded sum, stores it at `+0x1C`, and issues EEPROM writes is **not in this workspace**. Any report claiming a writer address would be inventing it. The falsifiable candidates, by call-site context only, are `func_0x0800cdec` and `func_0x08006d74` (slot-indexed, called immediately after `FUN_08010226` in the new-slot flow), with `func_0x08010770` / `func_0x08010298` as secondary candidates. See §6 for how to prove or kill each candidate with the paired save states.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### Magic signatures

**None.** No traced function compares any save byte against a constant signature. The slot loader validates *only* the seeded sum; the global loader likewise. Byte 0 of the sample (`0x41`, `'A'`) is consumed as `& 7` (= 1) by the unpacker. Listing it as a magic would be a guess, so `magic_signatures` in [save-format.json](save-format.json) is empty and the `0x41` observation is recorded as a field value.

### Checksum formula (from decompiled C)

Slot checksum — [decompiled.c:1145](ghidra/decompiled.c:1145):

```c
iVar4 = _DAT_08011b98;                                  // seed: VALUE NOT IN CORPUS
for (uVar3 = 0; uVar3 < 0x1c; uVar3++)
    iVar4 = (uint)*(byte *)(iVar1 + uVar3) + iVar4;     // sum8, u32 wraparound
bVar5 = *(int *)(slot_base + 0x60) != iVar4;            // stored u32_le at slot+0x1C
```

- Algorithm: `sum8` with a 32-bit seed, little-endian storage. Covered range: slot bytes `0x00..0x1B` (28 bytes). Stored at slot offset `0x1C`, size 4.
- Global checksum — [decompiled.c:622](ghidra/decompiled.c:622): identical shape, seed `_DAT_0800a730` (also not in corpus), covered `0x00..0x133` of the global block (308 bytes), stored `u32_le` at file offset `96 + 308 = 404`.

### Python verification against the real .sav (executed)

Script: `/tmp/verify.py` (run in this workspace; output reproduced verbatim).

```
file size=512 sha256=b636037889c9c8e5d3c902a395298762b20d68f1b98a1a82ee671469aaa1b670
slot0 bytes: 41 00 17 04 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 07 5b cd 71 00 00 00 00
slot0 off=0x00 sum8(0..27)=0x000001fc stored@0x1c=0x00000000 match_seed0=False
slot1 off=0x20 sum8(0..27)=0x00001be4 stored@0x1c=0xffffffff match_seed0=False
slot2 off=0x40 sum8(0..27)=0x00001be4 stored@0x1c=0xffffffff match_seed0=False
slot0 seed needed (stored-sum mod 2^32) = 0xfffffe04
slot0 crc32(0..23)=0xdaef2508 stored@0x18=0x71cd5b07
global sum8(0..307)=0x000132cc stored@404=0xffffffff all_ff=True
bytes 408..511 all FF: True, slots1-2 all FF: True
```

Interpretation, without varnish:

- With seed 0 the sample slot 0 **fails** its own reader's check (`0x1FC ≠ 0`). Three mutually exclusive explanations remain: (a) the true seed is `0xFFFFFE04` — possible but unfalsifiable here and numerically ugly; (b) this snapshot's slot 0 is genuinely invalid and would be zeroed on load (the file was captured at frame 1402, paired with pre/post states at frames 1368/1402, so it may predate the first successful flush); (c) the emulator's `.sav` byte order within each 8-byte EEPROM block differs from the RAM buffer order the checksum runs over (the reader unpacks u16s in descending order, `+6,+4,+2,+0`). I tested order permutations (identity, u16-reversed-per-block, byte-swapped, fully reversed): `sum8` over the full 28 bytes is permutation-invariant, so no permutation rescues a seed-0 match, and no CRC32/CRC16/XOR variant tested matched the `0x71CD5B07` word at `0x18` either. Explanation (c) therefore cannot fix the checksum, only field offsets.
- Blank slots 1–2 and the blank global block also fail (computed `0x1BE4` / `0x132CC` vs stored `0xFFFFFFFF`), which is exactly what erased EEPROM should do: the loaders zero them and move on. This consistency supports the formula while leaving the seed open.
- **Verdict: formula, range, and storage are `CONFIRMED_STATIC`; on-sample verification is FAILED with the only seed available (0) and INDETERMINATE for the true seed.** The required seed `0xFFFFFE04` is reported as a hypothesis to test (§6), never as a finding.

## 5. Complete Field Map Table

RAM base below = the state-struct pointer (`param_1` in the loaders). Slot buffer address = `base + 0x44 + slot*0x20 + file_offset`. "Writers" lists only corpus-proven writers; the EEPROM serializer is untraced (§3.5), so file-image writers are honestly marked `unknown (untraced)`.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00` (slot+0x00) | 1 | u8 bitfield (mask `0x07`) | `base+0x08` bits 17–19 | unknown (untraced serializer); RAM side mutated by `FUN_080119d2` handlers | `FUN_08011794` | `0x41` → field 1 | CONFIRMED_STATIC | Reader shifts `byte & 7` into RAM `+0x08 << 0x11`; only low 3 bits are consumed, raw `0x41` upper bits ignored by all traced code |
| `0x01` | 1 | u8 bitfield (mask `0x01`) | `base+0x08` bit 24 | unknown (untraced) | `FUN_08011794` | `0x00` → 0 | CONFIRMED_STATIC | `byte & 1` → `<< 0x18` |
| `0x02` | 1 | u8 bitfield (mask `0x03`) | `base+0x08` bits 28–29 | unknown (untraced) | `FUN_08011794` | `0x17` → field 3 | CONFIRMED_STATIC | `byte & 3` → `<< 0x1C`; raw value 0x17 has bits above the mask that no traced code reads |
| `0x03` | 1 | u8 bitfield (mask `0x0F`) | `base+0x0C` bits 0–3 **and** `base+0x08` bits 20–23 | unknown (untraced) | `FUN_08011794` | `0x04` → 4 in both lanes | CONFIRMED_STATIC | Same nibble is fanned into two RAM words by the decompiled code (likely one bitfield viewed through two struct overlays); both writes are in the corpus |
| `0x04` | 1 | u8 bitfield (mask `0x1F`) | `base+0x0C` bits 4–8 | unknown (untraced); default 4 set in RAM by `FUN_08010226` | `FUN_08011794` | `0x00` → 0 | CONFIRMED_STATIC | `byte & 0x1F` → `<< 4` |
| `0x05` | 1 | u8 bitfield (mask `0x3F`) | `base+0x0C` bits 9–14 | unknown (untraced); default 0x17 set in RAM by `FUN_08010226` | `FUN_08011794` | `0x00` → 0 | CONFIRMED_STATIC | `byte & 0x3F` → `<< 9` |
| `0x06` | 1 | u8 bitfield (mask `0x1F`) | `base+0x0C` bits 15–19 | unknown (untraced) | `FUN_08011794` | `0x00` → 0 | CONFIRMED_STATIC | `byte & 0x1F` → `<< 0x0F` |
| `0x07` | 9 | bytes (blob; first byte = occupancy flag) | `base+0x30` (9 bytes) | unknown (untraced) | `FUN_08011794` via `func_0x0802e5a4(base+0x30, base+0x4B+slot*0x20, 9)` — source is slot-buffer+7 (`base+0x4B`); `FUN_080119d2` tests first byte `!= 0` per slot | all `0x00` (slot appears unoccupied by this test) | CONFIRMED_STATIC | Copied verbatim on valid load; zeroed on invalid load. Semantics beyond occupancy (name? progress flags?) are UNKNOWN — no consumer of `base+0x30` bytes was traced |
| `0x10` | 4 | u32_le | `base+0x28` | unknown (untraced); zeroed by `FUN_08010226` / invalid-load path | `FUN_08011794` | `0x00000000` | CONFIRMED_STATIC | Direct `u32` copy from slot+0x10 |
| `0x14` | 4 | u32_le | `base+0x2C` | unknown (untraced); zeroed as above | `FUN_08011794` | `0x00000000` | CONFIRMED_STATIC | Direct `u32` copy from slot+0x14 |
| `0x18` | 2 | u16_le (mask `0x000F`) | `base+0x0C` bits 20–23 | unknown (untraced) | `FUN_08011794` | raw `0x5B07` → field 7 | CONFIRMED_STATIC | `u16 & 0xF` → `<< 0x14`; upper 12 bits of the raw word are never read by traced code |
| `0x1A` | 2 | u16_le (mask `0x001F`) | `base+0x0C` bits 24–28 | unknown (untraced) | `FUN_08011794` | raw `0x71CD` → field 13 | CONFIRMED_STATIC | `u16 & 0x1F` → `<< 0x18`; together bytes `0x18..0x1B` form `0x71CD5B07`, whose unmasked bulk no traced code consumes — a wider field (counter/RNG) underneath the two masked lanes is a HYPOTHESIS |
| `0x1C` | 4 | u32_le checksum (seeded sum8) | none (checked in buffer) | unknown (untraced serializer) | `FUN_08011794` | `0x00000000`; computed (seed 0) `0x000001FC` → **mismatch** | CONFIRMED_STATIC (formula) / HYPOTHESIS (seed `0xFFFFFE04`) | See §4. Stored word compared against seed + sum of bytes `0x00..0x1B` |
| `0x20` | 32 | slot 1 image (same layout as slot 0) | `base + 0x64` buffer | unknown (untraced) | `FUN_08011794(base, 1)` | all `0xFF` (erased; checksum invalid) | CONFIRMED_STATIC | Same reader, slot index 1 |
| `0x40` | 32 | slot 2 image (same layout) | `base + 0x84` buffer | unknown (untraced) | `FUN_08011794(base, 2)` | all `0xFF` (erased; checksum invalid) | CONFIRMED_STATIC | Same reader, slot index 2 |
| `0x60` | 308 | global block payload (bytes) | `base + 0xB0` | unknown (untraced) | `FUN_0800a328` (checksum only; no unpacker traced) | all `0xFF` | UNKNOWN (semantics) / CONFIRMED_STATIC (geometry) | Read as one 312-byte image; field-level consumers not in corpus |
| `0x194` (404) | 4 | u32_le checksum (seeded sum8 over `0x60..0x193`) | none (checked in buffer at `base+0x1E4`) | unknown (untraced) | `FUN_0800a328` | `0xFFFFFFFF`; computed (seed 0) `0x000132CC` → mismatch (expected for erased block) | CONFIRMED_STATIC (formula) / UNKNOWN (seed `_DAT_0800a730`) | See §4 |
| `0x198` | 104 | unused tail | — | — | — | all `0xFF` | CONFIRMED_VERIFIED | Byte scan of the sample; no traced code addresses EEPROM bytes ≥ 408 |

## 6. Save Fuzzing & Counterfactual Verification Plan

Reload method for every test: write the mutated `.sav`, cold-boot from the paired states (`sav-00-pre.ss` frame 1368 → let the game pass the frame-1402 save point → compare against `sav-00-post.ss` frame 1402 and `final.ss` frame 1868), and watch (a) whether the slot survives `FUN_080119a2` validation, (b) RAM fields at `base+0x08`, `base+0x0C`, `base+0x28`, `base+0x2C`, `base+0x30`, (c) title/file-select UI.

| # | Mutation | Checksum repair | Predicted effect if this report is right |
|---|---|---|---|
| 1 | Slot 0 byte `0x00`: `0x41 → 0x42` (field 1→2) | Recompute seeded sum over `0x00..0x1B`, store at `0x1C` — requires first resolving the seed (test 7) | If seed known: slot still loads; RAM `base+0x08` bits 17–19 become 2; expect a visible mode/character/UI change. If the slot instead vanishes, the seed hypothesis is wrong |
| 2 | Slot 0 byte `0x00`: flip only bit 6 (`0x41 → 0x01`) | Repair as above | **No gameplay change predicted** (bits above mask `0x07` are ignored). Any change falsifies the reader map |
| 3 | Slot 0 bytes `0x18..0x1B`: `07 5B CD 71 → 08 5B CD 71` (masked lane 7→8) | Repair as above | RAM `base+0x0C` bits 20–23 become 8; upper bytes unchanged. Separates the masked-lane model from a "u32 counter at 0x18" model |
| 4 | Slot 0 byte `0x07`: `0x00 → 0x01` (blob first byte) | Repair as above | File-select should now treat slot 0 as **occupied** (`FUN_080119d2` tests `base+0x4B != 0`). No repair → slot zeroed in RAM and treated as empty |
| 5 | Slot 0 byte `0x03`: `0x04 → 0x05` | Repair as above | Both RAM lanes (`base+0x0C` bits 0–3 and `base+0x08` bits 20–23) move together; if only one in-game value changes, the fan-out is a decompiler artifact |
| 6 | Slot 0: corrupt one payload byte, **no** checksum repair | none | Loader must reject after 3 retries: RAM slot fields fall back to `FUN_08010226` defaults, buffer zeroed, slot treated as new/empty. Survival of any field falsifies the checksum range |
| 7 | Seed resolution: set slot 0 payload to all zero except store candidate checksums for seeds `0`, `0xFFFFFE04`, and `0x71CD5AAB`-style alternatives at `0x1C`, one boot each | n/a | Exactly the seed(s) whose image survives validation identify `_DAT_08011b98`. This is the gating experiment for tests 1–5 |
| 8 | Write a checksummed (post-test-7) image into slot 1 at `0x20` with blob byte `0x27 = 0x01`, distinct fields | Repair with resolved seed | A second occupied slot appears in file-select; selecting it loads its fields, proving slot independence and the `(param_1[1] & 0x7FF) >> 9` selection path |
| 9 | Global block: fill `0x60..0x193` with a known pattern, store seed-0 sum at `0x194`, boot; repeat with candidate seeds | varies | Whichever seed validates identifies `_DAT_0800a730` and proves whether any observable (options/language/unlocks) lives in the global block; zero observables + validation success still proves the geometry |
| 10 | Truncate/extend file: boot with 256-byte and 1024-byte `.sav` images | n/a | 512-byte EEPROM geometry predicts clean boot with slots beyond the image reading as erased; a hang or shifted fields would indicate the emulator, not the game, pads the image |

Writer-identification experiment (for §3.5): place execution watchpoints (or trace logging) on `func_0x0800cdec`, `func_0x08006d74`, `func_0x08010770`, `func_0x08010298` during a save action between the `sav-00-pre.ss` and `sav-00-post.ss` frames; whichever callee is followed within the same frame window by DMA3 activity targeting `0x0D000000` with a write header is the serializer entry. A negative result for all four means the writer was never called in the traced scenario at all, and the corpus simply does not contain the save path.

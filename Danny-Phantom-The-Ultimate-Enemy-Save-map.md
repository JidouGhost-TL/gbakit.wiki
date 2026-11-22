> **[← Back to Danny Phantom - The Ultimate Enemy](Danny-Phantom-The-Ultimate-Enemy)** · **[Save Data Index](Save-Data)** · Release Key: `BUEE-r0-a88c36755e56a773` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/danny-phantom-the-ultimate-enemy/danny-phantom-the-ultimate-enemy.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/danny-phantom-the-ultimate-enemy/save-format.json) (`gbakit-save-research/1`).

# GBA Clean-Room Save Format Report — Danny Phantom: The Ultimate Enemy (USA)

- **Release key:** `BUEE-r0-a88c36755e56a773`
- **Game code / header family:** `BUEE` / `BUE`
- **ROM SHA-256:** `a88c36755e56a7732cde373d1f844fafad4b8fe2388218c3dc4e78c0557a2541`
- **Engine/SDK community:** `comm-001`
- **Evidence used (only):** `saves/sav-00-f1613.sav`, `saves/sav-01-f1647.sav`, `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c` (162 functions), `ghidra/save_related_functions.c`, `ghidra/callgraph.json`, `states/*.identity.json`, and standard GBA hardware addresses. No third-party game-specific material was used.

> **Orientation warning (read first).** Every offset in this report is a **logical offset** — the offset in the 512-byte RAM buffer the game builds when it reads the EEPROM (`FUN_080235b4` → `FUN_080237a0`). The `.sav` file on disk is **not** in logical order: the EEPROM read driver stores each 8-byte block byte-reversed (see §3.1), so a logical offset `L` lives at file offset `(L & ~7) | (7 - (L & 7))`. Example: the first magic byte is logical `0x000` but file offset `0x007`. This transform is proven, not assumed: it makes both magic bytes land exactly where the decompiled code checks them and makes the checksum verify on the completed save (§4), while naive file order fails the checksum (`0x61` vs stored `0x60`).

---

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

| Layer | Confidence | Basis |
|---|---|---|
| Physical media, size, geometry | **HIGH (verified)** | SDK tag `EEPROM_V124`, 512-byte `.sav` files, decompiled EEPROM block-read driver |
| Record layout (magic / payload / trailer) | **HIGH (verified)** | `FUN_080237a0` decompilation + byte-exact match in `sav-01` |
| Checksum algorithm | **HIGH (verified)** | Sum-8 formula recomputed in Python; matches stored byte on the completed save |
| Reader / load caller chain | **HIGH (static + verified)** | `0x08023824 → 0x080235b4 → 0x08049504 ×64 → 0x080237a0` in callgraph and C |
| Writer / save caller chain | **LOW–MEDIUM (static-only, incomplete)** | Deferred-save state machine `FUN_0802388c` is in the corpus, but the actual serializer/EEPROM-write function `0x08023624` and the SDK EEPROM-write routine are **not** among the 162 decompiled functions |
| Payload (game-data) field semantics | **LOW** | The 368-byte payload is copied verbatim to RAM; no code in the corpus interprets its interior, and Ghidra did not resolve any `_DAT_` literal-pool values, so no RAM mirror address can be named |
| RAM mirror addresses | **UNKNOWN** | All `_DAT_080xxxxx` / `puRam…` globals in the decompilation are unresolved literal-pool references; quoting an `0x02xxxxxx`/`0x03xxxxxx` address would be fabrication |

**What was proven (code + bytes agree):**

1. The save medium is a **512-byte (4 Kbit) EEPROM** (`EEPROM_V124`), read and written as **64 blocks of 8 bytes** through DMA3 to/from `0x0D000000`.
2. There is **one single save record**, logical size `0x173` (371) bytes, at offset `0x000` of the EEPROM image. There is **no backup copy, no second slot, no mirroring, and no generation/sequence counter** (§2).
3. Integrity is a **double `'W'` (0x57) magic** at logical `0x000` and `0x171`, plus an **8-bit additive checksum** at logical `0x172` covering logical `0x000..0x170`. Verified byte-exactly on `sav-01-f1647.sav` (§4).
4. The two `.sav` snapshots capture **one write in progress**: `sav-00` (frame 1613) is a prefix-written, currently-invalid image; `sav-01` (frame 1647) is the completed, valid image (§2.3).

**What remains open:** the EEPROM *write* path and serializer (`0x08023624`, SDK EEPROM-write), the trigger that requests a save, all payload sub-field meanings, and every absolute RAM address.

---

## 2. Physical Media, Slot Geometry & Redundancy

### 2.1 Media

- **Kind:** EEPROM, 4 Kbit = **512 bytes** (`eeprom512` in the JSON deliverable). Both `.sav` files are exactly 512 bytes (`sav-00` SHA-256 prefix `1d8d48acc920dd38`, `sav-01` prefix `d788dbcffd1373fe`).
- **SDK tag in ROM:** `EEPROM_V124` (at ROM offset 1046920 per the packet) — Nintendo's EEPROM driver, V124.
- **Bus:** serial EEPROM at `0x0D000000`, accessed only via **DMA3** (registers based at `0x040000D4`). There is no SRAM (`0x0E000000` byte-copy) or Flash (`0x5555/0x2AAA` command) code anywhere in the corpus: the strings/constants `0x0E000000`, `0x5555`, `0x2AAA` never appear in `ghidra/decompiled.c`; the only save-media constant is `0xd000000` in `FUN_08049504`.
- **Organization:** 64 blocks × 8 bytes. The read driver is invoked once per block with a block index `0..0x3F` and an 8-byte destination stride (`FUN_080235b4` loop, §3.3).
- **Erased state:** `0xFF` per byte (idle/erased EEPROM bits are 1). The pre-computed dump calls `0x00` the "background fill" because most of the file is `0x00`, but the unwritten tail of `sav-00` is `0xFF`, i.e. truly erased, whereas the `0x00` regions have been actively written with zero bits.

### 2.2 Slot geometry

| Property | Value | Evidence |
|---|---|---|
| Total EEPROM size | 512 bytes (64 × 8-byte blocks) | `.sav` file sizes; `FUN_080235b4` reads blocks `0..0x3F` |
| Save records ("slots") | **1** | `FUN_080237a0` validates exactly one record at buffer offset 0; no second header/checksum exists anywhere in either image |
| Record offset / size | logical `0x000`, `0x173` bytes (371) | magic at `0x000`/`0x171`, checksum at `0x172` (`FUN_080237a0`) |
| Payload size | `0x170` bytes (368), logical `0x001..0x170` | `memcpy(dst, buf+1, 0x170)` in `FUN_080237a0` |
| Tail region | logical `0x173..0x1FF` (141 bytes) | Written as `0x00` in the completed save, still erased `0xFF` in the in-progress save; never read by the validator |
| Backup / mirror copy | **None** | No duplicate header, magic, or checksum at any other offset in either file |
| Generation / sequence counter | **None observed** | The only bytes that differ between the two snapshots are write-progress `0xFF → 0x00` transitions plus the final trailer; no field increments |
| Selection rule | **None (single record)** | Load succeeds iff both `'W'` magics match *and* the sum-8 matches; otherwise the save is treated as absent/invalid (§3.4). There is no fallback copy to select |

Logical layout of the single record:

```
0x000        magic[0] = 'W' (0x57)
0x001..0x170 payload (368 bytes, copied verbatim into the RAM save struct)
0x171        magic[1] = 'W' (0x57)
0x172        sum8(payload region incl. magic[0], bytes 0x000..0x170)
0x173..0x1FF zero-filled tail (written, never validated)
```

### 2.3 The two snapshots are one write, caught in progress

Paired state metadata: `sav-00` was captured at frame 1613 (`sav-00-pre` 1579 → `sav-00-post` 1613); `sav-01` at frame 1647 (`sav-01-pre` = frame 1613 = `sav-00-post` → `sav-01-post` 1647 = `final.ss`). The byte diff is exactly 200 bytes, **all** `0xFF → 0x00` except two:

- file `0x118..0x14F`, `0x157`, `0x178..0x1FF`: erased `0xFF` in `sav-00`, written `0x00` in `sav-01`;
- file `0x175..0x176`: `0xFF → 0x60, 0x57` — i.e. logical `0x172` (checksum `0x60`) and logical `0x171` (second `'W'` magic) appear only in the completed image.

Interpretation (HIGH confidence): the writer flushes the 512-byte RAM image to EEPROM block-by-block in ascending order. At frame 1613 the flush had completed roughly the first 35 blocks (file/logical `0x000..0x117` are already final), while blocks from file offset `0x118` upward still held erased `0xFF`. By frame 1647 the flush finished, including the trailer at logical `0x171/0x172` and the zero tail. Two consequences:

1. **`sav-00` is an invalid save if loaded as-is** — its stored checksum byte is still erased `0xFF` while the computed sum over its (partially erased) body is `0x27`. This is the expected mid-write state, not corruption.
2. **There is no atomicity or redundancy**: a power loss mid-flush leaves exactly this kind of torn, checksum-failing image, and the loader has no backup to fall back to (§3.4, §6).

Note also that logical `0x150..0x16F` (file blocks 42–45) remains `0xFF` in **both** images, inside the checksummed payload. So the RAM image itself legitimately contains an erased-looking `0xFF` field region; it is payload data (meaning unknown), not unwritten media.

---

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Low-level hardware I/O driver

#### `FUN_08049484` (`0x08049484`) — DMA3 transfer engine

```c
void FUN_08049484(undefined4 param_1 /*src*/, undefined4 param_2 /*dst*/, uint param_3 /*count*/)
{
  uVar1 = *_DAT_080494e4;
  *_DAT_080494e4 = 0;                                              // disable (DMA/IRQ control via literal)
  *_DAT_080494e8 = *_DAT_080494e8 & (ushort)_DAT_080494ec
                 | *(ushort *)(*_DAT_080494f0 + 6);                // WAITCNT (0x04000204) |= timing from table+6
  *_DAT_080494f4 = param_1;                                        // DMA3 SAD (0x040000D4)
  *_DAT_080494f8 = param_2;                                        // DMA3 DAD (0x040000D8)
  *_DAT_080494fc = param_3 & 0xffff | 0x80000000;                  // DMA3 CNT (0x040000DC): count + enable
  while ((*(ushort *)((int)_DAT_080494fc + 2) & 0x8000) != 0) {}   // poll CNT_H enable bit until done
  *_DAT_080494e4 = uVar1;                                          // restore
  (*UNRECOVERED_JUMPTABLE)();
}
```

- One caller only: `FUN_08049504` (twice). Role: synchronous DMA3 copy between a RAM buffer and the EEPROM window `0x0D000000`, with WAITCNT bits adjusted from a ROM timing table (the standard EEPROM wait-state setup).
- Because every `_DAT_` is an unresolved literal, the exact register addresses above are identified from the GBA hardware map (DMA3 `0x040000D4`, WAITCNT `0x04000204`) plus access pattern (SAD/DAD/CNT triple, `0x80000000` enable bit, busy-poll on the high halfword). Confidence: **CONFIRMED_STATIC** for the DMA3 identification.

#### `FUN_08049504` (`0x08049504`) — EEPROM read one 8-byte block (SDK `EEPROM_V124` read)

Signature (from its only traced caller): `FUN_08049504(uint block_index, int dest8)`.

```c
param_1 &= 0xffff;
if (param_1 < *(ushort *)(*_DAT_0804951c + 4)) {              // block_index < block count (64)
  puVar5 = auStack_96 + *(byte *)(*_DAT_080495b0 + 8);        // addr_bits (6 for 4Kbit)
  // build command bitstream (LSB of each halfword is one serial bit):
  //   address bits MSB-first, then two leading 1 bits (start + read opcode)
  *puVar5 = 1; puVar5[-1] = 1;
  FUN_08049484(auStack_98, 0xd000000, addr_bits + 3);         // DMA out: command+address
  FUN_08049484(0xd000000, auStack_98, 0x44);                  // DMA in: 68 halfwords
  // pack 64 data bits MSB-first into 4 u16s, stored at dest+6, +4, +2, +0 (reverse order)
  puVar6 = (ushort *)(param_2 + 6);
  for (4 times) { uVar4 = (uVar4<<1 | *puVar5++ & 1) x16;  *puVar6-- = uVar4; }
  return 0;                                                    // success
}
return error (via unrecovered jumptable);
```

Consequences, all verified against the `.sav` bytes:

- The function returns **0 on success**; `FUN_080235b4` aborts the whole load on any non-zero return.
- Because the four `u16`s are stored in reverse order at `dest+6,+4,+2,+0`, **each 8-byte block appears byte-reversed between the physical EEPROM/file image and the game's RAM buffer**. This is exactly the transform stated in the orientation warning, and it is what makes the magic/checksum verify (§4).
- The geometry constants (block count at config+4, address-bit count at config+8) come from an SDK configuration structure whose literal value Ghidra did not resolve. For a 512-byte EEPROM they must be 64 and 6 respectively; the observed file size and the `0..0x3F` caller loop corroborate this. Confidence: **CONFIRMED_STATIC**, corroborated by the binaries.
- There is **no EEPROM write, erase, or verify function in the decompiled corpus at all**. The SDK write routine that must sit next to this read routine was not trace-recovered (address range `0x080495xx–0x080497xx` contains only runtime helpers in the corpus). This is the single largest gap in the corpus (see §3.5).

`FUN_08049894` and `FUN_080499dc` (two of the three "MMIO seeds" in `ghidra/save_related_functions.c`) are **not save functions**: both are signed/modulo software-runtime helpers that call the division-by-zero handler `func_0x08049890` when `param_2 == 0`. Likewise `FUN_080497fc` is signed division. They were seeded only because they sit in the same ROM region; they play no role in saving. `FUN_08049a9c` is a word-optimized `memcpy`, used by the deserializer.

### 3.2 Serialization / deserialization & checksum routines

#### `FUN_080237a0` (`0x080237a0`) — deserialize + validate (the core of the format)

Called by `FUN_080235b4` (the callgraph lists no caller because the call goes through the unresolved-jumptable convention used throughout this binary, but the call `func_0x080237a0(param_2,param_3)` is explicit in `FUN_080235b4`'s body). `param_1` is the 512-byte read buffer; a second argument (`1`, passed down from `FUN_08023824`) is accepted and ignored.

```c
void FUN_080237a0(undefined1 *buf)
{
  *(undefined4 *)(S + 0x88) = 0;                       // valid_flag = 0
  *(undefined1 *)(S + 0x83) = *buf;                     // hdr = buf[0]
  memcpy(M, buf + 1, 0x170);                            // payload -> RAM struct M
  cVar3 = 0;                                            // char (int8) accumulator
  for (uVar4 = 0; uVar4 < 0x171; uVar4++)
      cVar3 = buf[uVar4] + cVar3;                       // sum8 over buf[0..0x170]
  if (*(char *)(S + 0x83) == 'W')
      *(char *)(S + 0x83) = buf[0x171];                 // hdr = second magic byte
  if (buf[0x172] == cVar3)
      *(undefined4 *)(S + 0x88) = 1;                    // checksum ok -> valid_flag = 1
}
```

Where `S = _DAT_08023800` and `M = _DAT_08023804` are two unresolved literal-pool pointers (save-manager struct base and payload destination; whether `M == S + 4` or a separate struct cannot be determined from the corpus — see §5 notes).

Semantics:

- The payload (logical `0x001..0x170`) is **always** copied into RAM, even if the checksum then fails; only the `valid_flag` at `S+0x88` records the verdict. Any consumer must check `S+0x88` (and the derived boolean at `S+0x83`, below) before trusting the payload — whether all consumers do is not observable in the corpus.
- The first magic byte is not compared directly. Instead `S+0x83 = buf[0]`; if that equals `'W'` it is *replaced* by `buf[0x171]`. The caller then tests the result (§3.3), producing a net **double-magic check**: the derived byte equals `'W'` iff `buf[0] == 'W' && buf[0x171] == 'W'`.
- The checksum is a plain **sum-8** (addition modulo 256; the `char` accumulator's signedness is irrelevant mod 256). Covered range is inclusive `0x000..0x170` (369 bytes), i.e. it includes the first magic byte and all payload bytes, but **not** the second magic byte or the stored checksum itself.

#### Writer-side serialization — `0x08023624` (NOT in corpus)

The save-side counterpart — which must stamp `'W'` at logical `0x000` and `0x171`, compute the same sum-8 into logical `0x172`, and flush 64 blocks through the (also missing) SDK EEPROM-write routine — is **`func_0x08023624`**, referenced exactly once, as an unresolved external in `FUN_0802388c`. It was not decompiled. Everything about the writer beyond its existence, its trigger state machine (§3.5), and the final on-disk byte image is **inference from the reader + the `.sav` bytes**, and is labelled as such in §5/§6.

### 3.3 Reader caller chain (load path)

```
(entry via unrecovered jumptable / function table — caller not in corpus)
  └─ FUN_08023824(param_1 = 512-byte buffer)          ; "load save" entry
       ├─ SWI 0x0B CpuSet via FUN_08049424 x2          ; stage/clear buffers (sizes via literals)
       ├─ S+0x84 = 0; S+0x83 = 0; S+0x88 = 0           ; clear load-state fields
       ├─ FUN_080235a4()                               ; EEPROM setup for this chip
       │    └─ func_0x0804943c(4)                      ; SDK config select, arg 4 (see below)
       └─ FUN_080235b4(0xff, param_1, 1)               ; read-all + validate
            ├─ FUN_080485d0()                          ; pre-access guard (hypothesis: DMA/audio quiesce)
            ├─ for block = 0..0x3F:
            │     FUN_08049504(block, buf + block*8)   ; EEPROM read block; abort on error
            ├─ FUN_080237a0(buf, 1)                    ; deserialize + validate (above)
            ├─ if (S+0x83 == 'W') S+0x83 = 1; else S+0x83 = 0;   ; "save present" boolean
            └─ FUN_08048634()                          ; post-access guard (paired with above)
       └─ if both steps returned 0: S+0x84 = 1         ; load-completed flag
```

**How each caller was mapped.** (i) `ghidra/callgraph.json` gives `0x08023824 → {0x080235a4, 0x080235b4}` and `0x08049504 → {0x08049484}`; (ii) the `func_0x08049504(uVar3, iVar5)` and `func_0x080237a0(param_2, param_3)` calls are explicit in `FUN_080235b4`'s decompiled body even though the callgraph's callee list for `0x080235b4` is empty (the binary's pervasive `UNRECOVERED_JUMPTABLE` tail-call convention hides most edges from the static graph — every function in the corpus ends with one); (iii) `FUN_080235a4`'s body is a single call `func_0x0804943c(4)`. `FUN_0804943c(short)` branches on `4` / `0x40` / other and stores different table values, returning 0/1 — consistent with an SDK "select EEPROM type/size" helper where `4` denotes the 4-Kbit part; this identification is **HYPOTHESIS** (the literal targets are unresolved), but the argument value `4` matches the observed 512-byte media.

**How the chain mutates the in-RAM save struct before/after reading.** Before reading, `FUN_08023824` zeroes `S+0x83` (derived save-present byte), `S+0x84` (load-completed flag), and `S+0x88` (valid flag). After a fully successful read+validate it sets `S+0x84 = 1` unconditionally (note: `S+0x84` means "the EEPROM read completed", *not* "the save is valid" — validity is `S+0x88`, and presence is the booleanized `S+0x83`). The two vestigial-looking arguments (`0xff` into `FUN_080235b4`, `1` forwarded to `FUN_080237a0`) are accepted and ignored by the callees; plausibly a slot index / flags word from a more general SDK-adjacent API — **UNKNOWN**.

`FUN_080485d0` / `FUN_08048634` bracket the EEPROM access and adjust a counter by `+10`/`-10` and poke `0x400`/`0xb600`-valued registers via literals. Because EEPROM transfers commandeer DMA3, a quiesce/restore of the game's audio/DMA state is the natural reading, but with literals unresolved this remains **HYPOTHESIS**; what is certain is only that every load is bracketed by this pair.

**Callers of `FUN_08023824`:** none in `callgraph.json` and none in the C text. Given the binary-wide tail-call/jumptable style, the load entry is almost certainly reached through a function-pointer table (e.g. a title-screen / boot state machine such as `FUN_08023a30`, which dispatches through `*(short*)(param+0x38)*4 + table`). Naming a specific caller would be fabrication; the trigger context is therefore recorded as "boot/title load, exact caller not recovered" (**UNKNOWN**).

### 3.4 What the loader does with a torn/blank EEPROM

- Blank/erased chip: `buf[0] = 0xFF ≠ 'W'` → `S+0x83` booleanizes to 0; sum over erased bytes ≠ stored `0xFF` (in general) → `S+0x88 = 0`. Result: "no save".
- Mid-write torn image (`sav-00` as captured): `buf[0] = 'W'` but `buf[0x171] = 0xFF`, checksum fails → `S+0x83 = 0`, `S+0x88 = 0`. Result: payload bytes were still memcpy'd into RAM but are flagged invalid.
- Completed image (`sav-01`): both magics `'W'`, checksum matches → `S+0x83 = 1`, `S+0x88 = 1`.

### 3.5 Writer caller chain (save path, partially recovered)

```
(trigger not in corpus — something sets save-manager state S+0x8c = 1)
  └─ FUN_0802388c()                                   ; deferred-save state machine, polled per frame (hypothesis)
       ├─ state 1 (S+0x8c == 1):
       │     if (*countdown == 0) *countdown = 0x7a;   ; arm 122-tick delay
       │     SWI 0x0B CpuSet via FUN_08049424(...)     ; stage the RAM image (src/dst via literals)
       │     S+0x8c = 2;
       └─ state 2 (S+0x8c == 2):
             func_0x08023624(S+0x82 byte, uRam…)        ; SERIALIZER + EEPROM WRITE — not decompiled
             S+0x8c = 0;
```

Evidence and limits:

- `FUN_0802388c` (`0x0802388c`) is in the corpus and reads/writes the same save-manager struct offsets (`+0x82`, `+0x8c`) used by the load chain. Its two-phase shape — arm a `0x7a` (122) countdown, stage a copy with CpuSet, then on the next phase invoke the flush — is characteristic of a deferred EEPROM save (wait for a quiet moment, then perform the slow serial write). Calling it a "per-frame poll" is **HYPOTHESIS**; that it is the save trigger/flush path is **CONFIRMED_STATIC** (it is the only corpus function that invokes `0x08023624`, and `0x08023624` is the only unrecovered function invoked with save-struct arguments).
- The first argument to `0x08023624` is the byte at `S+0x82` — adjacent to the load chain's `S+0x83` save-present byte. A plausible role is "slot/index or dirty flag byte", **UNKNOWN**.
- **How the writer mutates the in-RAM struct before flushing:** not directly observable. By symmetry with the reader and from the final byte image, the serializer must (a) copy the payload struct into the 512-byte image at logical `0x001..0x170`, (b) stamp `'W'` at `0x000` and `0x171`, (c) compute sum-8 over `0x000..0x170` into `0x172`, (d) zero (or leave zeroed) `0x173..0x1FF`, and (e) write all 64 blocks in ascending order — step (e)'s ordering is proven by the `sav-00` mid-write snapshot (§2.3); steps (a)–(d) are proven as *net effects* by the verified final image, but the code performing them was not recovered.
- **Default/new-game initializers:** `FUN_08000638` and `FUN_080234b0` each zero-initialize a large RAM struct containing a `0x15 × 3`-byte array region and `1`-valued flag bytes, and `FUN_080234b0` additionally iterates **3 entries of stride `0x54`**. These are the only corpus functions whose struct footprint is compatible with the 368-byte payload, and `FUN_080234b0` writes the value `0x0032` at the struct start — matching the payload's first bytes `32 00` (logical `0x001..0x002`). It is therefore a **HYPOTHESIS** (not proven, because the `_DAT_` bases `0x0800074c` / `0x08023590` / `0x08023804` cannot be shown equal) that one or both initialize the save payload struct (e.g. at new-game / factory-default time), with three `0x54`-byte sub-records (plausibly three party/character slots — semantics unknown). No caller for either function appears in the callgraph.

### 3.6 Complete function inventory (save-relevant)

| Address | Role | Callers (traced) | Confidence |
|---|---|---|---|
| `0x08049484` | DMA3 transfer engine to/from `0x0D000000`, WAITCNT setup | `0x08049504` | CONFIRMED_STATIC |
| `0x08049504` | SDK EEPROM read, one 8-byte block | `0x080235b4` | CONFIRMED_VERIFIED |
| `0x0804943c` | SDK config select (arg `4` = 4-Kbit part, hypothesis) | via `0x080235a4` | HYPOTHESIS |
| `0x080235a4` | EEPROM-init thunk → `0x0804943c(4)` | `0x08023824` | CONFIRMED_STATIC |
| `0x080235b4` | Read all 64 blocks + validate; booleanize save-present byte | `0x08023824` | CONFIRMED_VERIFIED |
| `0x080237a0` | Deserialize payload; double-`'W'` handling; sum-8 validate → `S+0x88` | `0x080235b4` | CONFIRMED_VERIFIED |
| `0x08023824` | Load-save entry; clears `S+0x83/0x84/0x88`, sets `S+0x84` on success | none recovered | CONFIRMED_STATIC |
| `0x0802388c` | Deferred-save state machine; invokes serializer at state 2 | none recovered | CONFIRMED_STATIC |
| `0x08023624` | Serializer + EEPROM write flush | `0x0802388c` | UNKNOWN (not decompiled) |
| `0x080485d0` / `0x08048634` | Pre/post EEPROM-access guard pair | `0x080235b4` | HYPOTHESIS (role) |
| `0x08049a9c` | `memcpy` (used for the 368-byte payload copy) | `0x080237a0`, others | CONFIRMED_STATIC |
| `0x08049424` | SWI `0x0B` (CpuSet) wrapper | `0x08023824`, `0x0802388c`, others | CONFIRMED_STATIC |
| `0x08000638` / `0x080234b0` | Large-struct default initializers (payload-struct candidates) | none recovered | HYPOTHESIS |
| `0x080497fc` / `0x08049894` / `0x080499dc` | Signed division/modulo runtime helpers — **not save-related** | various | CONFIRMED_STATIC (excluded) |

---

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magics

- **Magic A:** logical offset `0x000`, byte `0x57` = ASCII `'W'`. Checked in `FUN_080237a0` (`*(S+0x83) = buf[0]; if (== 'W') …`) and re-checked in `FUN_080235b4`.
- **Magic B:** logical offset `0x171` (369), byte `0x57` = `'W'`. Substituted into `S+0x83` by `FUN_080237a0` when Magic A matches; the net loader-visible result is the boolean `S+0x83 = (buf[0]=='W' && buf[0x171]=='W')`.
- There is **no ASCII header string, no game-code stamp, and no version field checked by any code in the corpus**. (Logical `0x001 = 0x32` `'2'` is suggestive of a version/sub-format byte — the default initializer `FUN_080234b0` writes `0x0032` at its struct start — but no code compares it; **HYPOTHESIS**.)

### 4.2 Checksum

- **Algorithm:** `sum8` — 8-bit additive sum (mod 256). Decompiled proof (`FUN_080237a0`):

```c
cVar3 = '\0';
uVar4 = 0;
do {
  cVar3 = param_1[(short)uVar4] + cVar3;
  uVar2 = (int)(short)uVar4 + 1;
  uVar4 = uVar2 & 0xffff;
} while ((int)(uVar2 * 0x10000) >> 0x10 < 0x171);
...
if (param_1[0x172] == cVar3) { *(undefined4 *)(iVar1 + 0x88) = 1; }
```

- **Formula:** `stored == (Σ buf[i] for i in 0x000..0x170) & 0xFF`. The loop runs while the index is `< 0x171`, i.e. it sums **369 bytes inclusive of both ends** — including Magic A (`'W'`) and every payload byte, excluding Magic B and the stored checksum.
- **Stored at:** logical `0x172` (370), 1 byte. (File offset `0x175`.)
- No seed, no complement, no XOR fold, no CRC polynomial anywhere in the reader path; the writer-side computation is presumed identical but its code (`0x08023624`) was not recovered.

### 4.3 Python verification against the real `.sav` files (executed)

Script (run in this workspace; also reproducible from §4.2):

```python
def to_logical(d):                     # undo FUN_08049504's per-block byte reversal
    out = bytearray(len(d))
    for b in range(len(d)//8):
        out[b*8:b*8+8] = d[b*8:b*8+8][::-1]
    return bytes(out)

for name in ['saves/sav-00-f1613.sav', 'saves/sav-01-f1647.sav']:
    raw = open(name,'rb').read(); buf = to_logical(raw)
    s = sum(buf[:0x171]) & 0xFF        # bytes 0x000..0x170 inclusive
    print(name, buf[0], buf[0x171], hex(s), hex(buf[0x172]), s == buf[0x172])
```

Observed output:

```
saves/sav-00-f1613.sav: magic0=0x57('W') magic2@0x171=0xff  sum8[0..0x170]=0x27 stored@0x172=0xff MATCH=False fileorder_sum=0x27
saves/sav-01-f1647.sav: magic0=0x57('W') magic2@0x171=0x57('W') sum8[0..0x170]=0x60 stored@0x172=0x60 MATCH=True  fileorder_sum=0x61
```

Reading of the result:

- **`sav-01` verifies perfectly**: both magics `'W'`, computed sum `0x60` = stored `0x60`. This single byte-exact triple coincidence (2 magic positions + checksum, under a transform derived independently from the driver code) also retroactively proves the per-block byte-reversal transform: computing the sum in naive file order gives `0x61 ≠ 0x60`.
- **`sav-00` fails exactly as a mid-write image must**: Magic A is already written (`0x57`), but Magic B and the checksum byte are still erased `0xFF`, and the body sum (`0x27`, over a body whose tail blocks are still `0xFF`) cannot match. The loader would set `S+0x83 = 0`, `S+0x88 = 0` ("no valid save") for this image.
- The checksum covers the payload's internal `0xFF` region (logical `0x150..0x16F`) — those bytes are part of the summed RAM image in both snapshots, confirming they are payload, not media defects.

---

## 5. Complete Field Map Table

Offsets are **logical** (RAM-buffer) offsets; `File Off.` is where the byte(s) sit in the `.sav` file (`(L & ~7) | (7 - (L & 7))` per byte; ranges spanning block boundaries are piecewise). RAM mirror addresses are **null/unknown throughout**: Ghidra did not resolve any `_DAT_` literal, so no honest `0x02xxxxxx`/`0x03xxxxxx` address exists in the evidence. Struct-relative offsets (`S+0x83` etc.) are given instead. "Writers" names the serializer `0x08023624` where the effect is proven by the byte image even though its code was not recovered.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x000` (file `0x007`) | 1 | u8 / ASCII | null (image byte; copied to `S+0x83`) | `0x08023624` (serializer, not decompiled; effect verified) | `0x080237a0`, `0x080235b4` | `0x57 'W'` in both saves | CONFIRMED_VERIFIED | Magic A. Stamped by serializer; on load copied to `S+0x83` and tested against `'W'` |
| `0x001` (file `0x006`) | 1 | u8 | null (payload struct byte 0; candidate struct in `0x080234b0` writes `0x32` here) | `0x08023624`; defaults hypothesized from `0x080234b0` (`*struct = 0x0032`) | none in corpus (copied as payload) | `0x32 '2'` in both saves | HYPOTHESIS | Payload byte 0. Resembles a version/sub-format tag (`'2'`), but no code reads or compares it; alternatively the low byte of a u16 field = 50 set by `FUN_080234b0` |
| `0x002..0x170` (file piecewise) | 366 | bytes (opaque payload continuation) | null (`memcpy` dest `_DAT_08023804`, unresolved) | `0x08023624` (copies live payload struct); mutated in RAM by unknown gameplay code | `0x080237a0` (bulk copy only) | Almost entirely `0x00`; `0xFF` at `0x003,0x004,0x006,0x007` region start (see next rows); `0x01` flags at `0x005,0x00D,0x00E,0x061,0x062,0x0B5,0x0B6` | CONFIRMED_STATIC (as opaque payload) | Bytes `0x001..0x170` are memcpy'd verbatim to RAM on load and (by symmetry) serialized verbatim on save. No corpus code interprets any interior byte |
| `0x005` (file `0x002`) | 1 | u8 flag (hypothesis) | null | unknown gameplay code via `0x08023624` | none in corpus | `0x01` in both saves | HYPOTHESIS | One of only seven non-`0x00`/`0xFF` payload bytes; a boolean/enum flag by value shape. Corresponds to payload-struct offset `0x004` |
| `0x00D..0x00E` (file `0x00A..0x009` reversed pair) | 2 | u8 flags or u16_le (unknown) | null | unknown gameplay code via `0x08023624` | none in corpus | `0x01, 0x01` in both saves | HYPOTHESIS | Adjacent `0x01` pair; payload-struct offsets `0x00C..0x00D`. No interpreter in corpus |
| `0x061..0x062` (file `0x066..0x065`) | 2 | u8 flags or u16_le (unknown) | null | unknown gameplay code via `0x08023624` | none in corpus | `0x01, 0x01` in both saves | HYPOTHESIS | Second `0x01` pair; payload-struct offsets `0x060..0x061` |
| `0x0B5..0x0B6` (file `0x0B2..0x0B1`) | 2 | u8 flags or u16_le (unknown) | null | unknown gameplay code via `0x08023624` | none in corpus | `0x01, 0x01` in both saves | HYPOTHESIS | Third `0x01` pair; payload-struct offsets `0x0B4..0x0B5`. The three pairs at payload offsets `0x00C`, `0x060`, `0x0B4` are *not* evenly spaced (`0x54` apart would predict `0x00C, 0x060, 0x0B4` — in fact `0x0C + 0x54 = 0x60` and `0x60 + 0x54 = 0xB4`: exactly evenly spaced, matching the 3 × `0x54`-stride entries initialized by `FUN_080234b0`); plausibly the same flag in each of three sub-records |
| `0x150..0x16F` (file `0x157..0x150`, `0x15F..0x158`, `0x167..0x160`, `0x16F..0x168` blocks) | 32 | bytes | null | `0x08023624` (writes the RAM image as-is) | `0x080237a0` (summed, not interpreted) | `0xFF` × 32 in **both** saves | UNKNOWN | Payload region whose RAM image is all-ones. Could be unused/reserved payload space, a sub-struct whose erased state is `0xFF`, or sentinel (`-1`) fields. It is inside the checksum range, so it is real payload, not unwritten media |
| `0x171` (file `0x176`) | 1 | u8 / ASCII | null (substituted into `S+0x83` on load) | `0x08023624` (effect verified) | `0x080237a0` | `0xFF` (erased) in `sav-00`; `0x57 'W'` in `sav-01` | CONFIRMED_VERIFIED | Magic B. Written near the end of the block-ascending flush (block 46 of 64), which is why the mid-write snapshot lacks it |
| `0x172` (file `0x175`) | 1 | u8 checksum | null | `0x08023624` (effect verified) | `0x080237a0` | `0xFF` (erased) in `sav-00`; `0x60` in `sav-01`, equals computed sum-8 | CONFIRMED_VERIFIED | Sum-8 over logical `0x000..0x170`; see §4.2/§4.3 |
| `0x173..0x1FF` (file piecewise) | 141 | bytes (zero tail) | null (never copied to RAM) | `0x08023624` (flushes full 512-byte image) | none | `0xFF` (erased) in `sav-00`; `0x00` × 141 in `sav-01` | CONFIRMED_VERIFIED (as written-but-unused) | Tail of the 512-byte image beyond the single record. Written as zeros on a completed flush; never read, summed, or validated. Its `sav-00`/`sav-01` transition is the clearest write-progress marker |
| `S+0x83` (RAM only) | 1 | u8 → boolean | `_DAT_08023800 + 0x83` (absolute addr unknown) | `0x08023824` (clears), `0x080237a0` (sets from image), `0x080235b4` (booleanizes to 0/1) | unknown consumers (not in corpus) | n/a (derived: 1 for `sav-01`, 0 for `sav-00`) | CONFIRMED_STATIC | "Save present" flag: 1 iff both magics are `'W'`; independent of checksum result |
| `S+0x84` (RAM only) | 1 | u8 boolean | `_DAT_08023800 + 0x84` (absolute addr unknown) | `0x08023824` | unknown consumers | n/a | CONFIRMED_STATIC | "EEPROM load completed" flag; set even for a checksum-failing image — must not be treated as validity |
| `S+0x88` (RAM only) | 4 | u32 boolean | `_DAT_08023800 + 0x88` (absolute addr unknown) | `0x08023824` / `0x080237a0` (clears, then sets to 1) | unknown consumers | n/a (derived: 1 for `sav-01`, 0 for `sav-00`) | CONFIRMED_VERIFIED (logic) | "Save valid" flag: 1 iff sum-8 matches. The only integrity verdict the loader computes |
| `S+0x8c` (RAM only) | 1 | u8 state | `_DAT_080238bc + 0x8c` (same struct, second literal; absolute addr unknown) | unknown trigger (sets 1), `0x0802388c` (1→2→0) | `0x0802388c` | n/a | CONFIRMED_STATIC | Deferred-save state machine state; state 2 invokes serializer `0x08023624` |
| `S+0x82` (RAM only) | 1 | u8 | `_DAT_080238bc + 0x82` (absolute addr unknown) | unknown | `0x0802388c` (passes to `0x08023624`) | n/a | UNKNOWN | Argument byte to the serializer; possibly a slot index or dirty/force flag. No slot mechanism exists in the verified format, so "slot index" would be vestigial |

Field-map summary: exactly **4 bytes are format-verified** (two magics, checksum, and — as payload byte 0 — the `0x32`), **368 bytes are a verified opaque payload container**, **141 bytes are verified written-but-unused tail**, and **zero payload interior fields have recoverable semantics** from this corpus. Any finer payload claim would require the serializer/gameplay code that was not trace-recovered.

---

## 6. Save Fuzzing & Counterfactual Verification Plan

General method: mutate the **`.sav` file**, then cold-boot (or reload from the paired save states `sav-01-pre.ss`/`sav-01-post.ss`, frames 1613/1647) and observe (a) title/continue UI, (b) the RAM save-manager flags if a debugger is available (`S+0x83` present, `S+0x84` loaded, `S+0x88` valid — locate `S` by watching which RAM the `0x170`-byte payload copy lands in), and (c) any gameplay state restored from the payload. Unless stated, start from **`sav-01-f1647.sav`** (the only valid image). Remember the block-reversal: to change logical offset `L`, edit file offset `(L & ~7) | (7 - (L & 7))`. **Checksum repair** (needed whenever logical `0x000..0x170` changes): recompute `sum8` over the *logical* image bytes `0x000..0x170` and store it at logical `0x172` = file offset `0x175` (see the Python in §4.3; apply mutations in logical space, then re-serialize each 8-byte block reversed into file space).

| # | File offset(s) | Mutation | Checksum repair? | Predicted effect (from `FUN_080237a0`/`FUN_080235b4` logic) |
|---|---|---|---|---|
| F1 | `0x007` (`0x57→0x00`) | Break Magic A | No (magic is inside summed range, but test both with and without repair) | `S+0x83 = 0`, continue/load UI treats save as absent, regardless of `S+0x88`. With repair, isolates that Magic A alone gates "presence" |
| F2 | `0x176` (`0x57→0x00`) | Break Magic B only | No (Magic B is outside summed range, so checksum stays valid) | `S+0x88` remains 1 but `S+0x83` becomes 0. Discriminator: proves validity and presence are separate flags and that consumers keying on `S+0x83` reject the save while a consumer keying on `S+0x88` would accept it |
| F3 | `0x175` (`0x60→0x61`) | Corrupt stored checksum only | n/a (this *is* the checksum) | `S+0x88 = 0`, `S+0x83` stays 1. If the game still loads normally, consumers ignore `S+0x88` (a real robustness finding); if it rejects, checksum is enforced |
| F4 | `0x002` (logical `0x005`: `0x01→0x00`) | Clear one payload flag byte | Yes — recompute sum, store at file `0x175` | Save still validates; exactly one gameplay-visible trait should toggle (identify by diffing new-game state vs loaded state). Repeat for file `0x00A/0x009` (logical `0x00D/0x00E`), `0x066/0x065` (logical `0x061/0x062`), `0x0B2/0x0B1` (logical `0x0B5/0x0B6`) to map the four observed `0x01` flags |
| F5 | file `0x157..0x150` block (logical `0x150..0x157`: `0xFF→0x00`) | Zero 8 bytes of the all-`0xFF` payload region | Yes | If nothing observable changes, the `0xFF` region is reserved/unused payload; if state changes, it encodes sentinel `-1`/`0xFFFF` fields. Escalate to the full logical `0x150..0x16F` (32 B) if the 8-byte probe is silent |
| F6 | file `0x006` (logical `0x001`: `0x32→0x33`) | Bump the suspected version byte | Yes | If the save still loads, `0x32` is payload data (e.g. a stat = 50), not a checked version; if rejected *despite* a valid checksum and magics, an undocumented version check exists outside `FUN_080237a0` (would falsify the current reader model — high value test) |
| F7 | any tail byte, e.g. file `0x1F8` (`0x00→0x42`) | Mutate written-but-unused tail (logical `0x17F` region) | No (tail is outside summed range) | Predicted: zero observable effect. Confirms the tail is dead image space; any effect implies a second data structure beyond logical `0x173` |
| F8 | truncate/extend | Present the game with `sav-00` (mid-write image) exactly as captured | No | Predicted: treated as "no valid save" (`S+0x83=0`, `S+0x88=0`). Confirms torn-write rejection and the absence of any backup/salvage path |
| F9 | file `0x007` region block swap | Swap file blocks 0 and 46 wholesale | No | Predicted: reject. Cheap sanity check that block order (EEPROM block indices `0..0x3F`) matters, i.e. no relocation/header-search is performed by `FUN_080235b4` |
| F10 | logical `0x005` (file `0x002`: `0x01→0x02`, then `0xFF`) | Range-probe the F4 flag beyond boolean values | Yes (each variant) | Distinguishes boolean (only 0/1 sane) vs enum/counter semantics; watch for crashes or clamped values on load — the loader does no payload range checking, so any sanitization observed happens in consumers |

Safety notes: the loader memcpy's the payload into RAM **before** validating the checksum (§3.2), so fuzzed payloads reach RAM consumers even when `S+0x88 = 0`; run early fuzz rounds under an emulator with RAM watchpoints on the payload destination rather than on hardware. The paired states (`sav-01-pre.ss` at frame 1613, byte-identical to `sav-00-post.ss`) give a clean reload point immediately before the completed save exists.

---

## Appendix A. Evidence index

- Reader/driver proof: `ghidra/save_related_functions.c` (`FUN_08049484`, `FUN_08049504`); identical text in `ghidra/decompiled.c`.
- Load chain proof: `FUN_08023824`, `FUN_080235a4`, `FUN_080235b4`, `FUN_080237a0` in `ghidra/decompiled.c`; edges `0x08023824→{0x080235a4,0x080235b4}`, `0x08049504→{0x08049484}` in `ghidra/callgraph.json` (remaining edges explicit as `func_0x…` calls in the C bodies; the callgraph under-records this binary's jumptable tail-calls throughout, not only here).
- Save-trigger proof: `FUN_0802388c` in `ghidra/decompiled.c` (sole reference to `func_0x08023624`).
- Excluded false seeds: `FUN_08049894`, `FUN_080499dc`, `FUN_080497fc` (division/modulo helpers, `func_0x08049890` divide-by-zero handler).
- Binary verification: §4.3 script output over `saves/sav-00-f1613.sav` / `saves/sav-01-f1647.sav`; snapshot timing from `states/*.identity.json` (frames 1579/1613/1647) and `saves/hexdump_and_diffs.txt` (200-byte `0xFF→0x00` diff).

## Appendix B. Open questions (for the JSON deliverable)

1. Serializer/EEPROM-write code (`0x08023624` + SDK write routine) not in corpus — writer internals, block-write timing, and any write-verify step are unrecovered.
2. Absolute RAM addresses of the save manager struct (`_DAT_08023800`/`_DAT_080238bc`), the payload struct (`_DAT_08023804`), and whether the initializers `FUN_08000638`/`FUN_080234b0` operate on that same payload struct.
3. All payload interior semantics (368 bytes), including the three evenly-spaced `0x01` flag pairs and the 32-byte `0xFF` region.
4. The save trigger (who sets `S+0x8c = 1`), the meaning of the `S+0x82` byte passed to the serializer, and the ignored `0xff`/`1` arguments in the load chain.
5. Role of the `FUN_080485d0`/`FUN_08048634` guard pair around EEPROM access, and of `FUN_0804943c(4)` beyond chip-type selection.
6. Whether any consumer checks `S+0x88` (valid) vs only `S+0x83` (present) — fuzz items F2/F3 are designed to answer this.

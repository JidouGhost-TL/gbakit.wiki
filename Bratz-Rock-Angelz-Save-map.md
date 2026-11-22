> **[← Back to Bratz - Rock Angelz](Bratz-Rock-Angelz)** · **[Save Data Index](Save-Data)** · Release Key: `BRRE-r0-08f5dc54324dd7e9` · Confidence: `LOW`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/bratz-rock-angelz/bratz-rock-angelz.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/bratz-rock-angelz/save-format.json) (`gbakit-save-research/1`).

# SAVE-FORMAT-REPORT — Bratz - Rock Angelz (USA, Europe) — Clean-Room GBA Save Format Analysis

- **Title:** Bratz - Rock Angelz (USA, Europe)
- **Release Key:** `BRRE-r0-08f5dc54324dd7e9`
- **Game Code / Header Family:** `BRRE` / `BRR`
- **ROM SHA-256:** `08f5dc54324dd7e9cc3fb50bfa1e39e2f6ff7a94ce4c907fc84f88d076df9c0e`
- **Engine / SDK Community:** `comm-001`
- **Corpus inspected:** `saves/sav-00-f1473.sav` (512 B), `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c` (154 functions, 5122 lines), `ghidra/save_related_functions.c` (2 MMIO seeds, 3 functions), `ghidra/callgraph.json` (154 entries), `states/*.ss.identity.json` (4 paired states: `sav-00-pre` frame 1439, `sav-00-post` frame 1473, `gameplay` frame 1094, `final` frame 1795)
- **Method:** clean-room only. Every claim below is derived from the workspace `.sav` bytes, trace-guided Ghidra C, and the callgraph, plus standard GBA hardware addresses supplied in the packet (EEPROM bus `0x0D000000` via DMA3 `0x040000D4`, EWRAM `0x02000000`, IWRAM `0x03000000`). No third-party game-specific source was used.

---

## 1. Executive Summary & Overall Confidence

**Overall Confidence: `LOW`**

What was proven, and at what strength:

| Claim | Strength | Basis |
|---|---|---|
| Save media is EEPROM, 512 B total (4 Kbit), read as 64 blocks x 8 B | **CONFIRMED_STATIC** (code) + consistent with `.sav` size | `FUN_0802458c` loop bound `0x40`, `FUN_0804c75c` 8-byte block read, SDK tag `EEPROM_V124`, `.sav` is exactly 512 B |
| Low-level read path: EEPROM serial bitstream over DMA3 to/from `0x0D000000` | **CONFIRMED_STATIC** | `FUN_0804c6dc` DMA register writes + busy-wait; `FUN_0804c75c` calls it with `0xd000000` |
| Integrity check is an 8-bit additive sum over EEPROM bytes `[0x04, 0x120)`, stored at `0x121` | **CONFIRMED_STATIC**; vacuous match on the sample | `FUN_080247e4` summation loop and comparison; Python recomputation in section 4 |
| Single save image, no slots, no backup copy, no generation counter in the traced reader | **CONFIRMED_STATIC** (absence in traced code) | `FUN_0802458c` reads blocks `0..63` once; `FUN_080247e4` validates one image |
| Any field semantics inside the 284-byte payload | **UNKNOWN** | No writer and no payload consumer was traced; the only `.sav` is blank |
| EEPROM write / serialization path | **UNKNOWN — not present in corpus** | No function in the 154-function decompilation or the callgraph writes to `0x0D000000`; see section 3.4 |
| Magic signature in the `.sav` | **None found** | The sample contains no non-fill bytes at all |

Why `LOW` and not higher: the only `.sav` snapshot, `sav-00-f1473.sav`, is **blank** — bytes `0x000-0x19F` are `0x00` (416 bytes) and bytes `0x1A0-0x1FF` are `0xFF` (96 bytes), with **zero** non-fill bytes (verified by Python in section 4). It therefore cannot confirm any magic, any payload field, the stored checksum value of a real save, or the `'Z'`-branch byte at `0x120`. The checksum formula, EEPROM geometry, and reader architecture are solidly established from decompiled code (`CONFIRMED_STATIC`), but nothing about actual saved *content* could be verified against a populated save (`CONFIRMED_VERIFIED` was not attainable for any content field). The save **writer** is entirely absent from the traced corpus, so how the in-RAM struct is mutated and flushed — explicitly requested by the packet — can only be reported as *not traced*, not reconstructed.

A second honesty note: literal-pool values (`_DAT_08024xxx`, `_DAT_0804cxxx`) are **not resolved to concrete addresses in the text decompilation**. Consequently every RAM mirror address below is reported as `null` / unresolved rather than guessed as a `0x02xxxxxx`/`0x03xxxxxx` value. Any report that named exact RAM addresses from this corpus alone would be fabricating them.

---

## 2. Physical Media, Slot Geometry & Redundancy

- **Media kind:** EEPROM (`eeprom512` in the JSON deliverable). Evidence: SDK tag `EEPROM_V124` at ROM offset `1269204` (per packet metadata); the only save-bus address used in the corpus is `0x0D000000`, the GBA EEPROM bus; transfers are DMA3-driven serial bitstreams (`FUN_0804c6dc`, section 3.1), which is the EEPROM access method (EEPROM is not memory-mapped for direct byte access like SRAM at `0x0E000000`). No Flash `0x5555/0x2AAA` command sequence and no SRAM byte-copy save driver appear anywhere in the decompilation.
- **Total size:** **512 bytes** (4 Kbit). Proven two ways: (a) the `.sav` file is exactly 512 bytes; (b) `FUN_0802458c` (`ghidra/decompiled.c:2295`) loops `uVar3` from `0` while `< 0x40` (64 iterations), calling the 8-byte block reader `FUN_0804c75c` and advancing the destination by 8 each time — `64 x 8 = 512`. This matches a 4-Kbit EEPROM organized as 64 individually addressed 64-bit blocks. It is *not* an 8-KB (64-Kbit, 1024-block) EEPROM: the caller never issues a block address `>= 0x40`.
- **SDK tag:** `EEPROM_V124` (ROM offset `1269204`, supplied in packet metadata; the ROM itself is not in the workspace, so this is metadata-trusted, not re-verified from ROM bytes).
- **Active byte spans (in the sample):** *none, in the content sense.* Python scan of `sav-00-f1473.sav` (section 4): `0x000-0x19F` = `0x00` (416 B, the emulator backing-file background per `hexdump_and_diffs.txt`, which records `background_fill=0x00`), `0x1A0-0x1FF` = `0xFF` (96 B = EEPROM blocks 52-63). The pre-computed hexdump lists `0x01a0..0x0200` as the single "active range" only because `0xFF` differs from the `0x00` background — it is a fill region, not save data. There are no magic bytes, no ASCII, and no non-fill bytes anywhere in the file.
- **Number of save slots/copies:** **1.** The traced loader (`FUN_08024704` -> `FUN_0802458c` -> `FUN_080247e4`) reads exactly one 512-byte image starting at EEPROM block 0 and validates it once. No second image offset, no slot index parameter, and no slot-selection UI path is present in the traced functions.
- **Mirroring/redundancy:** **None traced.** The image is read once into a RAM buffer and validated by a single checksum byte. There is no primary/backup pair, no duplicate payload copy inside the 512 bytes that the reader compares, and no fallback: on any block-read failure `FUN_0802458c` aborts to its post-read hook without calling the validator (section 3.3).
- **Generation/sequence counters:** **None traced.** No field in the image is incremented, compared as a version, or used to choose between copies anywhere in `FUN_080247e4` or its callers. Bytes `0x122-0x1FF` are never read by the validator at all, so a counter hidden there cannot be excluded — but there is no evidence for one.
- **Selection rule:** Not applicable — single image. Load succeeds or fails as a whole; validity is reported only as a boolean (RAM struct `+0x23`, section 5) computed from the checksum byte at `0x121`.
- **Fill byte:** `0xFF` is the erased/untouched EEPROM cell value, observed in blocks 52-63 (`0x1A0-0x1FF`). The `0x00` region is the emulator's backing-file background, *not* evidence that the game wrote zeros — although a game-written zeroed payload cannot be distinguished from background in this sample, which is precisely why the checksum match in section 4 is vacuous.

---

## 3. Save Writer, Reader & Caller-Chain Architecture

All addresses are `0x08xxxxxx` ROM addresses as named in the Ghidra corpus. How callers were mapped: (1) direct textual call sites `FUN_xxxxxxxx(...)` / `func_0x...(...)` in `ghidra/decompiled.c` were grepped; (2) each edge was cross-checked against `ghidra/callgraph.json` `callers`/`callees`; (3) edges present in the C text but absent in the JSON (because Ghidra emitted them as `func_0x...` indirect/jumptable calls, e.g. `func_0x080247e4`, `func_0x0804c75c`) are marked **[C-text only]**; edges in the JSON with no visible C call are marked **[callgraph only]**. Every function below terminates in an `UNRECOVERED_JUMPTABLE` tail call in the decompilation, so return-value and fall-through details are partially obscured — flagged where it matters.

### 3.1 Low-level hardware I/O driver

#### `0x0804c6dc` — DMA3 transfer engine (`FUN_0804c6dc`, `decompiled.c:4150`)
- **Role:** `read | write` (generic DMA mover; the only mover used for the EEPROM bus).
- **What it does (decompiled proof):** saves and zeroes `*_DAT_0804c73c` (an interrupt/DMA-control shadow), masks a control register via `*_DAT_0804c740 & (ushort)_DAT_0804c744 | *(ushort *)(*_DAT_0804c748 + 6)`, then writes `param_1` (source) to `*_DAT_0804c74c`, `param_2` (destination) to `*_DAT_0804c750`, and `param_3 & 0xffff | 0x80000000` (count + enable bit 31) to `*_DAT_0804c754`, then busy-waits on bit `0x8000` of the control high halfword before restoring the saved register. This register triple (source, destination, count|enable) with a busy poll is the DMA3 register block at `0x040000D4` per the packet's hardware spec; the individual register addresses themselves are behind unresolved `_DAT_` literals, so the identification is by register *pattern and order*, marked `CONFIRMED_STATIC`.
- **Callers:** `0x0804c75c` only (callgraph + C text). **Callees:** none.

#### `0x0804c75c` — EEPROM single-block read, 8 bytes (`FUN_0804c75c`, `decompiled.c:4181`) **[MMIO seed]**
- **Role:** `read` (one 64-bit EEPROM block). This is a **reader only**: both of its DMA calls receive *from* the EEPROM bus into a stack buffer; no data is ever DMA'd *to* `0x0D000000` except the command/address bitstream.
- **Protocol as decompiled:** (a) `param_1` (block address) is masked to 16 bits and bounds-checked against `*(ushort *)(*_DAT_0804c774 + 4)` — a device-descriptor block-count field (must be `<=` the caller's max `0x3F`); out-of-range returns an error via the jumptable tail. (b) The address is shifted out MSB-first into a stack array of `ushort` bit cells (`auStack_96`), the count of address bits taken from descriptor byte `+8` (6 bits for a 64-block/512-B EEPROM, by geometry). (c) Two header bits are forced to `1` (`*puVar5 = 1; puVar5[-1] = 1`) — the start bit and the read opcode bit(s) of the serial EEPROM command; the decompilation cannot resolve the exact opcode encoding beyond "two leading 1 bits", so the opcode is reported as observed bits, not named. (d) `FUN_0804c6dc(auStack_98, 0xd000000, addr_bits + 3)` DMAs the command+address bitstream **to** `0x0D000000`. (e) `FUN_0804c6dc(0xd000000, auStack_98, 0x44)` DMAs `0x44` (68) halfword cells **from** `0x0D000000` back into the same stack buffer (dummy/start cells + 64 data bits). (f) The 64 data bits are reassembled MSB-first, 16 bits at a time, into 4 `ushort`s written *backwards* from `param_2 + 6` — i.e. 8 bytes stored at `param_2[0..8)` in reverse halfword order relative to the serial stream.
- **Callers:** none listed in `callgraph.json` (`callers: []`), but the C text shows the sole caller `0x0802458c` calling it as `func_0x0804c75c` **[C-text only]**. **Callees:** `0x0804c6dc` (callgraph + C text).
- **Returns:** a status tested as `sVar1 != 0` by the caller (non-zero = failure); the success value passes through the unrecovered jumptable, so the exact success code is `UNKNOWN`.

#### `0x0804c694` — EEPROM type/configuration selector (`FUN_0804c694`, `decompiled.c:4122`)
- **Role:** `read`-support (device identification/configuration; not a data mover).
- **What it does:** branches on `param_1`: `4` writes one descriptor pointer (`*_DAT_0804c6a8 = _DAT_0804c6ac`), `0x40` writes another (`*puRam0804c6bc = uRam0804c6c0`), any other value writes a third and returns `1`. The sole traced call passes `4` (`FUN_0802457c`), selecting the descriptor whose fields `FUN_0804c75c` then consults (block count at `+4`, address-bit count at `+8`). That the selected geometry is the 512-B one is corroborated by the caller's `0x40`-block loop; the mapping of argument `4` to "4 Kbit" is a plausible reading of the value, stated here as **hypothesis**, while "selects the EEPROM descriptor used by the reader" is `CONFIRMED_STATIC`.
- **Callers:** none in callgraph; C text shows sole caller `0x0802457c` as `func_0x0804c694(4)` **[C-text only]**.

#### Debunked seed: `0x0804cf54` is **not** a save function
`ghidra/save_related_functions.c` lists `FUN_0804cf54` (`decompiled.c:4340`) as a seed, but its body is a signed division/remainder helper (sign normalization, shift-based long division, calls `func_0x0804cf1c` on divide-by-zero). It touches no MMIO, no `0x0D000000`, and no save buffer. Its presence in the seed file is an MMIO-scan false positive. It is excluded from the save architecture and from `save-format.json`'s driver list (mentioned there only via `open_questions` context in this report). The same caution applies to its sibling arithmetic helpers `0x0804ce88` / `0x0804d024` etc., which are runtime math, not integrity code — no CRC or checksum hides in them (they were read; they implement division/multiplication helpers).

### 3.2 Serialization / deserialization & checksum routines

#### `0x080247e4` — Validator / deserializer (`FUN_080247e4`, `decompiled.c:2356`)
- **Role:** `deserialize | checksum` (read-side only; it never writes EEPROM).
- **Inputs:** `param_1` = pointer to the 512-byte RAM image just read from EEPROM (a second argument is passed by the caller — `param_3` of `FUN_0802458c`, value `1` from `FUN_08024704` — but the decompiled signature takes one parameter, so the second argument's use is **not recovered**).
- **Exact behavior (decompiled proof, `decompiled.c:2366-2382`):**
  1. `*_DAT_08024854 = 0x53` (`'S'`) — a byte store to an unresolved pointer, executed unconditionally *before* any validation. Because the destination literal is unresolved, this is **not** claimed as a magic-signature check or write into the save image; no byte of the `.sav` is compared against `0x53` anywhere. See section 4.1.
  2. `*(RAM_struct + 0x22) = param_1[0]` — EEPROM byte `0x00` is copied to the RAM save struct at offset `+0x22` (struct base = value of `_DAT_08024850`, unresolved).
  3. `FUN_0804e900(_DAT_08024858, param_1 + 4, 0x11c)` — `memcpy`-style copy (section 3.2, next entry) of **284 bytes** from EEPROM offset `0x04` to a RAM destination (unresolved literal `_DAT_08024858`, presumably inside/near the same RAM struct; its offset from the struct base cannot be recovered from the text corpus).
  4. Checksum recomputation: `cVar3` (8-bit `char`) accumulates `param_1[4] + param_1[5] + ... + param_1[0x11F]` — see section 4.2 for the exact loop bounds and formula.
  5. `'Z'` branch: `if (*(char *)(RAM_struct + 0x22) == 'Z') *(char *)(RAM_struct + 0x22) = param_1[0x120];` — if the copied byte 0 equals `0x5A` (`'Z'`), it is *replaced in RAM* by EEPROM byte `0x120`. The EEPROM bytes themselves are not modified. Semantics (a sentinel meaning "take the real value from the extension byte") are **hypothesis**; the mechanics are `CONFIRMED_STATIC`.
  6. Validity flag: `*(bool *)(RAM_struct + 0x23) = (param_1[0x121] == cVar3);` — RAM struct `+0x23` becomes the boolean "checksum matches".
  7. `*_DAT_08024874 = *(undefined1 *)(RAM_struct + 0x22)` — the (possibly `'Z'`-substituted) byte 0 value is additionally published to a second unresolved global.
- **Callers:** none in `callgraph.json`; C text shows sole caller `0x0802458c` as `func_0x080247e4(param_2, param_3)` **[C-text only]**, invoked only after all 64 block reads succeed.
- **What it does *not* do:** it does not reject or re-read on checksum failure (it only records the boolean at `+0x23`); it does not read bytes `0x01-0x03` or `0x122-0x1FF` for validation; it contains no magic comparison.

#### `0x0804e900` — word-optimized `memcpy` (`FUN_0804e900`, `decompiled.c:5089`)
- **Role:** `deserialize` (bulk copy primitive). Copies `param_3` bytes from `param_2` to `param_1` in 16-byte unrolled word steps when both pointers are word-aligned, then word, then byte tail; returns the destination. Used by the validator for the 284-byte payload copy and by unrelated code elsewhere (`0x08000878` region, `0x080480a0`, `0x08048958`) — a generic libc-style routine, not save-specific. **Callers (save chain):** `0x080247e4` **[C-text only]** (callgraph lists no callers for it at all).

### 3.3 Reader caller chain (complete, traced)

```
0x08024704  FUN_08024704        top-level load entry        [callers: none traced]
   |  (a) func_0x0804c664(&uStack_c, param_1, _DAT_08024734)   BIOS MemCopy (SWI 0x0B via 0x0804c664):
   |      pre-fills the 512-byte destination buffer from a zeroed word — the buffer is
   |      zero-initialized before any EEPROM data arrives.
   |  (b) sVar1 = FUN_0802457c()
   v
0x0802457c  FUN_0802457c        EEPROM presence/type probe  [caller: 0x08024704]
   |  uVar1 = func_0x0804c694(4)  -> selects EEPROM descriptor (section 3.1)
   |  returns the probe result through an unrecovered jumptable.
   |  If it returns non-zero, 0x08024704 skips the read entirely.
   v  (only if probe == 0)
0x0802458c  FUN_0802458c        full-image read, 512 B      [caller: 0x08024704]
   |  (a) FUN_08024560(param_1=0xff)
   |  (b) loop block = 0..0x3F:  sVar1 = func_0x0804c75c(block, dest); dest += 8
   |        on any sVar1 != 0: FUN_08024530(0xff) and return error immediately
   |  (c) on full success: func_0x080247e4(dest_base, 1)  -> validate/deserialize
   |  (d) FUN_08024530(param_1)  (both paths)
   v
0x0804c75c  (per block, x64) -> 0x0804c6dc (x2 per block: command DMA out, data DMA in)
0x080247e4  (once, on success) -> 0x0804e900 (284-byte payload copy) + sum8 (section 4)
```

Supporting hooks in the chain:

- **`0x08024560` — pre-read hook** (`decompiled.c:2261`, called by `0x0802458c` before the block loop). Sets `*_DAT_08024578 = 0`; if its argument `!= 0xff` it calls `FUN_08001dc8`. In the traced call the argument *is* `0xff`, so the `FUN_08001dc8` branch is **not taken** on this path. What the cleared global gates is unresolved (jumptable tail). Role: `read` support; semantics **unknown**.
- **`0x08024530` — post-read hook** (`decompiled.c:2241`, called by `0x0802458c` on both success and failure paths). Sets `*_DAT_08024558 = 1`; if its argument `!= 0xff` and a flag byte (`*(char *)(iRam0802455c + 3)`) is non-zero after calling `FUN_08001ddc`, it calls `FUN_08001fe4(param_1)`. Again the traced argument is `0xff`, so neither sub-call fires on the traced path. The pair `24560` (clear before) / `24530` (set after) brackets the EEPROM transaction around a shared flag — consistent with a bus/interrupt guard or a "save system busy" latch, but the corpus does not prove which; reported as **hypothesis-free unknown**.
- **`0x08001dc8`, `0x08001ddc`, `0x08001fe4`** — one-line flag manipulators reached only from the hooks' untaken branches (`callgraph.json` confirms `24530 -> {01ddc, 01fe4}`, `24560 -> {01dc8}`). They set/clear bytes at unresolved addresses and call `func_0x0804b810` / `func_0x0804b874` / `func_0x0804b264` (outside the save corpus). They do not touch the EEPROM image and are **not** save-field writers on any traced path.
- **`0x0804c664` — BIOS MemCopy wrapper** (`decompiled.c:4070`, `software_interrupt(0xb)`). Used by `0x08024704` to zero-pre-fill the read buffer. (Sibling wrappers `0x0804c660` SWI `0x0C`, `0x0804c668` SWI `0x13`, `0x0804c66c` SWI `0x12`, `0x0804c670` SWI `0x11`, `0x0804c68c` SWI `5` exist in the corpus but have no save-chain call site.)

**How each caller mutates the in-RAM save struct before flushing:** it does not — there is no flush. Every traced caller mutates only (a) the 512-byte staging buffer (`0x08024704` zero-fills it; `0x0802458c` fills it from EEPROM), and (b) the RAM save struct during *load* (`0x080247e4` writes struct `+0x22`, struct `+0x23`, and the 284-byte payload destination). No caller writes gameplay state *into* the struct and then to EEPROM in this corpus. The RAM struct's concrete base address is unrecoverable (unresolved `_DAT_08024850`), so "RAM Mirror Addr" is `null` throughout section 5 — the *offsets within* the struct (`+0x22`, `+0x23`) are the recoverable facts.

### 3.4 The writer: absent from the corpus (explicit negative result)

The packet requires documenting the save writer. The honest finding is that **no writer exists in the provided corpus**:

- Text search of all 5122 lines of `ghidra/decompiled.c` for the EEPROM bus address finds exactly two references, both in the *read* function `FUN_0804c75c` (`0xd000000` as DMA destination for the command bitstream, and as DMA source for read-back). No function constructs a write bitstream (start + write opcode + address + 64 data bits), polls an EEPROM write-busy state, or DMAs payload data to `0x0D000000`.
- `ghidra/callgraph.json` contains no caller of `0x0804c6dc` other than `0x0804c75c`, and no other function whose callees include any EEPROM primitive.
- `ghidra/save_related_functions.c` — the pre-extracted seed file built from MMIO references — contains the same reader chain plus the debunked arithmetic seed `0x0804cf54`, and no writer.

Because the decompilation is *trace-guided* (154 functions actually executed in the recorded traces), the most likely explanation is that the save-*writing* code path was never executed during trace capture (consistent with the only `.sav` being blank and with `sav-00-pre`/`sav-00-post` bracketing a read/load event rather than a confirmed write). The writer's address, its serialization order, how it computes the stored checksum byte at `0x121` (presumably the same sum8, but that is **hypothesis** until a writer is observed), what it stores at bytes `0x01-0x03` and `0x120`, and whether it writes the `0x1A0-0x1FF` tail are all **UNKNOWN**. No writer address is invented anywhere in this report or in `save-format.json` (`writers` arrays name only functions with a textual call site / store in the corpus).

### 3.5 Function inventory (save-relevant)

| Addr | Name (this report) | Role | Traced callers | Traced callees |
|---|---|---|---|---|
| `0x08024704` | LoadSaveImage (top) | deserialize (entry) | none | `0x0802457c`, `0x0802458c`, `0x0804c664` |
| `0x0802457c` | ProbeEEPROM | read (probe) | `0x08024704` | `0x0804c694` |
| `0x0802458c` | ReadEntireEEPROM | read (512 B) | `0x08024704` | `0x08024560`, `0x0804c75c`, `0x080247e4`, `0x08024530` |
| `0x08024560` | PreReadHook | read (support) | `0x0802458c` | `0x08001dc8` (untaken for `0xff`) |
| `0x08024530` | PostReadHook | read (support) | `0x0802458c` | `0x08001ddc`, `0x08001fe4` (untaken for `0xff`) |
| `0x080247e4` | ValidateAndDeserialize | deserialize, checksum | `0x0802458c` [C-text only] | `0x0804e900` |
| `0x0804c75c` | ReadEEPROMBlock8 | read (8 B block) | `0x0802458c` [C-text only] | `0x0804c6dc` |
| `0x0804c6dc` | DMATransfer | read/write (DMA mover) | `0x0804c75c` | — |
| `0x0804c694` | SelectEEPROMType | read (config) | `0x0802457c` [C-text only] | — |
| `0x0804e900` | Memcpy | deserialize (copy) | `0x080247e4` [C-text only] (+ unrelated) | — |
| `0x0804c664` | BIOS MemCopy (SWI 0x0B) | deserialize (zero-fill) | `0x08024704` [C-text only] (+ unrelated) | — (BIOS) |
| `0x0804cf54` | *(signed remainder — NOT save)* | — (debunked seed) | — | `0x0804cf1c` |

---

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signatures

**None.** No byte or byte string in the 512-byte image is compared against a constant by any traced function. The validator `FUN_080247e4` performs no header/magic test: it unconditionally copies byte 0 and the payload, then records only the checksum boolean. The two ASCII-looking constants in the validator are:

- `0x53` (`'S'`): **stored to** an unresolved pointer (`*_DAT_08024854 = 0x53`), never compared against save data. It is not a magic signature and is not claimed as one in `save-format.json` (`magic_signatures` is empty).
- `0x5A` (`'Z'`): compared against the *RAM copy* of byte 0 (`*(char *)(RAM_struct + 0x22) == 'Z'`) to trigger substitution from byte `0x120`. This is a sentinel branch on one field, not a multi-byte magic. It is documented as a field (section 5), not as a signature.

In the sample `.sav`, no magic could be observed in any case: the file contains only `0x00` and `0xFF` fill (section 4.3 output). `verified_in_code=false`, `verified_in_sav=false` for every candidate — hence the empty `magic_signatures` array rather than an invented one.

### 4.2 Checksum algorithm (exact)

- **Algorithm:** `sum8` — 8-bit additive checksum (sum of bytes modulo 256; the accumulator is a `char`, so wraparound is inherent).
- **Formula:** `computed = ( Σ byte[i] for i in [0x04, 0x120) ) & 0xFF`, i.e. bytes `0x04` through `0x11F` inclusive (284 bytes). No seed, no complement, no XOR, no CRC, no endianness (byte-wise).
- **Stored at:** EEPROM offset **`0x121`** (289), 1 byte. **Valid iff** `stored == computed`; the result is written as a boolean to RAM struct `+0x23`. A mismatch does **not** abort the load in this function — the payload has already been copied to RAM before the comparison result is stored.
- **Decompiled proof** (`ghidra/decompiled.c:2370-2381`, `FUN_080247e4`):
  ```c
  func_0x0804e900(_DAT_08024858, param_1 + 4, 0x11c);   // copy 0x11C = 284 bytes from offset 4
  ...
  cVar3 = '\0';
  uVar5 = 4;
  do {
    cVar3 = cVar3 + param_1[(short)uVar5];
    uVar2 = (int)(short)uVar5 + 1;
    uVar5 = uVar2 & 0xffff;
  } while ((int)(uVar2 * 0x10000) >> 0x10 < 0x120);    // while next index < 0x120
  ...
  *(bool *)(iVar1 + 0x23) = param_1[0x121] == cVar3;   // stored byte vs computed sum8
  ```
  Loop-bound check: the body executes for indices `4, 5, ..., 0x11F`; after adding index `0x11F`, `uVar2 = 0x120`, the condition `0x120 < 0x120` fails and the loop exits. The covered range is therefore exactly `[0x04, 0x120)` — the same 284 bytes that were just copied to RAM (`0x11C = 284`). Byte `0x120` and the stored byte `0x121` itself are **not** covered.
- **Functions:** `0x080247e4` (compute + compare). No other checksum, CRC, XOR-fold, or sum over save data exists in the traced corpus (the arithmetic helpers `0x0804ce88`/`0x0804cf54`/`0x0804d024` family were read and are division/multiplication runtime, not integrity code).
- **Confidence:** `CONFIRMED_STATIC` for the formula. It is deliberately **not** `CONFIRMED_VERIFIED`: the only sample is blank, so the "match" below is vacuous (see 4.3). Claiming verification from an all-zero payload would be dishonest — any sum, XOR, or CRC of zero bytes with a zero stored byte "matches".

### 4.3 Python verification against the real `.sav` (executed output)

Script executed in the workspace against `saves/sav-00-f1473.sav` (Python 3, `hashlib`/`struct`):

```text
len=512 sha256=2c467c76522d19826a854c105c19a5ed244415357d49fc8bb0ea3f24d8be778c
counter=Counter({0: 416, 255: 96})
non-zero ranges [('0x1a0', '0x200')]
0xFF ranges [('0x1a0', '0x200')]
0x00 ranges [('0x0', '0x1a0')]
byte0=0x00 byte1-3=000000 byte0x120=0x00 stored_checksum[0x121]=0x00
sum8[4:0x120) computed=0x00 stored=0x00 match=True (vacuous: payload all zero)
sum8[0:0x120)=00 sum8[4:0x121)=00 xor8=0
xor8[4:0x120)=0x00
sum16le payload=0000
ascii runs: []
any 'BRRE'/'S' magic? False []
block  0 off 0x000: 00 00 00 00 00 00 00 00
block 52 off 0x1a0: ff ff ff ff ff ff ff ff
block 63 off 0x1f8: ff ff ff ff ff ff ff ff
```

Interpretation, stated plainly:

1. **Computed vs stored:** `sum8[0x04:0x120) = 0x00`; stored byte at `0x121` is `0x00`; they are equal — but every input byte is `0x00`, so this equality carries **no evidential weight** for the formula. The formula rests entirely on the decompiled loop (4.2). This is recorded in `save-format.json` as `match: true` with `confidence: CONFIRMED_STATIC`, and the vacuity is disclosed here and in `open_questions` rather than hidden.
2. The file's SHA-256 (`2c467c76522d1982...`) matches the value in `saves/hexdump_and_diffs.txt`, confirming the analyzed bytes are the corpus bytes.
3. No alternative integrity value is present to cross-check: XOR-8, sum-16, etc. over the payload are all `0x0000` for the same vacuous reason and are **not** claimed as algorithms.
4. A non-blank save (e.g. captured after a confirmed in-game write from the `sav-00-pre`/`sav-00-post` state pair, if a write can be induced) is required to promote this checksum to `CONFIRMED_VERIFIED`. The fuzzing plan in section 6 is designed to produce exactly that evidence.

---

## 5. Complete Field Map Table

Conventions: "RAM Mirror Addr" is `null` everywhere because literal-pool pointer values (`_DAT_08024850` = RAM struct base, `_DAT_08024858` = payload destination, `_DAT_08024874` = byte-0 shadow) are unresolved in the text decompilation; struct-relative offsets that *are* proven are given in the field name/evidence. "Writers" lists only functions that store to the field in the corpus — for EEPROM-image fields there are none (no writer traced), and the column says so instead of inventing one. Observed values are from `sav-00-f1473.sav` only (the sole sample; n=1, blank).

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x000` | 1 | u8 (sentinel-interpreted) | null (RAM struct `+0x22` via `_DAT_08024850`; value also shadowed to `_DAT_08024874` global) | EEPROM writer: **none traced** (UNKNOWN). RAM-side: `0x080247e4` writes the RAM copy (and may overwrite it from offset `0x120`) | `0x080247e4` (copies `param_1[0]` to RAM `+0x22`, compares RAM copy to `0x5A`/`'Z'`) | `0x00` | HYPOTHESIS (mechanics CONFIRMED_STATIC; semantics unknown) | Mapped by `FUN_080247e4` store `*(struct+0x22) = param_1[0]` and `'Z'` compare (`decompiled.c:2369,2378`). Updated (in RAM only) by substitution from `0x120` when equal to `'Z'`. What value a writer stores, and what `'Z'` means, are unknown. Not a proven magic byte. |
| `0x001` | 3 | bytes (unknown) | null | none traced | **none traced** — never read by `0x080247e4` or any traced caller | `00 00 00` | UNKNOWN | Gap between the byte-0 field and the payload copy start (`param_1 + 4`). No traced code reads or writes these 3 bytes. Could be reserved, part of an unproven header, or writer-only metadata. |
| `0x004` | 284 (`0x11C`) | bytes (internal structure unknown) | null (destination = unresolved `_DAT_08024858`; presumably within/near the RAM save struct) | EEPROM writer: **none traced** (UNKNOWN). RAM-side consumer of the copy: `0x080247e4` via `0x0804e900` | `0x080247e4` (copies to RAM; also the exact byte range summed for the checksum) | all `0x00` (284 bytes) | HYPOTHESIS (extent/copy CONFIRMED_STATIC; internal fields UNKNOWN) | Mapped by `FUN_0804e900(_DAT_08024858, param_1 + 4, 0x11c)` and by the checksum loop bounds `[4, 0x120)` in `FUN_080247e4`. No traced function reads individual payload offsets after the copy within this corpus, and no writer exists to attribute field-level updates to, so the payload is **not** subdivided — subdividing it would be fabrication. This is the principal open field. |
| `0x120` | 1 | u8 | null (read directly from the EEPROM image; no dedicated RAM mirror — its value lands in RAM struct `+0x22` only via substitution) | EEPROM writer: **none traced** (UNKNOWN) | `0x080247e4` (`param_1[0x120]`, read only when byte 0 == `'Z'`) | `0x00` | HYPOTHESIS (read mechanics CONFIRMED_STATIC; semantics unknown) | Mapped by the `'Z'` branch (`decompiled.c:2379`). Interpreted cautiously as an extension/alternate value for the byte-0 field; alternatively the first payload-adjacent byte the writer uses for another purpose. Not covered by the checksum. |
| `0x121` | 1 | u8 (sum8) | null (compared in the image; result mirrored to RAM struct `+0x23` as bool) | EEPROM writer: **none traced** — the writer-side computation is presumed (not proven) to be the same sum8 (UNKNOWN) | `0x080247e4` (`param_1[0x121] == cVar3`) | `0x00` | CONFIRMED_STATIC (formula + stored offset proven in code; sample match vacuous — section 4.3) | Mapped by the validator's comparison and loop bounds (`decompiled.c:2374-2381`). Updated: unknown (no writer); repair procedure for fuzzing is "recompute sum8 over `[0x04,0x120)` and store at `0x121`" (section 6). |
| `0x122` | 126 (`0x7E`) | bytes (unknown) | null | none traced | **none traced** | all `0x00` | UNKNOWN | Region between the checksum byte and the `0xFF` tail. The traced reader never accesses `>= 0x122`. Could be unused padding, a second structure the traced build never loads, or writer-only data. No claim made. |
| `0x1A0` | 96 (`0x60`) | bytes (erased-fill) | null | none traced | **none traced** | all `0xFF` (EEPROM blocks 52-63) | HYPOTHESIS (fill interpretation) | Mapped negatively: outside every traced read (`0x0802458c` reads blocks 0-63 into the buffer, but `0x080247e4` never consumes `>= 0x122`). `0xFF` is the EEPROM erased state; this tail is most plausibly never-written cells. Alternatively the writer touches it and the reader ignores it — indistinguishable from this corpus. |

Notes on completeness: the seven ranges above tile the entire 512-byte image (`0x000-0x1FF`) with no gaps and no overlaps. Ranges are intentionally coarse where the evidence is coarse — one 284-byte payload row is the honest field map for a corpus with no writer and a blank sample; finer rows would be invented, not mapped. There are **no** proven `u16_le`/`u32_le`/`bitflags`/`bcd`/`ascii` fields: endianness-typed rows would require at least one traced multi-byte load/store against the image or a non-blank sample, neither of which exists. (The block reader reassembles serial bits into `ushort`s internally — `FUN_0804c75c` — but that is a transport detail of the EEPROM protocol, not a field type.)

---

## 6. Save Fuzzing & Counterfactual Verification Plan

**Test harness:** use the paired states `states/sav-00-pre.ss` (frame 1439) and `states/sav-00-post.ss` (frame 1473) as the load bracket, with `states/gameplay.ss` (frame 1094) and `states/final.ss` (frame 1795) as gameplay/UI baselines. For each mutation: patch the `.sav`, present it as the EEPROM image at cold load (the `0x08024704` path runs at load, per its position as an uncalled entry in the traced graph), reload from the pre-state, advance past frame 1473, and record (a) whether RAM struct `+0x23` (checksum-valid bool) semantics change — observable indirectly via any "load succeeded / save data present" UI or gameplay divergence vs. the blank-boot baseline (the packet's cold-reload probe already establishes `visual_delta_vs_blank_boot: true` as an observable), (b) any crash/hang, and (c) the resulting `.sav` if the game rewrites it (which would also reveal the writer — capture and diff it before anything else).

**Checksum repair (applies wherever marked):** after mutating any byte in `[0x04, 0x120)`, recompute `sum8 = (Σ bytes[0x04..0x11F]) & 0xFF` in Python and write it to offset `0x121`. Mutations to offsets `0x00`, `0x120`, `0x121`, and `>= 0x122` do **not** require repair (outside the covered range) — that asymmetry is itself a testable prediction of the mapped formula.

| # | Offset (hex) | Size | Mutation | Checksum repair? | Predicted effect (from mapped code) |
|---|---|---|---|---|---|
| F1 | `0x121` | 1 | Stored checksum `0x00 -> 0x01` on the otherwise blank image | No (this *is* the stored byte) | Checksum now mismatches: RAM `+0x23` bool becomes false. Predicted: game treats save as invalid/absent (blank-boot behavior) despite a present image. If the game instead loads data normally, the bool's consumer (untraced) ignores it — refuting the assumed gating. Control for F2-F5. |
| F2 | `0x004` | 1 | First payload byte `0x00 -> 0x01`, no repair | No | Same invalid-bool outcome as F1 (computed sum becomes `0x01` vs stored `0x00`). Confirms byte `0x04` is inside the covered range and that the payload was copied regardless (effect, if any, appears only via the validity gate). |
| F3 | `0x004` | 1 | First payload byte `0x00 -> 0x01`, **with** repair (`0x121 := 0x01`) | Yes | Validity bool true again; the mutated payload byte is now live in RAM (payload destination `_DAT_08024858`). Predicted: some gameplay/profile state differs from blank boot — this is the entry experiment for payload field discovery. Sweep the mutation across payload offsets (one byte at a time, repaired each time) to map which offsets produce observable deltas; cluster responsive offsets into candidate fields. |
| F4 | `0x11F` | 1 | Last covered byte `0x00 -> 0xFF`, with repair | Yes | Boundary probe: if load stays valid, `0x11F` is confirmed inside the range (as coded). Pair with F5. If validity breaks *despite* repair computed over `[0x04,0x120)`, the range mapping is wrong — stop and re-derive. |
| F5 | `0x120` | 1 | Extension byte `0x00 -> 0x41` (`'A'`), byte 0 left `0x00`, no repair | No | Predicted **no effect at all**: `0x120` is read only under the `'Z'` branch and is not checksummed. Any observable change refutes the branch mapping. |
| F6 | `0x000` + `0x120` | 1+1 | Byte 0 `:= 0x5A` (`'Z'`), byte `0x120 := 0x41` (`'A'`), no repair (neither offset is covered) | No | Predicted: load proceeds, checksum still validates, and RAM struct `+0x22` ends up `0x41` instead of `0x5A` (substitution). Observe whatever byte-0-driven behavior exists (profile/name/UI initial?) for a difference between the `'Z'`-only and `'Z'+'A'` cases. Also try byte 0 `:= 0x53` (`'S'`) to test whether the unresolved `0x53` store in the validator hints at an expected value — predicted, on current evidence, no special behavior. |
| F7 | `0x001` | 3 | Bytes `0x01-0x03 := 'BRRE'`-style non-zero (`42 52 52`), no repair | No | Predicted **no effect**: the gap bytes are never read and not checksummed. Any effect means a magic/header check exists outside the traced validator — a major finding; capture it. |
| F8 | `0x122` and `0x1A0` | 1+1 | `0x122 := 0x01`; separately fill block 52 (`0x1A0-0x1A7`) with `0x00` | No | Predicted **no effect** (never read, not checksummed). Tests the "unused tail" hypothesis on both the zero region and the `0xFF` tail. |
| F9 | `0x004` | 284 | Fill entire payload with `0xFF`, with repair (`0x121 := (284*0xFF) & 0xFF = 0x44`) | Yes | Stress / counterfactual: a maximally non-blank, *valid*-checksum image. Predicted: either rich observable divergence (payload fields are permissively interpreted) or a crash/garbage state (payload fields are range-checked elsewhere) or clean rejection (an additional, untraced validity check exists beyond the sum8 — e.g. in the bool's consumer). Each outcome discriminates a different architecture. Do this only in the emulator with the pre-state as recovery point. |
| F10 | whole file | 512 | Truncate/extend image (256 B / 1024 B) and present as EEPROM | No | Geometry counterfactual: the reader always issues exactly 64 block reads; a short image should produce read-failure aborts in `FUN_0802458c` (post-hook reached with error, validator never called → blank-boot behavior), confirming the fixed 512-B geometry independent of file size. |

**Writer-discovery experiment (highest value, do first if a write can be induced):** from `sav-00-pre`, perform any in-game action that plausibly saves (profile creation, settings change, progression), reach `sav-00-post`, and dump the EEPROM. If the dump is non-blank: (1) verify the sum8 formula against real data (promoting section 4 to `CONFIRMED_VERIFIED` or refuting it), (2) read byte 0 / `0x120` / `0x01-0x03` / tail values from a genuine write, (3) re-run the trace with the write path exercised so the writer function enters the trace-guided corpus, then repeat this analysis for the write side. Until then, all writer-side statements in this report remain explicitly unknown.

**Negative controls:** (i) the unmodified blank `.sav` (baseline: computed `0x00` = stored `0x00`, validity bool true on a zero payload — note this means the blank image *passes* the traced checksum, so "checksum valid" alone never proves a save is present; any presence detection must live in the untraced bool consumer or in payload content checks); (ii) an all-`0xFF` 512-byte image (computed sum `0x44` vs stored `0xFF` → invalid bool predicted, distinguishing erased-media behavior from the blank-file baseline).

---

## Appendix A. Evidence Index

- EEPROM block read (bitstream + DMA): `ghidra/decompiled.c:4181-4231` (`FUN_0804c75c`), reproduced in `ghidra/save_related_functions.c:40-91`.
- DMA engine: `ghidra/decompiled.c:4150-4173` (`FUN_0804c6dc`); `ghidra/save_related_functions.c:9-33`.
- Full-image read loop (64 blocks): `ghidra/decompiled.c:2295-2325` (`FUN_0802458c`).
- Load entry + zero pre-fill: `ghidra/decompiled.c:2332-2349` (`FUN_08024704`).
- Validator/deserializer + checksum: `ghidra/decompiled.c:2356-2387` (`FUN_080247e4`).
- EEPROM type selector: `ghidra/decompiled.c:4122-4143` (`FUN_0804c694`); probe wrapper `decompiled.c:2279-2290` (`FUN_0802457c`).
- Hooks: `decompiled.c:2241-2254` (`FUN_08024530`), `decompiled.c:2261-2274` (`FUN_08024560`).
- Memcpy: `ghidra/decompiled.c:5089-5121` (`FUN_0804e900`); BIOS wrappers `decompiled.c:4060-4115`.
- Debunked seed (signed remainder, not save): `ghidra/decompiled.c:4340-4460` (`FUN_0804cf54`); `ghidra/save_related_functions.c:96-160`.
- Callgraph edges quoted from `ghidra/callgraph.json` (154 entries); C-text-only edges flagged inline in section 3.
- `.sav` facts: file length 512, SHA-256 `2c467c76522d19826a854c105c19a5ed244415357d49fc8bb0ea3f24d8be778c`, byte census `{0x00: 416, 0xFF: 96}`, ranges `0x00:[0x000,0x1A0)`, `0xFF:[0x1A0,0x200)` — Python output in section 4.3, consistent with `saves/hexdump_and_diffs.txt` (`background_fill=0x00`, active range `0x01a0..0x0200`).

## Appendix B. Open Questions (also in `save-format.json`)

1. Where is the EEPROM writer? It is absent from the 154-function trace-guided corpus (no write bitstream to `0x0D000000` exists in the decompilation). Its address, serialization, and stored-checksum computation are unknown.
2. What are the semantics of byte `0x000`, the `'Z'` (`0x5A`) substitution from byte `0x120`, and the unresolved `0x53` (`'S'`) store in `FUN_080247e4`?
3. What is the internal field structure of the 284-byte payload at `0x004-0x11F`? No writer or per-field consumer was traced and the only sample is blank, so no sub-field can be mapped without fabrication.
4. What are the concrete RAM addresses behind `_DAT_08024850` (save struct base), `_DAT_08024858` (payload destination), `_DAT_08024874`, and `_DAT_08024854`? The text decompilation leaves all literal-pool values unresolved, so RAM mirror addresses are reported as `null`.
5. What consumes the checksum-valid boolean at RAM struct `+0x23`, and does it gate gameplay state, show an error, or silently ignore invalid saves? The validator only records the boolean.
6. What are bytes `0x001-0x003`, `0x122-0x19F`, and the `0xFF` tail at `0x1A0-0x1FF` for? No traced code reads them; are they writer-only, reserved for a second structure, or unused?
7. Can the sum8 checksum be promoted from `CONFIRMED_STATIC` to `CONFIRMED_VERIFIED`? The blank sample's match is vacuous (all-zero payload); a non-blank, game-written save is required.
8. What do the pre/post-read hooks `FUN_08024560`/`FUN_08024530` and the `0x0804c694(4)` descriptor fields (block count at `+4`, address bits at `+8`) resolve to concretely, and what is the second argument passed to `FUN_080247e4` by `FUN_0802458c`?
9. Is the `0x1A0-0x1FF` `0xFF` region ever written by the game, or is it simply never-touched EEPROM cells?

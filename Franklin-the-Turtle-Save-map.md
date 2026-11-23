> **[← Back to Franklin the Turtle](Franklin-the-Turtle)** · **[Save Data Index](Save-Data)** · Release Key: `BFKP-r2-a34ed93e2c398c50` · Confidence: `LOW`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/franklin-the-turtle/franklin-the-turtle.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/franklin-the-turtle/save-format.json) (`gbakit-save-research/1`).

# Franklin the Turtle (Europe) (En,Fr,De,Es,It,Sv,No,Da,Fi) (Rev 2) — Clean-Room GBA Save Format Report

Release key: `BFKP-r2-a34ed93e2c398c50` · Game code `BFKP` / header family `BFK` · ROM SHA-256 `a34ed93e2c398c50ec68fe58dffab37a81fa8385da63d3a0a532a5b51cebc10d` · Community `comm-006`

All findings derive only from this workspace: `saves/*.sav`, `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c` (35 functions), `ghidra/save_related_functions.c` (3 functions), `ghidra/callgraph.json`, and standard GBA hardware addresses from PACKET.md. No third-party game-specific sources were used.

## 1. Executive Summary & Overall Confidence

**Overall confidence: LOW** (driver layer: `CONFIRMED_STATIC`/`CONFIRMED_VERIFIED`; game-field layer: `HYPOTHESIS`/`UNKNOWN`).

**Proven (code + bytes):**

- The save medium is **EEPROM, 512 bytes total** (`eeprom512`, PACKET "EEPROM 4K" = 4 Kbit). Access is serial via **DMA3 to `0x0D000000`**, exactly as implemented by `FUN_08036800`/`FUN_08036880`/`FUN_08036944` in `save_related_functions.c`.
- The EEPROM transfer unit is **8 bytes** (4× `u16`): the read routine unpacks 64 data bits, the write routine packs 64 data bits. There are thus 64 addressable blocks (`addr 0..63`) if the full 512 B is used.
- `cap-00-future-0.sav` is a fully erased image (512× `0xFF`, SHA-256 `9f56cda75fefeab90f6fa5d5ddc9601544b121732c5ecccab32e631060453a5d`); `cap-01-future-1.sav` is an initialized, almost-empty image (507× `0x00`, only 5 nonzero bytes, SHA-256 `7eb73968d59482c2d0b240db8163d8e676fb57a1ba0208cfed727be28e93130e`). Both were verified byte-by-byte in Python (Section 4).
- **No magic signature and no checksum/integrity routine exists in the traced code set**, and no candidate checksum explains the `.sav` bytes consistently (Section 4). PACKET metadata agrees: `ascii_magic_strings: []`, `candidate_checksum_or_counter_spans_hex: []`, `sdk_tags: none`.

**Open / not proven:**

- The **ultimate callers** of the EEPROM read/write routines are absent: `ghidra/callgraph.json` lists `callers: []` for both `0x08036880` and `0x08036944`, and both exit through an `UNRECOVERED_JUMPTABLE`. Therefore the in-RAM save struct address (`0x02xxxxxx`/`0x03xxxxxx`), serialization order, slot-selection rule, and every game-semantic field updater are **unknown**. The remaining 32 decompiled functions (heap allocator `FUN_0803a5c0`/`FUN_0803ea0c` family, audio/graphics helpers `FUN_0802e*`, `memset`/`memcpy`-like `FUN_0800014e`/`FUN_08000160`/`FUN_08041f04`) contain no EEPROM/`0x0D000000` references and are not save code.
- Only one progressed sample exists and it is 99% zeros, so the field map (Section 5) is necessarily sparse: 5 nonzero bytes are mapped as hypotheses, everything else is `UNKNOWN` payload/padding.
- `states/` is empty, so no RAM-vs-EEPROM correlation was possible.

This LOW rating is the honest consequence of a truncated caller chain plus a near-blank progressed save; upgrading it requires a progressed `.sav` with substantial nonzero content and/or decompilation of the indirect-jump callers.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Basis |
|---|---|---|
| Media kind | EEPROM (`eeprom512`) | PACKET `EEPROM 4K`; driver targets `0x0D000000` via DMA3 |
| Total size | 512 bytes (`0x000–0x1FF`) | Both `.sav` files are 512 B; PACKET `retained_sav_bytes: 512` |
| SDK save tag | none | PACKET `SDK Save Tags in ROM: none detected` |
| Erased fill byte | `0xFF` | `cap-00` is uniformly `0xFF` (EEPROM erased state) |
| Initialized fill byte | `0x00` | `cap-01` is 507/512 `0x00` |
| Transfer unit | 8 bytes (64 bits) per EEPROM transaction | `FUN_08036880` unpacks 4×u16; `FUN_08036944` packs 4×u16 |
| Block count | 64 blocks of 8 B (hypothesis: full device used) | 512 / 8; address range checked against descriptor `+4` in both routines |
| Address bits | Inferred 6 (64 blocks) | Descriptor byte at `+8` is read at runtime; its ROM value was not resolved from the `DAT_` constants in the decompilation, so 6 is inferred from the 512 B file size, not read from ROM |

**Slot geometry — hypothesis, not proven.** In `cap-01`, nonzero bytes recur at file offsets `0x07`, `0x87`, `0x107`, `0x187` — i.e. at `+7` within each consecutive 128-byte region (`0x00`, `0x80`, `0x100`, `0x180`) — with a single extra byte at `0x0E` in region 0 only. This is consistent with **4 slots/copies of 128 B (16 EEPROM blocks each)**, each carrying a flag/status byte at `+7`:

| Region | File range | EEPROM blocks | `+7` byte in cap-01 | Other nonzero |
|---|---|---|---|---|
| slot_0 (hyp.) | `0x000–0x07F` | 0–15 | `0xFC` @ `0x07` | `0x08` @ `0x0E` |
| slot_1 (hyp.) | `0x080–0x0FF` | 16–31 | `0x01` @ `0x87` | — |
| slot_2 (hyp.) | `0x100–0x17F` | 32–47 | `0x01` @ `0x107` | — |
| slot_3 (hyp.) | `0x180–0x1FF` | 48–63 | `0x01` @ `0x187` | — |

Alternative geometries cannot be excluded with one near-blank sample: (a) one global 512 B image where offsets `0x07/0x87/0x107/0x187` are four unrelated flag bytes; (b) 64 independent 8 B records where the last byte of blocks 0/16/32/48 is a status byte. The 128 B stride repetition is the only structural signal, hence `HYPOTHESIS`.

**Redundancy / mirroring:** No evidence of primary/backup mirroring. If the 4×128 B reading is right, slots 1–3 are byte-identical sparse images (`0x01` at `+7`, else zero) while slot 0 differs (`0xFC`, `0x08`) — that is *not* the pattern of a mirrored backup (which would duplicate slot 0). It looks more like one touched/active region plus three default-initialized regions, but which is "active" cannot be determined.

**Generation/sequence counters:** None identified. No byte increments between the two samples in a counter-like way (cap-00 is blank; there is no second progressed sample). The differing `+7` values (`0xFC` vs `0x01`) could encode state rather than sequence.

**Selection rule:** `UNKNOWN`. No loader/selection code is in the traced set (Section 3). PACKET's cold-reload probe reports `save_preserved_on_load: true`, `reverted_to_blank_boot: false` for the `cap-01` image, i.e. the initialized sparse image is accepted on load rather than rejected/reinitialized — weak evidence against a strict whole-image checksum gate (see Section 4).

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Low-level DMA3 driver — `FUN_08036800` (`0x08036800`)

Generic DMA3 engine used for EEPROM transfers, in `save_related_functions.c` / `ghidra/decompiled.c:809`:

```c
void FUN_08036800(undefined4 param_1, undefined4 param_2, uint param_3) {
  uVar1 = *_DAT_08036860; *_DAT_08036860 = 0;                       // save & mask interrupts
  *_DAT_08036864 = *_DAT_08036864 & mask | *(ushort *)(*_DAT_0803686c + 6);
  *_DAT_08036870 = param_1;                                          // DMA3 SAD  (0x040000D4)
  *_DAT_08036874 = param_2;                                          // DMA3 DAD  (0x040000D8)
  *_DAT_08036878 = param_3 & 0xffff | 0x80000000;                    // DMA3 CNT: count + enable (0x040000DC)
  while ((CNT >> 16 & 0x8000) != 0) { /* poll busy */ }
  *_DAT_08036860 = uVar1;                                            // restore interrupts
}
```

The exact `DAT_` target addresses are not resolved in the decompilation, but the register pattern (source, dest, `count | 0x80000000` enable, busy-poll on the high halfword) is uniquely DMA3 per the GBA spec addresses in PACKET.md (`0x040000D4` block). Both EEPROM routines call it with one endpoint literally `0xd000000` (EEPROM window `0x0D000000`).

### 3.2 EEPROM reader — `FUN_08036880` (`0x08036880`)

Signature: `FUN_08036880(uint addr, int destRAM)`. Behavior (decompiled.c:840–891):

1. Bounds-check: `if (addr < *(ushort *)(desc + 4))` — descriptor `+4` is the device block count; out-of-range reads silently return an error value (`uRam0803689c`) via the unrecovered jumptable tail.
2. Builds the address bitstream MSB-first on the stack: for `desc[+8]` (address-bit count) iterations it stores `addr` and shifts right, walking the buffer downward; then writes two `1` halfwords — the EEPROM **read opcode header `11`** (plus start bit semantics).
3. `FUN_08036800(stackBuf, 0x0D000000, addrBits + 3)` — clocks out header+address.
4. `FUN_08036800(0x0D000000, stackBuf, 0x44)` — clocks in **68 halfwords** = 64 data bits + 4 dummy bits, per the standard EEPROM read frame.
5. Unpacks 64 bits MSB-first (`uVar4 = uVar4 << 1 | *p & 1`) into 4× `u16`, stored downward from `destRAM + 6` — i.e. 8 bytes at `destRAM+0..7` in little-endian word order.

Each call therefore reads exactly **one 8-byte EEPROM block** into RAM. There is no looping over blocks, no checksum verification, and no magic comparison in this routine.

### 3.3 EEPROM writer — `FUN_08036944` (`0x08036944`)

Signature: `FUN_08036944(uint addr, ushort *srcRAM, char waitFlag)`. Behavior (decompiled.c:898–981):

1. Same bounds-check against descriptor `+4`.
2. Packs 4× `u16` from `srcRAM` (8 bytes) bit-by-bit MSB-first (16 iterations per word), then the address bits, into a stack bitstream; prepends `0` then `1` — the EEPROM **write opcode header `10`**.
3. `FUN_08036800(stackBuf, 0x0D000000, addrBits + 0x43)` — clocks out 2 opcode + address + 64 data (+ stop) bits.
4. Busy-wait: polls `uRam0d000000 & 1` (EEPROM ready bit read back through the data line) using a timer register (`*_DAT_08036a30`, wrap `0xe4`) with timeout `0x88` ticks; the `waitFlag` (`param_3`) controls whether it loops until ready.

Each call writes exactly **one 8-byte EEPROM block** from RAM. No erase routine is needed (EEPROM is byte/block writable, unlike Flash); no `0x5555/0x2AAA` Flash command sequence or SRAM `0x0E000000` access exists anywhere in the decompiled set — confirming EEPROM-only storage.

### 3.4 Caller chains — what was traced and how

`ghidra/callgraph.json` edges (complete graph, 35 nodes):

| Caller | Callee | Evidence |
|---|---|---|
| `0x08036880` | `0x08036800` | callgraph `callees: [0x08036800]`; literal calls at decompiled.c:868–869 |
| `0x08036944` | `0x08036800` | callgraph `callees: [0x08036800]`; literal call at decompiled.c:944 |
| — | `0x08036880` | `callers: []` — **no traced caller** |
| — | `0x08036944` | `callers: []` — **no traced caller** |

**How each caller was mapped:** (1) callgraph edges were cross-checked against literal `FUN_08036800(...)` call sites and the `0xd000000` constant in the C bodies; (2) every other function in `decompiled.c` was searched for `0x0D000000`, `FUN_08036880`, and `FUN_08036944` references — none exist; (3) the remaining functions were classified by body (heap allocator/free-list `FUN_0803a5c0`, `FUN_0803a3e0`, `FUN_0803ea0c`, `FUN_0803ab90`, `FUN_0803b3ec`; memset/memcpy `FUN_0800014e`, `FUN_08000160`, `FUN_08041f04`; sequencer/audio-graphics `FUN_0802e*` cluster) and none touches save media.

**Consequence (stated plainly):** the chains are exactly two links long — `[unknown game caller] → FUN_08036880/FUN_08036944 → FUN_08036800 (DMA3)`. Both EEPROM routines end in `UNRECOVERED_JUMPTABLE` indirect jumps, which is where trace guidance lost the return path. Therefore:

- **How each caller mutates the in-RAM save struct before flushing: UNKNOWN for every field.** The RAM source/destination is purely the caller-supplied pointer (`param_2`); no caller body exists in this workspace to show which `0x02xxxxxx`/`0x03xxxxxx` struct offsets are set, in what order, or how a file offset maps to a RAM offset beyond the trivial 8-byte-block correspondence. Any report claiming such mappings from this corpus would be fabricating them; the field table in Section 5 accordingly lists writers/readers only at driver granularity (`FUN_08036944` writes the block containing the offset; `FUN_08036880` reads it) and RAM mirror as unknown.
- Serialization/deserialization above the 8-byte block layer (block iteration order, slot offsets passed as `addr`, any byte-swapping) is likewise **not present** in the corpus. The only serialization that provably exists is the bit-level packing/unpacking inside `FUN_08036880`/`FUN_08036944` described above.

## 4. Magic Signatures & Checksum / Integrity Algorithm

**Magic signatures: none.** No ASCII string, constant byte sequence, or header comparison appears in any save-related function, and both `.sav` images contain no ASCII (PACKET: `ascii_magic_strings: []`). `magic_signatures` in `save-format.json` is therefore empty — verified in code (`verified_in_code: n/a`) and in bytes.

**Checksum: none identified — and that is a positive finding about this corpus, not an omission.** Specifically:

- No function in the 35-function decompilation computes a sum/XOR/CRC over a buffer and stores or compares it; the only loops over save data are the bit pack/unpack loops in the two EEPROM routines.
- The EEPROM routines transfer caller buffers verbatim (bit-packed) with no integrity field added, stripped, or checked, and no failure path other than the address bounds-check.

**Python verification against the real `.sav` files** (executed in this workspace):

```
cap-00-future-0.sav  sha256=9f56cda75fefeab90f6fa5d5ddc9601544b121732c5ecccab32e631060453a5d
  sum8=0x00  sum16le=0xff00  xor8=0x00  crc32=0xbd7bc39f   (512x 0xFF blank)
cap-01-future-1.sav  sha256=7eb73968d59482c2d0b240db8163d8e676fb57a1ba0208cfed727be28e93130e
  sum8=0x07  sum16le=0xff08  xor8=0xf5  crc32=0xbe9dd84f
  nonzero bytes: 0x07=0xfc  0x0e=0x08  0x87=0x01  0x107=0x01  0x187=0x01
  per-128B-region: sum8 = 0x04, 0x01, 0x01, 0x01
  region0 sum8 excluding byte+7 = 0x08  (equals byte+14=0x08 — see below)
  region1-3 sum8 excluding byte+7 = 0x00, byte+14 = 0x00
```

Candidate-checksum tests, all **rejected as unproven**:

- *Stored byte = sum8 of the rest of its region:* region 0 gives `0x08`, which matches byte `+14` only if byte `+7` is excluded and byte `+14` is the stored value — but regions 1–3 then require stored `0x00` at `+14` with byte `+7 = 0x01` unexplained by any sum (their payload sum is `0x00`, so `+7` cannot simultaneously be a sum and `0x01`). A single coincidental match on a near-zero buffer (where almost any additive checksum is 0 or the payload's lone byte) is not verification.
- *Whole-image sum16/xor/crc stored somewhere:* no nonzero byte in `cap-01` equals `0xff08`, `0xf5`, or `0xbe9dd84f` in any obvious encoding (the image's only values are `0xfc`, `0x08`, `0x01`).
- *Complement/check-digit at `+7`:* `0xFC` is the two's-complement negation of `0x04` (region 0's `sum8`), which is suggestive, but regions 1–3 would then store `-0x01 = 0xFF`, not `0x01`. Inconsistent — rejected.

**Conclusion:** formula, covered range, and stored offset are all `UNKNOWN`; confidence `UNKNOWN` in `save-format.json`. Either the game genuinely has no integrity check (plausible for a children's title with flag-byte saves, and consistent with PACKET's probe accepting the sparse image on cold reload), or the checker lives in the untraced caller. Section 6 gives the mutations that decide between these.

## 5. Complete Field Map Table

Writers/readers are at driver granularity for the reason proven in Section 3.4: `FUN_08036944` is the only EEPROM write path and `FUN_08036880` the only read path in the corpus, each operating on the 8-byte block containing the offset. RAM mirror is unknown for every field (no caller traced). Observed values: cap-00 is `0xFF` at every offset (blank), so only cap-01 values are listed.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x000–0x1FF` | 512 | bytes (64× 8 B EEPROM blocks) | unknown (caller-supplied ptr) | `0x08036944` via untraced caller | `0x08036880` via untraced caller | cap-00: all `0xFF`; cap-01: 507× `0x00` + 5 nonzero | CONFIRMED_VERIFIED | Direct Python scan of both files; block size proven by 64-bit pack/unpack in driver |
| `0x007` | 1 | bitflags (hyp.) | unknown | `0x08036944` (block 0) | `0x08036880` (block 0) | cap-01: `0xFC` (`11111100b`) | HYPOTHESIS | Last byte of EEPROM block 0; `+7` of hypothesized slot_0 (128 B stride pattern). Six high bits set — progress/valid flags guess; updater unknown |
| `0x00E` | 1 | u8 (hyp.) | unknown | `0x08036944` (block 1) | `0x08036880` (block 1) | cap-01: `0x08` | HYPOTHESIS | Byte 6 of EEPROM block 1 (`0x08–0x0F`); only nonzero byte outside the `+7` pattern. Counter/settings/checksum-byte candidates all unproven (Section 4) |
| `0x087` | 1 | bitflags (hyp.) | unknown | `0x08036944` (block 16) | `0x08036880` (block 16) | cap-01: `0x01` | HYPOTHESIS | `+7` of hypothesized slot_1; last byte of block 16. Single low bit — valid/occupied-flag guess |
| `0x107` | 1 | bitflags (hyp.) | unknown | `0x08036944` (block 32) | `0x08036880` (block 32) | cap-01: `0x01` | HYPOTHESIS | `+7` of hypothesized slot_2; last byte of block 32 |
| `0x187` | 1 | bitflags (hyp.) | unknown | `0x08036944` (block 48) | `0x08036880` (block 48) | cap-01: `0x01` | HYPOTHESIS | `+7` of hypothesized slot_3; last byte of block 48 |
| `0x000–0x006, 0x008–0x00D, 0x00F–0x086, 0x088–0x106, 0x108–0x186, 0x188–0x1FF` | 507 | bytes / unknown payload-or-padding | unknown | `0x08036944` | `0x08036880` | cap-01: all `0x00` | UNKNOWN | Zero in the only initialized sample; cannot distinguish empty progress fields from reserved padding without a progressed save |

No field can be rated `CONFIRMED_STATIC` at game-semantic level, because no field-specific writer exists in the corpus; the two `CONFIRMED_VERIFIED` rows are the whole-image facts proven by both code (512 B EEPROM, 8 B blocks) and bytes.

## 6. Save Fuzzing & Counterfactual Verification Plan

No paired `.ss` save-states exist in this workspace (`states/` is empty), so each test is: patch a copy of `cap-01-future-1.sav`, boot the ROM with it, and observe (a) whether the image is accepted, rewritten, or reverts to blank/default boot (compare against PACKET's baseline: `cap-01` is `save_preserved_on_load: true`), (b) title/load-screen UI, (c) any EEPROM write-back — re-dump the `.sav` after boot and diff; a write-back reveals exactly which blocks the loader touches via `FUN_08036944`. **Checksum repair: none is currently known** — every target below is run *without* repair first, precisely because rejection-vs-acceptance is the experiment that proves or kills the checksum hypothesis. If a mutation is rejected, repeat it while also adjusting the Section 4 candidate bytes (`+7`, `+14`) and note which combination is accepted.

| # | Offset | Mutation | Checksum repair | Predicted observable effect |
|---|---|---|---|---|
| F1 | `0x07` | `0xFC → 0x00` | none | If slot_0 header/flags: region 0 progress disappears or save reinitializes. If accepted unchanged: byte is inert payload at this state. |
| F2 | `0x07` | single-bit flips `0xFC → 0xFE, 0xF8, 0xBC …` | none | Each cleared bit maps to one unlock/progress element in UI if bitflags; a rejection on any flip indicates integrity coverage of block 0. |
| F3 | `0x0E` | `0x08 → 0x00 / 0x09 / 0xFF` | none | Value-like change (counter/settings) vs save-invalid (checksum byte) vs no effect (padding-adjacent flag). Decisive for the Section 4 coincidence. |
| F4 | `0x87` | `0x01 → 0x00` | none | If slot-valid flag: slot_1 vanishes from any load/select UI or is reinitialized on boot (watch for write-back of `0x01`). |
| F5 | `0x87` | `0x01 → 0xFC` | none | If `+7` is a shared flags format, slot_1 should behave like slot_0 (progress appears); if valid-bit only, no change beyond validity. |
| F6 | `0x107`, `0x187` | `0x01 → 0x00` (one at a time) | none | Replicates F4 for slots 2/3; divergent behavior between regions kills the uniform-slot hypothesis. |
| F7 | `0x08–0x0F` (excl. `0x0E`) | randomize block 1 | none | No effect + no rejection ⇒ block 1 payload is unused at this progress state; rejection ⇒ integrity covers block 1. |
| F8 | whole image | all `0x00` (zero every byte) | none | Accepted as empty save ⇒ validity is "not-`0xFF`" or per-flag based; rewritten to `cap-01` pattern ⇒ boot-time initialization writes exactly blocks 0/1/16/32/48 (diff the re-dump to confirm). |
| F9 | whole image | restore all `0xFF` (= cap-00) | none | Expected blank/default boot; establishes the erased-state baseline and whether the game formats EEPROM on first boot. |
| F10 | `0x00–0x06` | randomize block 0 payload, keep `0x07 = 0xFC` | none | If accepted, `+7` is not a checksum over block 0; if rejected, recompute candidates (sum8/complement) over block 0 and retry with repaired `+7`. |
| F11 | `0x80–0xFF` | copy slot_0 region over slot_1 region verbatim | none | If slots are interchangeable, slot_1 loads slot_0's state; if a slot index is encoded inside the region, load fails or still shows slot_1 state. |
| F12 | any single byte in `0x10–0x7F` | `0x00 → 0x01` at `0x10`, `0x20`, `0x40`, `0x7F` | none | Probes whether slot_0's zero span is progress fields (UI/gameplay change) or padding (no effect); rejection at any point localizes integrity coverage. |

**RAM-side predictions (for when save-states are available):** because `FUN_08036880` deposits each block at a caller-chosen RAM pointer with no transformation beyond bit-unpacking, the RAM mirror of file offset `X` should be byte-identical to the `.sav` at `X` once the base is found. Procedure: snapshot RAM at the title screen with cap-01 loaded, search EWRAM/IWRAM for the byte pattern `… FC … 08 …` at the `0x07/0x0E` relative spacing, and the base found is the save-struct base — after which every fuzz target above gains a directly watchable RAM address, and breakpoints on `FUN_08036944` entry will log `(addr, srcRAM)` pairs that reveal the true slot/block write order.

---

*Deliverable B (`save-format.json`, schema `gbakit-save-research/1`) contains the same findings in machine-readable form. Its `overall_confidence` is `LOW`, its `checksums` list records the rejected candidates with computed-vs-stored Python output, and its `fields` list mirrors the table in Section 5.*

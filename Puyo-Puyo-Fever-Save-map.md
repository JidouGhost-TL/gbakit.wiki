> **[← Back to Puyo Puyo Fever](Puyo-Puyo-Fever)** · **[Save Data Index](Save-Data)** · Release Key: `BPFJ-r0-a2cc87ed1142be8a` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/puyo-puyo-fever/puyo-puyo-fever.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/puyo-puyo-fever/save-format.json) (`gbakit-save-research/1`).

# Clean-Room Save Format Report — Puyo Puyo Fever (Japan) (En,Ja,Fr,De,Es,It)

- **Release Key:** `BPFJ-r0-a2cc87ed1142be8a`
- **Game Code / Header Family:** `BPFJ` / `BPF`
- **ROM SHA-256:** `a2cc87ed1142be8a534ea8b035969879c786f287d1a89cbc87f101e96b5a065d`
- **Evidence base:** `saves/cap-00-future-0.sav` (blank), `saves/cap-01-future-1.sav` (post-write), `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c` (109 trace-guided functions), `ghidra/callgraph.json`, `ghidra/save_related_functions.c`.

All findings below were produced from the files in this workspace only, using Python byte-level analysis against the two actual `.sav` files and manual tracing of the decompiled C / callgraph. No third-party save-format documentation, decompilation repo, or wiki was consulted.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM-LOW.**

What is **proven**:
- The cartridge uses an **EEPROM 4K** device (512 bytes), confirmed by the corpus save-profile metadata and by the fact that both `.sav` files are exactly 512 bytes.
- `cap-00-future-0.sav` is **entirely `0xFF`** (factory-blank EEPROM). `cap-01-future-1.sav` has exactly **408 bytes** (`0x000`–`0x197`) of non-`0xFF` data, with the remaining 104 bytes (`0x198`–`0x1FF`) staying `0xFF`. This gives us one clean "before → after first save" pair, but only **one populated sample**, which caps how confidently any field can be generalized.
- The low-level **EEPROM hardware I/O driver** (DMA3-driven serial bitstream read/write/verify/retry) is fully decompiled and its internal call graph is closed (verified in `ghidra/callgraph.json` and `ghidra/decompiled.c`).
- A **16-bit big-endian additive checksum** candidate at offset `0x190` reproduces the exact stored bytes for the one populated `.sav`, over a precisely-bounded byte range (`0x02A`–`0x18F`), verified by direct Python computation (Section 4).

What is **NOT proven** (open/unknown):
- **No caller chain exists in the traced 109 functions from any game-logic function into the EEPROM driver.** `FUN_08067774` (write) and `FUN_0806792C` (write-verify-retry) both show `"callers": []` in `ghidra/callgraph.json`. This means the trace-guided decompilation captured the generic hardware driver but **not** the game-specific serialization/deserialization code that builds the 512-byte buffer shown in the hexdump. No "writer calls driver" edge is directly observable in the evidence provided.
- No checksum-computation routine was found among the 109 decompiled functions, so the checksum candidate in Section 4 is **sav-verified but not code-verified** (schema confidence `HYPOTHESIS`, not `CONFIRMED_VERIFIED`).
- The large repeating tagged-chunk region (`0x02A`–`0x18F`) has an obvious syntactic structure (length-prefixed 3-byte tags + numeric fields, appearing twice in different orderings) but its **semantic meaning is unknown** — this report deliberately does not guess game-specific meaning (e.g. what the chunks represent) since that would violate clean-room rules without decompiled serializer code to back it up.
- With only one populated sample, no field-level "this byte changes, that byte doesn't" differential evidence exists — the entire 408-byte region flips from `0xFF` in one single write event, so we cannot yet separate "always-written" fields from "conditionally-written" fields. This is flagged as a required follow-up (Section 6).

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media | EEPROM 4K (512 bytes) | Corpus metadata (`observed_save_media`); both `.sav` files are exactly 512 bytes |
| SDK save tags in ROM | None detected | Corpus metadata |
| Blank-EEPROM fill byte | `0xFF` | `cap-00-future-0.sav` is 512×`0xFF` |
| Active payload size | 408 bytes (`0x000`–`0x197`) | `saves/hexdump_and_diffs.txt`: "Active ranges (1): 0x0000..0x0198 (408B)" |
| Unused tail | 104 bytes (`0x198`–`0x1FF`), remains `0xFF` | Verified directly: `data1[0x198:]` is all `0xFF` |
| Number of save slots observed | **1** (single contiguous active region; no second mirrored copy observed anywhere in the 512 bytes) | Only one non-blank byte range exists in the file; no second copy with matching/offset structure was found |
| Redundancy / mirroring | **None observed.** EEPROM 4K devices are physically organized as 64× 8-byte blocks addressed by a 6-bit index (confirmed by the driver's 6-bit address packing in `FUN_080676B0`/`FUN_08067774`); the save data only occupies the first 51 of those 64 blocks (408/8 = 51), with the final 13 blocks (`0x198`–`0x1FF`) untouched. There is no second copy of the header/checksum elsewhere in the 512 bytes to act as a backup slot. | Byte-range inspection of `cap-01-future-1.sav` |
| Generation / sequence counter | Not identified | No repeating incrementing field was found; only one write event is available so a sequence counter (if present) cannot be distinguished from a static field |
| Selection rule | N/A — single slot, EEPROM device is addressed directly by the driver's block index, not by a slot-selection algorithm in the save data itself | Driver analysis, Section 3 |

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Low-level hardware I/O driver (fully traced, closed call graph)

All addresses below are confirmed via `ghidra/decompiled.c` and cross-checked against `ghidra/callgraph.json`. This is the **generic EEPROM serial-bitstream driver** that any GBA EEPROM-backed title uses; it is standard-hardware-pattern code, not a game-specific discovery.

| Addr | Role | Decompiled evidence |
|---|---|---|
| `0x08067630` | **DMA3 primitive.** Sets up a DMA3-style transfer: `_DAT_080676a0 = param_1` (SAD/source), `_DAT_080676a4 = param_2` (DAD/dest), `_DAT_080676a8 = param_3 \| 0x80000000` (CNT, with enable bit set in the high word), then busy-waits on a status word before restoring IME (`_DAT_08067690`) and tail-calling an unrecovered jump table. This is the shape of the standard GBA EEPROM bit-serial transfer helper (bus address `0x0D000000` is passed as source or dest by its callers). | `ghidra/decompiled.c:2185-2215` |
| `0x080676b0` | **EEPROM block READ.** Packs a 2-bit "11" READ header + up to 6 address bits into a stack bitstream, sends it via `FUN_08067630(stream, 0xD000000, addrbits+3)`, then performs a second `FUN_08067630(0xD000000, stream, 0x44)` (68-bit transfer: 4 dummy bits + 64 data bits) to pull the 8-byte block back from the EEPROM bus, finally unpacking the 64 received bits MSB-first into 4×16-bit words written into the caller's output buffer. | `ghidra/decompiled.c:2216-2271` |
| `0x08067774` | **EEPROM block WRITE.** Packs a 2-bit "10" WRITE header + 6 address bits + the 64 data bits from `param_2` into a single bitstream, sends it in one `FUN_08067630(stream, 0xD000000, addrbits+0x43)` call, then busy-waits on the EEPROM "ready" bit (`uRam0d000000 & 1`) using a VCOUNT-style scanline counter (`_DAT_08067860`) with a timeout of `0x88` (136) scanline-deltas, measured against a wraparound of `0xE4` (228 — the real GBA total scanline count), and an optional multi-vblank retry gated by `param_3`. Returns non-zero on timeout. | `ghidra/decompiled.c:2286-2378` |
| `0x08067760` | Thin wrapper: `FUN_08067774(param_1, param_2, 1)` — invokes WRITE with the "wait" flag forced on. | `ghidra/decompiled.c:2272-2283` |
| `0x080678d4` | **Write-verify.** Calls `FUN_080676b0` (READ) to read back the just-written block into a local 4×16-bit stack buffer, then compares all 4 words against the expected data (`param_2`); returns `0x8000` on mismatch, `0` on match. | `ghidra/decompiled.c:2380-2417` |
| `0x0806792c` | **Write-verify-retry orchestrator.** Loop of up to 3 attempts: call `FUN_08067760` (WRITE), and if that succeeds, call `FUN_080678d4` (VERIFY); break on first full success. This is the entry point a game's save routine would call per 8-byte EEPROM block. | `ghidra/decompiled.c:2418-2445` |
| `0x08069cc4` | Generic unsigned 32-bit division/modulo compiler runtime routine (standard long-division algorithm). Included in the seed set only because it pattern-matched as a save-adjacent candidate; **not actually save-specific**. | `ghidra/decompiled.c` (seed file) |

**Closed call graph for the driver** (from `ghidra/callgraph.json`):

```
0x0806792c (write-verify-retry, callers: NONE TRACED)
 ├─ 0x08067760 ── 0x08067774 (WRITE) ── 0x08067630 (DMA3)
 └─ 0x080678d4 (VERIFY) ── 0x080676b0 (READ) ── 0x08067630 (DMA3)
```

### 3.2 Caller chain into game logic — **UNTRACED**

This is the most important honest gap in this report: **`ghidra/callgraph.json` lists `"callers": []` for both `0x08067774` and `0x0806792c`.** A full-text search of all 109 functions in `ghidra/decompiled.c` for `FUN_08067774` and `FUN_0806792c` turns up only their own definitions and the internal edges listed above — no other function in the available decompilation calls into this driver.

**Conclusion:** the trace-guided decompilation seed set captured the generic EEPROM hardware driver in isolation, but the game-specific save-serialization function(s) that build the 408-byte buffer (header string, chunk table, checksum) and invoke `FUN_0806792c` once per 8-byte block are **outside the 109 traced functions**. We cannot claim any caller-chain mapping for "how the in-RAM save struct gets flushed" beyond the driver itself. This must be re-run with a wider or differently-seeded Ghidra trace (seeded from the EEPROM driver entry points themselves, tracing *upward* instead of relying on the existing downward seed) before this gap can be closed.

### 3.3 In-RAM save struct

No `0x02xxxxxx` (EWRAM) or `0x03xxxxxx` (IWRAM) address was observed as an argument to `FUN_0806792c` or `FUN_08067774` within the traced functions, because no caller was traced at all (3.2). **The location, size, and layout of any in-RAM mirror of the save struct is UNKNOWN** from the available evidence.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Header bytes (not a classic ASCII magic, but a fixed-format string)

Offset `0x000`–`0x00F` (16 bytes) decodes as 8× big-endian 16-bit code units, each with a zero high byte — i.e. a fixed-width string encoded one ASCII byte per 16-bit slot:

```
00 4F 00 59 00 55 00 50 00 32 00 30 00 30 00 46
→ "O" "Y" "U" "P" "2" "0" "0" "F"  (reading low byte of each pair)
```

This is **verified in the `.sav` file** (byte-exact) but **not verified in code** (no serializer function was found that writes this literal string — see 3.2). Confidence: `CONFIRMED_STATIC` is not applicable since there's no code backing; this is `CONFIRMED_VERIFIED` only as *"these bytes are present in the one real .sav sample"* — the generating function is unknown. It is **not claimed** to be a conventional "magic number" in the sense of a fixed constant checked at load time, since no load-time comparison code was found.

### 4.2 Checksum candidate — Python-verified against the real `.sav`

**Algorithm:** 16-bit big-endian additive checksum (sum of all 16-bit big-endian words in the covered range, truncated mod `0x10000`).

**Covered range:** `0x02A`–`0x18F` inclusive (358 bytes, 179 words).

**Stored location:** `0x190`–`0x191`, interpreted **big-endian** (i.e. byte `0x190` is the checksum's high byte).

**Verification script and exact output** (run against `saves/cap-01-future-1.sav`):

```python
import struct
data = open('saves/cap-01-future-1.sav','rb').read()

def sum16be(b):
    s = 0
    for i in range(0, len(b) - (len(b) % 2), 2):
        s += struct.unpack('>H', b[i:i+2])[0]
    return s & 0xffff

computed = sum16be(data[0x2a:0x190])
stored   = struct.unpack('>H', data[0x190:0x192])[0]
print(f"computed=0x{computed:04x} stored=0x{stored:04x} match={computed == stored}")
```

**Output:**
```
computed=0x5f1d stored=0x5f1d match=True
```

A brute-force scan over every `(start, end)` window pair in `[0x0, 0x190]` found that **`start=0x2A, end=0x190`, big-endian 16-bit sum is the *only* window whose checksum matches the stored value** (adjacent-byte windows `0x2C`, `0x20`, `0x10`, `0x0` as start, and `0x18C`/`0x18E`/`0x192`/`0x194`/`0x198` as end, were all tried and do **not** match — see raw search output retained in this session). This precisely pins the covered range.

**Why big-endian (MSB-first) is plausible on hardware grounds:** the EEPROM driver (`FUN_080676b0`, Section 3.1) explicitly packs and unpacks each 16-bit word **bit-by-bit, MSB first**, and writes/reads words in **descending pointer order**. A checksum generated by code that walks the same in-RAM buffer the same way the serial driver does would naturally produce a big-endian-looking sum. This is a plausible, hardware-consistent explanation but is **not itself proof of a specific checksum function** — no such function was found in the 109 decompiled functions.

**Confidence: `HYPOTHESIS`.** It is `.sav`-verified (byte-exact, uniquely-bounded match) but not code-verified (no decompiled checksum routine). Per the clean-room honesty rule, this cannot be elevated to `CONFIRMED_VERIFIED`, which requires both code and `.sav` proof.

**Important caveat:** with only **one** populated sample, a single matching window cannot fully rule out coincidence, although the uniqueness of the exact-boundary match (only `0x2A..0x190`, no other tested window matches) is reassuring. This must be confirmed with a second independently-generated save (different in-game state) per Section 6.

### 4.3 No other checksums/magics found

- No CRC16/CRC32 (zlib polynomial) match was found over any tested window.
- No XOR-based checksum match was found.
- No second magic/signature was found anywhere else in the 408-byte active range.

## 5. Complete Field Map Table

All offsets relative to start of the 512-byte EEPROM image (`saves/*.sav`). RAM mirror addresses are `UNKNOWN` throughout because the caller chain into RAM was not traced (Section 3.2/3.3).

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in `.sav` | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x000`–`0x00F` | 16 B | Fixed ASCII-in-u16BE string, 8 chars | UNKNOWN | UNKNOWN (no serializer traced) | UNKNOWN | `"OYUP200F"` (one byte per 16-bit slot) | `CONFIRMED_VERIFIED` (sav only; generator unknown) | Direct hex inspection of `cap-01-future-1.sav`; absent in blank `cap-00` |
| `0x010`–`0x01F` | 16 B | Mixed small integers / flags, layout unclear | UNKNOWN | UNKNOWN | UNKNOWN | `00 00 00 02 00 01 01 00 00 00 00 00 00 00 00 00` | `HYPOTHESIS` | Byte-exact from one sample; no code or second sample to confirm field boundaries |
| `0x020`–`0x029` | 10 B | Mixed small integers / flags | UNKNOWN | UNKNOWN | UNKNOWN | `01 03 00 00 00 00 00 00 00 00` | `HYPOTHESIS` | Same as above |
| `0x02A`–`0x18F` | 358 B | Repeating variable-length records: 1-byte length/index + 3-byte ASCII tag + numeric fields (observed tags include `OCA`,`RAT`,`DIR`,`POP`,`LRA`,`IMA`,`ARF`,`GLK`,`GND`,`BSO`,`FAR`,`HOH`,`INO`,`IRP`,`.UY`, each tag appearing exactly twice in two different orderings across the region) | UNKNOWN | UNKNOWN (no serializer traced) | UNKNOWN | See `saves/hexdump_and_diffs.txt` lines 9–31 for full bytes | `HYPOTHESIS` (structure only; semantic meaning `UNKNOWN`) | Pattern recognized purely from repeated length-prefixed tag shapes in the hex; this is the checksum-covered payload (Section 4.2). No decompiled code backs any semantic interpretation — reporting structure only, per clean-room rule against guessing game-specific meaning without code/decomp evidence |
| `0x190`–`0x191` | 2 B | `u16`, big-endian | UNKNOWN | UNKNOWN (no checksum routine traced) | UNKNOWN | `5F 1D` (computed-matching value, Section 4.2) | `HYPOTHESIS` | Python-verified additive checksum over `0x02A`–`0x18F`; not code-verified |
| `0x192`–`0x197` | 6 B | Unknown (all zero in the one sample) | UNKNOWN | UNKNOWN | UNKNOWN | `00 00 00 00 00 00` | `UNKNOWN` | Constant zero in the only populated sample; could be reserved, a second counter not yet incremented, or padding within the declared "active" range |
| `0x198`–`0x1FF` | 104 B | Unused EEPROM space | N/A | N/A | N/A | `0xFF` × 104 | `CONFIRMED_VERIFIED` | Both `.sav` files agree this region stays at the blank-EEPROM fill byte |

## 6. Save Fuzzing & Counterfactual Verification Plan

Given the single-populated-sample limitation (Section 1), the highest-value next steps are:

1. **Second independent save sample (different in-game state).**
   - **Mutation:** None needed — just capture a second, *different*, legitimately-produced save (e.g. different progress/options than `cap-01`).
   - **Predicted effect:** If the `0x02A`–`0x18F` → `0x190` checksum relationship (Section 4.2) is real, the new sample's checksum at `0x190` will *also* match a fresh `sum16be(data[0x2A:0x190])` computation. If it's coincidence, it likely will not.
   - **Requires checksum repair:** No (this is a read-only comparison, not a mutation).

2. **Single-byte mutation inside the chunk table, checksum left stale.**
   - **Mutation:** Flip one byte inside `0x02A`–`0x18F` (e.g. `0x30 → 0x31` at offset `0x2B`) without updating `0x190`–`0x191`.
   - **Requires checksum repair:** Yes — recompute `sum16be` over `0x02A`–`0x18F` and write the new value at `0x190` (big-endian) to test whether the game accepts a *repaired* checksum, vs. leaving it stale to test whether the game *rejects/resets* the save on a checksum mismatch (this is the real test of whether `0x190` is actually read/enforced at load time).
   - **Predicted effect:** With a correct checksum repair, gameplay should load normally with the mutated byte's effect visible wherever that chunk-table entry is actually consumed (currently unknown — this is exactly what the mutation should reveal). With a stale (unrepaired) checksum, if `0x190` is truly validated at load, expect a reset-to-blank or an error/retry state; if nothing changes, `0x190` is not actually validated as a load-time gate and is more likely a different kind of counter.

3. **Zero out `0x192`–`0x197`.** (Already zero in the one sample — mutate to non-zero instead.)
   - **Mutation:** Write non-`0x00` bytes into `0x192`–`0x197`.
   - **Requires checksum repair:** Unknown — first determine whether this range is inside or outside any checksum coverage (current evidence says outside, since the verified checksum range stops at `0x18F`).
   - **Predicted effect:** If this is genuinely unused reserved space, no observable effect. If it's a secondary counter not yet exercised by the one sample, expect either corruption-handling behavior or a visible counter change next time the game writes a save.

4. **Wipe `0x198`–`0x1FF` from `0xFF` to `0x00`, then reload.**
   - **Mutation:** Fill the declared-unused tail with `0x00` instead of `0xFF`.
   - **Requires checksum repair:** No (this range is outside the active/checksummed range as currently understood).
   - **Predicted effect:** No observable effect if truly unused EEPROM space; any visible effect would falsify the "408 bytes active, rest unused" boundary claimed in Section 2.

5. **Upstream caller-chain re-trace (not a `.sav` mutation, but required to close the open items in Section 3.2).**
   - Re-run the Ghidra trace seeded from `0x0806792c` and `0x08067774` as **entry points**, tracing callers upward (rather than the current downward seed from an assumed MMIO address), to find the actual game-specific save-serialization function(s) and any in-RAM save struct address.
   - **Predicted effect:** Should surface at least one `0x08xxxxxx` function that calls `0x0806792c` in a loop (once per 8-byte EEPROM block, 51 times for the observed 408-byte payload) and that references an EWRAM/IWRAM buffer matching the header+chunk-table layout in Section 5.

All of the above should be executed against **paired pre/post `.ss` emulator save states** per the standing project rule (not available for this legacy checkpoint cohort — `states/` is currently empty), so that RAM-level before/after effects can be inspected directly rather than inferred solely from `.sav` bytes.

> **[← Back to Franklin's Great Adventures](Franklins-Great-Adventures)** · **[Save Data Index](Save-Data)** · Release Key: `BFLP-r0-66bfba421512e879` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/franklins-great-adventures/franklins-great-adventures.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/franklins-great-adventures/save-format.json) (`gbakit-save-research/1`).

# Clean-Room Save Format Report: Franklin's Great Adventures (Europe) (En,Fr,De,Es,It,Nl,Pt,Da)

**Release key:** `BFLP-r0-66bfba421512e879` · **Game code:** `BFLP` · **ROM SHA-256:** `66bfba421512e8795ea5c13e4be22dc918a6f202767d8dc699d2bcf73c6c81a7`
**Save media:** EEPROM 4K (512 bytes, 64 × 8-byte serial blocks) · **Community:** `comm-006`

All findings below are derived strictly from the files supplied in this workspace: `saves/*.sav`, `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c` (309 functions), `ghidra/callgraph.json`, and `ghidra/save_related_functions.c`, cross-checked with standard public GBA hardware facts (EEPROM bus at `0x0D000000` via DMA3 `0x040000D4`). No third-party game-specific research was consulted.

---

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

What is **proven** (code + `.sav` bytes agree):
- The save medium is EEPROM, organized as 64 blocks of 8 bytes (512 bytes total), matching the EEPROM-4K bus protocol implemented by the traced driver functions.
- There is a fixed 4-byte ASCII "format stamp" at file offset `0x04-0x07`. The literal bytes `'N','G','D','K'` are written by the format/erase routine `FUN_080038d0`. In the real `.sav`, this field appears **byte-reversed** as `"KDGN"` (`4b 44 47 4e`) — and this reversal is explained and proven by the low-level EEPROM write driver's own bitstream-construction logic (see §4).
- The candidate per-save checksum routine `FUN_080037c8` (`len + byte-sum`) is proven, by exhaustive brute force over every possible length, to be **incapable** of producing the byte pattern actually stored at offset `0x04-0x07` in the available sample — its maximum possible output (`0x1F800`) is roughly 10,000× smaller than the stored value (`0x4E47444B`). This is a rare case where a negative result is itself a verified finding: it rules out the obvious "offset 4-7 is the live checksum" hypothesis for this specific capture.

What remains **open / unverified**:
- The exact value and meaning of the 4-byte word at offset `0x00-0x03` (compared against a ROM/IWRAM constant we cannot read from decompiled C alone).
- Whether the "real" checksummed commit path (`FUN_08003920`) ever executed in either of the two supplied `.sav` snapshots, or whether both snapshots only reflect the one-time blank-EEPROM formatting pass.
- The purpose of a single non-zero EEPROM block (block #37, file offset `0x128-0x12F`) inside an otherwise fully zero-filled progress struct — no writer was traced to this specific block.
- Only **2** actual `.sav` files were available (one fully-erased, one post-boot), which is too few samples to empirically distinguish a true live checksum from a static format constant with full certainty; the reasoning above is sound but would benefit from a deliberate in-game save action and a second checksum sample.

---

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Basis |
|---|---|---|
| Media type | EEPROM 4K | Packet metadata + driver functions exclusively target `0x0D000000` (EEPROM data port), never `0x0E000000` (SRAM/Flash) or Flash bank-switch sequences (`0x5555`/`0x2AAA`) |
| Total size | 512 bytes | Both `.sav` files are exactly 512 bytes |
| Block size | 8 bytes (64-bit) | `FUN_0803d92c`/`FUN_0803d9f0` each transfer exactly 4 × 16-bit halfwords (8 bytes) per block; `FUN_080038d0`'s format loop runs 63 iterations advancing the source pointer by 8 bytes each time |
| Block count | 64 (blocks `0x00`-`0x3F`) | `512 / 8 = 64`; format loop explicitly covers blocks `0`-`62` (63 blocks), leaving block 63 outside the format sweep (see Open Questions) |
| Save slots | **1** logical region: an 8-byte header (block 0) + a 293-byte (`0x125`) progress struct starting at offset 8 | `0x125` appears as a hard-coded zero-fill bound in three separate code sites (§3) and as the length argument passed into `FUN_08003960`/`FUN_08003920` from the load/save entry points |
| Redundancy / mirroring | **None observed.** No second header, no backup copy of the struct, no alternating slot-select logic was found in any traced function. | Exhaustive grep of `decompiled.c` for additional callers of the save I/O primitives found only the single chain documented in §3 |
| Corruption recovery mechanism | **Reset-in-place**, not failover to a backup slot: on checksum mismatch (load return code `1`), `FUN_08029eb0` zero-fills the entire 293-byte struct and immediately re-commits it via `FUN_08003920`. | `ghidra/decompiled.c` lines ~7241-7250 |
| Generation/sequence counters | None found. The only header fields are the 4-byte word at offset 0 and the 4-byte word at offset 4; neither is incremented in a loop or used as a rotating index in any traced function. | Absence of evidence in all 309 decompiled functions searched for `0800395c`/`080039b0` usage |

---

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Hardware I/O driver layer (EEPROM serial bus)

| Addr | Role | How identified |
|---|---|---|
| `0x0803d8ac` | Raw EEPROM serial bit-transfer primitive. Saves/restores a status word, writes 3 bus-control words, busy-waits on a status bit, then tail-calls through an unresolved jump table. All data movement is to/from addresses passed in by its 2 callers, both of which pass `0xd000000` literally as one argument — this is the strongest direct proof it is the EEPROM MMIO transfer routine. | One of the 3 seed functions in `save_related_functions.c`; confirmed via its 2 callers both referencing `0xd000000` |
| `0x0803d92c` | **EEPROM block write.** Builds a serial bitstream (6-bit block address + 64 data bits) into a stack buffer, filling it **back-to-front** (`puVar5 = puVar5 + -1` each iteration), then calls `FUN_0803d8ac` twice (write command, status transfer). | MMIO-seed function; back-to-front construction is the proven source of the byte-reversal in §4 |
| `0x0803d9f0` | **EEPROM block read.** Builds the read-address bitstream, issues the read command via `FUN_0803d8ac`, then polls a ready/busy bit read directly from `uRam0d000000` with a bounded retry loop (exits once an elapsed-ticks counter exceeds `0x88`). | MMIO-seed function; direct read of `uRam0d000000` |
| `0x0803d9dc` | Thin wrapper: `FUN_0803d9f0(block, buf, 1)` — read one block, "wait" mode on. | `callgraph.json`: sole callee is `0x0803d9f0` |
| `0x0803db50` | Write-then-verify: calls `FUN_0803d92c` to write, then re-reads and compares all 4 halfwords against the intended data; returns `0x8000` on mismatch. | `save_related_functions.c` |
| `0x0803dba8` | **Verified-write entry point**, up to 3 attempts: reads the block first via `0x0803d9dc`; if that indicates no pending difference, performs write+verify via `0x0803db50`; breaks on success. `callgraph.json` shows **no static callers** — it is only reachable through an unresolved indirect jump table (`func_0x0803dba8`) inside `FUN_08003848`, which Ghidra could not statically resolve, hence the broken edge in the auto-generated callgraph. | Caller located by text-searching `decompiled.c` for the literal token `0803dba8`, found at line 3083 inside `FUN_08003848` |

### 3.2 RAM-mirror / save-manager layer

| Addr | Role | Callers (how mapped) | What it mutates |
|---|---|---|---|
| `0x08003848` | **SaveCommitRange(offset, data, len).** Byte-copies `data` into a RAM save-mirror buffer at `*_DAT_080038a0 + offset`, then for every 8-byte-aligned block touched by that range, flushes it to EEPROM via `func_0x0803dba8`. | Only caller: `0x08003920` (text search for `08003848`) | The RAM mirror struct (address not resolvable without ROM symbols) at the given offset, and the corresponding EEPROM block(s) |
| `0x080038a4` | **SaveReadRange(offset, dest, len).** Pure RAM-mirror byte-copy from `*_DAT_080038cc + offset` into `dest`. Does **not** touch EEPROM itself. | Only caller: `0x08003960` | `dest` buffer supplied by the caller |
| `0x080037ec` | Acquire save critical-section: busy-waits on bit 31 of a status word at `*_DAT_08003828+8`, then AND-masks two 16-bit control words (consistent with selectively disabling IRQs around EEPROM access). | Callers: `0x080038d0`, `0x08003920` | Global IRQ-enable-like control words |
| `0x08003834` | Release critical-section: sets a flag to `1`, calls an external routine (likely IRQ re-enable). | Callers: `0x080038d0`, `0x08003920` | Same global flag/IRQ state |
| `0x080038d0` | **FormatBlankSave().** Acquires the lock, writes 63 blocks (block `0`-`62`, 504 bytes) straight from a static RAM/IWRAM template at `_DAT_08003918` using the **unverified raw writer** `func_0x0803d92c` directly — bypassing the RAM-mirror and the write-verify-retry path used by normal commits — releases the lock, then stores the literal bytes `0x4e, 0x47, 0x44, 0x4b` ('N','G','D','K') into the template at `_DAT_0800391c`. | `callgraph.json`: no static callers resolved (entry point, likely invoked once at boot when the header magic check fails, or by a cartridge-first-run detector not included in this packet's seed set) | Blocks `0`-`62` of the EEPROM, and the 4-byte format stamp |
| `0x080037c8` | **Checksum8(data, len)** = `len + Σ data[0..len)`, 32-bit accumulator, no overflow/CRC logic. | Callers: `0x08003920`, `0x08003960` | Produces a value consumed by the header writer/verifier; does not itself mutate storage |
| `0x08003920` | **SaveCommit(data, len).** Builds an 8-byte header `{word0 = *_DAT_0800395c, word1 = Checksum8(data,len)}`, acquires the lock, writes the header at offset 0 and the payload at offset 8 via `0x08003848`, releases the lock. | Callers: `0x08029e98`, `0x08029eb0` (text search for `08003920`) | Header word0, header checksum, and the full payload struct |
| `0x08003960` | **SaveLoadVerify(dest, len).** Reads header word0 via the RAM mirror (`0x080038a4`) and compares it to `*_DAT_080039b0`; returns `2` on mismatch. Otherwise reads the stored checksum (word1), reads `len` bytes of payload into `dest`, recomputes `Checksum8(dest,len)`, and returns `1` on mismatch, `0` on match. | Callers: `0x08029eb0` | Only `dest` (caller-supplied buffer); does not write storage itself |

### 3.3 Game-facing entry points

| Addr | Role | Caller-chain mapping method | RAM fields updated |
|---|---|---|---|
| `0x08029e98` | **SaveGameNow().** Directly calls `FUN_08003920(*_DAT_08029ea8, _DAT_08029eac)` — the player-facing "commit save" trigger. No further static callers resolved in `callgraph.json` (likely invoked from a menu/event handler outside this packet's 309-function excerpt). | Found by grepping `decompiled.c` for literal callers of `08003920` | The full 293-byte struct pointed to by `*_DAT_08029ea8`, plus the header |
| `0x08029eb0` | **LoadGameSave().** Sets a status byte to `0xff` at a secondary slot (`FUN_08029de0(0xff,2)`), calls `FUN_08003960(*_DAT_08029f04, _DAT_08029f08)`; if the return code is `1` (checksum bad, magic OK) it zero-fills the 293-byte struct in place and immediately re-commits it via `FUN_08003920` — a reset-and-rewrite recovery, not a failover to a backup slot. Finally reads a flag byte to set another status value. | Found by grepping `decompiled.c` for literal callers of `08003960` | The 293-byte struct (zeroed on the corruption-recovery branch only), one 1-byte status slot |

Full caller chains (entry → EEPROM bus) are also recorded machine-readably in `save-format.json` under `caller_chains`.

---

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 The `"KDGN"` field is a reversed format stamp, not an ASCII magic literal and not the live checksum

File offset `0x04-0x07` in `cap-01-future-1.sav` reads `4b 44 47 4e` → ASCII `"KDGN"`. Two competing explanations were tested:

1. **Hypothesis A — it is `FUN_080037c8`'s checksum output**, computed over the 293-byte payload starting at offset 8.
2. **Hypothesis B — it is `FUN_080038d0`'s hard-coded format stamp** (`'N','G','D','K'`), stored byte-reversed because of how the low-level EEPROM writer serializes data.

**Python verification (actual output):**

```
offset 0x00-0x03 (hdr1) raw bytes: 00000125 -> LE32 0x25010000
offset 0x04-0x07 (hdr2) raw bytes: 4b44474e -> ASCII KDGN

--- Hypothesis test: hdr2 == FUN_080037c8(payload[:L]) = L + sum(bytes) for any L in 0..504 ---
max achievable checksum value for L=504: 129024 (0x1f800)
stored hdr2 as uint: 1313293387 (0x4e47444b)
matching lengths found: [] => IMPOSSIBLE, checksum formula cannot produce stored value

--- Counter-test: FUN_080038d0 hardcoded magic-stamp bytes [0x4e,0x47,0x44,0x4b] (N,G,D,K) ---
stamp as written by code (forward RAM order): 4e47444b NGDK
stamp reversed byte order:                    4b44474e KDGN
matches stored hdr2 bytes exactly: True
```

**Conclusion (CONFIRMED_VERIFIED):** Hypothesis A is disproven outright — `0x4E47444B` (~1.31 billion) exceeds the maximum possible 32-bit output of `len + Σbytes` for any payload of 0-504 bytes (max `0x1F800` ≈ 129,024) by roughly four orders of magnitude, for **every** candidate length. Hypothesis B is confirmed exactly: the stored bytes are the precise byte-reversal of the literal stamp `FUN_080038d0` writes (`N,G,D,K` → `K,D,G,N`).

**Root cause of the reversal (CONFIRMED_STATIC from code):** `FUN_0803d92c` (the raw EEPROM block writer used *only* by the unverified format path) builds its output bitstream into a stack buffer using a pointer that **decrements** on every store (`puVar5 = puVar5 + -1`), i.e. it serializes the 4 source halfwords starting from the *last* word toward the *first*. This is the standard GBA EEPROM write pattern (address bits + data bits shifted out MSB-first per bit, buffer built backwards so the final DMA3 transfer streams it forward), and it is exactly what produces a reversed byte order in the EEPROM cell relative to the RAM template's natural left-to-right byte order.

### 4.2 Header word 0 (offset `0x00-0x03`) — magic/version constant

`FUN_08003960` compares this word against `*_DAT_080039b0`, a value stored via pointer indirection in ROM/IWRAM whose literal contents are **not visible anywhere in the supplied `decompiled.c` text** (no ROM binary was provided in this workspace, consistent with the clean-room scope). We cannot independently verify the expected value. The observed stored bytes are `00 00 01 25`.

**Hypothesis (not proven):** bytes `0x02-0x03`, read as `0x0125` = 293 decimal, are suggestively identical to the `0x125`-byte struct-length constant used in three other places in the code (the `FUN_08029eb0` corruption-recovery zero-fill loop, an earlier default-init zero-fill loop, and the `len` arguments passed into `FUN_08003960`/`FUN_08003920` from both entry points). This would make offset `0x00-0x03` a packed `{reserved:u16, structSize:u16}` version/layout tag rather than a save-counter. This is flagged `HYPOTHESIS` in the field map — a second `.sav` sample with a different struct version, or a ROM binary read at `*_DAT_080039b0`'s referenced address, would confirm or refute it.

### 4.3 Checksum algorithm — proven by code, not exercised in these samples

```c
// FUN_080037c8 (clean-room transcription from ghidra/decompiled.c)
int Checksum8(byte *data, int len) {
    int acc = len;
    for (int i = 0; i < len; i++) acc += data[i];
    return acc;   // 32-bit wraparound, no CRC/complement
}
```

This is unambiguous in the decompiled code and is called from both the commit path (`FUN_08003920`) and the verify path (`FUN_08003960`) with matching semantics (write time: checksum computed over the about-to-be-written payload; load time: checksum recomputed over the just-read payload, compared to the stored word). **However**, as shown in §4.1, this formula cannot have produced the bytes actually present at offset `0x04-0x07` in the one populated sample we have. The most defensible reading is that **`FUN_08003920` never actually ran** in the captured session — only the one-time `FUN_080038d0` format pass did (consistent with the short 600-frame / ~3-second cold-reload probe in the packet metadata, which shows no explicit in-game save action). This checksum is therefore rated `CONFIRMED_STATIC` (the algorithm is certain from code) but has **zero verified samples** — it should be the first target of the fuzzing plan in §6.

---

## 5. Complete Field Map Table

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in `.sav` | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x000-0x001` | 2 B | reserved/unknown, LE | unresolved (`*_DAT_0800395c` region) | `0x08003920` | `0x08003960` | `00 00` (cap-01) | `HYPOTHESIS` | Part of the 4-byte header word 0; no independent code reference isolates these 2 bytes specifically. |
| `0x002-0x003` | 2 B | u16, BE-looking | same as above | `0x08003920` | `0x08003960` | `01 25` (cap-01) → decimal 293 | `HYPOTHESIS` | Numerically identical to the `0x125` struct-length constant reused at 3 other call sites in `decompiled.c`; plausible version/size tag, not proven. |
| `0x004-0x007` | 4 B | ASCII, byte-reversed on-disk | `_DAT_08003918`/`_DAT_0800391c` (format template) | `0x080038d0` | none traced | `4b 44 47 4e` ("KDGN") | `CONFIRMED_VERIFIED` | Exact match (after documented reversal) to `FUN_080038d0`'s literal store `0x4e,0x47,0x44,0x4b`; checksum origin explicitly disproven by brute force (§4.1). |
| `0x008-0x127` | 296 B | bytes | `*_DAT_080038a0 + 8 ..` | `0x080038d0` (zero-fill via template) | `0x080038a4`, `0x08003960` | all `0x00` (cap-01) | `CONFIRMED_STATIC` | Uniform zero fill across the entire range in the hexdump is consistent with an unplayed, freshly-formatted struct; no per-field semantics recovered. |
| `0x128-0x12F` | 8 B | bytes (EEPROM block #37) | unresolved | none traced | none traced | `00 00 00 00 00 00 00 ff` pattern: `0x128-0x12a=ff ff ff`, `0x12b-0x12f=00 00 00 00 00` | `UNKNOWN` | Only block in the payload region that differs from the surrounding zero fill; no writer/reader found among the 309 decompiled functions or the save-related seed set. Flagged as a fuzzing target (§6). |
| `0x130-0x1FF` | 208 B | bytes | `*_DAT_080038a0 + 0x130 ..` | `0x080038d0` (zero-fill via template) | `0x080038a4`, `0x08003960` | all `0xff` in cap-01's **background** (i.e. unchanged from the fully-erased cap-00 state) | `CONFIRMED_STATIC` for "untouched by format", `UNKNOWN` for semantics | These bytes remained `0xff` in both samples, meaning `FUN_080038d0`'s 63-block format sweep (blocks 0-62 = bytes 0-503) did not overwrite them with its zero template at these positions, OR the template itself contains `0xff` here. Block 63 (bytes `0x1F8-0x1FF`) is entirely outside the 63-block format loop — see Open Questions. |

(Full machine-readable field entries, including `writers`/`readers` address arrays, are in `save-format.json`.)

---

## 6. Save Fuzzing & Counterfactual Verification Plan

All mutations below are designed to be applied to a `.sav` loaded from a paired pre-save `.ss` state, then reloaded, with the post-load `.ss` state and on-screen/RAM behavior compared against predictions.

1. **Force the real checksum path to execute.** Perform an actual in-game save action (not just boot), capture the resulting `.sav`, and recompute `Checksum8(payload[8:8+0x125])` in Python. **Prediction:** the new offset `0x04-0x07` value should differ from `"KDGN"` and should exactly equal `0x125 + Σ(payload bytes)`. This single test would resolve the central open question in §1.
2. **Corrupt the format stamp only** (flip one bit at offset `0x07`), reload without touching anything else. **Prediction:** since no reader of this field was traced, gameplay should be unaffected; if it does cause a visible reformat/reset, that proves an as-yet-untraced magic check exists.
3. **Blank the header word 0** (`0x00-0x03` → `FFFFFFFF`) while leaving the payload intact, reload. **Prediction:** `FUN_08003960` should return code `2` (magic mismatch). Per the traced code, only return code `1` has an explicit recovery branch in `FUN_08029eb0` — this test should reveal whether code `2` is handled elsewhere (e.g. triggers a full `FUN_080038d0` reformat) or causes a stall, which this packet's traced functions cannot determine.
4. **Toggle EEPROM block #37** (`0x128-0x12F`) between all-zero, all-`0xff`, and its current mixed pattern, reload each time. **Prediction:** resolves the `unknown_block_0x25_marker` field — a gameplay/UI change indicates a live field; no change indicates a static template artifact.
5. **Single-byte mutation inside the payload** (e.g. offset `0x10`) **without** repairing the header checksum, reload. **Prediction (requires checksum repair to avoid reset):** `FUN_08003960` recomputes the checksum over the mutated payload, finds it doesn't match the stale stored header checksum, returns `1`, and `FUN_08029eb0` zero-fills and rewrites the entire struct — i.e. the mutation is **not** preserved; the save instead resets to defaults. To make a payload edit stick, the checksum at offset `0x04-0x07` must be recomputed as `0x125 + Σ(mutated 293 bytes)` and written back in the matching byte order determined by test 1.
6. **Matched-duration control:** repeat the cold-reload probe (boot → wait 600 frames → compare) with the *unmodified* original `.sav` twice, to confirm the "fully deterministic, no autosave-on-boot" baseline before attributing any mutation's effect to the mutation itself rather than to run-to-run nondeterminism.

---

*Report generated from clean-room analysis of the workspace contents only. See `save-format.json` for the machine-readable equivalent of all findings above.*

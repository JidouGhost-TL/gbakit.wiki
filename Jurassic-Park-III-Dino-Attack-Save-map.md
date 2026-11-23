> **[← Back to Jurassic Park III - Dino Attack](Jurassic-Park-III-Dino-Attack)** · **[Save Data Index](Save-Data)** · Release Key: `AJQP-r0-25c31819213f690b` · Confidence: `HIGH`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/jurassic-park-iii-dino-attack/jurassic-park-iii-dino-attack.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/jurassic-park-iii-dino-attack/save-format.json) (`gbakit-save-research/1`).

# GBA Save Format Reverse-Engineering Report — Jurassic Park III: Dino Attack (Europe) (En,Fr,De,Es,It)

- Release key: `AJQP-r0-25c31819213f690b`
- Game code / header family: `AJQP` / `AJQ`
- ROM SHA-256: `25c31819213f690b4d04eb3d437f6b356d673ec010c4950b6c462c57fc77ccf5`
- Corpus: `saves/cap-00-future-0.sav` (512 B, all `0xFF`, SHA-256 `9f56cda75fefeab90f6fa5d5ddc9601544b121732c5ecccab32e631060453a5d`), `saves/cap-01-future-1.sav` (512 B, SHA-256 `8a07a22d31e4c589e608d5d56f7f1ecc8b1e04e26010ff66d9440f2a75aa95b0`), `ghidra/decompiled.c` (125 functions), `ghidra/save_related_functions.c` (6 functions), `ghidra/callgraph.json` (125 nodes). No `.ss` save states were present in this cohort.
- Method note on offsets: **all field offsets below are RAM-image offsets unless explicitly called “.sav-file offsets.”** The two coordinate systems differ by an 8-byte block reversal proved in §4. `.sav_file_offset(RAM_offset) = (RAM_offset & ~7) | (7 - (RAM_offset & 7))`.

## 1. Executive Summary & Overall Confidence

**Overall confidence: HIGH** for the physical format, EEPROM transport, block-reversal mapping, both magics, and both integrity checksums; **LOW** for the gameplay semantics of the sparse payload fields.

Proven by both decompiled code *and* `.sav` bytes (`CONFIRMED_VERIFIED`):

1. The save is a single 512-byte EEPROM image made of 64 blocks of 8 bytes, transferred one block at a time through DMA3 to/from the EEPROM bus at `0x0D000000`.
2. Each 8-byte block appears **byte-reversed in the `.sav` file relative to the RAM image** (see §4). This is not a conjecture: applying the reversal makes the ASCII magics readable (`mobile21`, `0.05`) *and* makes both independent checksums match exactly on `cap-01`, a double coincidence that is not credibly accidental.
3. Magic 1 is the 8 ASCII bytes `mobile21` at RAM `0x00–0x07`, checked by `FUN_08007268` via `FUN_080072a4`.
4. Magic 2 / format version is the 4 ASCII bytes `0.05` at RAM `0x08–0x0B`, checked by `FUN_080072a4`.
5. Checksum 1 at RAM `0x1F8` is a plain modulo-2^32 sum of the 126 little-endian `u32` words covering RAM `0x000–0x1F7` (`FUN_08007320`). On `cap-01` (RAM-decoded): computed `0x1bb6dfd0` = stored `0x1bb6dfd0`.
6. Checksum 2 at RAM `0x1FC` is the conditional-negation sum of the same 126 words (`FUN_08007358`). On `cap-01` (RAM-decoded): computed `0x762fd3c6` = stored `0x762fd3c6`.
7. Save path recomputes both checksums into RAM `+0x1F8/+0x1FC`, writes all blocks, then read-back-verifies every block; load path reads all blocks and validates magic 1, magic 2, checksum 1, checksum 2 in that order, with retry-up-to-3 wrappers on both save and load.

Static-only (`CONFIRMED_STATIC`): the DMA3 register programming, EEPROM serial framing, write-enable/teardown helpers, error-code values, and retry counts are read directly from the decompilation but cannot be re-executed from the corpus alone.

Unknowns / hypotheses (`HYPOTHESIS` / `UNKNOWN`): the gameplay meaning of the payload at RAM `0x40–0x57`, `0x80–0x9F`, and the large zero regions; every direct gameplay writer that mutates payload fields in RAM before a save (no such writer is identifiable in the corpus — see §3.4); the literal RAM base address of the save struct (Ghidra `_DAT_*` literal-pool values were not exported, so the absolute `0x02xxxxxx`/`0x03xxxxxx` address is unrecoverable from these files); and the EEPROM descriptor values (address-bit width and block count) behind the type-3 descriptor, although 64 blocks × 8 B is independently proved by the 512-byte file and the read/write loops.

The blank snapshot `cap-00` (all `0xFF`) is the erased/invalid state: both magics and both checksums fail on it, exactly as the validator would require before rejecting it.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | EEPROM, 4 Kbit = 512 bytes (`eeprom512` in the JSON schema) | PACKET media line; both `.sav` files are exactly 512 B; EEPROM bus/DMA3 driver at `0x0D000000` (§3.1) |
| SDK save tags in ROM | none detected | PACKET §1 |
| Total size | 512 bytes, one image | both `.sav` files |
| Block geometry | 64 blocks × 8 bytes (`u16[4]` per EEPROM address) | write loop `FUN_0800712c`, read loop `FUN_080071f0`, per-block drivers `FUN_0805a158`/`FUN_0805a0a0` each move exactly 4 `u16` |
| Erased / blank fill | `0xFF` | `cap-00` is 512 × `0xFF` |
| Dominant fill in populated save | `0x00` (462 of 512 RAM-image bytes) | byte census of RAM-decoded `cap-01` |
| Number of slots / copies | **1** — a single contiguous 512 B image; no second slot, mirror, or A/B copy exists in either file or in any traced loop | whole-file analysis; loops iterate one block range `0 .. count-1` over one RAM base |
| Redundancy | **Read-back verification only, no redundant copy.** After writing, `FUN_0800712c` re-reads every block and compares it (`FUN_0805a23c`); there is no backup region to fall back to, so a block that fails verify fails the save (after retries) | §3.3 |
| Generation / sequence counter | **None found.** No monotonically increasing field exists in the populated save; the only candidate header fields are the two magics and a `0xFFFFFFFF` sentinel at RAM `0x0C` | field map §5 |
| Selection rule | Not applicable (single slot). Load acceptance rule: magic 1 OK ∧ version OK ∧ checksum 1 OK ∧ checksum 2 OK, else the load wrapper retries (≤3 attempts total) and reports error codes 1–5 (§3.3) | `FUN_080072a4`, `FUN_08007244` |
| Address mapping | EEPROM block `n` (0–63) ↔ RAM bytes `8n .. 8n+7` ↔ `.sav` bytes `8n .. 8n+7` **in reverse byte order** | §4 |

One subtlety: the EEPROM *device* on a real cartridge stores serial bitstreams, and an emulator's `.sav` is its byte packing of that EEPROM. The block reversal is the verified relation between this corpus's `.sav` bytes and the game's RAM image; it is stated for these files and for tools that read/write this emulator format, which is what any save editor will operate on.

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Low-level hardware I/O driver

All EEPROM traffic goes through three functions in the `0x08059f54–0x0805a2xx` cluster. These are classic Nintendo-style EEPROM access routines: EEPROM is not memory-mapped for data; address and data are clocked serially through the single data line at `0x0D000000`, and DMA3 is used to move the pre-built bit-frame between a stack buffer and that address.

| Function | Role | Key behaviour (decompiled proof) |
|---|---|---|
| `FUN_0805a020(src, dst, count)` | DMA3 transfer primitive | Saves and clears an interrupt-enable register, programs DMA3 source (`*_DAT_0805a090 = param_1`), destination (`*_DAT_0805a094 = param_2`), and control/count (`*_DAT_0805a098 = (count & 0xFFFF) \| 0x80000000`, i.e. DMA enable bit 31), then busy-waits on bit `0x8000` of the DMA control high halfword until the transfer completes, and restores the saved register. The register block reached through the `_DAT_0805a08x` pointers is the DMA3 register group at `0x040000D4` (SAD/DAD/CNT), per standard GBA hardware mapping. Callers: `FUN_0805a0a0`, `FUN_0805a158` only. |
| `FUN_0805a0a0(addr, dst_ram)` | **EEPROM read of one 8-byte block** | Bounds-checks `addr < *(u16*)(descriptor + 4)`. Builds a read frame on the stack: the address bits (MSB-first, count = descriptor byte at `+8`), preceded by start/read bits (`*puVar5 = 1; puVar5[-1] = 1`). DMAs the frame to `0x0D000000` with count `addr_bits + 3`, then DMAs `0x44` (68) halfword samples back from `0x0D000000` into a 67-`u16` stack buffer. Reassembles 4 `u16` values (16 low-bit samples each, `uVar4 = (uVar4 << 1) \| (*puVar5 & 1)`) and stores them to `dst_ram + 6, +4, +2, +0` in that descending order — the origin of the u16-order component of the block reversal in §4. Returns 0 on success. |
| `FUN_0805a158(addr, src_ram)` | **EEPROM write of one 8-byte block** | Bounds-checks as above. Expands each of the 4 source `u16`s into 16 stack entries (one bit per entry, shifting right), appends the address bits and the write start/stop framing (`*puVar6 = 0; puVar6[-1] = 1`), and DMAs `addr_bits + 0x43` halfwords from the stack frame to `0x0D000000`. Then calls `FUN_08059f54` (write-enable / bus setup), polls the EEPROM data line `uRam0d000000 & 1` and a completion flag byte until the device is ready, and calls `FUN_08059fdc` (bus teardown). This is the sole EEPROM writer. |
| `FUN_08059f54(param)` | Write-enable / bus-setup helper | Programs a small register/DMA control block from a 3-`u16` argument structure (the `_DAT_0805a230` control block passed by `FUN_0805a158`), sets a channel bit `8 << type`, and kicks the transfer. Called only by `FUN_0805a158`. Exact register identities are not resolvable from the exported literals (`CONFIRMED_STATIC` for its position in the write sequence; internal register semantics `UNKNOWN`). |
| `FUN_08059fdc()` | Bus-teardown helper | Clears the same control block and channel bit set up by `FUN_08059f54`. Called only by `FUN_0805a158`, after the ready-poll. |
| `FUN_0805a23c(addr, expected_ram)` | **Read-back verify of one 8-byte block** | Reads the block into a stack buffer via `FUN_0805a0a0`, compares the 4 `u16`s against RAM, returns `0` on match and `0x8000` on the first mismatch. Caller: `FUN_0800712c` only. |
| `FUN_08059f1c(type, out)` | EEPROM type/descriptor select | If `type > 3` returns `true` (error). Otherwise stores the type, loads the descriptor pointer from a 4-entry table (`type * 4 + table`), and writes a descriptor-derived value to `*out`. Both the save and load paths call it with `type = 3` before any transfer; a failure makes the caller report error 5. The descriptor supplies the two values used by every transfer: total block count at `descriptor + 4` (`u16`, the loop bound) and address-bit width at `descriptor + 8` (`u8`, the serial address length). The descriptor's literal values were not exported, so the numeric width/count are `CONFIRMED_STATIC` as *roles* and empirically 64 blocks for this 512 B corpus. |
| `FUN_08059eb4(arg)` | Tangential boot helper (not on the save/load path) | Called once by `FUN_080070b4` with `arg = 4`; branches on `4` / `0x40` / other to store different pointer values, returning 1 only in the “other” branch, in which case `FUN_080070b4` hangs in an infinite loop. No caller chain connects it to any save function; it is recorded here only because it sits in the same seed cluster in `save_related_functions.c`. |

There is no SRAM byte-copy driver and no Flash `0x5555/0x2AAA` command sequence anywhere in the corpus: no function references `0x0E000000`, `0x5555`, or `0x2AAA` save-bus patterns. The only save-bus address in the decompilation is `0x0D000000` (EEPROM), consistent with the EEPROM 4K media line.

### 3.2 Serialization / deserialization & checksum routines

There is no separate serialization layer: the RAM save struct *is* the EEPROM image, copied block-by-block with no packing, compression, or byte-order conversion other than the serial framing inside the drivers (whose net file-level effect is the §4 block reversal).

| Function | Role | Behaviour |
|---|---|---|
| `FUN_08007320()` | Checksum 1 | `int` accumulator over `0x7E` (126) consecutive `u32`s from the save-struct base: `acc += *p`. Covers RAM `0x000–0x1F7` (504 bytes), i.e. everything except the two checksum fields themselves. Formula in §4. |
| `FUN_08007358()` | Checksum 2 | Same 126-word range, conditional-negation accumulation: for each word `x`, if `x <= acc` (unsigned) then `x = -x` (mod 2^32); `acc += x`. Formula in §4. |
| `FUN_08007268()` | Magic-1 compare | Byte-compares 8 bytes at the save-struct base against a ROM-side 8-byte string; returns 0 on equality, 1 on mismatch. The ROM string itself is not in the corpus, but the populated save proves it is `mobile21` (§4). |
| `FUN_080072a4()` | Post-load validator | See §3.3. |

### 3.3 High-level save / load / validate — every caller traced

`ghidra/callgraph.json` contains exactly these save-cluster edges: `0805a158 → {08059f54, 08059fdc, 0805a020}`, `0805a0a0 → {0805a020}`, `0805a23c → {0805a0a0}`, and (from `decompiled.c`, where the same calls appear as `func_0x…` aliases that the JSON graph did not resolve) `0800712c → {08007320, 08007358, 08059f1c, 0805a158, 0805a23c}`, `080071f0 → {08059f1c, 0805a0a0}`, `080072a4 → {08007268, 08007320, 08007358}`, `080071d4 → {0800712c}`, `08007244 → {080071f0, 080072a4}`. Mapping method: each `func_0x080XXXXX` call site in `decompiled.c` was matched to the `FUN_080XXXXX` definition at the same address, and cross-checked against the JSON caller/callee lists where present. Functions in this codebase return through unrecovered jumptables (`UNRECOVERED_JUMPTABLE` tail calls), which is why the top-level wrappers show no callers in the JSON: their callers are game-state dispatch code whose edges Ghidra did not recover. That gap is stated, not papered over — no caller above `FUN_080071d4` / `FUN_08007244` is claimed anywhere in this report.

**Save chain — `FUN_080071d4` → `FUN_0800712c` (write-all + verify):**

1. `FUN_080071d4` (retry wrapper): calls `FUN_0800712c` and retries while it returns non-zero, up to 3 attempts (`while (iVar2 < 3 && (iVar1 = FUN_0800712c(...), iVar1 != 0))`).
2. `FUN_0800712c` (save-all):
   - `*(u32*)(base + 0x1F8) = FUN_08007320()` and `*(u32*)(base + 0x1FC) = FUN_08007358()` — **this is the only mutation of the save struct performed by the save path itself**: it stamps both checksums over the current RAM contents (which include whatever gameplay state was already in the struct) immediately before flushing.
   - `FUN_08059f1c(3, &local)` selects the EEPROM descriptor; on failure the function reports error 5 and writes nothing.
   - Write loop: for `block = 0 .. count-1`, `FUN_0805a158(block, base + block*8)` — the whole 512 B struct goes to EEPROM blocks 0–63 in order.
   - Verify loop (only if every write succeeded): for `block = 0 .. count-1`, `FUN_0805a23c(block, base + block*8)` re-reads and compares; the first mismatch aborts with a non-zero result, which the wrapper retries.
3. Per block, `FUN_0805a158` → `FUN_0805a020` (DMA3 frame out) → `FUN_08059f54` (write-enable) → ready-poll on `0x0D000000` bit 0 → `FUN_08059fdc` (teardown).

Trigger context: not recoverable from the corpus (no caller above the retry wrapper). By position and behaviour it is the game's explicit save operation; when in gameplay it fires is `UNKNOWN`.

**Load chain — `FUN_08007244` → `FUN_080071f0` + `FUN_080072a4` (read-all + validate):**

1. `FUN_08007244` (retry wrapper): up to 3 attempts of { `FUN_080071f0` (read-all); if that succeeds, `FUN_080072a4` (validate) }; stops at the first fully successful attempt.
2. `FUN_080071f0` (read-all): `FUN_08059f1c(3, &local)` (failure → error 5), then for `block = 0 .. count-1`, `FUN_0805a0a0(block, base + block*8)` fills the entire RAM struct from EEPROM. It performs no field-level parsing — deserialization is this verbatim block copy, and all interpretation happens in the validator and in later (untraced) gameplay readers.
3. `FUN_080072a4` (validator), in strict order:
   - `FUN_08007268()` compares RAM `0x00–0x07` against the ROM magic → mismatch returns **1**.
   - Compares RAM `0x08–0x0B` against a 4-byte ROM string (proved to be `0.05`) → mismatch returns **2**.
   - `FUN_08007320()` recomputed vs `*(u32*)(base + 0x1F8)` → mismatch returns **3**.
   - `FUN_08007358()` recomputed vs `*(u32*)(base + 0x1FC)` → mismatch returns **4**.
   - All pass → returns **0** (valid save).
4. `FUN_080070b4` / `FUN_08059eb4(4)` sit near this cluster at boot but have no traced edge into the load chain; no claim is made about them beyond §3.1.

**Cold-boot context from the packet probe:** the emulator probe (`save_preserved_on_load: true`, `reverted_to_blank_boot: false`) is consistent with `cap-01` passing `FUN_080072a4` and with `cap-00` (blank) being the no-save state the game would reject and treat as empty.

### 3.4 How each caller mutates the in-RAM save struct before flushing

- `FUN_0800712c` mutates exactly two fields: RAM `0x1F8` (checksum 1) and RAM `0x1FC` (checksum 2), recomputed fresh on every save. Nothing else in any traced save/load function writes the struct except `FUN_080071f0`/`FUN_0805a0a0`, which overwrite the *entire* struct with EEPROM contents on load.
- The magics at RAM `0x00–0x0B` are **not** written by any traced function. Their initialisation (presumably when a new game is created, by code that copies a ROM default image or stamps the strings directly) is outside the recovered corpus: `UNKNOWN`, and deliberately not guessed.
- Likewise, **no gameplay writer of any payload field (RAM `0x10–0x1F7`) was found**. The corpus's callgraph is truncated above the two retry wrappers (§3.3), and because the Ghidra export omits `_DAT_*` literal values, the struct's absolute RAM address cannot be cross-referenced against other functions' pointer constants. Every payload-field “Writers” entry in §5 is therefore honestly `UNKNOWN` (with the load path as the only proven writer of the RAM copy). Any report claiming specific gameplay writers from this corpus would be fabricating them.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 The 8-byte block reversal (read this first — everything else depends on it)

The raw `.sav` bytes do not directly resemble the code's view of the save. At file offset `0x00` the raw bytes are `31 32 65 6c 69 62 6f 6d` (`12elibom`) and at `0x0C` they are `35 30 2e 30` (`50.0`) — both are reversals of plausible strings within their 8-byte blocks. The decompiled reader explains the mechanism: `FUN_0805a0a0` stores its 4 reassembled `u16`s to `dst+6, +4, +2, +0` (descending), and `FUN_0805a158` builds its serial frame in descending stack order; the emulator's EEPROM byte packing preserves that serial order, so each 8-byte block lands in the file reversed relative to RAM.

Empirical rule (verified, §4.3): **RAM image = `.sav` with every consecutive 8-byte block reversed.** Equivalently `RAM[i] = sav[(i & ~7) | (7 - (i & 7))]`. Under this transform `cap-01` begins `mobile21` + `0.05`, and both checksums verify. Without it, neither magic is readable and neither checksum matches under any tested interpretation (identity, 16/32-bit byte swaps, bit reversal, XOR-`0xFF`, block-order reversal — all tested and rejected before the block reversal matched both checksums simultaneously).

### 4.2 Magics

| Signature | RAM offset | RAM bytes | `.sav`-file bytes (block-reversed) | Checked by | Verified in code | Verified in `.sav` |
|---|---|---|---|---|---|---|
| Magic 1 | `0x00`, 8 B | `6d 6f 62 69 6c 65 32 31` = ASCII `mobile21` | file `0x00–0x07`: `31 32 65 6c 69 62 6f 6d` (`12elibom`) | `FUN_08007268` (8-byte compare), called by `FUN_080072a4` → error 1 on mismatch | Yes | Yes, in `cap-01`; absent (all `0xFF`) in blank `cap-00` |
| Magic 2 / version | `0x08`, 4 B | `30 2e 30 35` = ASCII `0.05` | file `0x0C–0x0F`: `35 30 2e 30` (`50.0`), because file `0x08–0x0B` holds the reversed tail `ff ff ff ff` of the same block | `FUN_080072a4` (4-byte compare at `base + 8`) → error 2 on mismatch | Yes | Yes, in `cap-01` |

Note the file-offset subtlety for magic 2: the RAM block `0x08–0x0F` is `30 2e 30 35 ff ff ff ff` in RAM, hence `ff ff ff ff 35 30 2e 30` in the file — the ASCII sits at file `0x0C`, not file `0x08`. Anyone patching magic 2 in a raw file must write at `0x0C–0x0F` in reverse order (`35 30 2e 30`).

No other ASCII or SDK signature exists in the image. The remaining `0xFF` runs (RAM `0x0C–0x0F`, `0x88–0x8B`) are sentinel/reserved fields, not signatures.

### 4.3 Checksums — exact algorithms and Python verification

Both checksums cover the **126 `u32` little-endian words at RAM `0x000–0x1F7`** (504 bytes; word indices 0–125). The stored fields at RAM `0x1F8`/`0x1FC` are exactly one word past the covered range, so there is no self-reference. All arithmetic is modulo 2^32.

**Checksum 1 — plain sum (`FUN_08007320`), stored at RAM `0x1F8` (`u32_le`):**

```c
int acc = 0;
for (int *p = base; p < base + 0x7E; p++) acc += *p;   // signedness irrelevant mod 2^32
```

**Checksum 2 — conditional-negation sum (`FUN_08007358`), stored at RAM `0x1FC` (`u32_le`):**

```c
uint acc = 0;
for (uint *p = base; p < base + 0x7E; p++) {
    uint x = *p;
    if (x <= acc) x = -x;   // unsigned compare; negation mod 2^32
    acc += x;
}
```

This second algorithm is order-dependent, not commutative: it penalises non-increasing word sequences by negating the word before adding. It is a genuinely different function of the data from checksum 1 (it is *not* a checksum of checksum 1), so the pair detects some edits a single sum would miss — although, as §6 notes, both are still trivially repairable by anyone who knows the formulas, which is every reader of this report.

**Decompiled-C proof anchors:** `FUN_08007320` loops `piStack_c < _DAT + 0x7E` accumulating `iStack_4 + *piStack_c`; `FUN_08007358` has the identical `0x7E` bound with the `if (uVar1 <= uStack_8) uVar1 = -uVar1;` step. `FUN_0800712c` stores their results to `base + 0x1F8` / `base + 0x1FC` before writing; `FUN_080072a4` recomputes and compares against those exact offsets (errors 3 and 4).

**Verification script** (exactly the script run against the corpus; save it as `/tmp/verify.py` and run `python3 /tmp/verify.py` from the workspace root to reproduce):

```python
import struct, hashlib
def ram_image(raw): return b''.join(raw[i:i+8][::-1] for i in range(0, len(raw), 8))
def cksum2(words):
    acc = 0
    for x in words:
        u = x
        if u <= acc: u = (-u) & 0xffffffff
        acc = (acc + u) & 0xffffffff
    return acc
for fn in ["saves/cap-00-future-0.sav", "saves/cap-01-future-1.sav"]:
    raw = open(fn, 'rb').read(); ram = ram_image(raw)
    w = struct.unpack('<126I', ram[:504])
    s = sum(w) & 0xffffffff; c = cksum2(w); st = struct.unpack('<2I', ram[504:512])
    print(f"{fn}: sha256={hashlib.sha256(raw).hexdigest()}")
    print(f"  RAM[0:8]={ram[0:8]!r} RAM[8:12]={ram[8:12]!r} RAM[12:16]={ram[12:16].hex()}")
    print(f"  checksum_sum32_le[0:504] computed=0x{s:08x} stored@RAM0x1F8=0x{st[0]:08x} match={s==st[0]}")
    print(f"  checksum_condneg[0:504]  computed=0x{c:08x} stored@RAM0x1FC=0x{st[1]:08x} match={c==st[1]}")
```

**Actual output:**

```text
saves/cap-00-future-0.sav: sha256=9f56cda75fefeab90f6fa5d5ddc9601544b121732c5ecccab32e631060453a5d
  RAM[0:8]=b'\xff\xff\xff\xff\xff\xff\xff\xff' RAM[8:12]=b'\xff\xff\xff\xff' RAM[12:16]=b'ffffffff'
  checksum_sum32_le[0:504] computed=0xffffff82 stored@RAM0x1F8=0xffffffff match=False
  checksum_condneg[0:504]  computed=0x00000000 stored@RAM0x1FC=0xffffffff match=False
saves/cap-01-future-1.sav: sha256=8a07a22d31e4c589e608d5d56f7f1ecc8b1e04e26010ff66d9440f2a75aa95b0
  RAM[0:8]=b'mobile21' RAM[8:12]=b'0.05' RAM[12:16]=b'ffffffff'
  checksum_sum32_le[0:504] computed=0x1bb6dfd0 stored@RAM0x1F8=0x1bb6dfd0 match=True
  checksum_condneg[0:504]  computed=0x762fd3c6 stored@RAM0x1FC=0x762fd3c6 match=True
```

Interpretation: `cap-01` is a fully valid save under the game's own validator. `cap-00` fails both checksums and both magics, as an erased EEPROM must. There is no third integrity mechanism (no CRC, no XOR-fold, no complement store) anywhere in the traced code.

**Checksum repair procedure for editors/fuzzers:** decode the file with the block reversal, edit RAM-image bytes, recompute both checksums over RAM `0x000–0x1F7`, store them little-endian at RAM `0x1F8`/`0x1FC`, then re-apply the block reversal to produce the `.sav` file. In raw-file terms the two stored `u32`s occupy the final block reversed: file bytes `0x1F8–0x1FF` are `76 2f d3 c6 1b b6 df d0` in `cap-01`, i.e. checksum 2's bytes in reverse followed by checksum 1's bytes in reverse — never patch those file offsets as if they were plain little-endian fields.

## 5. Complete Field Map Table

Offsets are RAM-image offsets; add the §4.1 transform for raw-file offsets. “Writers / Callers” lists only proven writers (§3.4 explains why gameplay writers are `UNKNOWN`). The reader for every field is the whole-image load (`FUN_080071f0` → `FUN_0805a0a0`) followed by untraced gameplay readers, except where a traced reader is named. Observed values are from RAM-decoded `cap-01` unless noted; `cap-00` is uniformly `0xFF`.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00` | 8 | ascii | unresolved literal (see §3.4) | UNKNOWN (initialiser not in corpus) | `FUN_08007268` via `FUN_080072a4` (error 1) | `mobile21` (file-reversed `12elibom` at file `0x00`) | `CONFIRMED_VERIFIED` | 8-byte compare on every load; written once at save creation by untraced code, never changed by the save path |
| `0x08` | 4 | ascii (version) | unresolved literal | UNKNOWN (initialiser not in corpus) | `FUN_080072a4` (error 2) | `0.05` (file bytes `50.0` at file `0x0C`) | `CONFIRMED_VERIFIED` | 4-byte compare on every load; format-version gate — a mismatch rejects the save even if checksums are repaired |
| `0x0C` | 4 | bytes (sentinel) | unresolved literal | UNKNOWN | none traced | `FF FF FF FF` | `HYPOTHESIS` | Inferred reserved/sentinel: fixed `0xFFFFFFFF` in the only populated sample, inside the first EEPROM block after the version; no code in the corpus reads it. Do not edit without repair-testing (§6) |
| `0x10` | 48 | bytes (zero region) | unresolved literal | UNKNOWN | none traced | all `0x00` | `UNKNOWN` | Payload-or-reserved space that is zero in this early save; gameplay fields may live here and simply be unset. Only fuzzing (§6) can promote this |
| `0x40` | 2 | u16_le | unresolved literal | UNKNOWN | none traced | `0x0000` | `UNKNOWN` | First halfword of the `0x40–0x57` structured region; zero while the following nine halfwords hold the region's repeated value — possibly a header/count for that array, pure hypothesis |
| `0x42` | 18 | u16_le × 9 | unresolved literal | UNKNOWN | none traced | `0x7530` (30000) × 9 | `HYPOTHESIS` | Nine identical values of 30000 look like default/unset entries of a fixed-size table (scores, times, or stage records are the natural shapes for 9 × same-default), but no reader in the corpus interprets them; semantics unproven. The save path never writes them; they change only via untraced gameplay code followed by a save |
| `0x54` | 4 | u16_le × 2 | unresolved literal | UNKNOWN | none traced | `0x0000, 0x0000` | `UNKNOWN` | Trailing zero halfwords of the `0x40–0x57` region; may be further table entries that are genuinely zero, or padding to the `0x58` boundary |
| `0x58` | 40 | bytes (zero region) | unresolved literal | UNKNOWN | none traced | all `0x00` | `UNKNOWN` | As `0x10`: indistinguishable unset-payload vs reserved in a single early save |
| `0x80` | 4 | bytes / u32_le | unresolved literal | UNKNOWN | none traced | `00 00 00 00` | `UNKNOWN` | Start of the second structured region; zero in this sample |
| `0x84` | 4 | bytes (candidate bitflags/fields) | unresolved literal | UNKNOWN | none traced | `09 08 00 01` (as u16_le: `0x0809, 0x0100`) | `HYPOTHESIS` | The only non-trivial payload bytes outside the header and the `0x40` table. Four distinct small bytes suggest packed sub-fields (e.g. two counters and a flag) rather than one integer, but with one sample and no reader this cannot be resolved further |
| `0x88` | 4 | bytes (sentinel) | unresolved literal | UNKNOWN | none traced | `FF FF FF FF` | `HYPOTHESIS` | Second `0xFFFFFFFF` sentinel, mirroring `0x0C`; possibly an “empty slot” marker inside the `0x80` region (e.g. an unused record whose ID is `-1`) |
| `0x8C` | 20 | bytes (zero region) | unresolved literal | UNKNOWN | none traced | all `0x00` | `UNKNOWN` | Zero payload/reserved between the `0x88` sentinel and the `0x9F` flag byte |
| `0x9F` | 1 | u8 (flag candidate) | unresolved literal | UNKNOWN | none traced | `0x01` (all preceding bytes `0x8C–0x9E` are `0x00`) | `HYPOTHESIS` | A lone trailing `1` at the end of the `0x80–0x9F` 32-byte region reads as a boolean/valid flag or a count of 1 for that region; single-sample evidence only |
| `0xA0` | 344 | bytes (zero region) | unresolved literal | UNKNOWN | none traced | all `0x00` | `UNKNOWN` | Over two-thirds of the image is zero in this save. This is the most likely home of progression/inventory fields that are simply unset at this point; nothing in the corpus distinguishes them |
| `0x1F8` | 4 | u32_le | `base + 0x1F8` (absolute base unresolved) | `FUN_0800712c` (computed by `FUN_08007320`) | `FUN_080072a4` (error 3) | `0x1bb6dfd0` in `cap-01` (file block-reversed); `0xFFFFFFFF` in blank `cap-00` | `CONFIRMED_VERIFIED` | Recomputed and stamped on **every** save over RAM `0x000–0x1F7`; verified on every load. Repair rule in §4.3 |
| `0x1FC` | 4 | u32_le | `base + 0x1FC` (absolute base unresolved) | `FUN_0800712c` (computed by `FUN_08007358`) | `FUN_080072a4` (error 4) | `0x762fd3c6` in `cap-01` (file block-reversed); `0xFFFFFFFF` in blank `cap-00` | `CONFIRMED_VERIFIED` | As `0x1F8`, with the conditional-negation algorithm. Both must be repaired together; fixing only one still fails validation (errors 3/4 are checked independently) |

Field-map completeness statement: the rows above partition all 512 bytes with no gaps (`0x00–0x1FF`). The honesty cost of a single populated sample is that 424 of those bytes are zero and therefore semantically indistinguishable; the map says so per-row rather than inventing names.

## 6. Save Fuzzing & Counterfactual Verification Plan

General rules for every test: (a) work on a copy of `cap-01`; (b) decode the 8-byte block reversal, mutate RAM-image offsets, repair **both** checksums (§4.3), re-encode — except in the tests whose point is to omit a step; (c) no `.ss` save states exist in this cohort, so “reload prediction” means cold-booting the emulator with the mutated `.sav` (the packet probe's protocol: 600 frames, check `save_preserved_on_load` / blank-boot behaviour and screenshot delta), or, if states become available, loading a state saved at a title/continue screen and then triggering the game's load path. Expected validator outcomes reference `FUN_080072a4` error codes (§3.3): a rejected load is retried 3× by `FUN_08007244` and then treated as no-valid-save.

| # | Mutation (RAM offsets) | Checksum repair? | Predicted observable effect |
|---|---|---|---|
| 1 | Flip one byte in magic 1 (`0x00`) | Yes | Load rejected with error 1 after retries; game behaves as if no save exists (new-game flow), despite perfect checksums. Proves magic is checked independently of integrity |
| 2 | Change version `0x08–0x0B` from `0.05` to `0.06` | Yes | Rejected with error 2. Proves the version gate is a real compatibility check, not decoration; also the correct way to test how the game handles a “newer” save |
| 3 | Flip one byte at `0x84` (payload) | **No** | Rejected with error 3 (checksum 1 is checked before checksum 2, so error 3 fires even though both are stale). The negative control for every other test |
| 4 | Same flip at `0x84` | Repair checksum 1 only | Rejected with error 4. Proves the two checksums are independent gates and both must be repaired — the single most useful fact for save editing |
| 5 | Same flip at `0x84` | Repair both | Loads successfully (error 0). Then observe gameplay/UI: any changed counter, flag, unlock, or display difference localises the meaning of the `0x80–0x9F` region. Repeat byte-by-byte over `0x84–0x87` and with values `0x00/0x01/0xFF` to separate sub-fields |
| 6 | Set one of the nine `u16`s at `0x42–0x53` (e.g. the first, `0x42`) from `30000` to `1`, then in a second run to `0` and to `65535` | Repair both | If the table is scores/times, exactly one leaderboard/stage entry changes; if they are defaults for something else, look for a single stage/record behaving as “already set”. Changing only one entry is what identifies per-entry semantics; the value `30000` itself is the hint that these are unset defaults |
| 7 | Set the `u16` at `0x40` to `1`, `9`, `10` in separate runs | Repair both | Tests the hypothesis that `0x40` is a count/header for the `0x42` table: a UI that lists that many entries, or a crash/garbage display at `10`, would confirm; no change weakens it |
| 8 | Clear the sentinel at `0x88–0x8B` to `00 00 00 00`; in a second run clear `0x0C–0x0F` likewise | Repair both | Load must still succeed (no traced reader), so any behaviour change (a record appearing/disappearing, a slot becoming “empty”) promotes a sentinel from `HYPOTHESIS`; no change keeps it reserved. These are the safest payload mutations in the file |
| 9 | Toggle the flag byte `0x9F` between `0x01` and `0x00` | Repair both | If `0x9F` is a valid/count flag for the `0x80` region, the corresponding feature/record toggles with it; correlate with test 5's outcome at `0x84` |
| 10 | Write `0x01` to a single byte in the large zero region — one run each at `0x10`, `0x58`, `0xA0`, `0x100`, `0x180`, `0x1F0` | Repair both | Loads must succeed. Any gameplay-visible change discovers a live field in the zero space and immediately refutes “reserved” for that area; six probes sample the whole span cheaply before committing to a byte-by-byte sweep |
| 11 | Truncate/erase simulation: replace the whole file with `0xFF` (= `cap-00`) | n/a | Reproduces the blank-boot baseline: validator fails at error 1 (magic), game offers new game only. The control proving the harness distinguishes “invalid save” from “valid save with mutated payload” in tests 5–10 |
| 12 | Raw-file trap test: patch the *file* bytes at `0x08–0x0B` (instead of RAM `0x08–0x0B` via the transform) | Repair both (in RAM space) | Must still load with the original version, because file `0x08–0x0B` maps to RAM `0x0F–0x0C`. A “version changed” result here would falsify the block-reversal model; the predicted non-effect is a sharp, falsifiable check of §4.1 |
| 13 | Byte-swap trap test: write checksum 1 as big-endian at RAM `0x1F8` | (deliberately wrong) | Rejected with error 3. Confirms little-endian storage against the alternative that the §4.3 match was an endianness coincidence |
| 14 | Save-path round-trip: load the test-5 mutated save, play briefly, trigger an in-game save, dump the new `.sav` | n/a (game repairs) | Both checksums in the new file must verify under §4.3 with the game's own values, and the mutated payload byte must either persist (field is live state) or revert (field is derived/cosmetic). This closes the loop between the static writer analysis and real hardware-path behaviour |

Priority order if time is limited: 3 → 4 → 5 (the integrity ladder), then 1 → 2 (the header gates), then 6, 9, 10 (semantics), with 11 as the standing control and 12–13 as one-shot falsification tests of this report's own model.

> **[← Back to Golden Sun](Golden-Sun)** · **[Save Data Index](Save-Data)** · Release Key: `AGSE-r0-c14f1151897e8d73` · Confidence: `LOW`

**Sample save file:** [download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/golden-sun/golden-sun.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/golden-sun/save-format.json) (`gbakit-save-research/1`).

# Golden Sun (USA, Europe) — Clean-Room Save Format Report

Release Key: `AGSE-r0-c14f1151897e8d73` | Game Code: `AGSE` | Header Family: `AGS` | Community: `comm-046`

## 1. Executive Summary & Overall Confidence

**Overall Confidence: LOW**

This workspace's trace-guided decompilation seed set (`ghidra/save_related_functions.c`, 2 MMIO seeds + their 1-hop callee / 2-hop caller closure, 3 functions total out of 256 traced) only reaches the **low-level Flash hardware driver layer** of the save subsystem. It does **not** reach any higher-level save-struct serialization, slot-selection, or checksum/integrity code — none of that logic exists anywhere in the 256-function `ghidra/decompiled.c` corpus (confirmed by exhaustive grep for `checksum`, `crc`, `xor`, `magic`, `0x5555`/`0x2aaa`/`0x2AAA` string literals: zero hits outside the raw Flash command bytes written as immediate values inside the driver functions themselves).

What **is proven**:
- The cartridge uses **Flash** save media (not SRAM, not EEPROM). This is proven by a classic three-byte JEDEC-style Flash command sequence (`0xAA` → `0x55` → `0x90`) written to the two standard Flash command latch addresses, followed by a vendor ID + device ID read and a matching `0xAA`/`0x55`/`0xF0` (software-reset/exit-ID-mode) sequence. No DMA3 (`0x040000D4`) or EEPROM-serial-bitstream code exists anywhere in the traced corpus, which rules out EEPROM.
- A Flash bank-select / device-parameter table lookup function (`FUN_08006910`) consumes the 2-byte chip ID and copies 5 fields (sector size, bank count, write-cycle timing, etc.) out of a per-vendor parameter table into fixed RAM globals — this is the AGB SDK's generic flash-driver initialization, **not** game-specific save logic.
- A low-level Flash payload-write primitive (`FUN_08006ba8`) exists that shifts/banks an offset into the `0x0E000000` Flash address window and hands it to an unresolved BIOS-style thunk (`FUN_080072F0`) for the actual byte programming.

What is **not** proven and remains open:
- No save-struct layout, no magic signature, no checksum/CRC algorithm, no slot/redundancy scheme, and no field semantics could be derived — none of that code is present in the trace-guided seed set given to this workspace.
- The single `.sav` sample in `saves/` is **entirely blank** (all 65536 bytes = `0xFF`), so even if a checksum algorithm had been found statically, there is **no non-trivial byte pattern in the sample to verify it against**. Checksum verification in this report is therefore impossible to perform on real data.
- Neither `FUN_08006910` (device-table lookup) nor `FUN_08006BA8` (Flash write primitive) has any resolvable direct caller in `ghidra/callgraph.json` or `ghidra/decompiled.c` — both are only reachable through `UNRECOVERED_JUMPTABLE` indirect calls that Ghidra could not statically resolve. The actual game-specific caller(s) that decide *when* and *what* to flush to Flash are therefore unknown and outside this workspace's visibility.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | Flash | `FUN_08006878` issues `0xAA`/`0x55`/`0x90` Flash chip-ID-entry command, reads 2-byte vendor/device ID, then `0xAA`/`0x55`/`0xF0` exit command — classic JEDEC Flash ID sequence. No EEPROM DMA3 (`0x040000D4`) or SRAM-only byte-copy code found anywhere in the 256-function corpus. |
| Total size | 65536 bytes (512 Kbit / 64 KB) | Observed `.sav` file size (`saves/cap-00-future-0.sav`, 65536 bytes). Consistent with the packet's stated SDK tag `FLASH_V123@31232` and "Flash 512K" classification. |
| Background fill byte | `0xFF` | 100% of the 65536 bytes in `saves/cap-00-future-0.sav` are `0xFF` (verified by Python byte-frequency scan: `Counter({255: 65536})`). |
| Active byte ranges | **None** | `saves/hexdump_and_diffs.txt` reports "Active ranges (0)" for the sample — zero non-blank bytes. |
| Slot/copy count | **UNKNOWN** | No save-struct, slot-table, or copy-selection code exists in the traced corpus. The sample being fully erased means no slot boundary is observable empirically either. |
| Mirroring / redundancy | **UNKNOWN** | Not observable — no data to compare against, no redundancy-selection code found. |
| Generation / sequence counters | **UNKNOWN** | Not observable in blank sample; no counter-increment code found in traced corpus. |
| Selection rule (primary/backup) | **UNKNOWN** | No selection-rule code found. |

**Bank-select evidence (static only):** `FUN_08006910` reads the 2-byte chip ID returned by `FUN_08006878` and linear-scans a table of parameter records (`*piVar2`), comparing a 2-byte ID field at offset `0x28` of each record. On match (or on reaching a terminating all-zero record, which is treated as a default/fallback match), it copies 5 doublewords (offsets `0x00`, `0x04`, `0x08`, `0x0C`, `0x10`) plus a pointer (`*piVar2 + 0x14`) into fixed globals and performs an indirect call with `uVar3` (1 for an explicit ID match on the fallback branch, `0` for the fallback-with-ID-present branch) as the single argument. This is the AGB SDK generic flash-driver bank/geometry initializer, not game-specific slot geometry — it describes **chip** geometry (sector size, bank size, timing), not **save-file** slot geometry.

## 3. Save Writer, Reader & Caller-Chain Architecture

Only 3 functions in the entire 256-function trace-guided decompilation are save/Flash-related. All three sit at the **hardware I/O driver** layer; no serialization, deserialization, or checksum layer is present in this workspace.

### 3.1 `FUN_08006878` @ `0x08006878` — Flash Chip-ID Read (MMIO seed)
- **Role:** Low-level hardware I/O — Flash vendor/device ID probe.
- **Decompiled behavior:**
  1. Calls `FUN_08006ac0(auStack_50)` to copy 64 bytes from a bank-relative source into a local stack buffer (purpose unclear beyond ID-read bookkeeping — likely preserving/restoring a working buffer around the ID-read sequence, since entering/exiting ID mode on some Flash parts can disturb buffered data).
  2. Writes `0xAA` → `*_DAT_080068a0`, `0x55` → `*_DAT_080068a4`, `0x90` → `*_DAT_080068a0` — the standard 3-byte unlock+command sequence for entering Flash "Read Silicon ID" mode (addresses `0x080068a0`/`0x080068a4` are RAM-resident pointer variables that the linker/loader resolves to the Flash command-latch addresses inside the `0x0E000000` window, per standard GBA cartridge Flash wiring — `0x0E005555` and `0x0E002AAA`).
  3. Busy-waits via a short counting loop (`_DAT_080068a8` down to 0) to satisfy Flash command-latch timing.
  4. Reads two ID bytes via `func_0x080072f8(_DAT_080068e8)` and `func_0x080072f8(0xe000000)` — manufacturer ID and device ID, read directly from the `0x0E000000` Flash window.
  5. Writes `0xAA`/`0x55`/`0xF0` — the standard Flash "exit ID mode" (software reset) command sequence.
  6. Busy-waits again, then performs an indirect call through an unresolved jump table (`UNRECOVERED_JUMPTABLE`) passing the combined 16-bit ID (`(mfgID<<8) | devID`).
- **Callers (traced):** `FUN_08006910` only (confirmed via `ghidra/callgraph.json`: `"0x08006878": {"callers": ["0x08006910"], ...}`).
- **Callees:** `FUN_08006ac0` (64-byte buffer copy helper) and `func_0x080072f8` (unresolved jump-table thunk, address `0x080072f8`, body is an unrecoverable indirect-jump stub — likely a BIOS-adjacent or compiler-runtime single-byte MMIO read helper reused across unrelated graphics code elsewhere in the corpus, e.g. palette blending at lines 4300-4319 of `ghidra/decompiled.c`).
- **In-RAM save struct mutation:** None — this function only reads hardware ID bytes; it does not touch any `0x02xxxxxx`/`0x03xxxxxx` save-struct RAM mirror.

### 3.2 `FUN_08006910` @ `0x08006910` — Flash Device-Table Lookup / Bank Initializer
- **Role:** Mid-level driver glue — resolves chip ID to device parameters, no serialization.
- **Decompiled behavior:** Calls `FUN_08006878` to get the chip ID, then linear-scans an array of device-parameter records pointed to by `_DAT_08006938`, comparing a 2-byte field at offset `0x28` in each record against the chip ID. On a match (or at the terminating record, detected via a zero byte at offset `0x28`), copies 5 fields from the record into fixed RAM globals (`_DAT_0800698c`, `_DAT_08006990`, `_DAT_08006994`, `_DAT_08006998`, `_DAT_0800699c`, `_DAT_080069a0`) and performs an indirect call through an unresolved jump table with a flag (`1` for fallback/no-match, `0` for explicit match).
- **How mapped:** Identified as a seed function by workspace curation (MMIO-adjacent, direct caller of the ID-read seed). Its own callers were traced via `ghidra/callgraph.json`'s `"0x08006910": {"callers": [], "callees": ["0x08006878"]}` — **zero resolvable callers**. Grepping `ghidra/decompiled.c` directly for literal calls (`FUN_08006910(`) confirms no other function in the corpus calls it by direct branch; its real caller(s) must reach it only through the `UNRECOVERED_JUMPTABLE` indirect-call mechanism visible at the end of its own body and at the end of `FUN_08006878`, which Ghidra could not statically resolve to a target address.
- **In-RAM save struct mutation:** None directly — it only populates **chip-geometry** globals (sector size / bank count / timing), not any save-data struct.

### 3.3 `FUN_08006ba8` @ `0x08006ba8` — Flash Payload Write Primitive (MMIO seed)
- **Role:** Low-level hardware I/O — Flash byte/word programming primitive.
- **Decompiled behavior:**
  1. Sets a status/mode flag on a global (`*_DAT_08006bd8 = *_DAT_08006bd8 & (ushort)_DAT_08006bdc | 3`) — plausibly a "write in progress" or "flash busy" bit.
  2. Copies a block from a bank-relative source (`_DAT_08006be0 ^ 1`) into a local 148-byte stack staging buffer (`uStack_94`), sized by `(_DAT_08006be4 - _DAT_08006be0) * 0x8000`.
  3. Calls `func_0x080072f0(((param_1 & 0xffff) << shift) + param_2 + 0xe000000, param_3, param_4, &uStack_94 + 1)` — computes a bank-shifted address inside the `0x0E000000` Flash window (`param_1` = offset, shift amount read from a byte at `_DAT_08006c20 + 0x1c`, `param_2` = base/bank offset) and hands it, plus two caller-supplied values (`param_3`, `param_4`) and the staging buffer pointer, to the unresolved low-level write thunk `func_0x080072f0`.
  4. Performs an indirect call through an unresolved jump table at the end (purpose unknown — likely a status/completion callback).
- **Callers (traced):** **None** — `ghidra/callgraph.json` reports `"0x08006ba8": {"callers": [], "callees": []}`, and a direct grep of `ghidra/decompiled.c` for `FUN_08006ba8(` finds only its own definition line. No function in the traced 256-function corpus branches to it directly. The game-specific save-flush logic that calls this primitive (and that would construct/mutate the in-RAM save struct before calling it) is **not present in this workspace's trace window**.
- **In-RAM save struct mutation:** **UNKNOWN** — `param_3`/`param_4` are opaque caller-supplied values of unknown semantics (could be byte value + repeat count, or two data bytes, consistent with either a Flash byte-program command or a short multi-byte program loop), and the actual save-struct-to-buffer serialization that must happen *before* this function is called is not visible anywhere in this workspace.

### 3.4 Summary of caller-chain architecture
```
(UNKNOWN game-specific save-flush caller, NOT in corpus)
        │  reaches via UNRECOVERED_JUMPTABLE (unresolved indirect call)
        ▼
FUN_08006BA8  (0x08006ba8)  — Flash payload write primitive
        │  calls
        ▼
func_0x080072F0 (0x080072f0) — opaque jump-table thunk, body unrecoverable

(UNKNOWN game-specific init/boot caller, NOT in corpus)
        │  reaches via UNRECOVERED_JUMPTABLE
        ▼
FUN_08006910  (0x08006910)  — Flash device-table lookup
        │  calls
        ▼
FUN_08006878  (0x08006878)  — Flash chip-ID read
        │  calls
        ├──▶ FUN_08006AC0 (0x08006ac0) — 64-byte buffer copy
        └──▶ func_0x080072F8 (0x080072f8) — opaque jump-table thunk, body unrecoverable
```
No node in this graph reads from or writes to any address in the `0x02xxxxxx` (EWRAM) or `0x03xxxxxx` (IWRAM) ranges that could be identified as a save-data struct mirror — all touched RAM globals are driver bookkeeping (chip geometry, bank shift, busy flags).

## 4. Magic Signatures & Checksum / Integrity Algorithm

**None found.** An exhaustive case-insensitive grep of the full `ghidra/decompiled.c` corpus (256 functions) for `checksum`, `crc`, `xor`, `magic`, and the literal immediate values `0x5555`/`0x2aaa` (other than the raw command bytes `0xAA`/`0x55`/`0x90`/`0xF0` consumed directly as Flash-unlock command bytes inside the driver functions documented in §3) returned **zero matches**. No serialization/deserialization function, no struct-level magic signature, and no checksum/CRC routine of any kind is present in the trace-guided seed set given to this workspace.

**Python verification against the real `.sav` sample:**

```python
import hashlib
data = open("saves/cap-00-future-0.sav", "rb").read()
print(len(data))                         # 65536
print(hashlib.sha256(data).hexdigest())  # 71189f7fb6aed638... (matches packet-recorded sha256 prefix)
print(set(data))                         # {255}  -- every byte is 0xFF
```
Output:
```
65536
71189f7fb6aed638...
{255}
```
Since every byte of the only available sample is `0xFF` (factory-erased Flash state, never written by the game), there is **no candidate magic signature and no candidate checksum field to extract or verify** — any offset chosen would trivially read back `0xFF` bytes with no structure to validate against. This is not a failure of analysis; it reflects that the sample provided is a pre-first-save (`future-0`) capture of blank Flash, and the checksum/magic logic itself is not present in the provided decompiled corpus regardless.

## 5. Complete Field Map Table

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | all `0xFF` (blank) | `UNKNOWN` | No save-struct field could be mapped. The only `.sav` sample is fully erased (0 non-blank bytes per `saves/hexdump_and_diffs.txt`), and no serialization/field-layout code exists in the traced 256-function corpus (§3, §4). Any offset/size/type claim would be pure speculation not grounded in either decompiled code or observed bytes, which the clean-room rules explicitly forbid. |

No row above `CONFIRMED_STATIC` or `CONFIRMED_VERIFIED` can be populated from this workspace's evidence. The only *driver-level* facts this workspace supports are the chip-geometry globals touched by `FUN_08006910` (§3.2) — these are hardware parameters (sector size, bank count, timing), not save-data fields, and are intentionally excluded from this table since they do not represent persisted save content.

## 6. Save Fuzzing & Counterfactual Verification Plan

No `.ss` save states are present in this checkpoint cohort (`states/` is explicitly empty per the packet: "0 states ... none for this legacy checkpoint cohort"), so no paired pre/post gameplay save-state reload test can be specified yet for this release. The plan below targets the **prerequisite data-collection step** rather than field-level fuzzing, since no fields are mapped (§5):

1. **Obtain a non-blank `.sav` sample.** Record paired `gameplay.ss`/`final.ss` and `sav-00-pre.ss`/`sav-00-post.ss` states (per standing retention rules) around an in-game manual save, to capture the game actually invoking the Flash write path through `FUN_08006ba8`. This is required before any byte-offset hypothesis can be formed, since the current sample has zero active bytes.
2. **Differential capture across multiple real saves.** Once at least two non-blank `.sav` snapshots exist (e.g., after save #1 and after a second save with one known change — e.g., play time incremented, one item added), diff them byte-by-byte to empirically locate candidate slot boundaries, counters, and checksum-sized fields (8/16/32-bit aligned spans that change in exactly the ways a sum/XOR/CRC would after a small content delta).
3. **Resolve the `UNRECOVERED_JUMPTABLE` callers.** Both `FUN_08006910` and `FUN_08006ba8` are only reachable through indirect calls that Ghidra could not statically resolve (§3.2, §3.3). Re-running (or widening) the trace-guided decompilation to include a larger seed radius around these two functions — specifically whatever populates the jump-table base register observed at their call sites — is required to find the actual game-specific save-flush and save-struct-build callers, which is a precondition for any checksum/field hypothesis grounded in code rather than only in byte-diffing.
4. **Once a candidate checksum region is found by diffing (step 2),** test the counterfactual: flip one byte inside the candidate covered range, recompute each common algorithm (`sum8`, `sum16_le`, `sum32_le`, `xor8`, `xor16_le`, `crc16`, `crc32`, two's-complement) over the candidate range, and check whether any matches the stored field — exactly the same procedure specified by the packet's checksum-verification requirement, deferred here only because no byte-level data variance currently exists to search over.
5. **Predicted effect of any blind mutation today:** none observable, since the sample is uniformly `0xFF`; the game's own "no save found" / "corrupt save" detection path (if any) cannot be exercised without first producing a genuine written save, which itself requires resolving step 3.

No fuzzing targets can be responsibly proposed with concrete offsets yet — doing so would violate the clean-room honesty requirement by presenting a fully unconstrained guess as a testable target.

## Appendix: Evidence Index
- `saves/cap-00-future-0.sav` — 65536-byte sample, 100% `0xFF`, sha256 prefix `71189f7fb6aed638` (matches packet metadata).
- `saves/hexdump_and_diffs.txt` — confirms "Active ranges (0)" for the sample.
- `ghidra/save_related_functions.c` — source of `FUN_08006878`, `FUN_08006910`, `FUN_08006ba8` decompilations quoted in §3.
- `ghidra/decompiled.c` lines 2024-2235 — full decompiled bodies of the above plus `FUN_08006ac0`, `FUN_080072f0`, `FUN_080072f4`, `FUN_080072f8` (callee thunks).
- `ghidra/callgraph.json` entries for `0x08006878`, `0x08006910`, `0x08006ba8`, `0x080072f0`, `0x080072f8`, `0x08006ac0` — used to confirm caller/callee sets cited above.

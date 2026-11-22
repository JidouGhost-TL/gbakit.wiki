> **[← Back to Mini Moni. - Mika no Happy Morning Chatty](Mini-Moni-Mika-no-Happy-Morning-Chatty)** · **[Save Data Index](Save-Data)** · Release Key: `AHCJ-r0-07686d054252b4e2` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/mini-moni-mika-no-happy-morning-chatty/mini-moni-mika-no-happy-morning-chatty.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mini-moni-mika-no-happy-morning-chatty/save-format.json) (`gbakit-save-research/1`).

# GBA Save Format Report — Mini Moni. - Mika no Happy Morning Chatty (Japan)

- **Release Key:** `AHCJ-r0-07686d054252b4e2`
- **Game Code / Header Family:** `AHCJ` / `AHC`
- **ROM SHA-256:** `07686d054252b4e2744806968690c95681a57b87dd3192be19edd3b36d4088e0`
- **Engine / SDK Community:** `comm-011`
- **Method:** Clean-room analysis strictly from workspace artifacts: `saves/*.sav` binaries, `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c` (152 functions), `ghidra/callgraph.json`, `ghidra/save_related_functions.c`, plus standard GBA hardware address specs. No third-party game-specific sources were used.
- **Workspace inventory note:** `PACKET.md` §1 profile summary mentions `total_sav_files: 6`, but the workspace on disk contains exactly **2** `.sav` files (`saves/cap-00-future-0.sav`, `saves/cap-01-future-1.sav`, each 32768 bytes) and **0** save states in `states/`. All byte-level claims below are based on the 2 files actually present. Corpus metadata discrepancies are flagged where relevant and never silently resolved.

---

## 1. Executive Summary & Overall Confidence

**Overall Confidence: `MEDIUM`**

### What was proven (code + `.sav` bytes agree)

| Claim | Evidence |
|---|---|
| Save media is **SRAM, 32 KiB (256 Kbit)** at `0x0E000000` | `FUN_0801cf54` calls `FUN_08010968(0xe000000, _DAT_0801d130, 0x8000)`; size `0x8000` = 32768 exactly matches both `.sav` files. SDK tag `SRAM_V112` recorded in `PACKET.md` §1 (ROM itself is not in the workspace; tag taken as packet metadata). |
| Only integrity/magic is the 14-byte ASCII string **`MINIMONI_V1009`** at file offset `0x00` | Present verbatim in `saves/cap-01-future-1.sav` bytes `0x00–0x0D`; load path string-compares it (`FUN_0801bf30`) and first-boot path string-copies it (`FUN_0801befc`) in `FUN_08010968`. |
| `cap-00-future-0.sav` is the **erased/blank** state | All 32768 bytes are `0xFF` (verified in Python: histogram `[(255, 32768)]`). |
| `cap-01-future-1.sav` is a **freshly initialized, otherwise empty** save | Bytes `0x00–0x0D` = magic; bytes `0x0E–0x7FFF` are all `0x00` (32754 zero bytes, 14 non-zero bytes total). No gameplay fields have ever been populated in the available samples. |
| **No stored checksum exists** in the save image (no sum/XOR/CRC field) | Exhaustive code search found no accumulation loop over the save buffer in the save path; integrity is (a) magic `strcmp` and (b) `VerifySram`-style byte-compare (`FUN_08040dcc`). Python verification in §4 shows every standard candidate value differs from the zero bytes that would have to store it. |
| Load path is fully traced | Boot `FUN_08000248` → init `FUN_0801cf54` → `FUN_08010968` → read wrapper `FUN_08010a94` → SRAM library `FUN_08040cf8` + verify `FUN_08040dcc`. See §3. |

### What remains open (honest gaps)

1. **Write-back / flush call site is not in the traced corpus.** The write wrapper `FUN_08010a1c` (RAM→SRAM byte copy + verify) has **no caller** in `ghidra/decompiled.c` or `ghidra/callgraph.json`. The initialized magic in `cap-01-future-1.sav` proves a write (or emulator-side zeroing + write) happened at runtime, but the flushing caller — likely reached through one of the many `UNRECOVERED_JUMPTABLE` tail dispatches that Ghidra could not recover — cannot be named from the available files. Confidence impact: field-level write behavior is `CONFIRMED_STATIC` at best.
2. **No populated gameplay save exists in the workspace.** Both samples are blank/initialized-only, so **no** gameplay field (progress, items, names, counters) can be mapped from observed bytes. The field map (§5) therefore contains one verified field (magic) plus explicitly-marked unknown regions. Any further field claim would be fabrication.
3. **Absolute RAM addresses are unrecoverable from the decompilation alone.** Ghidra emitted literal-pool references (`_DAT_0801d130`, `_DAT_08010a08`, …) without their stored values (no ROM binary in workspace). RAM mirror base, descriptor address, and the expected-string ROM address are therefore described structurally, not as absolute `0x02xxxxxx`/`0x03xxxxxx` values.
4. **Descriptor-to-file offset mapping is ambiguous** (two models, §5.1). The cleared RAM fields at descriptor offsets `+0xA8`, `+0x138`, `+0x139` and the 6-entry `u16` array cannot be assigned file offsets without the missing literal-pool values.
5. Corpus metadata conflict: `PACKET.md` §1 says 6 `.sav` files / `dominant_fill_byte: 0x00` / `non_fill_bytes_max: 32768`; disk truth is 2 files, one all-`0xFF`, one 14-non-zero-bytes. Disk truth wins.

### Confidence justification

`MEDIUM` (not `HIGH`): media geometry, magic, load chain, and absence of checksum are solid, but the save **writer caller chain is incomplete** and the **field map is 1 field deep**. `MEDIUM` (not `LOW`): the load/verify/init behavior is directly readable in decompiled C and corroborated byte-for-byte by the two samples.

---

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Source / Confidence |
|---|---|---|
| Media kind | SRAM (`sram`) | `0x0E000000` base in `FUN_0801cf54` call; SDK tag `SRAM_V112` (packet metadata). `CONFIRMED_STATIC` + hardware spec |
| Total size | **32768 bytes (0x8000, 256 Kbit)** | Transfer size argument `0x8000` in `FUN_08010968(0xe000000, …, 0x8000)`; both `.sav` files are 32768 bytes. `CONFIRMED_VERIFIED` |
| SRAM bus address | `0x0E000000` (GBA SRAM window) | Literal `0xe000000` at the single `FUN_08010968` call site. `CONFIRMED_STATIC` |
| File image span | Single active range `0x0000–0x7FFF` | Whole-chip transfer; `hexdump_and_diffs.txt` active range `0x0000..0x000e` for initialized sample (only magic differs from fill). |
| Erased fill byte | `0xFF` | `cap-00-future-0.sav`: 32768 × `0xFF`. `CONFIRMED_VERIFIED` |
| Initialized fill byte | `0x00` | `cap-01-future-1.sav`: bytes `0x0E–0x7FFF` all `0x00`. Consistent with a zeroed RAM mirror flushed wholesale (see §3.4 caveat). |
| Slots / copies | **1 slot, 1 copy** (`slot_0`, offset 0, size 32768) | Single `(base, buffer, 0x8000)` triple; no second base/offset, no A/B partitioning anywhere in the 152 functions. `CONFIRMED_STATIC` (absence-of-evidence within traced corpus) |
| Mirroring / redundancy | **None observed** | No duplicate write, no mirrored region, no cross-check between copies. Integrity relies solely on magic compare + SRAM verify-compare (§4). |
| Generation / sequence counters | **None observed** | No monotonic counter field exists in either sample (all post-magic bytes are `0x00`) and no counter-increment code exists in the save path. A counter cannot be distinguished from never-written zeros in these samples — flagged, not claimed absent in populated saves. |
| Slot selection rule | Not applicable (single image). Load accepts the image iff magic at `0x00` equals `MINIMONI_V1009` (NUL-terminated compare); otherwise it re-initializes in RAM (see §3.3). | `FUN_08010968` + `FUN_0801bf30`. |

**Geometry verdict:** The game treats the entire 32 KiB SRAM as one flat image with a 14-byte header magic and no internal partitioning visible in code or samples. There is no evidence of the multi-slot / backup-copy schemes common in other GBA titles.

---

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.0 How callers were mapped (method)

1. Parsed all 152 function bodies in `ghidra/decompiled.c` (headers `// 080xxxxxx mode=thumb`) and extracted every `FUN_080xxxxx` / `func_0x080xxxxx` reference.
2. Cross-checked against `ghidra/callgraph.json` (152 entries). The callgraph records `FUN_`-style edges only; SDK/library calls emitted as `func_0x08040xxx` are **absent** from callgraph callees — e.g. `FUN_08010968` shows `callees: []` in JSON yet its body calls `func_0x08010a94` and `func_0x0801bf30`. All chains below therefore merge both sources and say which source proves each edge.
3. Searched the full decompilation for hardware signatures: SRAM base `0x0E000000` (1 hit), Flash command words `0x5555`/`0x2AAA` (0 hits), EEPROM/DMA3 `0x040000D4` (0 hits — no `DMA` string at all), WAITCNT `0x04000204` literal (0 hits; WAITCNT access is via unresolved `_DAT_` pointers, identified by code shape in §3.1).
4. Verified every claimed `.sav` effect in Python against the raw binaries (§4).

### 3.1 Low-level hardware I/O drivers (SRAM library, `0x08040xxx`)

These are the Nintendo-style SRAM routines (SDK tag `SRAM_V112` per packet). Ghidra did not recover their internal jump tables; behavior is identified from body shape + call sites.

| Addr | Behavioral role | Proof |
|---|---|---|
| `0x08040d5c` | **Byte-copy engine** `(src, dst, size)`: sets WAITCNT-class register (`*_DAT_08040d94 = *_DAT & mask \| 3`) then `while (size-- != -1) *dst++ = *src++;`. Byte-wise because SRAM has an 8-bit data bus. | Body fully decompiled. This is the only fully-visible copy loop; it anchors direction inference for the other routines. |
| `0x08040cf8` | **SRAM→RAM transfer (read)** `(sram_src, ram_dst, size)`: sets the same WAITCNT-class register, copies a code blob from ROM (`_DAT_08040d2c.._DAT_08040d30`) onto the stack, then calls the RAM-resident engine `FUN_08040e74(args…, stack+1)`. Running the copy from RAM/stack is the classic pattern for SRAM access timing safety. | Body decompiled; direction inferred from caller argument order (`*desc` = `0x0E000000` first, RAM buffer second) + `FUN_08040d5c` `(src,dst)` convention. `CONFIRMED_STATIC` (engine body at `0x08040e74` is an unrecovered jump table, so direction rests on argument order, not on the loop itself). |
| `0x08040dcc` | **Verify-compare** `(ram, sram, size)`: same WAITCNT setup + code-to-stack copy + `FUN_08040e74` dispatch; returns non-zero result consumed by both wrappers (`if (iVar3 != 0) { store; strcpy; }`). Behaviorally this is `VerifySram`: byte-compare RAM mirror against SRAM, report mismatch. | Called identically by read wrapper `FUN_08010a94` and write wrapper `FUN_08010a1c` immediately after the transfer. Return-value detail (mismatch offset vs. boolean) is `UNKNOWN` — engine not decompiled. |
| `0x08040e74` | RAM-resident transfer engine (jump-table stub, not decompiled). | Referenced by `0x08040cf8`, `0x08040dcc`. |
| `0x08040ca0` | BIOS SWI `0x0E` wrapper. | `software_interrupt(0xe)`. Not save-specific. |
| `0x08040ca4` | BIOS SWI `0x0C` (`CpuFastSet`-class) wrapper; used by `FUN_0801c75c`. | `software_interrupt(0xc)`. |
| `0x08040ca8` | BIOS SWI `0x0B` (`CpuSet`-class) wrapper. | `software_interrupt(0xb)`. |
| `0x08040cb0` | BIOS SWI `1` wrapper; called once at boot by `FUN_08000248(0xff)`. | Not save-specific. |
| `0x08040ccc` | BIOS SWI `5` (`VBlankIntrWait`-class) wrapper; called by `FUN_0801cf54`. | Not save-specific. |

**Negative results (searched, 0 hits):** No Flash `0x5555/0x2AAA` command sequence, no EEPROM serial/DMA3 bitstream, no `0x040000D4` (DMA3) reference. The media conclusion (SRAM-only) rests on the positive `0x0E000000` hit plus these absences across all 152 functions.

### 3.2 Serialization / deserialization wrappers

| Addr | Role | Behavior |
|---|---|---|
| `0x08010a94` | **Deserialize / load** (SRAM→RAM + verify) | Reads descriptor triple via `_DAT_08010ac4` (`*desc`=SRAM addr, `desc[1]`=RAM buffer, `desc[2]`=size): `func_0x08040cf8(*desc, desc[1], desc[2])` then `iVar3 = func_0x08040dcc(desc[1], *desc, …)`. On verify failure (`iVar3 != 0`): stores result to `piRam08010acc` and `strcpy`-class copies a string to `piRam+8` (error/status reporting; exact semantics `UNKNOWN`). Sole caller: `FUN_08010968` (textual ref; callgraph omits `func_` edges). |
| `0x08010a1c` | **Serialize / store** (RAM→SRAM + verify) | Mirror image via `_DAT_08010a4c`: `func_0x08040d5c(desc[1], *desc, desc[2])` — with `FUN_08040d5c(src=RAM, dst=SRAM)` this is unambiguously RAM→SRAM — then the same verify call and error branch. **No caller exists in the corpus** (see §3.4). |
| `0x0801bf30` | `strcmp` (returns 0 iff equal, via unrecovered tail dispatch) | Used once: magic validation in `FUN_08010968`. |
| `0x0801befc` | `strcpy` (copies until NUL, returns length; does **not** append the terminator) | Used to write the magic into RAM in `FUN_08010968`, and for unrelated string init in `FUN_0801cf54` (8×) etc. Terminator note matters for fuzzing (§6): destination must already be zero. |
| `0x0801be5c` | Empty stub (`return;`) called by `FUN_0801cf54` after the save call | Possibly a compiled-out hook. No save effect observable. |

### 3.3 Top-level save manager: `FUN_08010968` (`0x08010968`)

Signature: `FUN_08010968(undefined4 sram_base, undefined4 ram_buffer, undefined4 size)` — the **only** function that binds the triple together. Called exactly once in the corpus:

```c
// FUN_0801cf54 (game/system init)
FUN_08010968(0xe000000, _DAT_0801d130, 0x8000);   // SRAM 0x0E000000, RAM mirror (value unresolved), 32768 bytes
```

Step-by-step (decompiled body, `ghidra/save_related_functions.c` lines 45–90 and `ghidra/decompiled.c`):

1. **Bind descriptor:** `puVar1 = _DAT_08010a08; *puVar1 = sram_base; puVar1[1] = ram_buffer; puVar1[2] = size;` The descriptor is a ≥ `0x13A`-byte work struct (fields touched up to `+0x139`).
2. **Load:** `func_0x08010a94();` — SRAM→RAM transfer + verify (§3.2).
3. **Validate magic:** `iVar4 = func_0x0801bf30(_DAT_08010a0c, puVar1 + 4);` — `strcmp(expected_rom_string, descriptor+16)`. `descriptor+16` is byte offset `0x10` (pointer arithmetic on `undefined4*`: `+4` words). The ROM expected string is not in the workspace, but the `.sav` bytes prove its value is `MINIMONI_V1009` (see §4; `CONFIRMED_VERIFIED` by bytes + copy direction in step 4).
4. **First-boot init (only if `strcmp != 0`, i.e. blank/corrupt/wrong save):**
   - Registers a callback/state struct: `*(undefined2 **)_DAT_08010a10 = auStack_24 (=0); *(ptr)(_DAT_08010a10+4) = puVar1; *(ptr)(_DAT_08010a10+8) = _DAT_08010a14;`
   - Writes magic into RAM: `func_0x0801befc(expected, puVar1 + 4);` (`strcpy` to descriptor+16).
   - Zeroes three descriptor bytes: `*(u8)(puVar1 + 0x4e) = 0` → byte offset `0x138`; `*(u8)((int)puVar1 + 0x139) = 0`; `*(u8)(puVar1 + 0x2a) = 0` → byte offset `0xA8`.
   - Clears six `u16` slots: `for (i=0..5) func_0x08010b10(i, 0);` where `FUN_08010b10(idx, val)` writes `*(u16*)((idx&0xff)*2 + _DAT_08010b24 + 0x102) = val` (array base unresolved).
5. **Mark valid/dirty (unconditional):** re-binds the triple, then `*(undefined2 *)(puVar1 + 3) = 1;` — `u16` flag at descriptor byte offset `0x0C` set to `1`. Interpreted as "save present/initialized" flag in RAM; whether it also triggers the missing flush is `UNKNOWN`.
6. Returns through an unrecovered jump table (state-machine dispatch; the true continuation — plausibly including the write-back — is not visible).

**How the in-RAM struct is mutated before any flush:** On blank media the only mutations proven by code are: magic string at descriptor+16, zeroing of `+0xA8/+0x138/+0x139`, clearing of 6×`u16` array entries, and flag `+0x0C = 1`. No other save-field writers exist in the save path. All other `FUN_0801cf54` callees (below) mutate a **different** struct (`_DAT_0801d10c`, the general game-state block) or display/audio state — they do not touch the SRAM descriptor, and conflating them with save fields would be an error. They are listed for completeness of the caller chain, with their actual (non-save) effects stated.

### 3.4 The missing flush — write-back gap (critical honesty note)

`cap-01-future-1.sav` contains the magic at `0x00` over a `0x00` (not `0xFF`) background. Erased SRAM reads `0xFF` (proven by `cap-00`). Therefore, between the two captures, **something wrote at least the magic — and, if the `0x00` background came from the same write, the whole 32 KiB zeroed mirror** — to SRAM. Yet:

- `FUN_08010968`'s traced body calls only the **read** wrapper, never `FUN_08010a1c`.
- `FUN_08010a1c` has **zero callers** in both `ghidra/decompiled.c` (text search: only its own header + definition) and `ghidra/callgraph.json` (`callers: []` — in fact the entry is absent from callgraph callees entirely; the function exists in decompilation but is unreachable in the traced graph).

Possible resolutions, in order of likelihood given the pervasive `UNRECOVERED_JUMPTABLE` tails (nearly every function ends in one — this ROM uses a state-machine/jump-table style Ghidra could not resolve):

1. The flush is invoked from an untraced state reached via a jump-table tail (e.g. the tail at the end of `FUN_08010968` itself, or a later gameplay state that sets the `+0x0C` flag and dispatches to `FUN_08010a1c`). **Most likely.**
2. The emulator harness zero-filled SRAM before the init write of the header block, so only a partial write occurred. Cannot be distinguished from (1) with the given samples.
3. `FUN_08040cf8` direction is reversed (write, not read), making `FUN_08010a94` itself the flush. Argued against by argument order vs. the visible `FUN_08040d5c` loop, but not disprovable while `FUN_08040e74` remains a stub. Retained as a live alternative; fuzzing test F-06 (§6) discriminates it.

**Consequence for this report:** Every "writer" attribution beyond first-boot init is marked `CONFIRMED_STATIC` or `HYPOTHESIS`. No gameplay writer chain is claimed, because none exists in the evidence.

### 3.5 Complete caller chains

**Chain A — Boot → Init → Load/Validate/First-boot-init (fully traced):**

```
FUN_08000248 (boot/entry; callers: none in corpus)
  └─ FUN_0801cf54 (system/game init; callers: none; callees per callgraph.json:
  │     0x08002a80, 0x08010968, 0x08011b94, 0x08011d94,
  │     0x0801be5c, 0x0801befc, 0x0801c75c, 0x0801cf00)
  │     ├─ FUN_0801cf00()          — writes fixed 0x100/0 pattern to a u16 table (_DAT_0801cf4c). Non-save (display/attr-class init).
  │     ├─ FUN_08010968(0x0E000000, RAM_MIRROR, 0x8000)   ★ SAVE LOAD
  │     │     ├─ func_0x08010a94() — SRAM→RAM (func_0x08040cf8) + verify (func_0x08040dcc)
  │     │     ├─ func_0x0801bf30(expected, desc+16) — strcmp magic
  │     │     └─ [if mismatch] func_0x0801befc(expected, desc+16) — strcpy magic;
  │     │                      zero desc+0xA8/+0x138/+0x139; 6× FUN_08010b10(i,0)
  │     ├─ FUN_0801be5c()          — empty stub.
  │     ├─ FUN_0801c75c()          — SWI 0x0C copy (func_0x08040ca4), clear +0x30, func_0x08037700(). Non-save.
  │     ├─ FUN_08002a80()          — zeroes 2×64×u32 arrays + bytes +0x204/+0x30C + 256 bytes at +0x20C
  │     │                            of struct _DAT_08002ae8 (via func_0x08006708/0x0800674c). Game-state clear, non-save.
  │     ├─ FUN_08011b94(0)         — (param!=1, so FUN_08002894 skipped) → FUN_08010b9c(0,1,4,0x500):
  │     │                            fills transfer/display struct fields +0xC0..+0xE0, +0xC4=param, +0xC5=1,
  │     │                            +0xC6=param3>>2, +0xC8=param4>>8. Non-save (graphics/state setup).
  │     └─ 8× FUN_0801befc(str, table+0x20+i*0x20) + zero table — string table init. Non-save.
  └─ FUN_0801d50c()                — empty stub (called after FUN_0801cf54 in boot).
```

Boot context for `FUN_08000248`: initializes descriptor `*_DAT_080002c4 = …`, calls `func_0x08040cb0(0xff)` (SWI 1), `func_0x08001c68`, `func_0x080006ac`→`func_0x080005ec`, `func_0x0800055c`, `func_0x08001a44`, `func_0x080026f8`, `func_0x080003bc`, three `FUN_080002ec` task registrations, `func_0x08001960`, then `FUN_0801cf54()`, then `FUN_0801d50c()`. Only `FUN_0801cf54` in this list touches SRAM.

**Chain B — Store (orphaned in corpus):**

```
??? (unrecovered jump-table dispatch; not in decompiled.c / callgraph.json)
  └─ FUN_08010a1c (no callers)
        ├─ func_0x08040d5c(RAM, SRAM, size) — byte-copy RAM→SRAM  ★ SAVE STORE
        └─ func_0x08040dcc(RAM, SRAM, size) — verify-compare
```

**Chain C — Init-adjacent helpers also invoked during `FUN_0801cf54` (traced, non-save, listed so they are not mistaken for save writers):**

- `FUN_08011d94(idx)` ×4: `*(u16*)(idx*2 + _DAT_08011db4 + 10) = 0; *(u8*)(idx + _DAT_08011db8 + _DAT_08011dbc) = 2;` — per-index state init (4 entries).
- `func_0x0801ed14()` (called at top of `FUN_0801cf54` as `func_0x0801ed14`): zeroes a 0x80-entry table.
- `func_0x0801d418()` → `func_0x0801dda4()`, `FUN_08011150()`, `FUN_08011e24()`, `func_0x0801ec9c()` — gameplay/display setup downstream of init; none reference the SRAM descriptor literals (`_DAT_08010a08` family appears only in `FUN_08010968`/`FUN_08010a94`/`FUN_08010a1c` — verified by text search).

**Caller-mapping proof summary:** `ghidra/callgraph.json` independently confirms edges `08000248→(none listed; root)`, `0801cf54→{08010968, 08002a80, 08011b94, 08011d94, 0801be5c, 0801befc, 0801c75c, 0801cf00}`, `08011b94→{08002894, 08010b9c}`, `0801c8b4→0801c454`, `08030fa8→{080002ec, 08002894}`. Textual `func_` references add the SDK edges the callgraph omits. No other function in the 152 references `0x0E000000`, the descriptor literals, or the SRAM library trio.

---

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signature

| Property | Value |
|---|---|
| Bytes (hex) | `4d 49 4e 49 4d 4f 4e 49 5f 56 31 30 30 39` |
| ASCII | `MINIMONI_V1009` |
| File offset | `0x00`, size 14 (plus at least one `0x00` terminator/pad byte at `0x0E`; bytes `0x0E–0x0F` are `00 00` in `cap-01`) |
| RAM location | Descriptor + `0x10` (compared and written as a NUL-terminated string) |
| Verified in code | Yes — `strcmp` (`FUN_0801bf30(_DAT_08010a0c, desc+16)`) gates first-boot init; `strcpy` (`FUN_0801befc(expected, desc+16)`) writes it. Functions: `0x08010968`, `0x0801bf30`, `0x0801befc`. |
| Verified in `.sav` | Yes — `cap-01-future-1.sav[0:14] == b"MINIMONI_V1009"`. Absent (all `0xFF`) in blank `cap-00-future-0.sav`, exactly as the init-branch logic predicts. |
| Confidence | `CONFIRMED_VERIFIED` |

Version reading (`V1009` ≈ v1.009) is an observation about the string content, not a separately-proven version field. There is no second magic, no end-of-image trailer magic, and no per-slot magic (single image).

### 4.2 Checksum / integrity algorithm

**Finding: there is no stored checksum, CRC, or hash anywhere in the save format as evidenced.** Integrity consists of exactly two mechanisms, neither of which stores a computed value in the image:

1. **Magic compare** (§4.1) — rejects blank/corrupt images at load.
2. **SRAM verify-compare** (`FUN_08040dcc`, called by both wrappers after every transfer) — byte-for-byte comparison of RAM mirror vs. SRAM contents at transfer time. This detects transfer errors; it writes nothing to the image.

**Decompiled proof (absence):** The complete save path (`FUN_08010968`, `FUN_08010a94`, `FUN_08010a1c`, `FUN_08040cf8`, `FUN_08040d5c`, `FUN_08040dcc`, `FUN_0801bf30`, `FUN_0801befc`, `FUN_08010b10`) contains no loop that accumulates a sum/XOR/CRC over the save buffer and no store of a computed value into the buffer. The only accumulation loops in the corpus belong to unrelated graphics/task code. The verify routine's result is used only as a branch condition (`if (iVar3 != 0)` → error-string copy), never written into the image.

**Formula fields (as required, stated negatively and precisely):**
- Algorithm: `unknown` — more precisely, **none / not present**. No formula, seed, covered range, or stored offset exists to report.
- Covered range: N/A. Stored offset/size: N/A (no stored bytes).
- The JSON deliverable therefore carries `"checksums": []` with the reasoning recorded in `open_questions`, rather than inventing an entry. (Schema permits an empty list; a fabricated `custom` entry would violate clean-room honesty.)

### 4.3 Python verification output (actual run against `saves/*.sav`)

Executed in this workspace (Python 3, `hashlib`/`struct`/`binascii`):

```
== saves/cap-00-future-0.sav len=32768 sha256=2d864c0b789a43214eee8524d3182075125e5ca2cd527f3582ec87ffd94076bc
 [0:14] = b'\xff\xff\xff\xff\xff\xff\xff\xff\xff\xff\xff\xff\xff\xff'  [14:16] u16le = 0xffff
  [0:14] magic only: sum8=0xf2 sum16=0x0df2 xor8=0x00 crc32=0x139124d5
  [0:32768] full: sum8=0x00 sum16=0x8000 xor8=0x00 crc32=0x1b43eabd
  stored u16@14 = 0xffff, u16@32766 = 0xffff, u32@32764 = 0xffffffff
  byte histogram: [(255, 32768)]

== saves/cap-01-future-1.sav len=32768 sha256=e6fb0287851c140c2a6a6c860735c67036070f6b344091ab886f7e8e23b89fac
 [0:14] = b'MINIMONI_V1009'  [14:16] u16le = 0x0
  [0:14] magic only: sum8=0xdf sum16=0x03df xor8=0x07 crc32=0x4868c2ff
  [0:32768] full: sum8=0xdf sum16=0x03df xor8=0x07 crc32=0x1bfc77fe
  [16:32768]: sum8=0x00 sum16=0x0000 xor8=0x00 crc32=0xcda8065e
  stored u16@14 = 0x0000, u16@32766 = 0x0000, u32@32764 = 0x00000000
  byte histogram: [(0, 32754), (73, 3), (77, 2), (78, 2), (48, 2)]
```

**Reading of the output (computed vs. stored):**

| Candidate (covered range) | Computed | Would-be stored bytes in `cap-01` | Match? |
|---|---|---|---|
| sum16 over `[0:14]` | `0x03DF` | `0x0000` @ `0x0E` | **No** |
| sum8 over `[0:14]` | `0xDF` | `0x00` @ `0x0E` | **No** |
| xor8 over `[0:14]` | `0x07` | `0x00` @ `0x0E` | **No** |
| CRC32 over `[0:14]` | `0x4868C2FF` | `00 00 00 00` @ `0x0E` | **No** |
| CRC16-Modbus over `[0:14]` | `0xD7B6` | `0x0000` @ `0x0E` | **No** |
| sum16 over full image | `0x03DF` | `0x0000` @ `0x7FFE` | **No** |
| CRC32 over full image | `0x1BFC77FE` | `00 00 00 00` @ `0x7FFC` | **No** |

Every standard candidate fails, and every byte after the magic is `0x00` — there is nowhere a non-trivial checksum could hide in this sample. Combined with the code-side absence, the honest conclusion is **no stored checksum** (`CONFIRMED_VERIFIED` for these samples; a checksum that only appears in populated saves cannot be ruled out metaphysically, but there is zero code evidence for one — see fuzzing test F-05).

Reproduction script (run in workspace root):

```python
import pathlib, struct, binascii, hashlib
for fn in ["saves/cap-00-future-0.sav", "saves/cap-01-future-1.sav"]:
    d = open(fn, "rb").read()
    print(fn, len(d), hashlib.sha256(d).hexdigest())
    print(" magic:", d[:14], "u16@14:", hex(struct.unpack("<H", d[14:16])[0]))
    print(" sum16[0:14]:", hex(sum(d[:14]) & 0xffff),
          "crc32[0:14]:", hex(binascii.crc32(d[:14]) & 0xffffffff))
```

---

## 5. Complete Field Map Table

### 5.1 Mapping model (read before the table)

Two structures must not be conflated:

- **SRAM descriptor / work struct** (base = value of `_DAT_08010a08`, absolute address unresolved): holds `{sram_addr @+0x00, ram_buffer @+0x04, size @+0x08, flag @+0x0C, string @+0x10, …}`. Its `+0xA8/+0x138/+0x139` bytes and the 6×`u16` array (via `FUN_08010b10`, base `_DAT_08010b24 + 0x102`) are RAM-side fields.
- **File image / RAM mirror** (base = value of `_DAT_0801d130`, absolute address unresolved): the byte-for-byte image transferred by the `0x8000`-byte copy. File offset `0x00` is its first byte.

If the RAM mirror base equals descriptor+16, descriptor offsets map to file offsets by `file = desc − 0x10` (so `+0xA8→0x98`, `+0x138→0x128`, `+0x139→0x129`, flag `+0x0C` would fall *before* the image and never be stored). If the mirror is a separate buffer, only the string's presence at file offset 0 is proven and the other descriptor fields have no file offset at all. The workspace cannot decide between these models (literal-pool values missing). The table therefore gives file offsets only where bytes prove them, and lists RAM-descriptor fields separately with `UNKNOWN` file mapping. This is the maximum honest precision.

### 5.2 Field map

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00` | 14 | `ascii` (NUL-terminated string in RAM; stored without guaranteed terminator write) | RAM mirror base + `0x00` (descriptor + `0x10`); absolute addr unresolved (`_DAT_0801d130` / desc) | `FUN_0801befc` (strcpy) called by `FUN_08010968` first-boot branch; flush writer unknown (§3.4) | `FUN_0801bf30` (strcmp) in `FUN_08010968` after `FUN_08010a94` load | `cap-00`: `FF`×14 (absent/erased). `cap-01`: `4D 49 4E 49 4D 4F 4E 49 5F 56 31 30 30 39` = `MINIMONI_V1009` | `CONFIRMED_VERIFIED` | Mapped by: (1) bytes at file 0x00 in initialized sample; (2) strcmp gate + strcpy write in `FUN_08010968`; (3) erased sample lacks it. Updated only on first boot / invalid-save init in traced code; rewritten wholesale by the (untraced) flush. |
| `0x0E` | 2 | `bytes` (string terminator + pad; `u16_le` reading `0x0000` is coincidental) | Mirror + `0x0E` | Zero-fill of mirror (init/flush path untraced in detail) | None identified (strcmp stops at NUL within the 14 chars; terminator byte itself never explicitly read in decompilation) | `cap-00`: `FF FF`. `cap-01`: `00 00` | `CONFIRMED_VERIFIED` (as observed bytes); role `HYPOTHESIS` | `FUN_0801befc` does not write a terminator, so the `0x00` at `0x0E` must come from prior zeroing. Treat as terminator/padding, not a checksum (proven non-checksum in §4.3). |
| `0x10` | 32752 (`0x7FF0`) | `bytes` (unstructured payload region) | Mirror + `0x10` … + `0x7FFF` | None identified in corpus (no gameplay writer traced; flush untraced) | `FUN_08010a94` load copies it wholesale; no field-level reader identified | `cap-00`: all `FF`. `cap-01`: all `00` (32752 bytes). No non-fill byte has ever been observed here. | `UNKNOWN` | Whole-image copy only. Internal layout (progress, inventory, names, settings) is **completely unmapped** — no populated sample exists and no field-level accessor references the descriptor/mirror literals outside the init path. Any subdivision claimed now would be invented. |
| *(RAM only)* desc `+0x0C` | 2 | `u16_le` flag (`=1` after successful load-or-init) | Descriptor base + `0x0C` (absolute unresolved) | `FUN_08010968`: `*(u16*)(desc+3) = 1` (unconditional, after optional init) | None identified in corpus | N/A (not proven to be stored in file; under mirror-model it sits before the image and is never flushed) | `CONFIRMED_STATIC` (RAM behavior); file presence `UNKNOWN` | Set on every boot path. Hypothesized "save valid/dirty" flag. Fuzzing cannot target it in the file until its storage is proven. |
| *(RAM only)* desc `+0xA8` | 1 | `u8` (zeroed on first-boot init) | Descriptor + `0xA8` (`puVar1 + 0x2A` words) | `FUN_08010968` init branch: `= 0` | None identified | If mirror-model holds: file `0x98` = `00` in `cap-01` (consistent, not discriminating). Otherwise N/A. | `HYPOTHESIS` | Cleared only when magic mismatches. Semantic meaning unknown. File offset `0x98` applies **only** under the unproven mirror-model (§5.1). |
| *(RAM only)* desc `+0x138` | 1 | `u8` (zeroed on first-boot init) | Descriptor + `0x138` (`puVar1 + 0x4E` words) | `FUN_08010968` init branch: `= 0` | None identified | Mirror-model file offset would be `0x128` (`00` in `cap-01`, non-discriminating). | `HYPOTHESIS` | Same as above. Adjacent `+0x139` suggests a 2-byte field at `+0x138` cleared byte-wise; type kept `u8`×2 in JSON to match the two separate stores in code. |
| *(RAM only)* desc `+0x139` | 1 | `u8` (zeroed on first-boot init) | Descriptor + `0x139` (byte store) | `FUN_08010968` init branch: `= 0` | None identified | As above (mirror-model `0x129`). | `HYPOTHESIS` | See `+0x138`. |
| *(RAM only)* array via `FUN_08010b10` | 12 (6 × `u16_le`) | `u16_le` array, indices 0–5, cleared to 0 on init | `_DAT_08010b24 + 0x102 + idx*2` (absolute unresolved) | `FUN_08010b10(idx, 0)` ×6 in `FUN_08010968` init branch. (`FUN_08011b94`→`FUN_08010b9c` writes a *different* struct; not this array.) | None identified | No file offset assignable. | `CONFIRMED_STATIC` (RAM clearing); file mapping `UNKNOWN` | Six slots cleared together suggests per-slot/per-entry defaults (e.g. 6 records), but with zero populated bytes this remains structural speculation. Recorded in JSON as one array field with null file offset is *not* possible (schema requires offset) — therefore recorded as RAM-side fields with offset values equal to descriptor-relative offsets and explicit `HYPOTHESIS` + evidence stating they are **not** proven file offsets. Consumers must read the evidence string. |

> **Field-map bottom line:** Exactly **one** field (the magic) is verified. The remaining 32754 bytes are a single unknown payload region in the only initialized sample. This is a property of the evidence (two captures: erased + first-boot), not of analyst effort: 152 functions were searched for field-level accessors and none exist outside the init path.

---

## 6. Save Fuzzing & Counterfactual Verification Plan

**Preconditions & method:** No `.ss` save states ship in this workspace (`states/` is empty), so each test below specifies the state to create first: boot the ROM with `cap-01-future-1.sav` as SRAM, reach the title/gameplay, create an emulator save state **after** SRAM load (post-`FUN_08010968`), then mutate SRAM bytes (via `.sav` edit + cold reload, or via emulator memory edit at SRAM `0x0E000000` + in-game save trigger if one can be found). **Checksum repair column:** this format has **no checksum to repair** (§4) — "repair" below means only restoring the magic where noted. Every prediction is falsifiable; "no effect" results are informative, not failures.

| ID | Target (file offset / SRAM addr) | Mutation | Checksum repair | Predicted observable effect (gameplay / UI / RAM) | What it discriminates |
|---|---|---|---|---|---|
| F-01 | `0x00` (`0x0E000000`), size 1 | Change `M` (`0x4D`) → `X` (`0x58`), keep rest | None (restore magic only to revert) | Cold reload treats save as invalid: first-boot init branch reruns — RAM descriptor+16 rewritten to `MINIMONI_V1009`, `+0xA8/+0x138/+0x139` re-zeroed, 6×`u16` cleared, flag `+0x0C=1`. If a flush follows, `.sav` returns to pristine initialized image (all gameplay progress that depends on the payload is reset/defaulted). | Magic gate is the sole validity check. If the game instead loads normally, the strcmp model is wrong. |
| F-02 | `0x00–0x0D`, size 14 | Overwrite with 14 × `0xFF` (simulate erased header on initialized body) | None | Same as F-01 (init branch). Contrasts with F-01 by proving the check is string equality, not a single-byte sentinel. | Full-string vs. single-byte validation. |
| F-03 | `0x0D` (last magic char `9`=`0x39`), size 1 | `0x39` → `0x38` (`…V1008`) | None | Init branch reruns (version-like suffix is part of the compared string, not parsed numerically — predicted). If the game accepts it, suffix handling is more lenient than strcmp (would falsify the `FUN_0801bf30` reading). | Whether `V1009` is compared literally. |
| F-04 | `0x0E`, size 1 | `0x00` → `0x41` (`A`) | None needed if prediction holds | **No effect predicted:** load still succeeds (strcmp compares the 14 chars; the terminator position shifts but `MINIMONI_V1009A…` still has `MINIMONI_V1009` ≠ expected only if compare requires equal length — `FUN_0801bf30` returns equal only when both hit NUL together, so appending `A` at the terminator slot makes RAM string `MINIMONI_V1009A` ≠ `MINIMONI_V1009` → **init branch reruns**). Refined prediction: save rejected/re-initialized. Either outcome is decisive about terminator sensitivity. | Exact strcmp semantics (length-sensitive) vs. prefix compare. Must be run; both outcomes are pre-registered here. |
| F-05 | Payload sweep: `0x10`, `0x100`, `0x1000`, `0x4000`, `0x7FFF` (one at a time), size 1 each | `0x00` → `0x01`, cold reload + attempt normal save/load cycle | None (no checksum exists to repair — if the game *rejects* a mutated payload while accepting F-04-style header-intact loads, a hidden integrity mechanism exists and this report's §4 conclusion must be revised) | Predicted: load succeeds (no checksum to fail); byte either has no visible effect (unused/reserved) or alters a specific gameplay value (first field discovery). RAM watch: descriptor fields and mirror bytes after load show where the byte lands. | (a) Hidden-checksum falsifier; (b) payload field discovery probe. |
| F-06 | Whole image | Cold-load `cap-01`, then **without any gameplay input**, dump SRAM again | N/A | If SRAM bytes changed (beyond any emulator fill behavior), a flush occurs during/right after init — supporting the "tail-dispatch flush" model (§3.4-1) and implying `FUN_08010968`'s unrecovered tail reaches `FUN_08010a1c`. If unchanged, flush requires a later gameplay trigger (find it by watching SRAM writes at `0x0E000000` during play). | Write-back timing; indirectly tests the `FUN_08040cf8` direction alternative (§3.4-3): if init *writes* the pristine image over a deliberately dirtied SRAM (pre-fill SRAM with `0xAA`, boot, inspect), then `FUN_08010a94` is a store, not a load — run this variant first as F-06b. |
| F-07 | `0x10–0x7FFF` (fill) | Fill payload with `0xAA`, keep magic intact, cold reload | None | Predicted: load accepted (magic ok, no checksum); game either crashes/misbehaves (payload fields are trusted blindly — field-mapping opportunity via bisecting the `0xAA` range) or sanitizes values (range checks exist). Bisect by halves to localize the first field. Do **not** run before F-05. | Payload trust + first field localization. High information, higher crash risk — use save states. |
| F-08 | File size | Truncate `.sav` to 16384 bytes; separately, extend with `0xFF` to 65536 | None | Predicted: emulator/loader still transfers fixed `0x8000` (size is a code constant, not file-derived); truncated file loads as partially-filled SRAM (verify behavior emulator-dependent — record, don't over-claim). | Confirms size is code-fixed `0x8000`, not negotiated. Low priority; emulator-dependent. |
| F-09 | RAM-side (not file): descriptor flag `+0x0C`, descriptor `+0xA8/+0x138/+0x139`, 6×`u16` array | Via emulator debugger after a populated save exists: set each to non-zero, trigger any in-game save, dump `.sav` and diff | None | First test that can assign these RAM fields file offsets (or prove they are never stored). Requires a populated save first — blocked until gameplay captures exist. | Resolves the §5.1 mirror-model ambiguity. |

**Repair procedure (all tests):** To revert any mutation, restore bytes from `cap-01-future-1.sav` (magic `4D…39` at `0x00`, zeros elsewhere). No checksum recomputation step exists. If F-05/F-07 ever reveals rejection of header-valid payload mutations, stop and re-derive §4 — that observation would falsify this report's central integrity claim.

**Observation checklist for every reload:** (1) title-screen save/continue UI state; (2) RAM descriptor flag `+0x0C` and string at `+0x10`; (3) full SRAM dump diff vs. pre-test dump; (4) whether `.sav` file on disk was rewritten (mtime + hash).

---

## Appendix A. Evidence Index

| Evidence | Location |
|---|---|
| Magic bytes, erased sample, sizes, hashes | `saves/cap-01-future-1.sav` (`e6fb0287…`), `saves/cap-00-future-0.sav` (`2d864c0b…`); `saves/hexdump_and_diffs.txt` lines 1–8 |
| Load/init/store/verify bodies | `ghidra/decompiled.c`: `FUN_08010968`, `FUN_08010a94`, `FUN_08010a1c`, `FUN_08040cf8`, `FUN_08040d5c`, `FUN_08040dcc`, `FUN_0801bf30`, `FUN_0801befc`, `FUN_08010b10` |
| Boot/init chains | `ghidra/decompiled.c`: `FUN_08000248`, `FUN_0801cf54`; `ghidra/save_related_functions.c` (9-function extract) |
| Call edges (independent corroboration) | `ghidra/callgraph.json` (152 entries; `FUN_`-edges only — SDK `func_` edges from decompilation text) |
| Negative searches | `0x5555`/`0x2AAA`/`DMA`/`0x040000D4`: 0 hits in `ghidra/decompiled.c`; `0x0E000000` literal: 1 hit (`FUN_0801cf54` call) |

## Appendix B. Open Questions (also in `save-format.json`)

1. Which (untraced) caller invokes `FUN_08010a1c` to flush the RAM mirror to SRAM, and what gameplay event triggers it?
2. What are the absolute RAM addresses behind `_DAT_0801d130` (mirror), `_DAT_08010a08` (descriptor), `_DAT_08010b24` (u16 array)? (Requires ROM or a RAM dump.)
3. Does the RAM mirror base equal descriptor+16 (file offset = descriptor offset − 0x10), or is the mirror a separate buffer?
4. What is the internal layout of payload bytes `0x10–0x7FFF`? (Requires a populated/gameplay save capture; current samples are blank/initialized only.)
5. What does `FUN_08040dcc` return on mismatch (offset vs. boolean), and what do the wrappers' error-string copies (`piRam+8`) feed?
6. Is the `0x00` background of `cap-01` from a full 32 KiB flush or emulator zero-fill? (F-06/F-06b discriminates.)
7. Why does packet metadata claim 6 `.sav` files while the workspace contains 2? (Corpus provenance; does not affect byte/code findings.)

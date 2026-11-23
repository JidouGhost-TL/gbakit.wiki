# Unified Romhack Patching: IPS, UPS, and BPS

`gbakit` includes a clean-room, zero-dependency patch engine for the three major Game Boy Advance romhack patch formats: **IPS** (International Patching System), **UPS** (Universal Patching System), and **BPS** (Beat Patching System).

The engine supports automatic format detection, bi-directional XOR patching, CRC-32 validation, and dictionary/run-length compression across both the Rust API (`gba-patches`) and the CLI (`gbakit patch`).

---

## 1. Format Comparison Matrix

| Feature | IPS (`PATCH`) | UPS (`UPS1`) | BPS (`BPS1`) |
| :--- | :--- | :--- | :--- |
| **Magic Header** | `PATCH` (5 bytes: `0x50, 0x41, 0x54, 0x43, 0x48`) | `UPS1` (4 bytes: `0x55, 0x50, 0x53, 0x31`) | `BPS1` (4 bytes: `0x42, 0x50, 0x53, 0x31`) |
| **Max File Size** | 16 MiB (24-bit offset; 2 MiB standard) | Arbitrary (64-bit Variable-Length Integer) | Arbitrary (64-bit Variable-Length Integer) |
| **File Expansion / Shrink** | Expansion only (zero padding) | Full expansion and shrinking support | Full expansion and shrinking support |
| **Delta Strategy** | Absolute offset overwrites & RLE | Relative offset XOR delta chunks | 4-opcode linear reconstruction |
| **Dictionary Copy** | ❌ None | ❌ None | ✅ `SourceCopy` & `TargetCopy` |
| **Run-Length Encoding** | ✅ IPS RLE records (`0x0000` size) | ❌ Not native (explicit XOR runs) | ✅ `TargetCopy` sliding lookback |
| **Checksum Safeguards** | ❌ None (or non-standard truncate) | ✅ Source, Target, & Patch CRC-32 | ✅ Source, Target, & Patch CRC-32 |
| **Reversibility** | ❌ Destructive (cannot unpatch) | ✅ Fully reversible (XOR symmetry) | ❌ One-way (requires reverse patch) |
| **Metadata Header** | ❌ None | ❌ None | ✅ Variable-length metadata string |

---

## 2. Variable-Length Integer (VLI) Encoding

Both UPS and BPS encode file lengths, offsets, and chunk sizes using a **bijective base-128 variable-length integer** numeration system:
- Lower 7 bits (bits 0–6) carry raw numerical payload.
- Bit 7 (`0x80`) is the **termination flag**:
  - `(byte & 0x80) == 0`: More bytes follow; accumulator adds `shift` and shifts left by 7.
  - `(byte & 0x80) != 0`: Final byte of the integer sequence.
- Bijective adjustment: After extracting lower 7 bits during encoding, if remaining value is non-zero, the value is decremented (`data -= 1`) to eliminate ambiguous duplicate representations (such as redundant leading zero bytes).

### Reference Algorithm

```text
Decoding (Bijective Base-128):
  data = 0
  shift = 1
  loop:
    byte = read_byte()
    data += (byte & 0x7F) * shift
    if (byte & 0x80) != 0:
      return data
    shift <<= 7
    data += shift

Encoding (Bijective Base-128):
  loop:
    byte = data & 0x7F
    data >>= 7
    if data == 0:
      write_byte(0x80 | byte)
      break
    write_byte(byte)
    data -= 1
```

---

## 3. UPS Specification Details

UPS patches are structured into three sections:
1. **Header**: ASCII `UPS1`, followed by `source_size` (VLI) and `target_size` (VLI).
2. **Payload Chunks**: Continuous XOR delta blocks terminating before the final 12-byte footer.
   - Each chunk decodes an `offset_delta` (VLI) specifying unchanged bytes to skip.
   - A stream of non-zero XOR difference bytes is applied: `target[relative++] ^= x`.
   - A single `0x00` byte terminates the XOR sequence and advances `relative` by 1.
3. **Trailer Checksums (12 bytes)**:
   - `0x00..0x04`: 32-bit LE Source CRC-32.
   - `0x04..0x08`: 32-bit LE Target CRC-32.
   - `0x08..0x0C`: 32-bit LE Patch CRC-32 (CRC-32 of all preceding patch bytes).

### Bi-directional XOR Unpatching
Because bitwise XOR is self-inverting (`A ^ B ^ B = A`), applying a UPS patch to the modified ROM with target size set to original source size perfectly restores the pristine input ROM.

---

## 4. BPS Specification Details

BPS patches reconstruct the target ROM sequentially from offset 0 to `target_size` using a linear virtual machine.

### Header & Metadata
- Magic: `BPS1` (`0x42, 0x50, 0x53, 0x31`).
- `source_size` (VLI)
- `target_size` (VLI)
- `metadata_len` (VLI) + `metadata` (`[u8; metadata_len]`).

### Four Action Opcodes
The command byte is packed as `(length - 1) << 2 | opcode`:

1. **`0: SourceRead`**:
   Copies `length` bytes directly from `source[output_offset]` to `target[output_offset]`. Zero payload bytes in patch.
2. **`1: TargetRead`**:
   Reads `length` literal bytes from the patch stream and writes them directly to `target[output_offset]`.
3. **`2: SourceCopy`**:
   Decodes a signed relative offset delta:
   `delta = (offset_data >> 1) * ((offset_data & 1) ? -1 : 1)`.
   Updates `source_relative_offset += delta`, then copies `length` bytes from `source` to `target`.
4. **`3: TargetCopy`**:
   Decodes a signed relative offset delta and updates `target_relative_offset += delta`.
   Copies `length` bytes from already-written target data into the current output position.
   - When pointing to `output_offset - 1`, this opcode functions as hardware-grade **Run-Length Encoding (RLE)**.
   - When pointing to earlier blocks, this opcode functions as a LZ77-style sliding window dictionary copy.

### Footer Checksums
- `source_crc32`: 32-bit LE CRC-32 of source file.
- `target_crc32`: 32-bit LE CRC-32 of target file.
- `patch_crc32`: 32-bit LE CRC-32 of all patch bytes up to the trailer.

---

## 5. CLI Usage

The `gbakit patch` subcommand supports unified creation and application:

### Applying Patches (Auto-Format Detection)
The patch format (`IPS`, `UPS`, or `BPS`) is automatically detected from the file header magic:
```bash
gbakit patch apply <patch> <input_rom.gba> <output_rom.gba>
```

Example output:
```bash
$ gbakit patch apply sword_of_mana_rev.ups vanilla.gba patched.gba
# Verifies patch CRC-32, source CRC-32, applies XOR deltas, and validates target CRC-32
```

If an invalid source ROM is provided to a UPS or BPS patch, `gbakit` rejects the operation with a clear CRC diagnostic:
```text
Error: apply patch patch.bps: BPS source CRC-32 mismatch: expected 0x5B2889A1, found 0x937F01C4
```

### Creating Patches
By default, the format is deduced from the output file extension (`.ips`, `.ups`, `.bps`):
```bash
# Create a BPS patch
gbakit patch create clean.gba modified.gba -o translation.bps

# Create a UPS patch
gbakit patch create clean.gba modified.gba -o fix.ups

# Create an IPS patch
gbakit patch create clean.gba modified.gba -o hack.ips
```

Explicit format override via `--format` / `-f`:
```bash
gbakit patch create clean.gba modified.gba -o custom_diff.bin --format bps
```

Output format summary JSON:
```json
{"format":"bps","orig_bytes":16777216,"modified_bytes":16777216,"patch_bytes":4812}
```

# How to Map a GBA ROM (`gbakit map`)

> **[← Home](Home)** · **[Translation Starter Guide](Translation-Starter-Guide)** · **[Common Data Formats](Common-Data-Formats)** · **[Ghidra GBA Guide](Ghidra-GBA-Guide)**

Map a partially-covered, regional, homebrew, or unindexed GBA ROM into a verified **`formatkit.asset-map.v1`** JSON file — combining `gbakit`'s 149 auto-detected formats with your own curated graphics, text, and `gba.data.schema` table entries.

---

## 1. Check If a Prebuilt Map Already Exists

Before mapping from scratch, check whether your ROM's SHA-256 is already in the public **3,377-ROM corpus**:

```bash
SHA=$(sha256sum game.gba | awk '{print $1}')
curl -fsSL https://jidoughost-tl.github.io/gbakit/data/rom-index.json -o rom-index.json
python3 -c 'import json,sys; print(json.dumps(json.load(open("rom-index.json")).get(sys.argv[1]), indent=2))' "$SHA"
```

If found, download `/data/asset-maps/<slug>.json.gz` (see **[AI Agents & Skills](AI-Agents-and-Skills)**) and use it as your starting point!

---

## 2. Generate an Initial Map (`gbakit map generate --with-code-refs`)

Run `gbakit map generate` to scan the ROM across all **149 registered GBA formats** (BIOS LZ77/Huffman/RLE, 70 studio containers/codecs, 21 audio engines, Mobiclip video, pointer tables, and `0xFF` free space). Pass `--with-code-refs` so `gbakit` also records 4-byte-aligned `0x08xxxxxx` code/data pointer references:

```bash
gbakit map generate game.gba --with-code-refs -o auto.asset-map.json --force --json
```

Render a human-readable Markdown coverage report to see what was detected and where unmapped "dark matter" islands remain:

```bash
gbakit map markdown auto.asset-map.json --rom game.gba -o coverage-report.md --force
```

---

## 3. Discover Unmapped Tables, Graphics & Audio

Run targeted scanners to uncover assets in unmapped regions:

```bash
# 1. Scan Wait State 0 (0x08000000) pointer tables and fixed-stride record tables
gbakit table scan game.gba --kind all --min-entries 8 --json

# 2. Rip candidate BGR555 palettes, 4bpp/8bpp tilesets, tilemaps, and sprites
gbakit gfx rip game.gba -o ripped/ --json

# 3. Scan all 21 supported sound engines (use --all for multi-engine ROMs)
gbakit audio scan game.gba --all --json

# 4. Scan for text pointer tables (built-in charmap or custom .tbl)
gbakit text scan game.gba --table shift-jis --min-entries 10 --json
```

If `table scan` finds an RPG item/monster/unit table (for example, 64 records of 16 bytes at `0x080000`), export a starter `formatkit.schema/1` JSON schema immediately:

```bash
gbakit table export-schema game.gba \
  --offset 0x80000 --count 64 --stride 16 \
  --id item_table -o items.schema.json
```

---

## 4. Write a Curated Asset Map (`curated.map.json`)

Create `curated.map.json` using the valid **`formatkit.asset-map.v1`** schema to record your hand-verified offsets, graphics relations (linking a tilemap to its tileset and palette), or `gba.data.schema` tables:

```json
{
  "schema": "formatkit.asset-map.v1",
  "schema_version": 1,
  "kit": "gbakit",
  "media": {
    "kind": "flat-rom",
    "fingerprint": {}
  },
  "entries": [
    {
      "id": "bg-title-pal",
      "offset": 1570816,
      "size": 512,
      "status": "mapped",
      "format_id": "gfx.gba-palette",
      "mapping": {
        "kind": "palette"
      }
    },
    {
      "id": "bg-title-tiles",
      "offset": 1571328,
      "size": 1536,
      "status": "mapped",
      "format_id": "gfx.gba-4bpp",
      "mapping": {
        "kind": "raw-image",
        "params": { "bpp": 4 },
        "relations": { "palette": "bg-title-pal" }
      }
    },
    {
      "id": "bg-title-map",
      "offset": 1572864,
      "size": 2048,
      "status": "mapped",
      "format_id": "gfx.gba-tilemap",
      "mapping": {
        "kind": "raw-image",
        "params": { "width": 32, "height": 32 },
        "relations": { "tiles": "bg-title-tiles", "palette": "bg-title-pal" }
      }
    },
    {
      "id": "item-names-table",
      "offset": 2359296,
      "size": 1024,
      "status": "mapped",
      "format_id": "gba.data.schema",
      "mapping": {
        "kind": "schema",
        "schema_ref": "item_names_schema"
      }
    }
  ]
}
```

### Status Values

- **`"mapped"`:** Curated, human-verified asset with an explicit `id` and `mapping` (preserved across `--merge` re-runs).
- **`"identified"`:** Auto-detected by `gbakit map generate` (re-scanned on each run).
- **`"opaque"`:** Known non-asset or encrypted/proprietary region you want preserved across `--merge` without speculative scanning.

---

## 5. Non-Destructively Merge & Verify (`--merge` + `map verify`)

Merge `curated.map.json` with `gbakit`'s auto-detector so your `"mapped"` and `"opaque"` entries are preserved alongside every auto-detected extent and free-space region:

```bash
gbakit map generate game.gba \
  --with-code-refs \
  --merge curated.map.json \
  -o merged.asset-map.json \
  --force --json
```

Verify the merged map against the ROM (validates fingerprint, byte bounds, non-overlap invariants, SHA-256 hashes, and test-decodes):

```bash
gbakit map verify game.gba merged.asset-map.json --json
```

A passing `map verify` (exit code `0`) confirms your map is ready for:

- **`gbakit assets extract` / `export` / `replace` / `replace-batch`**
- **Browser Workbench** Tab 2 (**Import Asset Map JSON**)
- **Ghidra 12.1.3** (`ImportGbaAssetMapScript.java` — prevents Ghidra from mis-disassembling graphics, palettes, and audio as ARM/Thumb code!)

---

## Related

- **[Translation Starter Guide](Translation-Starter-Guide)** — use your merged map for `assets tile-usage` and `replace-batch`
- **[Ghidra GBA Guide](Ghidra-GBA-Guide)** — import your `.asset-map.json` into Ghidra 12.1.3
- **[Common Data Formats](Common-Data-Formats)** — all 149 registered GBA format IDs
- **[Browser Workbench Guide](Workbench-Guide)** — preview and edit mapped assets visually in your browser

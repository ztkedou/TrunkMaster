# TrunkMaster-V 1.0.0 — English

**A real native VISE C++ `.asi` plugin for per-vehicle trunk capacity**, targeting GTA VI `1.0.2.1` on Windows x64. It is not a ViceHook plugin: it does not import `ViceHook.dll`, export `hookInstall`, or hide behind a `.vmod`/Luau wrapper.

> Verification level: cross-compiled, statically audited, and exercised by **35 offline mock scenarios / 1,213 assertions**. **No game was launched for this delivery**, and no real save has been tested. In-game boundaries are stated explicitly below.

## 1. Package and installation

The release ZIP extracts to this folder. Nothing in this build process modified a real `mods` directory or published a release.

1. Exit the game completely.
2. Back up your saves and the runner's `plugins` folder (at minimum any previous `TrunkMaster-V.asi/.ini` and other trunk mods).
3. Copy **both** `TrunkMaster-V.asi` and `TrunkMaster-V.ini` into the same folder: the `plugins\` directory next to `vise_core.dll` and `vise-menu.asi` in your VISE runner. The INI is read from the ASI's own module directory.
4. Do not enable Trunk200, Trunk20, Realistic Trunks, or another mod that hooks the same trunk functions. VISE permits one owner per target. If registration is refused, TrunkMaster-V logs it and rolls back instead of stacking writes.
5. Start the game normally. `vise.log` should contain `loaded plugin 'TrunkMaster-V.asi'` and `[就绪/READY] TrunkMaster-V`.
6. If the INI is absent, first load creates a bilingual default template beside the ASI, including commented examples for all 327 catalog vehicles.

## 2. What it does

- Expands the six **genuine** trunk categories to a canonical raw table of **201 slots: 1 non-bag slot + 200 bag slots** per tier. Every 12-byte slot entry is unique and sorted by `slotHash`; the first 21 logical entries preserve the Trunk20-compatible fill order.
- **Every target vehicle defaults to 200 bags** (`default_bags = 200`, including `storage_2`).
- `[Vehicles]` overrides each vehicle independently to **1..200 bags**. A key is a catalog vehicle ID such as `coquette4`, or a `0x`-prefixed 64-bit runtime `modelKey` such as `0x96F79E5E3405B7E9`. The plugin reads the key at `[model+0x60]` and resolves IDs through the embedded 327-row catalog.
- Configured K bags gives `K + 1` logical slots (the extra one is the non-bag slot) and capacity `K`. Examples: `coquette4 = 20` → 21 slots / 20 bags; `akane = 1` → 2 slots / 1 bag; `vectre = 199` → 200 slots / 199 bags.
- **Stored bags are never hidden.** If a trunk's used count exceeds its configured K, effective bags are temporarily `max(K, min(used, 200))` until the surplus is removed. Capacity and all three slot-query/compatibility paths use that same effective count.
- Logs and notices are bilingual. With `notify=1`, a bilingual toast is drawn for 7 seconds through the official VISE HUD draw API; no game native is invoked.

| Real tier | itemHash | categoryHash | Vanilla slots | Published raw slots |
|---|---:|---:|---:|---:|
| `vehicle_trunk_storage_2` | `0x37055C7C` | `0x57BD8300` | 3 (2 bags) | 201 |
| `vehicle_trunk_storage_4` | `0x53511513` | `0x7A36C7FA` | 5 (4 bags) | 201 |
| `vehicle_trunk_storage_6` | `0xD9F82267` | `0x5DB00EED` | 7 (6 bags) | 201 |
| `vehicle_trunk_storage_8` | `0x151E18AE` | `0x40DB5544` | 9 (8 bags) | 201 |
| `vehicle_trunk_storage_10` | `0xC6986959` | `0x402E7771` | 11 (10 bags) | 201 |
| `vehicle_trunk_storage_16` | `0x700FBC49` | `0xDDF4B2FF` | 17 (16 bags) | 201 |

The weapon locker (`0x48958D06` / `0x7A2BBA25`) is excluded. Non-target categories, items, vehicles and null inputs pass through to the original functions. Vehicles without a trunk container (for example motorcycles) are not given one.

## 3. Configuration

The bundled UTF-8 INI accepts LF/CRLF and an optional BOM. All 327 catalog rows are present as **commented examples at 200**, so an untouched file gives every model the default 200. Remove the leading `; ` from a row, or add your own line, to override it.

```ini
[General]
enabled = 1          ; 1=on, 0=off (off installs no hooks and writes no memory)
default_bags = 200   ; 1..200 for models without an override
notify = 1           ; 1=bilingual VISE HUD toast, 0=vise.log only

[Vehicles]
coquette4 = 20                       ; vehicle ID, case-insensitive
0x96F79E5E3405B7E9 = 2               ; same key via 0x64-bit modelKey; last duplicate wins
akane = 1                            ; values below vanilla are honored (2 effective slots)
banshee = 200
; unlisted models use default_bags
```

- Section names, keys, switches and IDs are case-insensitive. Switches accept `1/0/on/off/true/false/yes/no`.
- Bag values are decimal integers `1..200`; `default_bags` has the same range.
- `;` or `#` starts an inline comment. Unknown General keys, unknown vehicles, malformed/out-of-range values are logged bilingually and ignored; they never silently become another value.
- The last duplicate model entry wins. Unknown sections are ignored. Use the explicit `0x` prefix for raw keys; future models absent from the catalog can use their raw key.
- Restart the game after editing for the most predictable behavior. VISE-triggered reload invokes the old module's shutdown rollback, but live reload while storing bags has not been tested in-game.
- Configuration is consumed in memory. No save file is written and the INI is never rewritten after creation.

**Front-trunk (frunk) warning:** `storage_2` is shared by mid-engine frunk cars and ordinary rear-trunk two-bag cars. The earlier Trunk200 build observed on the owner's machine that globally expanding `storage_2` made the `coquette4` (Coquette D10) frunk interaction prompt disappear. This product follows the requested uniform default 200, so **frunks are expanded by default and that regression may recur**. To retain a stock frunk, set that model to its vanilla bag count:

```ini
[Vehicles]
coquette4 = 2   ; Coquette D10, vanilla 2 bags
comet7 = 2      ; Comet S2
thrax = 2       ; Truffade Thrax
```

Other models remain at the default 200.

## 4. Safe rollback and removal

- **Full read-only preflight first.** For all six tiers, verify the live category hash, header, slots pointer, vanilla count/capacity, and every original 12-byte slot against the known vanilla layout. Any mismatch (another trunk mod, wrong build, unreadable pointer) means no raw category is written.
- **Hooks first, transactional publication.** Five native detours are installed with VISE `register_hook`. While raw headers are changed, the `OLD` view serves the verified vanilla tables. Raw fields are written `capacity → slots pointer → count`; a new count is never paired with the old small allocation. Only after all six tiers read back exactly as canonical is `NEW` published atomically.
- **Automatic startup rollback.** A refused `register_hook`, failed preflight, failed raw write or verification mismatch restores touched fields `count → capacity → slots pointer`, reads back and checks original entries, then removes installed hooks with VISE `unregister_hook`. Logs say `startup failed and rolled back` / `已执行回滚`.
- **Normal shutdown rollback.** Pin the `OLD` safe view; restore original pointer/count/capacity for each tier and verify original bytes; then unregister the HUD callback and hooks. Completion is logged as `shutdown complete: hooks=0, raw tables restored and verified`. If a host already removed hooks before invoking the callback (as the VISE documentation describes), `NOT_FOUND` is treated as already gone.
- **Temporarily busy platform.** If `unregister_hook` returns `VISE_ERR_UNAVAILABLE`, raw tables are still restored and the remaining hook stays on the `OLD` safe view until VISE cleans it up. If a rollback write itself fails, the plugin keeps hooks and the `OLD` view over intermediate raw state and logs an error rather than claiming success. Process exit discards all in-process edits.
- **Manual removal:** exit the game, remove `plugins\TrunkMaster-V.asi` (and the INI if no longer wanted), restore any backed-up trunk mod. If an abnormal runtime rollback failed, exiting and restarting without the plugin is the reliable fallback because original category definitions reload from the game image.

**Save safety:** expanded category definitions exist only in process memory. Bags above vanilla depend on the plugin republishing tables at each start/load. Before lowering a limit, setting `enabled=0`, uninstalling or switching mods, retrieve bags above the target count and save normally. Test with a copied save. Persistence, UI scrolling and round-trips beyond 16 bags and for borrowed slot hashes have not been verified in-game; do not claim surplus bags survive without the plugin.

## 5. VISE ABI and honest boundaries

See `docs/RESEARCH_VISE_ABI.md` for source-level evidence.

- Target host: VISE `v0.9.8`, official `sdk/include/vise.h` **ABI 1.10**, 28-slot host vtable. The plugin requires major 1, minor ≥ 1.6 and a host `size` covering `unregister_hook`; it reports its own required `abi_minor = 6`. Startup checks the `"hooks"` capability, `target_image.build == "1.0.2.1"`, and COFF timestamp `0x6AF783D4`.
- Exports: only `vise_plugin_init` and `vise_plugin_shutdown`, using the official `VISE_PLUGIN_ENTRY` / `VISE_PLUGIN_SHUTDOWN` macros. The production ASI is an x64 DLL renamed `.asi`; its export table has exactly those two names. It has no ViceHook exports and imports no ViceHook DLL.
- Native hooks: five calls to official `host->register_hook` with image-relative RVAs, 16-byte `expected` guards, typed detours and `original` outputs. Removal uses `host->unregister_hook`. This is the real ABI 1.6 native hook surface, not a lookalike export.
- **Memory boundary:** VISE 0.9.8's public host vtable has **no generic memory read/write/patch slot**. To change engine category definitions, this trusted in-process native `.asi` uses its own Win32 calls: `VirtualQuery` validates readable pages, and `VirtualProtect` temporarily permits writes to only the six category headers before restoring page protection. This is **plugin-side process memory access**, not a "VISE memory API". Hooks themselves are entirely VISE-managed; TrunkMaster-V does not inline-patch game function entries itself.
- Read-only helpers (category lookup, script-array element setter, trunk-container getter) are also called directly by RVA from native code. No game native is invoked, no script is injected, and there is no `.vmod` package.

### How per-vehicle views work

1. The six raw tables always stay canonical 201.
2. The capacity detour receives the actual vehicle, identifies its tier through trunk container → item → category (or the original classHash default when no container exists), reads the 64-bit model key at `[model+0x60]` plus the container's used count, and computes configured K and effective `E=max(K,min(used,200))`. It records trunk GUID → configured K in a bounded registry and returns original capacity minus `200-E`.
3. Slot functions only receive categoryHash/itemHash, never a vehicle. The `GetInventoryItem` detour therefore remembers `guid[1]` on the calling thread when the game reads a trunk record, the same context mechanism used by the public Realistic Trunks project. `HasSlotCount`, `HasSlotInfo` and `CompatibleSlots` resolve that GUID to configured K and expose only the first `E+1` logical entries, trimming the compatible script array's count to `E+1`. Capacity and slots share the same E.
4. With no GUID context at all, slot queries fall back to `default_bags` (200 by default), never to another vehicle's low override. **Low per-model overrides depend on the normal game call chain going through capacity/item reads first.** That ordering has precedent in the public upstream, but this delivery has exercised it only with synthetic call ordering; it was not traced at every call site in-game. Other threads do not inherit the thread-local context.

## 6. Verified versus unverified

Executed and passing offline:

- **Build:** Zig 0.17.1, `-target x86_64-windows-gnu -std=c++17 -O2 -Wall -Wextra -Werror`; production ASI is 200,704 bytes. A separate fault-injection test variant exists only in `build/` and is not packaged.
- **Static: 64/64 checks.** PE32+ x64 DLL with ASLR/NX/HighEntropyVA; exactly two exports; imports only `KERNEL32.dll` and UCRT api-sets, zero ViceHook imports; vendored official `vise.h` matches the VISE 0.9.8 source SHA-256; canonical layout invariants; bilingual template, defaults and 327-row catalog.
- **Mock: 35/35 scenarios, 1,213 assertions**, detailed in `docs/TEST_REPORT.md`: default 200, bundled INI, independent overrides (1/2/5/17/33/64/120/150/199/200), `default_bags=50`, used-bag preservation, same-thread GUID switching, cross-thread isolation, six byte-exact raw tables, non-target passthrough, Chinese/English HUD text, toast off, old host / missing hooks capability, wrong build, byte-guard mismatch, registration refused at attempts 1/3/4/5, corrupt original slot rejected at preflight, normal shutdown, host-removed-before-callback shutdown, temporarily unavailable unregister, and **fault injection at each of the 18 raw publication writes with full restoration checked**.

Not verified and not implied by mocks:

- Never loaded into a real `vodka.exe` or VISE runner; no in-game confirmation of UI scrolling, actually storing slots 17..200, removing/selling bags, save/reload or coexistence with other mods.
- Not every one of the 327 catalog vehicles is known to have a trunk or belong to these six tiers. The catalog is only an ID → modelKey convenience; raw `0x` keys also work. Without a container, `storage_16` has no original default class branch and remains transparent, matching vanilla behavior.
- The `storage_2` frunk prompt regression is not solved here; the uniform 200 default still carries that risk. Use per-model overrides if affected.
- Actual VISE overlay Chinese glyph coverage was not checked in-game. If glyphs are missing, the English line and bilingual `vise.log` remain available.

## 7. Reproduce from source

```bash
python tools/gen_assets.py --check
python -I tests/run_all.py          # cross-build both ASIs + mock host; run 35 scenarios
python -I tools/verify_artifact.py  # PE imports/exports, template and layout audit
python -I tools/package_release.py  # build release ZIP, bilingual files, checksums
```

Tests load the produced ASI only inside the mock test process. They do not open a game PID or touch a real `mods` folder.

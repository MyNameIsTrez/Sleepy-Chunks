# AGENTS.md: Sleepy Chunks

Instructions and open work for this repository. Read it before touching `control.lua`.

## What this mod is

Sleepy Chunks is a WIP Factorio 2.x mod that is supposed to let a factory chunk stop
updating when its input and output rates are stable. The full design brief is in
`NOTES.md`. In short:

- A chunk with stable throughput goes into light sleep. It is inactive, but keeps an
  invisible loader plus chest on its input and output belts so the mod can sample item
  counts roughly every 60 seconds.
- A chunk that only talks to one already sleeping chunk can deep sleep.
- When the sampled rate drops, the chunk wakes and its neighbours re-evaluate.

`control.lua` is a first prototype. It currently implements none of the above end to
end: no sleeping state, no sampling interval, no neighbour chain. What it does have is
a hidden surface, per-belt "memory cells" (a decider combinator plus render objects) and
two console commands, `/light_sleep <cx> <cy>` and `/awake <cx> <cy>`.

## Current status (verified 2026-12-20 against Factorio 2.1.23)

The mod does not load, and neither command works even after it does load. Do not assume
any part of it works. The specific defects are listed under TODO, and the engine facts
behind them are under Verified engine facts so that nobody has to rediscover them.

- `info.json` says `"factorio_version": "2.0"`, so 2.1 refuses to load it.
- After bumping that, `data.lua` fails because `category` was merged into `categories`.
- The mod is disabled in the player's real `mod-list.json`. Never enable it there and
  never test in the player's real mod directory; see Testing.
- Git history is 23 commits from 2025-10-15 to 2025-10-22, HEAD `46a7e1e cleanup`.

## Repository layout

- `control.lua`: all runtime logic. Every open bug is here.
- `data.lua`: one placeholder recipe, `sleepy-iron-loop`, 4 iron plates in, 4 out, 1 s.
- `info.json`: name, version, description, `factorio_version`, dependencies.
- `NOTES.md`: the design brief and the original mspf measurements. Treat it as the
  specification, not as documentation of current behaviour.
- `README.md`: stub, one heading. Needs a real description once the design settles.
- `LICENSE`: MIT, Sander Bos 2025.

## Environment

- Factorio binary, 2.1.23:
  `~/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/common/Factorio/bin/x64/factorio`
- Changelog, for "when did this API change" questions:
  `.../common/Factorio/data/changelog.txt`
- Machine-readable runtime API and `defines`:
  `.../common/Factorio/doc-html/runtime-api.json`
- This repository lives inside the player's real mod directory. It is a git checkout of
  the mod source, and the same directory is what the game would load if the mod were
  enabled. Keep experiments out of it.

## How to run the game headlessly

Use a scratch mod directory under `~/agent-workspaces/`, never the real one.

```sh
FACTORIO=~/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/common/Factorio/bin/x64/factorio
WS=~/agent-workspaces/sleepychunks-harness
mkdir -p "$WS/mods" "$WS/out"
rsync -a --delete /path/to/SleepyChunks_0.1.0 "$WS/mods/"
"$FACTORIO" --create "$WS/out/test.zip" --mod-directory "$WS/mods"
"$FACTORIO" --benchmark "$WS/out/test.zip" --benchmark-ticks 300 --mod-directory "$WS/mods"
```

Hard-won facts about this loop:

- `--create` calls `on_init` for every enabled mod; the data stage runs there too, so
  data-stage errors surface on `--create`. `--benchmark` does not call `on_init`.
- An `on_init` error leaves a broken or missing zip behind. Delete `out/*.zip` before
  retrying, otherwise a stale save masks the failure.
- `log()` output only shows up from `--create`, and from `--benchmark` as
  `Script @__ModName__/control.lua:<line>:`. For anything that must be inspected, buffer
  into a table in `storage` and flush with `helpers.write_file`.
- `helpers.write_file(path, contents, true)`: the third argument appends. Files land in
  `script-output/`, which for this install is `~/.factorio/script-output/`. If unsure,
  locate it with `find ~ -maxdepth 5 -type d -name script-output`.
- `--benchmark` runs on a copy of the save, so writes made during a benchmark run are
  discarded afterwards. This is good for tests: every run starts from the same state.
- A table captured at file scope before `on_init` is not available to tick handlers,
  because the file scope re-executes on load and re-creates it. Only `storage` survives.
- `--benchmark-ticks N` is wall-clock bounded by the game speed; 300 ticks is fine, 20000
  ticks is slow. Prefer targeted short runs over long ones.
- Kill a hung run by PID, never with a `pgrep -f` pattern that also matches the wrapper.

## Verified engine facts (do not re-derive these)

These were measured on 2.1.23 with throwaway probe mods. Each line is a fact you can rely
on, and each one is a trap if ignored.

### Persistence

- `global` was renamed to `storage` in 2.0.7. `storage` is still the one persistent table
  and it is not deprecated. Storing mod state in `storage` is correct.
- `storage` is populated and restored on load. A value written from `on_init` or any
  event/handler is readable after a load.
- Writing to `storage` from `on_load` is an error: `Detected modifications to the
  'storage' table ... not save/load stable`.
- Functions cannot be stored in `storage`. Saving one is a non-recoverable error.
- A file-scope `local storage = {}` shadows the engine global for the whole chunk. Every
  later `storage.x = ...` then writes to the local, and all of it is discarded on load.
- Render objects persist across save/load, and `rendering.get_all_objects()` lists them
  after loading. Unlike tables, they are not lost, so unsaved IDs become orphans.

### Entity control

- `LuaEntity::active` is read only since 2.1.7. Writing it errors with
  `LuaEntity::active is read only.` Use `disabled_by_script` instead.
- `disabled_by_script` is writable on every entity, but `active` only reflects it for
  updatable entities. `is_updatable` is false for transport-belt, splitter,
  underground-belt, decider-combinator and arithmetic-combinator; true for inserter,
  furnace, assembling-machine and lab.
- Consequently `disabled_by_script` freezes a furnace (crafting progress stalls) and an
  inserter, but a belt with `disabled_by_script = true` keeps moving items. Belts cannot
  be frozen from script this way.
- `LuaEntity::is_freezable` is read only and there is no write. The engine's own freeze
  path is not exposed to mods.

### Belts and circuits

- Belts created with `create_entity` do not auto-connect to each other unless they are
  placed as a proper line; `belt_neighbours` reports what the engine actually connected.
  A lone belt has `inputs` and `outputs` nil and never moves items.
- `read_contents_mode` is a plain number enum:
  `defines.control_behavior.transport_belt.content_read_mode = {pulse=0, hold=1,
  entire_belt_hold=2}`. The default is `pulse`, which only reports on the tick an item
  enters the tile.
- `belt.get_signals(defines.wire_connector_id.circuit_red)` reads the circuit network on
  the belt's own tile. With a belt's own `read_contents` on and an item on that tile it
  reports `{item=N}` continuously in `hold` and `entire_belt_hold`, and only on the
  entry tick in `pulse`. With no network connection it returns nil.
- `get_signals` reports the shared network contents of the whole connected network, not
  one belt's contribution. Two belts on the same wire see each other.
- Old-style decider parameters (`{comparator=, output_signal=}`) are still accepted and
  normalized into `conditions`/`outputs`. The mod's pair normalises to condition
  `signal-everything = 0`, output `signal-everything`, `copy_count_from_input = true`.
- That pair is not a latch. With a self-loop and a constant source of 5, the output grew
  by 5 per tick (5, 10, 15, ... 40) and then froze at 35 when the source was destroyed.
  It never decays and never resets, so it is an accumulator, not a memory cell.
- A real sticky latch needs the condition to read the combinator's own output signal and
  `copy_count_from_input = false`. Measured with condition `signal-B > 0`, output
  `signal-B = 1`, `copy_count_from_input = false`, self-loop: the value survived 60 ticks
  after the kick source was destroyed.
- With a belt's `read_contents` as the source and an item parked on the tile, the mod-style
  cell output equalled the tile contents exactly (1). In the configuration the mod builds,
  the cell reproduces the belt's own reading and adds nothing.
- Entity positions snap to the tile grid of the entity. A decider combinator is 1x2, so
  `{x=0,y=0}` becomes `{0.5,0}` and `{210.5,210.5}` becomes `{210.5,211}`. Multiple
  entities created at the same position stack in one tile without error and keep distinct
  unit numbers; they are not merged into one entity.
- Combining entities at one tile is legal but unselectable and undebuggable.
- Since 2.0.72, decider, arithmetic and selector combinators are primary energy consumers
  (changelog 2.0.72). An unpowered combinator has
  `status = defines.entity_status.no_power` (60), `active = false`, and its output
  connector yields nil, so it silently produces nothing.
- A `big-electric-pole` has a 4x4 tile supply area, about 2 tiles from its centre.
  Measured along one row: deciders at dx 0, 1 and 2 were powered (status 1), dx 3 and out
  were `no_power`. Wire reach is much larger than supply reach, so wiring across surfaces
  works while a combinator far from any pole does not.
- Consequence for this mod: the pole, the energy interface and every cell combinator all
  sit on the single tile `{0.5,0}`, so every cell is inside the pole's supply area and
  works by accident. Spread the cells out and they go dead unless each stays powered.

### Combinator plumbing (the incantations that actually work)

These cost several failed runs each. Copy them instead of rediscovering them.

- A constant combinator has one section by default: `get_section(1)` returns it and
  `sections_count` is 1. Call these with a dot, not a colon: `ccb.get_section(1)`, not
  `ccb:get_section(1)` (a colon passes `self` and errors with
  `Arguments count error for 'get_section': Expected 1 argument but 2 were given`).
- `LuaLogisticSection::set_slot` takes the slot index first and the filter second:
  `sec.set_slot(1, {value={type="virtual", name="signal-A", quality="normal"}, min=5})`.
  The generated docs list the parameters the other way round; the runtime rejects that
  order with `'slot_index': real number expected got table`. Same dot-not-colon rule.
- A constant combinator exposes its output on the `circuit_red` / `circuit_green`
  connector ids, not on `combinator_output_red`. Asking for
  `get_wire_connector(combinator_output_red, false)` on a constant combinator returns nil,
  while a decider combinator does have `combinator_output_red`.
- Every `get_wire_connector` call needs `create_if_missing = true` as the second argument
  when the entity may not have that connector yet, otherwise the call returns nil and the
  next `connect_to` raises on nil.
- `connect_to(target, create_wire, origin)`: `origin = defines.wire_origin.player` wires
  are visible and player-editable, `defines.wire_origin.script` wires are not. Both work
  across surfaces.
- Reading a combinator's output with `get_signals(connector_id)` only reports a value if
  that connector has a wire attached. An unwired output connector returns nil even when
  the combinator is computing. Wire it to something, or read the network from the other
  end.
- Power supply is geometric, not force gated. A player-force pole and energy interface
  powered neutral-force and `TestForce` deciders placed in its supply area (status 1 at
  dx 1 and 2, `no_power` at dx 3), and a neutral pole powered a player-force decider on
  the same tile. Only distance mattered in these probes. Do not build a design that
  relies on cross-force supply at the edge of the area; re-measure if it matters.
- `LuaEntityPrototype` has no `supply_area_distance`. `LuaEntity.electric_network_id` is
  readable on every entity and returns nil for entities with no power connection (a
  transport belt returned nil, a powered decider returned 1), so it is a safe "is this
  thing on a live network" probe. Measure supply reach by placing consumers and reading
  `status`.

### Rendering

- `rendering.draw_sprite{sprite="item/iron-plate"}` and
  `rendering.draw_sprite{sprite="virtual-signal/signal-A"}` both work.
- Virtual signal names are capitalised (`signal-A`, not `signal-a`).
- Render objects survive save/load and are listed by `rendering.get_all_objects()`.

### Data stage

- `category` and `additional_categories` on a recipe were merged into a `categories`
  table. Using `category` on 2.1 errors: `'category' and 'additional_categories' got
  merged into 'categories' table`.
- `subgroup = "raw-material"` is a valid existing item subgroup, from base
  `item-groups.lua`. That line is not a bug.
- `defines.inventory.furnace_source` no longer exists. Use `crafter_input`, `fuel` and
  `crafter_output`.
- `helpers` and `prototypes` exist in the control stage. `LuaEntityPrototype` has no
  `is_updatable`; use the runtime entity for that.

## TODO

Ordered so that each item unblocks the next. The first two are the difference between
"nothing runs" and "something runs".

### P0: make it load

1. `info.json`: set `factorio_version` to `"2.1"` and update the `base` dependency to a
   2.1 version. Rewrite `description` to describe Sleepy Chunks, not the placeholder
   recipe.
2. `data.lua`: replace `category = "crafting"` with `categories = {"crafting"}`, or delete
   the recipe entirely. It is a free 4-for-4 iron loop and exists only to prove the data
   stage loads. Decide whether it stays as a debug item.

### P0: fix the two commands

3. `wake_chunk_entities` (line 169): `e.active = active` throws for the first entity.
   Use `e.disabled_by_script`, and accept that belts, splitters, underground belts and
   combinators will not stop. Do not wrap it in `pcall` to hide the limitation; see the
   mechanism decision below.
4. `classify_chunk_edge_belt` (line 187) returns `nil` for a corner belt whose
   north/south neighbour is missing, even when its east/west neighbour is a valid
   partner. Example: belt at `{0.5,0.5}` facing east with only an east neighbour
   classifies as `edge-no-neighbor` instead of `outgoing`. This is the `TODO` on line
   193. Check both axes, decide which flow wins if both match (they should be
   consistent, otherwise refuse to classify), and add tests for all four corners.
5. Neighbour lookup uses `find_entities_filtered{position=...}` and takes `[1]`. A
   diagonal belt is never found (fine, belts cannot feed diagonally), but a shared tile
   with several entities gives an arbitrary pick, and splitters and underground belts on
   the boundary are not matched at all. Decide the supported entity set explicitly.

### P0: persistence

6. Delete `local storage = {}` from line 9. It shadows the engine global, so
   `storage.channels` and `storage.transceivers` are recreated empty on every load and
   everything `create_hidden_source` registers is lost.
7. Move `drawn_rectangles`, `memory_cells`, `belt_ui`, `chunk_rectangles` and
   `chunk_memory_cells` (lines 5 to 7 and 222 to 223) into `storage`. Store entity unit
   numbers and render object IDs, not live Lua objects, then resolve them on demand with
   `game.get_entity_by_unit_number` and `rendering.get_object_by_id`. Entities and render
   objects both survive loads; the tables do not.
8. Adopt orphans on load: render objects drawn before a reload are still there and
   currently cannot be destroyed, so they accumulate forever. Either store
   `rendering.get_object_by_id` IDs in `storage` and keep them across loads, or tag every
   object with `rendering.draw_*{..., only_visible_in_editor=false}` plus an ownership
   check, and clean up unknown ones in `on_configuration_changed`.

### P0: stop making things worse every tick

9. `script.on_nth_tick(1, update_memory_cell_display)` (line 294) destroys and recreates
   two render objects per signal per cell per tick. A mod about saving UPS cannot spend
   its time allocating render objects 60 times per second. Redraw only when the sampled
   value changes, and run the sample on `on_nth_tick(30)` or `(60)` behind a
   `DEBUG_MODE`/setting gate. `DEBUG_MODE` currently gates only `log()`.
10. The display is also not showing throughput. It shows the contents of one belt tile
    (typically a constant number on a full belt), prefixed `+`/`-` by flow. The design
    wants a rate per sampling interval from the loader plus chest sampler. Either label
    it honestly as "items on tile" or replace it with the real sampler. Set
    `read_contents_mode = entire_belt_hold` if a stable per-tile value is wanted.

### P1: the mechanism decision

11. Decide how a sleeping chunk actually stops updating, before writing more code. Belts
    cannot be frozen with `disabled_by_script`, and the engine freeze is not mod
    accessible. The realistic options are (a) remove or teleport-out entities and rebuild
    them on wake, (b) drive belt `circuit_enable_disable` with a false condition, which
    stops movement but keeps the entity updating, or (c) restrict sleeping to chunks whose
    throughput is carried by inserters, furnaces and assemblers, which
    `disabled_by_script` does stop. Measure mspf for each before choosing. The
    `NOTES.md` numbers (16k chunks 46 mspf, all entities inactive 1.2 mspf, all destroyed
    0.6 mspf) came from the editor, not from script, so they do not prove that (b) or (c)
    reaches 1.2.
12. Implement the sampler the design describes: invisible loader plus chest on each
    boundary belt, read and clear the chest every N seconds, compare against the stored
    rate, wake on significant change, propagate to neighbours.

### P1: hidden combinator apparatus

13. Every memory cell creates its combinator at `hidden_pos = {x=0, y=0}` (line 92),
    which snaps to `{0.5,0}`. All of them stack in one tile. Give each cell a distinct
    position on the hidden surface (grid by index) so the result is debuggable, or drop
    the combinator completely.
14. The pole and energy interface at `{0,0}` (lines 44 and 45) sit on the same tile as
    every cell combinator, which is the only reason the cells ever work: combinators
    consume power and are dead without a pole in range. Keep them, but move them
    deliberately, and give each cell a position inside a known supply area. If cells are
    spread out, each cluster needs its own pole and source.
15. The cell combinator does not latch and is not a memory cell. Its normalised
    parameters are condition `signal-everything = 0` with
    `copy_count_from_input = true`, so the self-loop re-adds its own output every tick.
    With a constant source of 5 the output grew by 5 per tick (5, 10, ... 40) and then
    froze at 35 when the source was destroyed, which is an accumulator that can never be
    reset. A real latch needs the condition on the combinator's own output signal and
    `copy_count_from_input = false`; that version held a value for 60 ticks with the
    source gone. Whatever the cell is for, decide it explicitly: a rate sampler that is
    read and cleared on a schedule, or a sticky latch that is explicitly reset.
16. `update_memory_cell_display` never reads the combinator; it calls
    `belt.get_signals` directly. `storage.transceivers` is written and never read. Either
    the combinator is the source of truth and the display reads it, or the whole
    combinator layer goes. Do not keep both. Measured: with a belt item on the tile, the
    cell output equalled the tile contents exactly, so today the whole hidden surface adds
    nothing to what the display already reads.
17. `/awake` destroys combinators but leaves `memory_cells`, `storage.transceivers`,
    `belt_ui` render objects and the belt's `read_contents` flag behind. A destroyed belt
    leaves its combinator and render objects orphaned. Make teardown total, and add an
    `on_entity_died`/`on_script_trigger_effect` cleanup path for belts that disappear
    while a cell exists.

### P2: polish

18. `README.md` is a stub. Once the mechanism is settled, describe what the mod does and
    how to use the commands.
19. The player-facing surface is two console commands that require chunk coordinates.
    Consider a selection-tool or a hotkey so a player can click a chunk, and a settings
    page for the sampling interval and the "max chunks recalibrating at once" limit from
    `NOTES.md`.
20. `log()` calls `game.print` per event. Route debug output to a rate-limited channel or
    a `settings.global` toggle before this is used on a real factory.

## Testing: agent-written in-game Lua tests

The plan is that agents write in-game Lua tests for every edge case above, so that this
list stops being folklore. Nothing exists yet; this section is the contract for building
it.

### Shape

- Tests live in `tests/` in this repository, as a separate mod, for example
  `tests/SleepyChunksTests_0.1.0/`, depending on `SleepyChunks`. It is not shipped, never
  zipped into the release and never enabled in the player's real mod list.
- `tests/run.sh` copies `SleepyChunks_0.1.0` and the test mod into a fresh
  `~/agent-workspaces/sleepychunks-harness/mods/`, deletes stale `out/*.zip` and stale
  logs, runs `--create` then `--benchmark`, and exits non-zero if any line starts with
  `FAIL`. Print `PASS`/`FAIL` counts either way.
- Test output goes to one file per run, `script-output/sleepychunks-tests-<label>.log`,
  written with `helpers.write_file(..., true)` from the last test tick. Delete it before
  each run so appends cannot mix runs.
- Assertions are plain Lua, no framework:

```lua
local results = {}
local function check(name, cond, detail)
    results[#results + 1] = (cond and "PASS " or "FAIL ") .. name ..
        (detail and (" :: " .. tostring(detail)) or "")
end
```

- The test mod runs a tick-driven state machine: `on_init` builds the fixture world,
  `on_nth_tick` advances a phase counter, and the final phase flushes the log. Do not try
  to run everything in `on_init`; some behaviour needs ticks (belt movement, crafting
  progress, circuit propagation).
- Call the mod's logic through a stable API, not through console commands, because
  commands cannot be invoked headlessly. Add `remote.add_interface("sleepychunks", {...})`
  to the mod exposing at least `light_sleep(surface_index, cx, cy)`,
  `awake(surface_index, cx, cy)` and `dump_state()`, and have the commands call the same
  functions. That interface is also the contract the tests assert on, so it is worth
  designing deliberately.

### Required case list

Cover at least these, one `check` per assertion, named after the behaviour:

1. Loads on the current Factorio version: the mod's `info.json` version, the data stage,
   and `game.active_mods` containing `SleepyChunks`.
2. No storage shadowing: after a reload, a marker written in `on_init` via the mod's own
   state helper is still present, and the mod's state table is the engine `storage`.
3. Persistence of every collection: `memory_cells`, per-chunk cells, `belt_ui` IDs and
   `transceivers` survive `--create` then `--benchmark` (which is a load).
4. Orphan cleanup: render objects from a previous run are adopted or destroyed, count
   does not grow across two loads.
5. `classify_chunk_edge_belt` table test: interior tile, each of the four edges in both
   directions, `x.5` tile-centre coordinates, negative coordinates, all four corners with
   both neighbours present, all four corners with only the tangential neighbour, and a
   belt whose neighbour faces away. Cover splitter and underground belt on the boundary
   once the supported set is decided.
6. Freeze semantics: furnace crafting progress and inserter activity freeze under
   `disabled_by_script`, and belt item positions keep advancing (this is the documented
   limitation, so assert it explicitly so a future engine change is noticed).
7. One wire per cell: two belts with cells get distinct combinators, distinct unit
   numbers and do not see each other's signals.
8. Display cost bound: over 120 ticks with a cell present, the number of render objects
   stays constant after the first sample, and never scales with ticks.
9. Signal sampling: with `entire_belt_hold` and an item on the sensor tile, the reading is
   stable across ticks; with `pulse`, it appears only on the entry tick. Assert both, so
   the mode choice is pinned.
10. Teardown: after `/awake` (through the remote interface), the combinator, its render
    objects, its `transceivers` entry, the `memory_cells` entry and the belt's
    `read_contents` are all gone; a destroyed belt leaves nothing behind.
11. Combinator power: a cell combinator with no pole in range has status
    `no_power` (60), `active` false and nil output; a pole plus a charged energy interface
    on the same tile makes it status 1 and it produces output. Then place cells one per
    tile out to dx 0..4 and assert the boundary matches the 4x4 supply area (powered at 0,
    1, 2; unpowered at 3 and 4). This pins down the constraint on spreading cells out.
12. Cell arithmetic: assert what the cell actually does. With the mod's parameters it
    accumulates rather than latches (constant 5 gives 5, 10, 15, ... and freezes when the
    source goes), and a real latch needs the condition on its own output signal with
    `copy_count_from_input = false`. Whichever the mod chooses, the test should pin the
    chosen numeric behaviour, not just "a signal appeared".
13. Rate detection (after the sampler exists): stable input keeps the chunk asleep, a
    halved input wakes it, and the wake propagates to the next chunk in the chain.

### Rules

- Never point `--mod-directory` at the real mods directory, and never enable the mod in
  `mod-list.json`. The player's saves are in use.
- Every test must be deterministic. No randomness unless the seed is fixed, no reliance
  on map generation beyond a forced chunk around the fixture area
  (`request_to_generate_chunks` then `force_generate_chunk_requests`).
- Place fixtures at fixed coordinates on `game.surfaces[1]`, far from origin, and clean up
  between phases if a phase needs an empty area.
- A test that fails because the feature is unimplemented should say so in its name, for
  example `SKIP sampler not implemented`. Do not silently pass on `nil`.
- Keep a run under a minute. Split slow scenarios into separate small runs with labels
  rather than one long benchmark.

## Style

- No em-dashes anywhere, in code, comments, docs or commit messages. Rewrite the
  sentence.
- Match the existing four-space Lua indentation and `local function` style.
- Factorio API names are the source of truth; when unsure, query
  `doc-html/runtime-api.json` and grep `data/changelog.txt` for the version a behaviour
  changed, instead of relying on memory.

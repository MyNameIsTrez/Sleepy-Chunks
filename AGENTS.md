# AGENTS.md: Sleepy Chunks

Instructions and open work for this repository. Read Design direction before writing any
new code, and before touching `control.lua`.

## What this mod is

Sleepy Chunks is a WIP Factorio 2.x mod that turns a purpose-built belt megabase into a
rate model, and materialises the real factory only where the player is looking. The
original design brief was removed from the tree on 2026-12-20; its text and the mspf
measurements are preserved in git history at commit `46a7e1e`. The architecture has since
moved from freezing entities to a model plus viewport renderer. In short:

- Most chunks are parked: their entities do not exist, and the mod holds a rate and a
  snapshot. This is deep sleep, and it costs almost nothing in UPS.
- Boundary chunks are tracked: still no entities, but their item flow is validated
  against a buffer. This is light sleep.
- The viewport plus a margin is materialised: the real entities exist only there.
- A change at any boundary invalidates the model downstream, and backpressure invalidates
  it upstream, so the factory still behaves like a factory rather than a movie.

`control.lua` is a first prototype from before this architecture. It implements none of
the above end to end. What it does have is a hidden surface, per-belt "memory cells" (a
decider combinator plus render objects) and two console commands,
`/light_sleep <cx> <cy>` and `/awake <cx> <cy>`.

## Design direction

This is the current architecture, decided 2026-12-20. It supersedes the original mechanism
discussion (the intent to freeze entities in place). Read it as the target, and treat the
prototype code as evidence about the engine rather than as a starting point.

### Origin and numbers

The project started from the idea that a chunk with stable throughput could stop
updating, with light sleep keeping loader and chest I/O at the boundary and deep sleep
free. The measurements that motivated it were made in the editor on 2026-10-22:

- 16k factory chunks ran at 46 mspf.
- Destroying the 128k infinity chests did not lower the mspf.
- Marking all entities inactive brought it to 1.2 mspf.
- Destroying all entities brought it to 0.6 mspf.

Those numbers came from the editor, not from script, and the editor can set `active`
while a mod cannot. They are the reason parking, rather than freezing, is the mechanism:
parking reproduces the 0.6 mspf case with a mod-accessible API.

### Supported bases

The mod only has to work on vanilla bases that are built for it: a belt megabase with
perfect ratios and infinite ore, no trains, no logistic bots, no biters, no spoilage, and
no Space Age planets. Trains and other transports are a later phase. Do not spend effort
making arbitrary factories sleep. Fail loudly and refuse to park a chunk that does not
qualify.

### Three states

Model chunks in one of three states, and never conflate them:

1. Parked. No entities on the map. Upstream and downstream rates are known and
   consistent. Costs nothing per tick. This is deep sleep.
2. Tracked. No entities on the map, but the chunk owns one or more metered boundaries
   with a real buffer. The mod compares the buffer against the model each interval. This
   is light sleep, and it is the only place the model can be proven wrong.
3. Materialised. Entities exist, because the viewport is on the chunk. This is the real
   simulation, and it is the only thing that costs UPS.

The ripple moves chunks between parked and tracked. Only the viewport moves a chunk
between tracked or parked and materialised. That separation is why a full-model ripple
can run to completion without touching a single entity.

### The buffer is the control signal

Do not trigger on throughput. Trigger on buffer occupancy. A boundary chest is the running
integral of the model's error: if the model overproduces the chest fills, and if it
underproduces the chest drains. Occupancy is cheap to read (`get_item_count`, `get_contents`,
`is_full`) and it is exactly the quantity that matters. A deviation the buffer can absorb
is not an error, and occupancy knows that while a 60 second rate average does not.

Threshold: wake when `|observed - expected|` exceeds `max(absolute_floor, 1 percent of
expected)`, with the floor scaled by line capacity, and debounce over two intervals so
churn does not cause a wake storm.

### The ripple

Invalidation runs as a worklist with a convergence check, not a topological sweep, because
the model contains cycles (oil cracking, anything with feedback). Propagate both
directions: a supply drop runs downstream, a sink stall runs upstream. Persist the worklist
in `storage` so a save or load mid-ripple cannot leave the model half-invalidated.

Cap materialisation, never waking. Moving a chunk between parked and tracked is pure Lua
arithmetic and costs microseconds; even a million chunks is a few milliseconds spread over
ticks. Capping the ripple would cap correctness and let the model silently diverge, which
is the cheat this mod exists to avoid. The frame budget belongs to respawn, not to
invalidation.

### Materialisation and culling

- Respawning is viewport driven. Poll `player.position` and `player.physical_position`
  (remote view), and materialise a ring ahead of the camera rather than exactly at its
  edge. Spread entity creation across ticks with an explicit budget.
- Sleeping chunks still cost memory and save size, one parked copy each. UPS scales with
  the viewport, RAM and load time still scale with the whole factory. Measure the memory
  wall early; at the target scale it may arrive before the UPS wall.
- Faking the labs is in scope: `LuaForce::research_progress` is writable, so research can
  advance from the modelled science rate.

### What keeps it a factory and not a cheat

The claim to defend, and to put in the README, is this: the model wakes when its inputs
change, and every boundary is validated against real ticked items. It is not "the physical
factory produces the model's numbers everywhere". The physical factory exists where the
player looks, and the buffers tie the two together. State the guarantee precisely; do not
claim real items everywhere.

Under a perfect-ratio infinite-ore base the ripple almost never fires, because nothing
external disturbs the model. That is fine. Build the ripple after the model and the record
attempt, not before. Its real value is that every ripple is a live test that the assumed
rates still match real ticks after a load, a settings change, or a player edit.

### Build order

The order is deliberate, because each step decides whether the next is possible. Do not
start the model before the probes come back.

1. Probe parking: clone fidelity, inert-while-parked, respawn cost. See P1 item 11.
2. Make the prototype load, then delete the combinator layer and the leaked state. The
   prototype is evidence, not a foundation.
3. Build the model and the boundary meter on one hand-built chain.
4. Build the viewport materialiser.
5. Only then attempt the record base, and only then add the ripple.

Parked copies still cost memory and save size. UPS scales with the viewport, but RAM and
load time scale with the whole factory, so measure the memory wall early. At the target
scale it may arrive before the UPS wall.

Known consequences that need a policy before release, not before prototyping:

- A parked chunk leaves the power grid, and it has no entities to click, deconstruct or
  blueprint. Editing is TODO item 20.
- The vanilla production graph will not reflect a parked factory, because the per-minute
  flow series has no setter.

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

### Scripting surface for parking

These were read from `doc-html/runtime-api.json` on 2.1.23, not probed. Treat the first
three as facts about the API and the rest as questions to confirm in game.

- `LuaSurface::create_entities_from_blueprint_string` only works in simulations.
  Blueprint stamping is not available for respawn in a normal save.
- `clone_entities` and `clone_area` exist and clone in dependency order (rails before
  signals). `clone_area` can also clear the destination entities.
- `LuaForce::research_progress` is read/write, so faked research is possible.
- `LuaFlowStatistics` has `set_input_count`, `set_output_count` and `set_storage_count`,
  but the per-minute flow series that the production graph draws has no setter. The
  production tab will not reflect a parked factory.
- `LuaPlayer` exposes `position`, `physical_position` (remote view) and `zoom`, which is
  what a viewport materialiser needs.
- `LuaEntity` exposes writable `crafting_progress`, writable fluid methods
  (`set_fluid`, `insert_fluid`, `clear_fluids`), belt `insert_at`, and inserter
  `held_stack`, so a hand-written serializer is feasible if cloning loses state.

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

Items 9 and 10 describe work that item 13 deletes along with the rest of the combinator
layer. They are recorded so the defects are not lost, but if item 13 lands first, do not
fix these. The rule that survives is the one that matters: never draw or destroy render
objects on a per-tick schedule.

9. `script.on_nth_tick(1, update_memory_cell_display)` (line 294) destroys and recreates
   two render objects per signal per cell per tick. A mod about saving UPS cannot spend
   its time allocating render objects 60 times per second.
10. The display is also not showing throughput. It shows the contents of one belt tile
    (typically a constant number on a full belt), prefixed `+`/`-` by flow, so it reports
    occupancy rather than rate.

### P1: decide the materialisation mechanism by probing

11. The mechanism is decided in principle: parked chunks (no entities) plus viewport
    respawn, not frozen entities. Belts cannot be frozen with `disabled_by_script`, and
    the engine freeze is not mod accessible, so freezing is not an option. What is still
    open is how exact and how fast parking can be. Probe these in this order before
    building the model on them: (a) does `clone_area` / `clone_entities` preserve
    inventories, belt contents, fluidbox contents, crafting progress and circuit wires;
    (b) does a clone parked in an ungenerated chunk tick at all, and does it survive a
    save and load; (c) how many entities can be created or cloned per tick before the
    frame hitches. Each answer decides whether parking is exact or needs a hand-written
    serializer.
12. Implement the boundary meter every tracked chunk needs: a real buffer inventory plus
    the invisible loader that fills it, sampled each interval. Compare buffer occupancy
    against the model, not a rate average, and wake on the threshold in Design direction.
    Replaces the current per-belt memory cell entirely.

### P1: delete the legacy combinator apparatus

13. The hidden surface, the per-belt decider combinators, the pole and energy interface,
    `memory_cells`, `transceivers`, `belt_ui` and the render objects all exist to sample
    one belt tile. The new design replaces them with a buffer inventory and a number in
    `storage`, so none of it is needed. Delete the layer rather than fixing it. The facts
    that it taught are recorded under Verified engine facts, including that the cell is
    an accumulator rather than a latch and that every combinator must stay inside the
    pole's supply area. Keep only the boundary classification helper, which the model
    still needs to find the metered edges.

### P1: the model

14. Build the chunk graph and the rate model, independent of entities. Nodes are chunks
    with per-item input and output rates, edges are metered boundaries. Detect cycles and
    refuse to park a component that has one until it is modelled explicitly. Keep the
    model in `storage` as plain numbers keyed by chunk position.
15. Implement the invalidation ripple as a persisted worklist with a fixed point, both
    directions, and no cap on how many chunks it walks. Cap materialisation instead.
16. Implement the viewport materialiser: compute the materialised set from
    `player.position` and `player.physical_position` plus a margin, diff it against the
    current set each tick, and clone or create on entry and destroy or park on exit
    within a per-tick budget.

### P2: polish

17. `README.md` is a stub. Write the guarantee stated in Design direction, what the mod
    requires of a base, and how to use the commands.
18. The player-facing surface is two console commands that require chunk coordinates.
    Consider a selection-tool or a hotkey so a player can click a chunk, and a settings
    page for the sampling interval and the maximum number of chunks materialised at once.
19. `log()` calls `game.print` per event. Route debug output to a rate-limited channel or
    a `settings.global` toggle before this is used on a real factory.
20. Decide the editing policy for parked chunks: waking on any edit, a materialise-for-
    editing tool, or modelling deconstruction directly. Without one, players cannot
    modify a factory they cannot see.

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
  to the mod exposing at least `get_chunk_state(surface_index, cx, cy)`,
  `park(surface_index, cx, cy)`, `track(surface_index, cx, cy)`,
  `materialise(surface_index, cx, cy)`, `materialised_set(surface_index)`,
  `invalidate(surface_index, cx, cy, reason)` and `dump_state()`, and have the commands
  call the same functions. That interface is also the contract the tests assert on, so it
  is worth designing deliberately. Keep it free of side effects that depend on the player
  being present, so a headless run can drive it.

### Required case list

Cover at least these, one `check` per assertion, named after the behaviour. Cases 1 to 6
hold for any implementation. Cases 7 to 15 are the architecture and are the ones that
decide whether the mod is honest.

1. Loads on the current Factorio version: the mod's `info.json` version, the data stage,
   and `game.active_mods` containing `SleepyChunks`.
2. No storage shadowing: after a reload, a marker written in `on_init` via the mod's own
   state helper is still present, and the mod's state table is the engine `storage`.
3. Persistence of the model: chunk states, boundary rates, the parked snapshot index and
   the invalidation worklist survive `--create` then `--benchmark` (which is a load).
4. Orphan cleanup: parked entities and state entries from a previous run are adopted or
   destroyed, and the count does not grow across two loads.
5. `classify_chunk_edge_belt` table test: interior tile, each of the four edges in both
   directions, `x.5` tile-centre coordinates, negative coordinates, all four corners with
   both neighbours present, all four corners with only the tangential neighbour, and a
   belt whose neighbour faces away. Cover splitter and underground belt on the boundary
   once the supported set is decided.
6. Freeze semantics, as a pinned engine fact: furnace crafting progress and inserter
   activity freeze under `disabled_by_script`, and belt item positions keep advancing.
   This is the documented limitation that forces parking, so assert it explicitly so a
   future engine change is noticed.
7. Snapshot fidelity: build a chunk with belt items, a furnace mid-craft, a tank holding
   fluid and a wired combinator. Clone it, destroy the original, clone it back, and diff
   every field. Any field the clone loses must be named in a `FAIL` or restored by the
   serializer; do not let it pass silently.
8. Parked clone is inert and durable: a clone placed in an ungenerated chunk does not
   advance its `crafting_progress` across 120 ticks, and still exists after a reload.
9. Materialisation budget: a chunk entering the viewport is fully materialised within the
   configured entity budget, the same final state is produced whether the budget drains
   in one tick or several, and a chunk leaving the viewport is parked with its snapshot
   intact.
10. Occupancy control: a tracked boundary whose buffer stays inside its band keeps the
    chunk parked; filling or draining the buffer far past the band invalidates the chunk
    and its downstream neighbour; two intervals of small noise do not.
11. Ripple: a supply drop invalidates the chain downstream, a blocked sink invalidates the
    chain upstream, a modelled cycle converges instead of looping, and the worklist
    resumes correctly after a reload.
12. Model conservation: over many samples, items entering a boundary queue equal items
    leaving it times the conversion ratio, with none created or destroyed by the mod.
13. Faked science: with the model reporting a rate, `research_progress` advances at that
    rate and a technology completes with no physical labs present.
14. Refusal: a chunk containing a train stop, a logistic chest or an unmodelled fluid is
    refused with a clear message rather than parked, and the refusal is reversible.
15. Editing a parked chunk: whatever policy is chosen in TODO item 20, assert it, because
    the player must be able to modify a factory they cannot see.

### Rules

- Never point `--mod-directory` at the real mods directory, and never enable the mod in
  `mod-list.json`. The player's saves are in use.
- Every test must be deterministic. No randomness unless the seed is fixed, no reliance
  on map generation beyond a forced chunk around the fixture area
  (`request_to_generate_chunks` then `force_generate_chunk_requests`).
- Place fixtures at fixed coordinates on `game.surfaces[1]`, far from origin, and clean up
  between phases if a phase needs an empty area.
- A test that fails because the feature is unimplemented should say so in its name, for
  example `SKIP ripple not implemented`. Do not silently pass on `nil`.
- Keep a run under a minute. Split slow scenarios into separate small runs with labels
  rather than one long benchmark.
- A test that asserts an engine fact (such as freeze semantics) is a canary. If it starts
  failing after a Factorio update, re-probe the fact and update the documents instead of
  deleting the test.

## Style

- No em-dashes anywhere, in code, comments, docs or commit messages. Rewrite the
  sentence.
- Match the existing four-space Lua indentation and `local function` style.
- Factorio API names are the source of truth; when unsure, query
  `doc-html/runtime-api.json` and grep `data/changelog.txt` for the version a behaviour
  changed, instead of relying on memory.

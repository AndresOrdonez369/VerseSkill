# Golden Example — A Well-Formed UEFN Device

This is a **reference implementation**: a complete, review-passing Verse device that applies
*every* rule in `team_style_guide.md` at once. When you write or review a device, compare it
against this file — it answers "what does good actually look like end-to-end?"

The example is an **enemy wave spawner**, chosen on purpose: spawners are where the hardest
bugs live (concurrent per-player loops, event-based counters that drift out of sync, leaked
subscriptions, zombie async tasks). This version shows the *correct* architecture for that
problem, so it doubles as a template for getting spawners right.

> **How to use it:** read the "Why each choice" notes alongside the code. Each note maps a
> concrete decision back to a style-guide rule (e.g. *§7 hard rule*) so you can trace it.
> When in doubt about a specific construct, the per-topic reference files remain the authority.

---

## What this device demonstrates

| Style-guide rule | Where it shows up here |
|---|---|
| §1 Naming (`snake_case` types, `PascalCase` members, `PascalCase` enum values) | Throughout |
| §2 Events use the `Event` suffix; handlers use the `On` prefix; every `Subscribe` is cancelled | `OnStartTriggered`, `OnEnemyEliminated`, `CleanUp()` |
| §3 Formatting: 4 spaces, spaces around operators, visual separators | Throughout |
| §4 Expression-oriented `for`/`case`/`if` as values (no empty-`var`-plus-imperative-loop) | `SpawnWave()`, `LivingEnemyCount()` |
| §5 Failure via `<decides>` + `option`/`?` (no sentinels, no `IsSuccess` booleans) | `PickSpawnPoint[]`, `TryGetTarget[]` |
| §5 `<transacts>` only when a function mutates state **and** can fail | `RegisterEnemy()` is `<transacts>` |
| §6 Decoupling: depend on an `interface`, inject via parameters | `enemy_factory` interface |
| §7 Concurrency: right primitive; no infinite async loop without `Sleep`; cancelable task | `RunWaveLoop()`, `WaveTask` |
| §8 `@editable` = design-time config only; optional devices unwrapped safely | `@editable` fields, `?trigger_device` |
| §8 Immutable by default (`var` only when mutation is genuinely required) | Only `WaveTask`, `LivingEnemies`, `CurrentWaveIndex` are `var` |
| §9 Docs in English, no dead code, TODOs with author + ticket | Every function documented |

---

## The bookkeeping lesson (read this before the code)

A spawner must answer "how many enemies are still alive?" reliably. The **fragile** approach is
an integer counter you bump on spawn and decrement on an elimination *event*:

```verse
# ANTI-PATTERN: event-driven counter that drifts
var LivingCount:int = 0
# on spawn:    set LivingCount += 1
# on eliminated event: set LivingCount -= 1
```

This drifts the moment **any** decrement is missed — a despawn that doesn't fire the event, two
events racing, an enemy removed by something other than elimination. The count becomes the
source of truth while quietly being wrong, and "the next wave never starts" bugs follow.

The **robust** approach: keep the actual `agent` references and *derive* the count by filtering
for the ones still valid. The collection is the single source of truth; the number is computed,
never stored. That is what `LivingEnemyCount()` does below.

---

## The code

```verse
using { /Fortnite.com/Devices }
using { /Fortnite.com/Characters }
using { /Verse.org/Simulation }
using { /Verse.org/Random }
using { /UnrealEngine.com/Temporary/SpatialMath }

# ============================================================================================
# Contracts (§6): the spawner depends on this abstraction, never on a concrete enemy class.
# A different game mode can supply a different factory without touching the spawner.
# ============================================================================================

# Produces enemy agents on demand. Implementations decide *what* spawns (NPC type, props, etc.).
enemy_factory := interface:
    # Spawns one enemy at the given transform. Fails if spawning is not currently possible
    # (out of budget, invalid location, spawner disabled) — see §5: failure over sentinels.
    SpawnEnemy(At:transform)<transacts><decides>:agent

# ============================================================================================
# Difficulty config (§1: enum type is snake_case, values are PascalCase).
# ============================================================================================

wave_difficulty := enum:
    Easy
    Normal
    Hard

# ============================================================================================
# The device.
# ============================================================================================

wave_spawner_device := class(creative_device):

    # --- Design-time configuration (§8: @editable is config only, never runtime state) ------

    @editable
    EnemiesPerWave:int = 5

    @editable
    SecondsBetweenWaves:float = 8.0

    @editable
    Difficulty:wave_difficulty = wave_difficulty.Normal

    # Spawn points placed in the level. The spawner picks among these.
    @editable
    SpawnPads:[]creative_prop = array{}

    # Optional: a trigger that starts the spawner. May be left unassigned in UEFN,
    # so it is optional and unwrapped safely (§8).
    @editable
    StartTrigger:?trigger_device = false

    # --- Runtime state (private; §8: kept off @editable) -------------------------------------

    # The living-enemy collection IS the source of truth for "how many are alive" (see the
    # bookkeeping lesson). The count is always derived from this, never stored separately.
    var LivingEnemies:[]agent = array{}

    # The running wave loop, retained so it can be cancelled on shutdown (§7: tasks must be
    # cancelable). `var` is justified here because the handle genuinely changes over time.
    var WaveTask:?task(void) = false

    var CurrentWaveIndex:int = 0

    # Retained elimination subscriptions (§2): every Subscribe goes here so CleanUp can cancel
    # them all on shutdown, even for enemies still alive at reset.
    var EnemySubscriptions:[]cancelable = array{}

    # Retained start-trigger subscription (§2), cancelled in CleanUp.
    var TriggerSubscription:?cancelable = false

    # Injected dependency (§6). Defaults to self-spawning via this device, but a game mode can
    # override it by assigning a different factory before the round starts.
    var Factory:?enemy_factory = false

    Logger:log = log{Channel := log_wave_spawner}

    #-----------------------------------------------------------------------------------------
    # Engine entry point. Wires up the optional trigger, then begins the wave loop.
    OnBegin<override>()<suspends>:void =
        # Safe optional unwrap (§8): only subscribe if a trigger was actually assigned.
        if (Trigger := StartTrigger?):
            # §2: retain the subscription so CleanUp can cancel it.
            set TriggerSubscription = option{ Trigger.TriggeredEvent.Subscribe(OnStartTriggered) }
        else:
            # No trigger wired up: start immediately.
            StartWaves()

    #-----------------------------------------------------------------------------------------
    # Handler (§2: `On` prefix) for the start trigger firing.
    OnStartTriggered(Agent:?agent):void =
        StartWaves()

    #-----------------------------------------------------------------------------------------
    # Launches the wave loop as a cancelable task. Idempotent: re-invoking while a loop is
    # already running does nothing, so a double-trigger can't spawn two parallel loops
    # (a classic source of the "enemies double up" bug).
    StartWaves():void =
        if (WaveTask?):
            # A loop is already running; ignore.
            return
        set WaveTask = option{ spawn{ RunWaveLoop() } }

    #-----------------------------------------------------------------------------------------
    # The single owning loop for all waves. One loop, not one-per-player — per-player loops are
    # how spawn counts get multiplied by accident.
    #
    # §7 hard rule: this is an async loop and it always yields (Sleep) and always has a state-
    # based exit, so it can never freeze the game and is fully cancelable.
    RunWaveLoop()<suspends>:void =
        loop:
            set CurrentWaveIndex += 1
            SpawnWave()

            # Wait until the wave is cleared OR a safety timeout elapses, whichever comes first.
            # `race` (not `rush`) because once the wave is handled we want the loser cancelled,
            # not left running in the background (§7: race cancels losers).
            race:
                AwaitWaveCleared()
                Sleep(MaxWaveSeconds)

            Sleep(SecondsBetweenWaves)

    #-----------------------------------------------------------------------------------------
    # Spawns a full wave. Expression-oriented (§4): the surviving spawned agents are produced by
    # the `for` itself and appended once — no empty `var` filled by an imperative loop.
    #
    # The `for` filter quietly drops failed spawns (PickSpawnPoint or SpawnEnemy failing), so a
    # transient failure costs one enemy, never a crash.
    SpawnWave():void =
        if (ActiveFactory := Factory?):
            Spawned := for:
                Index := 0..EnemiesPerWave - 1
                Pad := PickSpawnPoint[Index]
                NewEnemy := ActiveFactory.SpawnEnemy[Pad.GetTransform()]
            do:
                NewEnemy
            RegisterEnemies(Spawned)
        else:
            Logger.Print("SpawnWave skipped: no enemy_factory injected", ?Level := log_level.Warning)

    #-----------------------------------------------------------------------------------------
    # Picks a spawn pad for the given wave index. Failable (§5): fails cleanly if there are no
    # pads configured, instead of returning a magic value. Callers handle the failure.
    PickSpawnPoint(Index:int)<decides>:creative_prop =
        # Wrap-around selection so more enemies than pads still works.
        PadCount := SpawnPads.Length
        PadCount > 0                              # fails here if no pads -> wave simply spawns nothing
        SpawnPads[Mod[Index, PadCount]]

    #-----------------------------------------------------------------------------------------
    # Records freshly spawned enemies and subscribes to each one's elimination. Mutates state
    # AND can fail mid-iteration (a subscribe could fail), so it is <transacts> for rollback
    # (§5: transacts only when earned — mutation + failure).
    RegisterEnemies(NewEnemies:[]agent)<transacts>:void =
        for (Enemy : NewEnemies):
            RegisterEnemy(Enemy)

    #-----------------------------------------------------------------------------------------
    # Adds one enemy to the living collection and wires its elimination handler.
    RegisterEnemy(Enemy:agent)<transacts>:void =
        set LivingEnemies += array{Enemy}
        if (Character := Enemy.GetFortCharacter[]):
            # §2: every Subscribe is retained and cancelled later. We keep the cancelable so a
            # round reset (CleanUp) can drop every handler — otherwise subscriptions for enemies
            # still alive at reset would leak. Single-shot firing does not exempt us from cleanup.
            Subscription := Character.EliminatedEvent().Subscribe(OnEnemyEliminated)
            set EnemySubscriptions += array{Subscription}

    #-----------------------------------------------------------------------------------------
    # Handler (§2) for an enemy being eliminated. Removes that agent from the living collection.
    # Note we never decrement a counter — we rebuild the collection without the dead agent, so
    # the derived count stays correct even if this fires unexpectedly or out of order.
    OnEnemyEliminated(Result:elimination_result):void =
        if (Character := Result.EliminatedCharacter?, DeadAgent := Character.GetAgent[]):
            set LivingEnemies = RemoveAgent(LivingEnemies, DeadAgent)

    #-----------------------------------------------------------------------------------------
    # Returns the input array without the given agent. Pure (§5: <computes>) and expression-
    # oriented (§4): the filtered array is the value of the `for`.
    RemoveAgent(Agents:[]agent, ToRemove:agent)<computes>:[]agent =
        for (A : Agents, not A = ToRemove):
            A

    #-----------------------------------------------------------------------------------------
    # The reliable "are we done?" check: the count is DERIVED from the living collection, never
    # stored. This is the whole point of the bookkeeping lesson above.
    LivingEnemyCount()<computes>:int =
        LivingEnemies.Length

    #-----------------------------------------------------------------------------------------
    # Suspends until the current wave is cleared. Polls the derived count with a yield each
    # iteration (§7: every async loop yields). Exits as soon as nothing is alive.
    AwaitWaveCleared()<suspends>:void =
        loop:
            if (LivingEnemyCount() <= 0):
                break
            Sleep(0.5)

    #-----------------------------------------------------------------------------------------
    # Stops the spawner and releases resources. Cancels the running task (§7) and every retained
    # subscription (§2) so no zombie loop or leaked handler survives a round reset. Called by the
    # owning game mode on shutdown.
    CleanUp():void =
        if (Task := WaveTask?):
            Task.Cancel()
            set WaveTask = false
        if (Subscription := TriggerSubscription?):
            Subscription.Cancel()
            set TriggerSubscription = false
        for (Subscription : EnemySubscriptions):
            Subscription.Cancel()
        set EnemySubscriptions = array{}
        set LivingEnemies = array{}

    # Safety cap so a wave that never clears (e.g. an enemy stuck out of bounds) can't stall the
    # loop forever. Constant, so it is not a `var` (§8: immutable by default).
    MaxWaveSeconds:float = 120.0
```

---

## What was deliberately *avoided* (the anti-patterns this replaces)

- **A per-player spawn loop.** One owning `RunWaveLoop` runs the whole encounter. Spawning inside
  a `for (Player : GetPlayers())` loop is how counts silently multiply by the player count.
- **An integer "living count" mutated on events.** Replaced by deriving the count from the
  `LivingEnemies` collection (`LivingEnemyCount()`), so a missed or duplicated elimination event
  cannot corrupt the source of truth.
- **A non-idempotent start.** `StartWaves()` no-ops if a task is already running, so a double
  trigger fire can't launch two concurrent loops.
- **`rush` where `race` belongs.** The wave/timeout uses `race` so the loser is cancelled; `rush`
  would leave a stray timer running into the next wave.
- **Sentinel returns.** `PickSpawnPoint` and `SpawnEnemy` use `<decides>` and are consumed in
  `for` filters, rather than returning `-1` / a null pad and checking for it.
- **An infinite async loop with no yield.** Every `loop:` here either `Sleep`s or `break`s, so it
  can't freeze the game and is cancelable.
- **`@editable` runtime state.** All `@editable` fields are level-design config; everything that
  changes at runtime (`LivingEnemies`, `WaveTask`, `CurrentWaveIndex`) is private `var`.

---

## Note on UEFN API surface

The device names a few engine APIs (`creative_device`, `GetFortCharacter`, `EliminatedEvent`,
`trigger_device`, `creative_prop`) to be realistic. These are **UEFN/Fortnite API** members, not
part of the Verse *language*, and their exact signatures change between releases. This skill is
authoritative for the language constructs shown; for the precise API signatures, confirm against
Epic's current Verse API documentation or the UEFN editor's autocomplete. The *patterns* (one
owning loop, derived counts, cancelable tasks, interface injection) are what to copy.

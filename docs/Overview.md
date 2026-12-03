# Engine Orchestration Framework

## Overview

This repository implements a **dependency-aware engine orchestration framework** designed for applications composed of multiple interdependent runtime engines.

The framework provides:

- declarative engine configuration
- deterministic startup ordering
- dependency health propagation
- context-based dependency injection
- controlled recovery and restart
- coordinated application lifecycle management

It is suitable for complex systems where _startup correctness, dependency availability, and controlled recovery_ are first-class concerns.

---

## How the parts work together

The host talks to the **coordinator** only. The coordinator owns one **mechanic**, a meta-engine whose tasks create,
configure and start the host's **engines**. For every registered engine the mechanic builds three lifecycle tasks, and
it wires the dependencies between engines through those tasks: an engine is only kick-started once the engines it
depends on are Ready.

![The host holds the current coordinator; the coordinator creates one mechanic and follows its state; the mechanic creates and starts each engine and follows each engine's state](images/coordinator-mechanic-engines.svg)

State flows upwards one level at a time: the coordinator follows only the mechanic's state, and the mechanic follows
the state of each engine. In more detail:

```mermaid
flowchart TB
    Host(["Host application"])

    Coordinator["<b>EngineCoordinator</b><br/>computed state<br/>lineage for generation switches"]

    MechanicNode["<b>MechanicEngine</b><br/>builds three lifecycle tasks<br/>per registered engine"]

    subgraph Mechanic["Lifecycle tasks run by the mechanic"]
        direction LR
        subgraph TasksA["for engine A"]
            direction TB
            CreateA["EngineCreationTask<br/>A"] --> ContextA["EngineContextTask<br/>A{oo}"] --> KickA["EngineKickStartTask<br/>A{+-}"]
        end
        subgraph TasksB["for engine B, which depends on A"]
            direction TB
            CreateB["EngineCreationTask<br/>B"] --> ContextB["EngineContextTask<br/>B{oo}"] --> KickB["EngineKickStartTask<br/>B{+-}"]
        end
        ContextA -. "first" .-> ContextB
        KickA -. "first" .-> KickB
    end

    subgraph Engines["Host engines: BaseEngine subclasses, each running its own EngineTasks"]
        direction LR
        EngineA["Engine A"]
        EngineB["Engine B<br/>context gives UnderlyingEngine(A)"]
    end

    Host -- "RegisterEngine, EnsureReadyAsync,<br/>GetEngineAsync, RestartWithDefinitionsAsync" --> Coordinator
    Coordinator -- "creates, starts, stops" --> MechanicNode
    MechanicNode -. "EngineStatusChanged" .-> Coordinator
    MechanicNode --> CreateA
    MechanicNode --> CreateB
    TasksA -- "create (EngineFactory), set context,<br/>start and wait until Ready" --> EngineA
    TasksB -- "create (EngineFactory), set context,<br/>start and wait until Ready" --> EngineB
    EngineB -. "uses" .-> EngineA
```

A typical start-up and lookup. The coordinator's calls run on the caller's side, so a slow engine does not hold up
other calls.

```mermaid
sequenceDiagram
    autonumber
    actor Host
    participant C as EngineCoordinator
    participant M as MechanicEngine
    participant T as Lifecycle tasks (per engine)
    participant E as Engine

    Host->>C: RegisterEngine(name, factory)
    Host->>C: GetEngineAsync(name)
    C->>C: StartAsync
    C->>M: StartAsync
    M->>T: build tasks from the descriptors, trigger start
    T->>E: creation task: EngineFactory
    T->>E: context task: ContextFactory, add underlying engines
    Note over T: kick-start waits for the kick-starts of its dependencies
    T->>E: kick-start task: StartAsync
    E->>E: run own tasks (required for running)
    E-->>M: EngineStatusChanged (Ready)
    M-->>C: EngineStatusChanged
    C->>C: state Running once all required engines are Ready
    C-->>Host: engine (Ready), or null when it failed or the time-out passed
```

The main types and how they relate:

```mermaid
classDiagram
    direction LR
    class IEngine {
        <<interface>>
        State
        Context
        StartAsync()
        StopAsync()
        EnsureReadyAsync()
        EngineStatusChanged
    }
    class BaseEngine {
        <<abstract>>
        #SetUpTasks()
        #CreateTask()
        #ReleaseResources()
    }
    class EngineTask {
        State
        RequiredForRunning
        AddDependsOn()
    }
    class EngineCoordinator {
        State
        RegisterEngine()
        EnsureReadyAsync()
        GetEngineAsync()
        RestartWithDefinitionsAsync()
        ShutdownAsync()
    }
    class MechanicEngine
    class EngineDescriptor {
        Name
        Version
        DependsOn
        RequiredForRunning
        EngineFactory
        ContextFactory
        RestartFromPrevious
        RecoveryHelper
    }
    class IEngineContext {
        <<interface>>
    }
    class EngineContextWithDependencies {
        UnderlyingEngine(name)
    }
    class EngineCreationTask
    class EngineContextTask
    class EngineKickStartTask
    class RestartPolicy
    class IRestartPolicyEnforcer {
        <<interface>>
    }
    class IReplacesPreviousEngine {
        <<interface>>
        ReleasePreviousEngine()
    }

    IEngine <|.. BaseEngine
    BaseEngine <|-- MechanicEngine
    BaseEngine "1" *-- "many" EngineTask : runs
    EngineTask <|-- EngineCreationTask
    EngineTask <|-- EngineContextTask
    EngineTask <|-- EngineKickStartTask
    EngineCoordinator "1" *-- "1" MechanicEngine : owns
    EngineCoordinator "1" o-- "many" EngineDescriptor : registered
    MechanicEngine "1" o-- "many" IEngine : creates and starts
    EngineCreationTask ..> EngineDescriptor : EngineFactory
    EngineContextTask ..> EngineContextWithDependencies : builds
    IEngineContext <|.. EngineContextWithDependencies
    EngineContextWithDependencies o-- IEngine : underlying engines
    EngineTask ..> IRestartPolicyEnforcer : recovery
    RestartPolicy ..> IRestartPolicyEnforcer : one enforcer per task
    EngineDescriptor ..> RestartPolicy : RestartPolicy, SetRestartPolicy()
    note for IReplacesPreviousEngine "Optional: implemented by an engine that takes over\nwhat its predecessor loaded in a generation switch"
```

### A worked example

A small web shop. Five engines: a `database`, a `payment` service that needs it, a `monitor` that watches payments,
the main `shop`, and an `outlet` that sells a selection of the main shop's catalogue.

```mermaid
flowchart LR
    database --> payment
    payment --> monitor
    database --> shop
    payment --> shop
    database --> outlet
    payment --> outlet
    shop --> outlet
```

The arrows point from an engine to the engines that need it, so the graph reads in start order. The host registers
them, each with the engines it depends on, and the coordinator derives the start order:

```csharp
var coordinator = new EngineCoordinator("web shop", logger, applicationToken);

coordinator.RegisterEngine("database", ct => Task.FromResult<IEngine>(new DatabaseEngine(logger)))
  .SetContextFactory(ct => Task.FromResult<IEngineContext>(new ConnectionContext(connectionString)))
  .SetRestartPolicy(RestartPolicy.Critical);

coordinator.RegisterEngine("payment", ct => Task.FromResult<IEngine>(new PaymentEngine(logger)))
  .SetRestartPolicy(RestartPolicy.External)
  .AddDependsOn("database");

// Not required for running: the shop opens without it, and EnsureReadyAsync does not wait for it.
coordinator.RegisterEngine("monitor", ct => Task.FromResult<IEngine>(new MonitorEngine(logger)),
    requiredForRunning: false)
  .AddDependsOn("payment");

coordinator.RegisterEngine("shop", ct => Task.FromResult<IEngine>(new ShopEngine(logger)))
  .AddDependsOn("database")
  .AddDependsOn("payment");

coordinator.RegisterEngine("outlet", ct => Task.FromResult<IEngine>(new ShopEngine(logger)))
  .AddDependsOn("database")
  .AddDependsOn("payment")
  .AddDependsOn("shop");

var payment = await coordinator.GetEngineAsync("payment", 30_000); // null if not Ready within 30 s
await coordinator.EnsureReadyAsync();                              // every engine required for running is Ready
// ... the application runs ...
await coordinator.ShutdownAsync();                                 // stops the engines, dependents first
```

`GetEngineAsync` starts the coordinator if nothing has started it yet, so the first lookup starts all five engines,
each once the engines it depends on are Ready, and returns as soon as `payment` is. The restart policies cover the
engines' lifecycle tasks: a database that cannot be reached is retried by `RestartPolicy.Critical` (three restarts in
a row, then it gives up), and the engines that depend on it wait. Engines without a policy of their own get
`RestartPolicy.Default`.

Inside one engine, the work is a task graph of its own. `shop` and `outlet` are the same `ShopEngine` class; the outlet
finds the main shop in its context and takes the basic catalogue from there instead of loading it:

```csharp
public sealed class ShopEngine(ILogger logger) : BaseEngine(logger)
{
  protected override void SetUpTasks()
  {
    var licence = CreateTask("Check licence", CheckLicenceAsync);
    var rules = CreateTask("Load rules", LoadRulesAsync).AddDependsOn(licence);

    // Null for the main shop: "shop" is a dependency of the outlet only.
    var mainShop = Context.GetUnderlyingEngine("shop") as ShopEngine;
    var basic = mainShop == null
      ? CreateTask("Load basic catalogue", LoadBasicCatalogueAsync).SetRecovery(RestartPolicy.Default)
      : CreateTask("Copy basic catalogue", ct => CopyBasicCatalogueAsync(mainShop, ct));
    basic.AddDependsOn(licence);

    var delta = CreateTask("Load delta catalogue", LoadDeltaCatalogueAsync).AddDependsOn(basic);
    var stock = CreateTask("Load stock", LoadStockAsync).AddDependsOn(delta);
    var prices = CreateTask("Load prices", LoadPricesAsync).AddDependsOn(rules).AddDependsOn(stock);
    CreateTask("Build search index", BuildIndexAsync).AddDependsOn(prices);

    // Keeps running once the shop is Ready; the engine does not wait for it.
    CreateTask("Refresh stock", RefreshStockLoopAsync, requiredForRunning: false).AddDependsOn(stock);
  }

  // CheckLicenceAsync, LoadRulesAsync and the other workers: Func<CancellationToken, Task>.
}
```

```mermaid
flowchart LR
    licence["Check licence"] --> rules["Load rules"]
    licence --> basic["Load basic catalogue<br/>(outlet: copy from shop)"]
    basic --> delta["Load delta catalogue"]
    delta --> stock["Load stock"]
    rules --> prices["Load prices"]
    stock --> prices
    prices --> index["Build search index"]
    stock -.-> refresh["Refresh stock<br/>(not required for running)"]
```

`Load rules` and the catalogue run side by side. The engine is Ready once `Build search index` has completed; a failed
`Load basic catalogue` is retried by its own policy without redoing `Check licence`.

---

## Core Concepts

The framework is structured around a small set of clearly separated concepts:

### 1. Engine Descriptor

`EngineDescriptor` is a _declarative definition_ of an engine.

It specifies:

- the engine’s logical name
- how to create a fresh engine instance
- how to compute its runtime context
- which other engines it depends on
- whether it is required for application readiness
- optional restart/recovery policy

Descriptors define _topology_, not behavior.  
They are collected before startup and remain fixed for the lifetime of a run.

Engine and task names are case-insensitive everywhere: in dependencies, lookups, context refreshes and definition
diffs. `AsBuilt` and `asbuilt` are the same engine. An engine refuses a second task under a name it already uses
(`Load` and `load` included): `CreateTask` and `AddTask` throw an `ArgumentException`, and during a set-up the start
fails. `AddTask` also refuses a task under a name other than its own `Name`, so a task is always found under the name it
reports.

---

### 2. Engine Context

`IEngineContext` represents immutable runtime context passed into an engine.

Key properties:

- contexts are **composed**, not mutated
- dependency engines are exposed via context
- a new context reaches a running engine through `RefreshEngineContextAsync`, which assigns it without a restart; the
  engine decides in its `ContextChanged` hook what to redo. On a coordinator that a generation switch has replaced
  (once it has handed over), it goes to the newer generation, as `ResetTasksForEngineAsync` does; a name that generation
  does not have throws an `ArgumentException`. A call that arrives during a switch that has the engine, before it hands
  over, waits until the switch has started the next generation and goes there too. A refresh that reaches a generation
  before it has created the engine and computed its context throws an `ArgumentException` or is replaced by the
  context the creation computes (a known defect): this happens during a switch, and right after one returns. After a
  switch, wait on the coordinator it returns before refreshing: `EnsureReadyAsync`, or `GetEngineAsync` for an engine
  not required for running, which `EnsureReadyAsync` does not wait for. A context that needs the engines
  rebuilt is a generation switch (`RestartWithDefinitionsAsync`)

Important implementations:

- `NoContext` — explicit “no context” null-object
- `EngineContextWithDependencies` — wraps a base context and exposes dependency engines

This approach avoids construction-time coupling while still enabling inter-engine interaction.

---

### 3. Engine Tasks

`EngineTask` is the smallest unit of orchestration.

Each engine is decomposed into a **task DAG**, typically consisting of:

1. creation
2. context resolution
3. kick-start / readiness

Characteristics:

- tasks form a directed acyclic graph (DAG)
- tasks have explicit dependency edges
- tasks are driven by a state machine
- failure and recovery are localized to the task level

Tasks are _restartable_ and _observable_, and they drive engine lifecycle state.

A task is either **required for running** (the engine is Ready once all of these have completed successfully) or a
**background task**, which never holds up readiness. A background task may keep running until the engine stops, as a
change monitor does; no readiness wait includes background tasks.

Recovery and restarts:

- A task with a recovery policy (`SetRecovery`) that fails, times out, or is cancelled from outside (its own token was
  not cancelled) goes to `Recovering`, waits, and runs its work again. Its state message says why.
- `RestartPolicy` limits the restarts: at most `MaxRestartsInWindow` within `Window`, and, in the presets, at most
  `MaxConsecutiveRestarts` in a row without a successful run, however long each attempt takes (the window alone never
  gives up on slow failures). The wait between restarts doubles from `InitialBackoff` up to `MaxBackoff`. A success or
  a reset starts counting again. The settings are fixed once the policy is made.
- A task that starts, or whose dependency completes, while another of its dependencies has failed ends
  `DependencyFailed` at once.

Resets:

- A reset ends the current run: the run's outcome is dropped (a run generation, checked under the task's trigger lock,
  for the work and for the recovery), its token is cancelled, and whoever waited on it is released when the next run
  completes.
- A run never runs next to the run before it: a reset, an end or a time-out cancels the run's token but cannot stop its
  work, so the next run (or the recovery) starts once that work has ended. Work must therefore check its token often:
  until it notices, the next run waits. After `EngineTask.PreviousRunWarningAfter` (30 s) the wait logs a warning and
  shows it in the task's message, and goes on waiting.
- Work reports its progress to `EngineTask.Running`, its own task, rather than to a task looked up by name: once the
  engine has built a new task set, a name finds the successor.
- A task cancelled from outside is reset too, as long as its engine is live; once the engine is stopped, its cancelled
  tasks stay cancelled.
- `BaseEngine.ResetTasksAsync(taskNames, resetDependentTasks)` resets tasks by name (ignoring case), and with
  `resetDependentTasks` every task that depends on them, directly or not; the coordinator's
  `ResetTasksForEngineAsync(engineName, taskNames, resetDependentTasks)` does it for one engine, once its start has
  settled (it is `Ready`, or its start failed); after a generation switch, on the next generation. A task that hangs
  during the engine's first start can be reset without that wait through the engine itself
  (`GetEngineIfCreated(engineName)`, cast to `BaseEngine`, then `ResetTasksAsync`), or its run bounded with the task's `Timeout`. An unknown name
  throws an `ArgumentException`, and a stopped engine an `InvalidOperationException`, before anything is reset. Through
  the coordinator, an engine that had started and is stopped before or during the reset throws an
  `EngineTaskNotReadyException` for its kick-start, `Cancelled`, which a generation switch hands on to the next
  generation; an engine that was not created throws an `InvalidOperationException` with its kick-start's exception
  inside. The tasks then run again: a Ready engine
  goes to `Starting` and back to `Ready`. Through the coordinator, an engine whose start was given up also has its
  kick-start reset, with the kick-starts that depend on it, but it is not started again: the engines that depend on it
  start, without their contexts being loaded again, and a new failure begins a fresh round of its restart policy. While a restart is prepared (the kick-start ends the engine's set to start it again
  with a new one, after a context change or for a retry), `ResetTasksAsync` waits until the engine has started again,
  which after a context change lasts until the kick-start has run again on the new context, and then returns without
  resetting: the new set's tasks run fresh. If the restart is given up or its set-up fails, it throws an
  `InvalidOperationException`; if the engine is stopped meanwhile, the stopped one above. `TriggerResetAsync` does not
  wait and resets nothing then.
- Every reset of several tasks (also `TriggerResetAsync`) goes in two passes. First it ends the current run of every
  task (its outcome is dropped, its token cancelled), dependents before the tasks they depend on, so no dependent goes
  on running on a dependency that is being reset; until its reset, a task whose run was ended ignores its dependencies'
  outcomes. Then it puts the tasks back in Created, dependencies first, so no started task of the set starts again (by a
  caller, or by a dependency's run) on a dependency of the set that is still to be reset. A task whose reset throws is
  cancelled, so nothing waits on it for good, unless it had already completed: it then keeps its state (its fail
  reason cleared), but its completion was already replaced, so it no longer counts as completed and a wait on it (the
  `EnsureReady` calls) ends only after a later reset of the task succeeds. The other tasks are reset anyway, started
  again and the engine state recomputed, as after a reset that succeeds; then the caller gets the reset's exception
  (and a start that fails too is logged). A reset does not wait for the work it cancels: work that ignores its token
  goes on until it checks.

Time: every task has a `TimeProvider` (its time-out, its run times, the backoff of a policy set with `SetRecovery`);
`BaseEngine.TimeProvider` passes one to the tasks an engine creates. Tests pass a clock they advance themselves.

Time-out: with `SetTimeOut` the work runs on the thread pool and races the time-out, so synchronous work times out too
(its token is cancelled and its outcome dropped; a recovery runs once the work has stopped). A stop or reset during the
race is a cancellation, not a time-out.

Logging: a task logs the same lines in every build; the logger's levels filter them. A failure is logged as an Error
once, where it was caught: the work's exception or the time-out (with a restart policy, once per failed attempt), or the
recovery's exception (with a restart policy, this is the limit being exceeded). Timed-out
work that does not stop within its grace period, so the task ends in TimedOut instead of recovering, adds one Warning:
the work is abandoned and the task is not retried. The tasks that depend on a failed task log at Debug. A cancelled task
logs one Warning, and so does each task that depends on it, as it is cancelled too. Entering the other states, work
started and completed, resets and recovery steps are Debug, and each transition is Trace. A host at Information sees
failures, cancellations, failing subscribers and dependency callbacks, and warnings such as a run that has not stopped
or an unhandled trigger, and lowers its level to see the lifecycle.

---

### 4. Engine

An `IEngine` is a long-lived runtime component.

Engines:

- do not manage their own startup ordering
- do not directly manage dependencies
- expose lifecycle methods (`StartAsync`, `EnsureReadyAsync`, `StopAsync`)
- announce each change of their state with `EngineStatusChanged`, so a host subscribes through `IEngine`. On a change
  to `Faulted`, the event's `Error` says why, and is never null: an `EngineTaskNotReadyException` for the required task
  whose failure faulted the engine (the one that failed first; its name, final state and `FailReason`, with the
  exception its work or recovery threw as the inner exception, none for a time-out). An engine Faulted without
  a failed task carries the exception its set-up threw, or an `InvalidOperationException` saying why. For
  every other state `Error` is null.
- observe a cancellation token

Concrete engines typically inherit from **`BaseEngine`**, which:

- owns the engine’s task DAG
- derives engine state from the states of its required tasks (`Created → Starting → Ready`, or `Faulted` when one
  failed; `Stopped` once the engine is stopped, or when a required task was cancelled and none failed)
- checks a new task set for cyclic dependencies before it replaces the current one. A start whose set-up fails (a
  cycle, or `SetUpTasks` throwing) publishes none of the new set, logs an error (unless it is the cancellation of a
  stop), leaves the engine `Faulted` with no tasks (`Stopped` if the engine was stopped meanwhile), and throws; the
  next start, or a recovery retry, builds the set again, and still waits for the work the replaced set left running
- coordinates cancellation and reset behavior
- shields itself from the code it calls back: a subscriber to `EngineStatusChanged`, or to a task's
  `CompletedStateReached`/`FailedStateReached`, that throws is logged and skipped, and the other subscribers (among
  them the tasks that depend on it) still get the change. This covers what a subscriber throws before it returns: the
  events' handlers return `void`, so an `async` subscriber must catch what it throws after its first `await` itself. A callback
  registered on a work's cancellation token that throws is logged too, and the stop, cancellation or time-out goes
  ahead
- releases a restart that a reset prepared as soon as the engine is cancelled (its parent token), so
  whoever waits for it is released and the engine is `Stopped` without a start or a stop. That `Stopped` is raised on
  the cancelling thread, inside `Cancel()`: an `EngineStatusChanged` subscriber must not block there or stop the engine
  synchronously from there

To wait for one task, `EnsureReadyAsync(task)` starts it (and what it depends on) if needed and returns once they have
all ended, whatever their state; cancelling its token ends the wait only. The caller then reads the task's state from
the task of that name in `Tasks`: a restart replaces the engine's tasks, and a task of the replaced set reads
`Cancelled`. `EnsureTasksReadyAsync(taskNames)` takes no token: it starts the engine's tasks if needed, waits until the
named ones have ended (not what they depend on), and returns false if it finds none of them.

Stopping is final: `StopAsync` cancels the engine's token, cancels the tasks that have not started their work, and the
engine reports `Stopped` from then on: a reset of its tasks or a start after the stop does nothing. A stop during a
start's set-up drops the new set unstarted; if the set-up then returns normally, the previous set stays, and if it
throws, the engine is left with an empty set, as after any failed set-up. A start replaces the task set; the previous
set's tasks that have not completed (a background monitor, tasks someone started or waits on) are ended first: they go
to Cancelled, which releases their waiters, and never run again. The new set's tasks start once the work of the replaced
set has stopped, so the two sets' work never runs at the same time. Once its work has ended, each task of the replaced
set has its token cancelled (a completed task's too, so work it left running stops) and its token source disposed; a
token whose source is disposed still reports cancellation, but its `WaitHandle` throws `ObjectDisposedException`. The
same holds for a task's token after a reset or a recovery, and for the engine's token after a stop.

Cancellation handlers must not block. The code after a cancelled `await` in a task's work (its
`catch (OperationCanceledException)`, for example) can run inline on the thread that cancels the task's token: the one
that stops the coordinator, engine or task, or the library's own on a time-out or a reset. Whether it does depends on
what was awaited: after `someTask.WaitAsync(token)` it does, after `Task.Delay(..., token)` it does not. It then runs
inside the library's `Cancel()`, and under a library lock. A handler that blocks there holds up the stop (or the
time-out's grace), and one that waits for something that needs the coordinator, engine or task being stopped can
deadlock it. Make `await Task.Yield()` the first statement of such a handler, so `Cancel()` does not wait for the rest
of it. On a thread with a `SynchronizationContext`, such as a WPF or WinForms UI thread, the rest then runs later on
that same thread, so do any blocking part in `await Task.Run(...)`. A callback registered with `token.Register(...)`
always runs synchronously on the cancelling thread, so it must not block either.

---

### 5. Mechanic Engine

The **`MechanicEngine`** is a _meta-engine_.

Its responsibilities:

- build the engine task DAG from descriptors
- create engine instances
- assign contexts
- start, stop, reset, and restart engines
- propagate dependency failures
- enforce recovery policies

The mechanic itself is an engine and participates in the same lifecycle model.

An engine's lifecycle tasks (creation, context, kick-start) recover by the descriptor's `RestartPolicy`, which is
`RestartPolicy.Default` unless the host sets another (`SetRestartPolicy` sets it too). A recovery helper that is set
(`SetRecoveryHelper`, an enforcer or a delegate) wins over it, and `RestartPolicy = null` turns recovery off. So an
engine whose load fails is retried with backoff, and each attempt is logged. An engine whose start failed reports
`Faulted` between attempts, and is started again (with a new task set, see below) for the next one; `Faulted` is final
only once the policy gives up, which a lookup sees (it waits for the retries, and then gets null). With
`RestartPolicy.Default` (five restarts in a row, the wait doubling from 1 s up to 10 s) a permanent error is given up on
after about 25 seconds and six attempts. An engine factory or restart factory that returns null fails the creation in
the same way, with an `InvalidOperationException` that names the engine. A host that needs a failed load to fault for
good at once sets `RestartPolicy = null`. The retries also delay what waits for the engine, such as `EnsureReadyAsync`
on the coordinator a generation switch returns. Other coordinator calls do not queue behind the switch. A lookup
(`GetEngineAsync`) for an engine the switch rebuilds from scratch, and a context operation or task reset also for one it
hands over, waits for the next generation to start and is answered there. One that reaches the next generation only
after a failed switch shut it down is answered by the coordinator it was asked of.

Every other lookup made through the host's coordinator during a switch sees the previous generation until the switch
hands over. This matters for an engine of the next generation that, from its own load, looks up another engine through
the host's coordinator; it should not do that during a switch. What it gets:

- for an engine the switch hands over (one with a restart factory): the previous generation's engine, which the
  hand-over then stops. The lookup races the hand-over, and gets either that engine or the next generation's;
- for an engine the switch adds: the lookup races the hand-over, and gets either null (an exception with
  `throwErrorIfNotFound`), as the previous generation does not know it, or the added engine;
- on a coordinator that was never started: the lookup can start the previous generation after all (its engine
  factories run a second time) and get its engine, which the hand-over stops, or get the next generation's engine: it
  races the hand-over.

One failure is not retried by the task that throws it, whatever its recovery: an `EngineTaskException` (derive from it
for a condition another attempt cannot change) thrown by a task's work ends that task `Cancelled`, with "Cancelled by
the work: " and its message as the reason. So an engine whose creation or context task throws one is not created again.
A generation switch's restart factory that returns the previous engine instead of a new one is such a case
(`EngineReturnedPreviousInstanceException`). Such a task is `Cancelled`, not `Failed`, so it is logged as a Warning, not
an Error, and the tasks and engines that depend on it are cancelled with it. A required task of the engine itself that
ends this way, or one that a required task depends on, stops the engine (it does not fault it), and the engine is not
started again: the kick-start ends `Failed` without a retry, whatever the restart policy, so a lookup gets null and the
coordinator hears of the failure as of any other engine that did not start. The tasks that depend on it add its reason
to theirs ("Cancelled because 'Load', which it depends on, was cancelled. Cancelled by the work: ..."). A reset of the
task runs it again. Every other exception is retried.

When the descriptor's recovery retries an engine's kick-start, the engine is started again with a new task set if it
is `Faulted`, or `Stopped` by one of its own tasks being cancelled from outside while the engine itself is live (not
by an `EngineTaskException`, see above). Until
the new set is built, nothing starts the old one and readiness waits wait for the new set. A lookup that arrives while
the kick-start retries waits for the retries, and gets null only once the kick-start has given up. An engine that was
stopped on purpose is never started again.

---

### 6. Engine Coordinator

The **`EngineCoordinator`** is the application-facing entry point.

It:

- collects engine descriptors before startup
- creates and starts the mechanic
- tracks aggregate engine readiness
- exposes application-level lifecycle state
- handles context refreshes and shutdown

Its application-level state is not stored but computed on every read, from its own start and shutdown and from the
required engines, as an engine's state is computed from its tasks. It follows the engines: a required engine that
fails takes the coordinator to `WaitingForEngines`, also after it was `Running`, and one brought back to `Ready` (for
example by `ResetTasksForEngineAsync`) brings it back to `Running`. A host that only needs to know that the start has
completed once should record that itself. [EngineStateMachine.md](EngineStateMachine.md) has the rules in order.

The coordinator is intentionally conservative: once shutdown starts, its state no longer follows the engines.

Shutdown stops the engines dependents first: an engine is stopped only once every engine that depends on it (its
descriptor's `DependsOn`) has been stopped, that is, their `StopAsync` has returned. Engines that do not depend on each
other, directly or through other engines, are not ordered, so they stop together, and an engine that is slow to stop
holds back only the engines it depends on. The order is between engines that were created: a registered engine whose
creation failed breaks the order through it, so with C → B → A and B not created, A and C stop together.

- An engine that throws while stopping is logged and counts as stopped; the shutdown rethrows the first such exception
  once every engine has been stopped, and the coordinator still ends `Stopped`. A switch does not rethrow such a
  failure from the generation it replaces, whose engines the next generation has already taken over: it logs a warning
  that the replaced generation's stop failed, and returns the new coordinator.
- An engine whose stop throws an `OperationCanceledException` gets a warning that its cleanup may not have finished,
  and that is not a failure. A `StopAsync` override sees the engine's own `Token` already cancelled, so cleanup that
  must finish should not use it, or should bound itself.
- An engine whose `StopAsync` never returns keeps the engines it depends on running: there is no time limit. After 30
  seconds a warning names it and the engines waiting for it, and an information line follows once it returns (or
  the error or warning for its failure, if it throws). Host
  code that can hang (an overridden stop, a custom `IEngine`, a blocking cancellation handler) should bound itself.
- An engine whose factory ignores its token and returns after the shutdown began is stopped as soon as it is created,
  possibly after the shutdown has returned; this is logged. A factory should honour its token.

The same order applies to the engines a switch rebuilds from scratch, which it stops before the next generation starts,
and to the shutdown of the generation a switch replaced. For the rebuilt engines the order runs through the whole graph:
with B → H → A, where A and B are rebuilt and H is handed over, B stops before A. An engine that is handed over is not
stopped then, so a handed-over engine that depends on a rebuilt one keeps running, and may see that dependency stop,
until the old generation shuts down. A failure stopping a rebuilt engine counts as stopped as well; the first is
rethrown once all have stopped, and the next generation does not start.

Its readiness follows the required engines only: an engine registered as not required for running may still be
loading, or have failed, while the coordinator is `Running`.

#### Generation switch

Descriptors are fixed for the lifetime of a coordinator. To change them, `RestartWithDefinitionsAsync` starts a next
coordinator (a generation) with the new descriptors and shuts the current one down:

- The switch compares the descriptors by name and version: a version bump marks that engine as changed,
  and every engine that depends on it (also indirectly) as having a changed dependency.
- An engine that existed before is created through its descriptor's restart factory (`SetRestartFactory`), which is
  handed the previous engine once (`EngineRestartInput`, with what changed), so it can take over loaded state. A later
  switch starts from the factory the descriptor was registered with, so generations do not keep each other alive.
  A restart factory may share or copy the previous engine's state, but must not take it away from that engine, and a
  next engine's `StopAsync` must not release what it shares with its predecessor: a generation switch that fails before
  it hands over stops the next engines and keeps the previous ones running.
- An engine that existed before but has no restart factory is rebuilt from scratch with its regular factory. Its
  previous engine is stopped before the next generation starts, so two copies of its data are never loaded at the same
  time.
- The replaced coordinator is shut down completely: every engine stops, whatever its state, and its mechanic is
  cancelled, so no kick-start or recovery goes on in it.
- All generations of a coordinator share a lineage that knows the current one (`Current`). A lookup on a replaced
  coordinator, also one that was already waiting, is answered by the current coordinator; an engine that the switch
  left out gives null.
- A switch asked of a replaced coordinator replaces the current one, and returns what that switch returns. One
  generation of a lineage runs at a time: of two switches on one coordinator, only the first to hand over replaces it.
  They run side by side, and the one that comes second cleans up its next coordinator and switches the current one.
  Overlapping `RestartWithDefinitionsAsync` calls on one coordinator are not queued: each builds a whole generation, and
  one wins. A host that can overlap them should serialise the calls itself.
- The switch returns once the next generation has started, without waiting until it is ready; the previous engines are
  then usually stopped before their replacements start, so a restart factory must be able to take over a stopped
  engine's state. To wait for the next generation, call `EnsureReadyAsync` on the coordinator the switch returns;
  `GetEngineIfCreated` gives an engine without waiting. Wait for the engine before a context refresh (`GetEngineAsync`
  if it is not required for running): one that comes before the next generation has created the engine throws or is
  lost (see contexts above).
- A switch that fails before it hands over (a rebuilt engine fails to stop, or the next coordinator fails to start)
  shuts the next coordinator down, or disposes it if it did not start, and throws its own failure. The current
  coordinator stays current; of its engines, only those rebuilt from scratch were stopped, and a lookup of one of them
  gives null.

##### Rebuilding one engine with a new context

`RefreshEngineContextAsync` gives a running engine a new context in place, and its `ContextChanged` decides what to
load again. To build the engine again with the new context instead, switch to a generation in which only its
descriptor differs:

```csharp
var definitions = coordinator.GetRegisteredDefinitions();
var current = definitions.Single(d => d.Name.Equals(name, StringComparison.OrdinalIgnoreCase));
var rebuilt = new EngineDescriptor(current.Name, engineFactory, current.RequiredForRunning, current.Version + 1)
  .SetContextFactory(newContextFactory);
foreach (var dependency in current.DependsOn)
  rebuilt.AddDependsOn(dependency);
// Set the restart policy, recovery helper and restart factory again, as the engine had them.
coordinator = await coordinator.RestartWithDefinitionsAsync(
  definitions.Where(d => d != current).Append(rebuilt));
```

- **Pass the factory the engine was registered with** as `engineFactory`, not `current.EngineFactory`: after an
  earlier switch that is the switch's own factory, which can hand the new engine an engine of an older generation, and
  each rebuild would chain one more generation to it.
- **Make a new descriptor.** `GetRegisteredDefinitions` returns the registered descriptors themselves, and the switch
  compares the candidates with them: a registered descriptor changed in place (`SetVersion`, `ContextFactory`) is
  compared with itself, and the engine counts as unchanged.
- **Bump the version.** The switch compares descriptors by name and version, not by their factories. Without the
  bump the engine counts as unchanged: its restart factory is told nothing changed (`EngineRestartInput.NothingChanged`)
  and may take over the old engine's state, which was loaded with the old context. With it, its restart factory is told
  the definition changed; without a restart factory it is rebuilt from scratch, stopped before the next generation
  starts.
- **Every engine is a new instance.** Each engine of the next generation gets a new instance and a context that its
  descriptor's context factory computes again. An engine with a restart factory is handed its previous engine and can
  take over its loaded state: one that depends on the rebuilt engine, also indirectly, is told a dependency changed
  (`DependencyChanged`), and its restart factory should load again what it built on it; the others are told nothing
  changed. An engine without a restart factory loads from scratch. To rebuild only the one engine, give the others a
  restart factory.
- **Contexts come from the factories again.** A context given with `RefreshEngineContextAsync` is not carried over: each
  engine gets what its descriptor's context factory computes, and a factory whose closure captured state at its
  registration computes that old state again. Register context factories that read the current state when they
  run.
- **Use the coordinator the switch returns.** The replaced one is shut down; a lookup on it is answered by the current
  generation.
- **During the switch** a lookup of an engine rebuilt from scratch gets the previous engine until its stop begins, and
  then waits for the next generation and is answered there; a lookup of one handed over to its restart factory gets the
  previous engine until the switch hands over. A context refresh or task reset of an engine the previous generation had
  waits for the next generation.
- **When the switch fails** before it hands over, the current coordinator stays current, and the engines that were not
  rebuilt from scratch keep running. A rebuilt engine without a restart factory was stopped already: a lookup of it
  gives null until a later switch succeeds.
- **One switch at a time.** Overlapping switches are not queued (see Non-goals): the host serialises them.

`DataPatchTest.EngineCoordinator_RestartWithDefinitions_DataPatchVersionBump_ReloadsPatchesButNotBase` covers the
version bump: the bumped engine is told its definition changed, the one built on it that its dependency changed, and
the one it is built on that nothing changed.

---

## Lifecycle Summary

At a high level:

1. Engines are **registered** via descriptors.
2. Coordinator is **started**.
3. Mechanic builds the task DAG.
4. Tasks execute respecting dependencies.
5. Engines reach **Ready**.
6. Application enters **Running** state.
7. A failure causes controlled re-initialization (the restart policy).
8. A change of descriptors is a generation switch: a next coordinator, which takes over what it can, replaces the
   current one, which is shut down.
9. Shutdown cancels all work deterministically.

---

## Design Principles

- **Declarative topology**  
  Startup order is derived, not coded.

- **Dependency-driven execution**  
  No imperative “start engine X then Y”.

- **Context immutability**  
  Replace, don’t mutate.

- **Explicit recovery**  
  Restart behavior is policy-driven.

- **Cooperative cancellation**  
  Each coordinator has a cancellation scope linked to the application token (also across generation switches), and
  each engine and task has its own, which a stop or a reset cancels. An engine created with `BaseEngine(logger)` is not
  linked to the coordinator's scope; the coordinator stops it explicitly. Work must observe its token: a stop takes
  effect once it does.

- **Observability first**  
  States and transitions are visible and loggable.

---

## Intended Use

This framework is intended for:

- multi-engine backends
- complex startup graphs
- systems requiring deterministic recovery
- environments where partial readiness is unacceptable

It is **not** intended as a lightweight task scheduler or job runner.

### Non-goals

The library stays small on purpose. A new public member, guarantee or hardening needs a caller that exists today.

- **No dispatcher or thread of its own.** The coordinator's calls run on the caller's side; task work runs on the
  thread pool.
- **No queueing of overlapping generation switches.** A host that can issue them serialises them itself.
- **No new generation-switch features.** The switch is kept as it is.
- **No guarantees for call patterns nobody uses.** A race found on such a path is documented rather than fixed.
- **No .NET Framework or `netstandard` target.**
- **No cross-process orchestration and no persistence.**

---

## Status

The framework is structurally complete and documented in code. Its behavior is pinned by the tests in
`tests/OrchestrationEngines.Tests`, including a snapshot of every transition of the task state machine
(`StateMachineTransitionsTest`).

Known open issues:

- nothing supervises an engine after its kick-start: a reload that fails leaves the engine `Faulted` until something
  starts it again.

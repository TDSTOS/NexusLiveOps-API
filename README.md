# NexusLiveOps API

A small Java API for plugins that want to work with NexusLiveOps: add progress to the running community goal, read
the active run and its milestones, see the next scheduled event, look up past runs of a campaign, and listen to five
Bukkit events (run started, milestone reached, run paused, run resumed, run ended).

- API version: **2** (NexusLiveOps 1.1.0; 1.0.x has version 1), see [Versioning](#versioning)
- Java 17 or newer; Paper 1.20.4 to 26.x and Folia
- Packages: `de.nexus.liveops.api` and `de.nexus.liveops.api.event`
- Download: [GitHub releases](https://github.com/TDSTOS/NexusLiveOps-API/releases), Javadoc online at
  [tdstos.github.io/NexusLiveOps-API](https://tdstos.github.io/NexusLiveOps-API/), see [Getting the jar](#getting-the-jar)

The API is one interface, `NexusLiveOpsApi`, two snapshot interfaces (`LiveOpsRun`,
`LiveOpsScheduledRun`), two enums (`RunState`, `RunOutcome`) and five events. Everything else inside the NexusLiveOps jar is obfuscated and not meant to be called.

## Contents

- [Getting the jar](#getting-the-jar)
- [Adding it to your build](#adding-it-to-your-build)
- [plugin.yml](#pluginyml)
- [Getting the API instance](#getting-the-api-instance)
- [Methods](#methods)
- [Events](#events)
- [Threads](#threads)
- [Examples](#examples)
- [Hook for NexusSeasons: liveops-goal](#hook-for-nexusseasons-liveops-goal)
- [What happens when ...](#what-happens-when-)
- [Versioning](#versioning)

## Getting the jar

Download `nexusliveops-api-1.1.0.jar` from the
[Releases page](https://github.com/TDSTOS/NexusLiveOps-API/releases). Next to it you find
`nexusliveops-api-1.1.0-sources.jar` and `nexusliveops-api-1.1.0-javadoc.jar`; attach them in your IDE to get the
documentation while you type. The same Javadoc is online at
[tdstos.github.io/NexusLiveOps-API](https://tdstos.github.io/NexusLiveOps-API/), one folder per version (for example
`/1.1.0/`).

The jar name carries the version of the NexusLiveOps release it came with. Use the newest one; a jar you compiled against keeps working with newer NexusLiveOps versions (see [Versioning](#versioning)). The
examples below use `1.1.0`.

You only compile against this jar. **Do not put it into your own plugin jar.** At runtime the classes come from the
NexusLiveOps plugin itself. If you shade a copy into your plugin, your copy is a different set of classes:
`NexusLiveOpsApi.get()` fails with a message that says so, and your event listeners are never called. A shaded copy
can also break other, correctly built plugins on the same server, because the server may hand them your copy.

## Adding it to your build

Put the jar into a folder of your project, for example `libs/`. There is no Maven repository.

### Gradle (Kotlin DSL)

```kotlin
repositories {
    maven("https://repo.papermc.io/repository/maven-public/")
}

dependencies {
    compileOnly("io.papermc.paper:paper-api:1.20.4-R0.1-SNAPSHOT")
    compileOnly(files("libs/nexusliveops-api-1.1.0.jar"))
}
```

If you use the Shadow plugin, nothing else is needed: `compileOnly` dependencies are not shaded.

### Maven

Either point Maven at the file:

```xml
<dependency>
    <groupId>de.nexus</groupId>
    <artifactId>nexusliveops-api</artifactId>
    <version>1.1.0</version>
    <scope>system</scope>
    <systemPath>${project.basedir}/libs/nexusliveops-api-1.1.0.jar</systemPath>
</dependency>
```

or install it into your local repository once

```
mvn install:install-file -Dfile=libs/nexusliveops-api-1.1.0.jar -DgroupId=de.nexus -DartifactId=nexusliveops-api -Dversion=1.1.0 -Dpackaging=jar
```

and depend on it with scope `provided`:

```xml
<dependency>
    <groupId>de.nexus</groupId>
    <artifactId>nexusliveops-api</artifactId>
    <version>1.1.0</version>
    <scope>provided</scope>
</dependency>
```

Both scopes keep the jar out of the maven-shade-plugin. Do not add a relocation for `de.nexus.liveops`.

## plugin.yml

```yaml
softdepend: [NexusLiveOps]   # or depend, if your plugin cannot work without it
```

Either entry makes sure NexusLiveOps is enabled before your plugin. With `softdepend` your plugin also loads when
NexusLiveOps is missing; then it must not touch any class of the API (see below).

## Getting the API instance

```java
if (getServer().getPluginManager().isPluginEnabled("NexusLiveOps")) {
    NexusLiveOpsApi api = NexusLiveOpsApi.get();
}
```

Check `isPluginEnabled` before the first line of code that touches a class of the API. The classes live in the
NexusLiveOps jar; without the plugin even loading a class of yours that mentions `NexusLiveOpsApi` fails with a
`NoClassDefFoundError`. A common pattern is a small hook class that is only created after the check (the probe in
`tools/bench/apiprobe/` does exactly that).

`NexusLiveOpsApi.get()` throws an `IllegalStateException` whose message tells you what is wrong: no server (for
example in a unit test), plugin not installed, plugin installed but not enabled, API classes loaded from a shaded copy
in another plugin (the message names that plugin), or enabled but the API module could not start. The same instance
is registered with Bukkit's `ServicesManager`; `Bukkit.getServicesManager().load(NexusLiveOpsApi.class)` returns it
too, or `null` instead of throwing.

NexusLiveOps registers the API early in its `onEnable` and removes it first thing in `onDisable`. A kept instance
stays safe to call after that but answers like a server without a run. Do not keep it across a disable; `get()` is
cheap.

## Methods

| Method | Thread | Result |
|---|---|---|
| `static int apiVersion()` | any | `1` in NexusLiveOps 1.0.x, `2` since 1.1.0 |
| `static NexusLiveOpsApi get()` | any | the instance, or `IllegalStateException` with the reason |
| `boolean addProgress(UUID player, long amount, String source)` | any, never blocks | `true` if counted |
| `Optional<LiveOpsRun> getActiveRun()` | any, never blocks | the active or paused run |
| `boolean isMilestoneReached(String milestoneId)` | any, never blocks | reached in the active run |
| `Optional<LiveOpsScheduledRun> getNextScheduledRun()` (since 2) | any, never blocks | the next start from `schedules.yml` |
| `CompletableFuture<Optional<LiveOpsRun>> getRun(UUID runId)` | any, returns at once | completes on the database thread |
| `CompletableFuture<List<LiveOpsRun>> findRuns(String campaignId)` | any, returns at once | completes on the database thread |

### addProgress

- With a player the amount counts as that player's contribution (ranking, participation rewards, placeholders). The
  player's last known name stays.
- Without a player (`null`) it only counts towards the total and is stored under the source `api:<source>`.
- `source` must match `[a-z0-9_-]{1,32}`, also when a player is given. Use the name of your plugin, for example
  `nexusseasons`.
- `amount <= 0` or an invalid source throw an `IllegalArgumentException`, a `null` source a `NullPointerException`.
- The result is `false` without an active run, while the run is paused, while NexusLiveOps starts or shuts down, and
  when this server does not own the run. A call that returned `true` counts exactly once; one that returned `false`
  never counts. Do not retry a contribution.
- Campaign filters (worlds, materials, guards) do not apply: your plugin decides what counts. The amount is counted as
  it is.

### LiveOpsRun

An immutable snapshot: `runId()`, `campaignId()`, `state()` (`ACTIVE`, `PAUSED`, `ENDED`), `outcome()` (`SUCCESS`,
`MISSED`, `CANCELLED`; only when ended), `progress()`, `target()`, `startedAt()`, `endsAt()`, `endedAt()` (only when
ended), `reachedMilestones()` (ids in the order they were reached) and `contribution(UUID)`. The contribution is known
only to a snapshot of the active or paused run; for an ended run, and for runs read from the database, it is empty.
`endsAt()` of a paused campaign with a `duration` includes the pause so far. Compare snapshots by `runId()`.

### getNextScheduledRun (since API version 2)

`scheduleId()`, `campaignId()` and `startsAt()` of the next planned event, or empty without an enabled schedule. Slots an
admin skipped are left out. `startsAt()` is in the past while the start waits, for example for a running event to end.

### getRun and findRuns

`getRun` returns any run by its id, ended ones too. `findRuns` returns the runs of one campaign, newest first, at
most the last 500, the running one included. For the active run both return the in-memory snapshot (current progress
and contributions). An invalid campaign id (`[a-z0-9_-]{1,48}`, not starting with `0`) throws an
`IllegalArgumentException`; a database error or a disabled plugin completes the future exceptionally with an
`IllegalStateException`.

## Events

| Event | When | Getters |
|---|---|---|
| `LiveOpsRunStartEvent` | a run was started (`/liveops start`, admin menu) | `getRun()` |
| `LiveOpsMilestoneReachEvent` | the active run reached a milestone | `getRun()`, `getMilestoneId()`, `getThreshold()` |
| `LiveOpsRunPauseEvent` (since 2) | the active run was paused | `getRun()` |
| `LiveOpsRunResumeEvent` (since 2) | a paused run was resumed | `getRun()` |
| `LiveOpsRunEndEvent` | a run ended (time, target, `/liveops stop`, `/liveops cancel`) | `getRun()`, `getOutcome()` |

Rules for all of them:

- **Notifications.** The change is already stored when the event is called. The events cannot be cancelled.
- **Synchronous on the global thread:** the server thread on Paper, the global region thread on Folia. On Folia a
  listener must not touch worlds, entities or inventories there; schedule such work with the entity or region
  scheduler.
- **In order.** Start, then milestones in the order they were reached, then the end. Several milestones reached at
  once come as one event each, the lower threshold first.
- **At most once.** Every event is called at most once, also across restarts, and is never called later. It is lost
  if the server crashes between storing the change and the next tick, and also on a clean shutdown: a milestone that
  is only stored by the last flush in `onDisable` (contributions of the last seconds) is reached afterwards, but no
  `LiveOpsMilestoneReachEvent` is called for it, neither before the shutdown nor at the next start. If your plugin
  must not miss anything, compare when it starts: `getActiveRun()` (or `findRuns`) and `reachedMilestones()` /
  `outcome()` (see the NexusSeasons hook below).
- **Loading is not starting.** A run that keeps running over a restart calls no start event. A run that expired while
  the server was offline calls its `LiveOpsRunEndEvent` exactly once: after a clean shutdown in the first tick after
  the next start, so after all plugins are enabled; after a crash only when the server takes the run over, which is
  up to about two minutes after the last heartbeat of the crashed start. Until then `getActiveRun()` shows the run as
  `ACTIVE` with `endsAt()` in the past, and `addProgress` returns `false`.
- **Pause and resume events** exist since API version 2. On NexusLiveOps 1.0.x the classes are missing, and registering a
  listener class that uses them fails. Put them into their own listener class and register it only when
  `NexusLiveOpsApi.apiVersion() >= 2`.

## Threads

- `addProgress`, `getActiveRun`, `isMilestoneReached` and `getNextScheduledRun` can be called from **any thread**: the server thread, a Folia
  region or entity thread, the global region thread, an asynchronous task or a thread of your own. They read the
  in-memory state of NexusLiveOps and never block.
- `getRun` and `findRuns` read the database. They return at once; the future completes on the database thread of
  NexusLiveOps, and callbacks you attach before that (`thenAccept`, `whenComplete`) run there. Keep them short, never
  block in them (every write of NexusLiveOps waits meanwhile) and do not call the Bukkit API on worlds, players or
  inventories there. Switch threads yourself:

  ```java
  api.findRuns("mining-rush").thenAcceptAsync(runs -> {
      // global thread (Paper: server thread)
  }, task -> Bukkit.getGlobalRegionScheduler().execute(plugin, task));
  ```

  For a player, use `player.getScheduler().run(plugin, t -> ..., null)` instead.
- The events always come on the global thread (see above).

## Examples

### Count something your plugin tracks

```java
public final class QuestHook {

    private final NexusLiveOpsApi api = NexusLiveOpsApi.get();

    /** Called when a player completes a quest; any thread. */
    public void questCompleted(Player player, int points) {
        if (!api.addProgress(player.getUniqueId(), points, "quests")) {
            // no active run, paused, or NexusLiveOps is shutting down: nothing was counted
        }
    }
}
```

### React to the events

```java
public final class LiveOpsListener implements Listener {

    @EventHandler
    public void onMilestone(LiveOpsMilestoneReachEvent event) {
        getLogger().info("Milestone " + event.getMilestoneId() + " of " + event.getRun().campaignId()
                + " reached at " + event.getThreshold());
    }

    @EventHandler
    public void onEnd(LiveOpsRunEndEvent event) {
        if (event.getOutcome() == RunOutcome.SUCCESS) {
            // the community goal was reached
        }
    }
}
```

### Show the active run

```java
api.getActiveRun().ifPresent(run -> sender.sendMessage(run.campaignId() + ": " + run.progress() + "/"
        + run.target() + (run.state() == RunState.PAUSED ? " (paused)" : "")));
```

## Hook for NexusSeasons: liveops-goal

The condition `liveops-goal: <campaign>` (optionally `outcome: SUCCESS`) of NexusSeasons is met when a run of that
campaign ended with the wanted outcome during the current age. Because the events are at-most-once, the hook uses
both ways:

1. **On start** (in `onEnable`, after `isPluginEnabled("NexusLiveOps")`) it asks the database:

   ```java
   api.findRuns(campaignId).thenAccept(runs -> {
       boolean met = runs.stream().anyMatch(run -> run.outcome().orElse(null) == RunOutcome.SUCCESS
               && run.endedAt().map(at -> !at.isBefore(ageStartedAt)).orElse(false));
       // hand "met" over to the thread NexusSeasons evaluates its conditions on
   });
   ```

2. **While running** it listens to `LiveOpsRunEndEvent` and checks `getRun().campaignId()`, `getOutcome()` and
   `getRun().endedAt()` against the same rule.

A run that ends while NexusSeasons is not running (or in the crash window of the event) is found by step 1 at the
next start. Evaluating the condition twice for the same run is harmless; key it by `runId()` if NexusSeasons should
react only once.

## What happens when ...

| Situation | Result |
|---|---|
| NexusLiveOps is not installed | `isPluginEnabled` is `false`; `get()` would throw "not installed" |
| No run is active | `addProgress` `false`, `getActiveRun` empty, `isMilestoneReached` `false` |
| The run is paused | `addProgress` `false`, `getActiveRun` shows `PAUSED` |
| During the start of NexusLiveOps (before the run is loaded) | like no run |
| After `onDisable` of NexusLiveOps | `addProgress` `false`, `getActiveRun` empty, the futures fail with `IllegalStateException`; queued events are dropped |
| The database is down | `addProgress` keeps counting in memory; `getRun`/`findRuns` fail with `IllegalStateException` |
| Another server owns the run (same database; one database serves one server) | `addProgress` `false` |
| The run expired while the server was down after a crash | until the takeover (up to about 2 minutes after the last heartbeat): `getActiveRun` `ACTIVE` with `endsAt()` in the past, `addProgress` `false`; then `LiveOpsRunEndEvent` |
| A milestone was only stored by the shutdown flush | reached after the restart (`reachedMilestones()`), but no `LiveOpsMilestoneReachEvent` |
| A listener throws | logged by NexusLiveOps; the other listeners and the next events are called anyway |

## Versioning

`NexusLiveOpsApi.apiVersion()` returns the API version of the installed plugin (a method, not a constant, so it shows
the installed version, not the one you compiled against). The API is only extended, never broken: nothing is
removed or changed. `NexusLiveOpsApi` and `LiveOpsRun` are implemented by NexusLiveOps alone; new methods
in later versions are therefore not a breaking change, but do not implement them yourself. A `switch` over `RunState`
or `RunOutcome` needs a `default` branch, because later versions may add constants. New parts come with a higher
API version; check `apiVersion()` before using them.

| API version | NexusLiveOps | New |
|---|---|---|
| 1 | 1.0.0 | first version |
| 2 | 1.1.0 | `getNextScheduledRun()`, `LiveOpsScheduledRun`, `LiveOpsRunPauseEvent`, `LiveOpsRunResumeEvent` |

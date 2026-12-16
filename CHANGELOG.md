# Changelog

## 3.5.6 — 2026-12-16

### Fixed

- okhttp is now published as a compile-scope (`api`) dependency rather than runtime-only. `FeatureflipClient.get` takes an okhttp `Call.Factory`, so apps calling it need the type on their compile classpath. Without it, Kotlin 2.5 warns at every call site that relies on that parameter's default, and a build with `allWarningsAsErrors` fails. Apps no longer have to add okhttp themselves to compile against the SDK.

## 3.5.5 — 2026-11-16

### Security

- The SDK key is now redacted from every line the SDK writes to `System.err`, including error messages from the HTTP stack, and from the `IOException` a failed request throws. A `Call.Factory` or interceptor whose exception quotes the `Authorization` header used to hand the key to the host's logs and crash reporters. (#5167)

## 3.5.4 — 2026-11-03

### Fixed

- Stopping the stream no longer lets a connection that was still being opened go through. When `stop()` ran just as a connect was starting, for example on a quick switch to the background, during `close()` or when `identify()` reconnected, that connect could still open its stream after `stop()` returned and hold the connection open on the server until it timed out. It now checks that the stream is still running right before it connects, and gives up if it is not. A `stop()` that landed while `start()` was launching its connect loop also no longer leaves that loop retrying in the background, where it could eventually start polling beside a stopped stream. Flag values were never affected. (#4947)
- The connection ID sent with `identify()` can no longer belong to a connection that has been replaced. A late `connection-ready` from the previous connection could overwrite the current ID after a foreground restart, or put back the ID that `stop()` had just cleared, so `identify()` pointed the server at a closed connection. (#4946)

## 3.5.3 — 2026-11-03

### Fixed

- The on-disk flag cache now always ends up holding the flags the client is serving. Two updates for the same user, such as a stream update and a fallback poll or two stream updates handled on different threads, could finish writing to disk in the opposite order to the one they were applied in, leaving the older flags on disk. The next cold start served them until its first fetch returned, or indefinitely while offline. Each disk write is now tagged with the in-memory snapshot it came from, and a write older than the newest one already written is dropped. This also covers the cross-user case fixed in 3.5.2. (#4945)

## 3.5.2 — 2026-11-03

### Fixed

- The on-disk flag cache no longer keeps the previous user's flags after `identify()`. A poll or stream update applied just before `identify()` could finish writing to disk after the new user's flags, so the next cold start served the old user's values until its first fetch returned, or indefinitely while offline. A cache write for a user that a later `identify()` has replaced is now dropped. (#4937)
- `identify()` no longer drops a healthy stream connection it did not need to replace. When the stream had been started after `identify()` swapped users, `identify()` reconnected it anyway. (#4937)
- Failed polls, rejected or failed stream connections (including the HTTP status, so a revoked key shows as 401/403) and unparseable stream events are now logged to `System.err` instead of being swallowed, so they no longer look like a healthy client. An outage logs once per kind of failure (an HTTP status or an exception type), not on every retry, so a revoked key that follows an unreachable host is still reported. Behavior is unchanged: the SDK keeps serving its last known flags and retries. (#4937)

## 3.5.1 — 2026-11-03

### Fixed

- A response requested for the previous user can no longer overwrite the new user's flags after `identify()`. A poll or stream frame still on the wire when `identify()` swapped users used to replace the new user's values with the old ones until the next poll, and since 3.5.0 it also told `onUpdate` listeners about the flip. The same applied to `initialize()`'s first fetch when `identify()` finished before it, and to an `identify()` whose response arrived after a later `identify()` had already been applied. Each of these is now dropped, and the last `identify()` wins. (#4886)
- Closing the last handle while `initialize()` was still fetching no longer leaves a client that streams forever. `initialize()` used to start the data source, the event processor and the lifecycle observer on the released core anyway, and nothing could stop them. It now starts none of them, and logs that it was closed. Closing during `identify()` no longer reconnects the released core's stream either, and `initialize()` on a closed handle does nothing. (#4901)

## 3.5.0 — 2026-11-02

### Added

- `FeatureflipClient.onUpdate(listener)` registers a `FlagUpdateListener` and returns a function that unsubscribes it. The listener fires when a streamed update that changes a flag, or a removed flag, arrives, when a poll or connect snapshot changes anything, and after a successful `identify()`. It receives the keys that changed, sorted ascending and never empty. It does not fire during `initialize()` or after a failed `identify()`. Listeners run on the delivering thread, so they must not block. (#4883)

## 3.4.1 — 2026-10-30

### Fixed

- `track()` and read reporting now attribute events to the context's `userId` when it has no `user_id`. A context of `mapOf("userId" to "u1")` used to send events with no user. `user_id` still wins when both are set, and an empty string counts as a value. (#4518)

## 3.4.0 — 2026-10-20

### Added

- Every request now sends `User-Agent: featureflip-android/<version>`, on evaluate, identify, event posts and the SSE stream alike. The SDK previously sent OkHttp's default `okhttp/<x>`, which the Java SDK sends too, so Android usage could not be told apart from Java or from anything else built on OkHttp. The version is generated at build time from the version the release tag sets, so it cannot go stale between releases. (#4141)
- `FeatureflipConfig.wrapperName` and `wrapperVersion`, for libraries that wrap this SDK (a React Native or Kotlin Multiplatform bridge). The wrapper's token follows the SDK's in the User-Agent, e.g. `featureflip-android/<version> my-wrapper/1.0.0`. An invalid token is ignored with a warning rather than failing construction. (#4141)

## 3.3.0 — 2026-10-07

### Added

- The SDK now reports the flags your app reads. Each call to `boolVariation`, `stringVariation`, `numberVariation`, `jsonVariation` or `flagDetail` can queue an `Evaluation` event, which goes to `/v1/client/events` in the same batches as `track()` events. Reading a key the SDK doesn't have counts too, with no variation. A flag goes out at most once an hour per variation and user, however often it's read, and again each time the app comes back to the foreground. A repeat read costs no allocation and no network. Loading flags, streaming updates, `identify()` and inspectors aren't reads. That lets Featureflip archive a client-side flag nothing reads any more without forcing it. (#3545)
- `sendEvaluationEvents` on `FeatureflipConfig`, default `true`. While it's on, calls to `/v1/client/evaluate` and `/v1/client/identify` send `X-Featureflip-Reports-Evaluations: 1`, and the server stops counting every flag it sends as evaluated. Set it to `false` and neither the reads nor the header are sent, so the server counts every served flag again, as it did for earlier versions. Like the other options, it's fixed by the first `get()` for a client key, and a later `get()` with a different value logs a warning and keeps the first. Against an Evaluation API that predates the header nothing breaks. The server keeps counting served flags and the reads add to them. (#3545)

### Changed

- Evaluation counts for client-side flags changed meaning. They used to count every flag sent to the device on each launch and `identify()`. Now they count reads, deduplicated hourly, so expect a visible drop as your users upgrade. (#3545)
- Client-side flags are now visible to staleness detection. A flag the app is sent but never reads can start showing as stale, and on Team plans and above that can mean a batch of stale-flag notice emails. The numbers are right. They're just new. (#3545)

### Fixed

- On a real device the SDK now registers for the app's foreground and background events. The registration used to fail without an error, so the flush on going to the background never ran, and streaming neither paused in the background nor resumed when the app came back.  An error thrown while handling one of those events is now contained and logged to `System.err` instead of reaching the app's main thread. (#3545)
- Apps no longer hold a second streaming connection open from launch. Android reports the app as in the foreground the moment the SDK registers, and the SDK reconnected the stream it had just opened without closing the first one, which then stayed open in the background too. The SDK now resumes on foreground only what it paused on background, and a restarted stream always closes the connection it replaces. (#3545)
- Apps minified with R8 or ProGuard now work with no rules of their own. The jar ships its own keep rules, which both tools apply automatically. Without them a minified app got every flag's default value, sent its events as empty batches, and never saw the app go to the background or come back. Any keep rules you added for the SDK yourself can stay. (#3545)

## 3.2.2 — 2026-10-01

### Changed

- Dependency updates: `jackson-databind` and `jackson-module-kotlin` 2.22.2 → 2.22.3. No API or behavior changes.

## 3.2.1 — 2026-09-19

### Fixed

- `track()` events now reach the server. They were posted to `/v1/sdk/events`, which accepts server SDK keys only — so every batch came back `401`, which the event processor correctly classifies as permanent and discards. Nothing was retried and nothing was logged above debug, so `track()` was a public API that silently did nothing. Events now post to `/v1/client/events`, the client-surface ingest this SDK's other calls already use. `identify()` and flag evaluation were never affected — `identify()` round-trips `/v1/client/identify`, and evaluations are recorded server-side on this SDK's behalf. Requires an Evaluation API that serves that endpoint; against an older one, events are dropped exactly as before. (#3069)
- The polling fallback no longer ends the SSE stream. After five consecutive failures — about 31 seconds of unreachability, so an edge incident, a bad deploy or a network partition — this SDK stopped the streaming source and cleared its reference before starting the poller, and nothing ever re-opened it: the app lost real-time updates for the rest of its life and polled `/v1/client/evaluate` every 30 seconds until it was killed. Flag changes, kill switches included, then arrived up to a poll interval late. Polling is now additive — it covers the outage while the stream keeps retrying underneath at the capped backoff, and the next delivered configuration frame retires the poller. Retiring it matters as much as arming it: a poller left running beside a healthy stream reverts SSE deltas with its own whole-store replaces. (#3075)
- The consecutive-failure counter now resets on a delivered configuration frame rather than on the connection handshake. A server that accepts a connection and then closes it without sending anything satisfied the handshake on every cycle, so the counter never accumulated — and with the stream now retrying indefinitely, that is the case where the fallback above would never arm at all. (#3075)
- Three races around the fallback's lifetime are closed: a poll already in flight when the poller was retired could land afterwards and revert the stream's snapshot; a fallback callback arriving after `close()` could start a poller nothing could stop; and returning to the foreground could resurrect a just-retired one. (#3075)

## 3.2.0 — 2026-08-26

### Added

- `flushAndAwait()` and `closeAndAwait()`: suspending variants that return once the flush attempt has completed. `flush()` and `close()` keep their signatures and are now non-blocking, so use these where the buffered events matter more than returning promptly. Mirrors `flush()`/`close()` on the Swift and Flutter SDKs, which are awaitable for the same reason. (#2478)

### Changed

- `flush()` and `close()` no longer wait for the flush they start. This is the flip side of the fix above and it is a behaviour change, not only a threading one: a caller already on a background thread — a `Worker`, a `Service`, a JVM shutdown hook — that relied on `close()` having delivered the final batch now returns before the send completes, and loses it if the process exits immediately. Use `closeAndAwait()` (or `flushAndAwait()`) on those paths. (#2478)

### Fixed

- `flush()` and `close()` no longer perform a blocking network round-trip on the calling thread. Both reached `EventProcessor`'s inline OkHttp `execute()` directly, so on Android's main thread — where `close()` is typically called, from `onPause`/`onDestroy` — they threw `NetworkOnMainThreadException`, crashing the host app rather than dropping an event. Both now hand the request to a background dispatcher and return, matching the background-transition path that already did this correctly. (#2478)

- An explicit `client.flush()` no longer opens a second drain loop while one is already running. The in-flight latch added for #2456 guarded only the batch-size trigger, so the periodic flush, an explicit `client.flush()` and a size-triggered flush could enter the loop together — two request streams against an endpoint the backoff gate exists to protect, and worse, a success in one cleared the gate a failure in the other had just armed, re-opening the one-request-per-evaluation behaviour outright. A caller arriving while a drain is running now waits for it and returns, matching the js and node SDKs. Shutdown still bypasses coalescing, because it is the last drain there will ever be. (#2477)

- The first SSE reconnect after a healthy stream drops is now jittered to `[d/2, d]`, like every other backoff level. The drops this absorbs are fleet-wide — a single edge event severs every stream at once — so every client re-entered the backoff together and waited an identical delay, republishing the drop's own synchronisation as a reconnect spike one backoff later. Measured in production: a drop spread across 2.5–3.0 ms produced a reconnect spread of 26–46 ms. The delay never exceeds the previous one and stays strictly positive, so a stream that fails immediately still cannot busy-loop. (#2508)

## 3.1.0 — 2026-08-24

### Fixed

- A permanently rejected batch of analytics events is no longer retried forever. The flush restored the batch on *any* exception, so a 401/403 (rejected SDK key) or 400 (malformed body) would be re-sent indefinitely, starving every later event. Only a retryable failure — 5xx, 429, or a transport fault — is kept now; anything else is dropped and the flush moves on, so one rejected batch cannot block the backlog behind it. (#2456)
- A failing events endpoint no longer receives one request per recorded event. A restored batch leaves the buffer at or above the batch size, so every subsequent event re-fired the size trigger. That trigger now backs off for one flush interval after a retryable failure and will not start a second flush while one is running; the periodic job remains the retry vehicle. (#2456)
- A flush failure is now reported. It was swallowed by a bare `catch (_: Exception)`, so events could be retried or discarded with nothing written to the log. (#2456)
- `stop()` makes a single final attempt and discards the remainder, rather than restoring a batch into a buffer nothing will ever drain again. (#2456)

### Added

- The event buffer is now bounded, at 1000 events, shedding the oldest first. It previously had no bound at all: because a failed batch was always put back, a sustained outage grew it without limit. The bound is lower than the server SDKs' 10,000 because this is a mobile client. (#2456)

### Changed

- A flush sends one request per batch instead of one for the whole buffer. A backlog can now reach the buffer bound, and a body that size invites a 413 — which is not retryable, so the path meant to preserve the backlog would have been the one that discarded it. (#2456)

## 3.0.0 — 2026-08-20

### Fixed

- A closed handle serves the caller's default from every accessor and reports not-initialized. `close()` releases the shared core — stopping streaming and polling, shutting down the event processor — but the in-memory cache stayed readable, so a closed client kept evaluating against a frozen snapshot that could never update again while still reporting itself initialized. (#2295)

- A failed initial flag fetch is now diagnosable rather than swallowed by a bare `catch (_: Exception)`. (#2294)
### Changed

- **BREAKING:** the evaluation context now accepts any JSON value, not just strings. It was typed `Map<String, String>`, so this SDK could not send a JSON number — and the engine's equality coercion only engages for numbers, so a rule like `age Equals ["25.0"]` matched on web and Flutter and silently no-opped here (#2293).

  `FeatureflipConfig.context` and `identify()` now take `Map<String, Any?>`, as do `EvaluationEvent.context` and the data sources. Source-compatible for callers passing a string map; breaking for code **reading** `event.context[k]` as a `String`.

## 2.4.1 — 2026-08-05

### Fixed

- `LICENSE` is now the verbatim Apache-2.0 text. Three phrases in the operative sections had been reworded and the appendix dropped, which left automated license scanners unable to identify it. The license itself is unchanged; the file now says what it always claimed to.
- The README's License section said MIT. `LICENSE`, the published POM and the Maven Central listing have always said Apache-2.0, which is the actual license.
- The README's Gradle snippets pinned `1.0.0`, four minor versions behind. It is the copy mirrored to `canopy-labs/featureflip-android`, so that was the install line anyone reading the public repo got.

## 2.4.0 — 2026-07-29

### Added

- **`onEvaluation` inspector callback.** `inspectors` config option registering in-process observers fired on every evaluation. Notified from the four variation accessors after type coercion — `flagDetail()` and all-flags accessors stay silent so one decision is never double-counted. `reason` is the engine's kebab-case string forwarded verbatim; a flag absent from the snapshot synthesizes `flag-not-found` (#1914).

## 2.3.0 — 2026-07-13

### Fixed

- Outage-recovery hardening: reconnect-forever fallback and replace-on-reconnect (#1882).
- The connect-snapshot store replacement is keyed off the explicit `full: true` marker rather than event order, which was ambiguous when a delta arrived first (#1886).
- The SSE stream is stopped when falling back to polling, instead of being left open alongside it (#1902).

## 2.2.0 — 2026-06-19

### Added

- A generated anonymous `user_id` is persisted in `SharedPreferences` (via an optional `applicationContext` on config, with an in-memory fallback when absent) and injected at every evaluate/identify/SSE call, so anonymous users bucket consistently (#1467).

## 2.1.1 — 2026-06-03

### Changed

- Bumped `com.fasterxml.jackson.core:jackson-databind` and `com.fasterxml.jackson.module:jackson-module-kotlin` from 2.21.3 to 2.22.0.

## 2.1.0 — 2026-05-27

### Added

- **`FlagValue.prerequisiteKey`** — optional `String?` field that surfaces the prerequisite flag that caused this flag to serve its off variation. Populated by the server on `/v1/client/evaluate` and `/v1/client/identify` responses when `reason == "prerequisite-failed"`; `null` otherwise. Decoded from the JSON `prerequisiteKey` field. Serialization omits the field when null (matches the server's wire format and the Swift SDK), so cache files only carry it when meaningful. Pre-existing cache files written by older SDK versions decode cleanly with `prerequisiteKey == null`.

## 2.0.0 — 2026-04-09

### BREAKING

- **Public `FeatureflipClient.create()` / `configure()` / `shared()` entry points removed.** The only way to obtain a client is now the static factory `FeatureflipClient.get(config)`. The factory dedupes by client key: repeated calls with the same key return handles pointing at a single shared underlying client, making per-Activity / per-ViewModel / DI-scoped registration harmless instead of leaking SSE connections and background workers.

  **Migration:**

  Before (instance-based):
  ``kotlin
  val client = FeatureflipClient.create(config)
  client.initialize()
  ``

  Before (singleton):
  ``kotlin
  FeatureflipClient.configure(config)
  FeatureflipClient.shared().initialize()
  ``

  After:
  ``kotlin
  val client = FeatureflipClient.get(config)
  client.initialize()
  ``

  The factory IS the singleton — calling `get()` multiple times with the same `clientKey` always returns handles sharing one underlying shared client. No more `configure()` / `shared()` ceremony.

- **`close()` is now refcounted.** When multiple handles share one cached core, calling `close()` on one handle does not shut down the core — the SSE connection, event processor, and lifecycle observer stay alive until the last handle is closed. Double-closing the same handle is idempotent and does not double-decrement the refcount. `FeatureflipClient.forTesting(...)` clients are not cached by the factory and are always independent.

- **`config` is ignored on repeat calls for the same client key.** The first `get()` for a given key owns the config used by the shared core; subsequent `get()` calls with meaningfully different `baseUrl` / `streaming` / `pollIntervalMs` / `flushIntervalMs` / `flushBatchSize` / `initTimeoutMs` will log a warning to `System.err` and reuse the cached core's config.

### Added

- `FeatureflipClient.get(config)` — static factory, the new primary entry point. Also `get(config, callFactory)` for tests that need a custom OkHttp `Call.Factory`.
- Internal `SharedFeatureflipCore` class separating expensive resources (HTTP client, disk cache, streaming/polling data sources, event processor, lifecycle observer) from the public handle. Refcounted via `AtomicInteger` with a CAS loop.
- `FeatureflipClient.debugLiveCoreCount()` and `FeatureflipClient.debugRefCount(clientKey)` public diagnostics (marked "not part of the stable API surface") for tests and lifetime debugging.
- `FeatureflipClient.resetForTesting()` public test helper for clean slate between tests. Also marked "not part of the stable API surface".

### Changed

- `FeatureflipClient` is now a thin handle over `SharedFeatureflipCore`. All evaluation, identify, track, flush, and close operations delegate to the core.
- Concurrent `get(sameKey)` calls from multiple threads resolve to exactly one core construction via `ConcurrentHashMap.putIfAbsent` + refcounted `tryAcquire` retry loop.

### Removed

- `FeatureflipClient.create(config)` and `create(config, callFactory)`.
- `FeatureflipClient.configure(config)`.
- `FeatureflipClient.shared()`.
- `FeatureflipClient.resetShared()` (replaced by `resetForTesting()`).

## 0.1.0

Initial release.

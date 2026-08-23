# Feature Considerations

This page records feature ideas that have been considered for pipewisp but are
not currently planned for implementation.

The purpose of this page is not to permanently reject these ideas. It preserves
the reasoning behind previous decisions so that the same design questions do
not need to be rediscovered from scratch.

Features should be reconsidered when a concrete use case demonstrates that the
current composition-oriented design is insufficient.

See [Design Principles](Design-Principles) for the principles used when
evaluating these ideas.

---

## Native multiple hooks

**Status:** Deferred

### Idea

Allow multiple hooks to be registered for the same lifecycle event, for
example:

```sh
pipewisp \
  --on 'ledctl on' \
  --on 'notify-start'
```

### Why it could be useful

Multiple side effects for a single lifecycle event are a natural requirement.
Native support could also make such configurations more compact.

### Why deferred

The same behavior can already be expressed by composing multiple pipewisp
processes:

```sh
producer \
  | pipewisp --on 'ledctl on' \
  | pipewisp --on 'notify-start' \
  | consumer
```

This keeps each pipewisp instance simple and allows each hook to have its own
configuration and failure behavior.

Adding native multiple-hook support would introduce ordering and failure-policy
questions into the core interface without a demonstrated need that composition
cannot satisfy.

### Reconsider when

Reconsider native multiple hooks if a concrete use case requires hooks to share
the exact same lifecycle state, ordering semantics, or other behavior that
cannot be represented cleanly by composing pipewisp processes.

---

## `PIPEWISP_SIGNAL`

**Status:** Deferred

### Idea

Expose the handled signal to the `off` hook when termination was caused by a
signal.

For example:

```text
PIPEWISP_EVENT=off
PIPEWISP_REASON=signal
PIPEWISP_SIGNAL=SIGTERM
```

### Why it could be useful

pipewisp already distinguishes handled signals internally, including their
resulting exit status.

Exposing the signal would preserve that information in the generic hook
context and allow hooks to distinguish, for example, SIGINT from SIGTERM.

### Why deferred

In typical cleanup scenarios, SIGINT and SIGTERM lead to the same action.

There is currently no concrete use case requiring an `off` hook to behave
differently depending on which handled signal caused shutdown.

The fact that the information is inexpensive to expose is not, by itself, a
reason to expand the public hook context.

### Reconsider when

Reconsider `PIPEWISP_SIGNAL` when a real use case requires different hook
behavior for different handled signals.

---

## Structured / JSON verbose output

**Status:** Deferred

### Idea

Provide machine-readable diagnostics, for example JSON Lines:

```json
{"type":"event","event":"idle","bytes":4096,"elapsed_ms":2134}
{"type":"hook","event":"idle","state":"exit","exit_code":0,"duration_ms":6}
```

### Why it could be useful

Structured output is easier to ingest into logging systems and avoids relying
on text parsing for automated analysis.

### Why deferred

The initial `--verbose` feature is intended primarily for interactive
diagnostics.

Its plain output is deliberately grep-friendly:

```text
pipewisp: type=event event=idle bytes=4096 elapsed_ms=2134
pipewisp: type=hook event=idle state=exit exit_code=0 duration_ms=6
```

Providing JSON would encourage consumers to depend on the diagnostic schema,
effectively creating another stable machine-readable interface that would need
compatibility consideration.

There is currently no concrete requirement for such an interface.

### Reconsider when

Reconsider structured diagnostics when users need to reliably ingest pipewisp
diagnostics into logging or observability systems and the plain diagnostic
format is insufficient.

---

## Asynchronous hooks

**Status:** Deferred

### Idea

Allow hooks to execute asynchronously so stream processing does not wait for a
hook to finish.

### Why it could be useful

Long-running hooks could execute without delaying stream processing.

This may appear attractive for operations such as notifications or telemetry.

### Why deferred

Synchronous hooks provide simple and deterministic lifecycle semantics.

Making hooks asynchronous introduces questions around:

- overlapping hook executions;
- lifecycle event ordering;
- process shutdown while hooks are still running;
- timeout and cancellation behavior;
- hook failure propagation;
- resource cleanup.

Commands that intentionally need detached behavior can already implement that
behavior outside pipewisp.

Adding asynchronous execution to the core would therefore introduce
substantial lifecycle complexity without a demonstrated requirement.

### Reconsider when

Reconsider asynchronous hooks when a concrete use case cannot be implemented
cleanly with an external command or composition and requires pipewisp itself to
manage concurrent hook lifecycles.

---

## First-data timeout

**Status:** Deferred

### Idea

Detect when no input data has arrived within a configured duration after
pipewisp starts.

For example:

```sh
pipewisp \
  --first-data-timeout 5s \
  --on-first-data-timeout 'notify-send "no data"'
```

Unlike `idle`, this would represent the state before the stream has ever
become active.

A possible lifecycle would be:

```text
on
 |
 +-- first-data-timeout
 |       |
 |       +-- first-data
 |
 +-- first-data
         |
         +-- idle <-> resume
```

A timeout event would not necessarily terminate pipewisp. It could remain a
lifecycle notification and allow policy to be implemented by the hook.

### Why it could be useful

pipewisp is in a natural position to know that the stream has started but no
data has arrived yet.

This could be useful for unattended pipelines where starting successfully but
never producing data is itself a condition worth observing.

It is also semantically different from `idle`: an idle stream was previously
active, while a stream waiting for its first byte has never become active.

### Why deferred

There is currently no concrete use case that justifies adding another
lifecycle event and its associated CLI surface.

For interactive use, a pipeline that fails to produce its first data would
normally be stopped manually and the producer investigated rather than waiting
for pipewisp to report a timeout.

For unattended operation, supervision or monitoring outside pipewisp may also
be a more appropriate place to enforce startup policy.

Although pipewisp can observe this state accurately, observability alone is
not sufficient reason to expand the lifecycle model.

### Reconsider when

Reconsider first-data timeout when a real unattended-pipeline use case needs
to distinguish "started but has never produced data" from ordinary idle
behavior, and external supervision or composition cannot express the desired
behavior cleanly.


# Lifecycle and Hook Considerations

This page records deferred ideas that would change pipewisp's lifecycle events
or hook execution model.

See [Feature Considerations](Feature-Considerations) for the index and the
principles used to evaluate these ideas.

---

## Native multiple hooks

**Status:** Deferred

### Idea

Allow multiple hooks to be registered for the same lifecycle event, for
example:

```sh
pipewisp \
  --on-ready 'ledctl on' \
  --on-ready 'notify-start'
```

### Why it could be useful

Multiple side effects for a single lifecycle event are a natural requirement.
Native support could also make such configurations more compact.

### Why deferred

The same behavior can already be expressed by composing multiple pipewisp
processes:

```sh
producer \
  | pipewisp --on-ready 'ledctl on' \
  | pipewisp --on-ready 'notify-start' \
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

---

## State hooks / `--on-active`

**Status:** Deferred

### Idea

Keep the current lifecycle event model (`ready`, `first-data`, `idle`, `resume`,
and `shutdown`) while also exposing a state-oriented hook such as `--on-active`.

The hook would run whenever the stream enters the active state, whether that
happens when the first data is observed or when data resumes after an idle
period.

### Why it could be useful

A command that should run whenever the stream becomes active currently needs
to be configured for both `first-data` and `resume`.

An `--on-active` hook could reduce that duplication and let users express the
shared behavior directly.

### Why deferred

The existing events already distinguish the two meaningful transitions:
initial activity is `first-data`, while renewed activity after inactivity is
`resume`.

Adding `--on-active` would introduce state alongside events as a second public
concept. That would require defining how state hooks relate to event hooks,
including their ordering, context, failure behavior, and documentation.

Reducing configuration duplication alone does not justify that additional
public model, and there is currently no concrete use case that requires an
active-state hook rather than separate `first-data` and `resume` hooks.

### Reconsider when

Reconsider state hooks when a concrete use case needs identical behavior
across initial and resumed activity, and expressing that behavior through the
existing event hooks creates a practical problem beyond minor configuration
duplication.

---

## First-output hook

**Status:** Deferred

### Idea

Add a lifecycle hook such as `--on-first-output` that runs exactly once after
the first successful write of one or more passthrough bytes to stdout.

A possible ordering would be:

```text
first-data
    |
    +-- first successful stdout write
            |
            +-- first-output
```

The hook context would use an event such as:

```text
PIPEWISP_EVENT=first-output
PIPEWISP_BYTES=1
```

### Why it could be useful

`first-data` is observed after the first non-empty input read and before those
bytes are written to passthrough stdout. A downstream write can still fail or
the downstream consumer can already be closed after that event.

A first-output hook could support a side effect that should begin only after
pipewisp has successfully forwarded at least one byte, rather than when input
activity is first observed.

### Why deferred

There is currently no concrete use case that requires this distinction. For
typical activity indicators and lifecycle notifications, observing the first
input data is the meaningful transition and the existing `first-data` hook is
sufficient.

The event would also add semantics directly beside the data path. Its contract
would need to define:

- whether a partial write returning both `n > 0` and an error triggers the
  event;
- ordering relative to `first-data`, idle, resume, and shutdown;
- strict hook-failure behavior after bytes have already reached stdout;
- the exact `PIPEWISP_BYTES` snapshot;
- effects on `io.Copy`, `WriterTo`, `ReaderFrom`, and zero-copy fast paths; and
- behavior for writers that report unusual short-write results.

Most importantly, a successful `Write` only means that the configured stdout
writer accepted bytes. It does not prove that a downstream process parsed,
persisted, displayed, or otherwise acted on them. The name and documentation
would need to avoid implying end-to-end delivery acknowledgment.

Adding another public event and copy-path observation barrier is not justified
without a workflow that needs precisely the guarantee pipewisp can provide.

### Reconsider when

Reconsider a first-output hook when a concrete use case must run a side effect
only after at least one successful stdout write, `first-data` is observably too
early, and writer acceptance is a sufficient guarantee without downstream
acknowledgment.

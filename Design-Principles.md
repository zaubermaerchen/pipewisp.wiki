# Design Principles

pipewisp is a small stream-lifecycle tool. It passes a byte stream through
unchanged while running commands at meaningful lifecycle transitions. These
principles define the boundary of the core tool and provide criteria for future
feature decisions.

## Preserve the data path

Standard output is reserved exclusively for the original input stream. The
stream is passed through byte-for-byte and in order. Hook output and pipewisp
diagnostics must not contaminate that data path; hook stdout and stderr are
therefore both directed to pipewisp's stderr.

This makes it safe to insert pipewisp between a producer and consumer without
changing the consumer's input format.

## Treat hooks as lifecycle side effects

Hooks observe stream lifecycle events and cause side effects. They are not
stream transformations and do not receive the passthrough stream on stdin.
Transforming, filtering, or interpreting data belongs in another process in the
pipeline.

Lifecycle events describe meaningful state around the stream, such as readiness
before stream processing (`ready`), observation of the first data (`first-data`),
transitions to and from inactivity (`idle` and `resume`), and lifecycle shutdown
(`shutdown`).

## Prefer composition over built-in complexity

Before adding CLI options or runtime semantics, first ask whether ordinary Unix
tools or multiple pipewisp processes can express the behavior naturally.
Composition keeps each process understandable and gives each step an independent
command, timeout, and error policy.

For example, multiple side effects at the same point in a pipeline can be
composed as separate pipewisp processes:

```sh
producer \
  | pipewisp --on-ready 'ledctl on' \
  | pipewisp --on-ready 'notify-start' \
  | consumer
```

Native multiple-hook support is not currently justified. It should be
reconsidered when a concrete use case requires shared lifecycle state, ordering
semantics, or another guarantee that process composition cannot express
adequately. The same test applies to requests for per-hook timeouts or error
policies: composition is preferred while independent pipewisp processes model
the desired behavior cleanly.

## Fill the gap, not the whole space

pipewisp exists to fill a narrow gap between existing Unix tools: observing
byte-stream lifecycle transitions and connecting them to external commands. It
should not absorb neighboring responsibilities merely because implementing
them would be convenient.

The intended boundary is:

```text
Transport        -> socat / nc
Progress / rate  -> pv
Timestamps       -> ts
Log routing      -> logger
Lifecycle hooks  -> pipewisp
```

`"possible to implement" != "belongs in the core"`

When an adjacent requirement can be solved naturally through composition,
pipewisp should leave it to the existing external tool. A built-in feature is
justified only when it represents lifecycle meaning that pipewisp uniquely
observes or when composition cannot express the required behavior cleanly.

This principle was inspired by the Findy Code idea of *sukima-kagu OSS*
("gap-filling furniture OSS"): a focused tool can be valuable precisely because
it fits a narrow space without trying to furnish the whole room.

## Keep the core small

pipewisp should remain focused on byte-preserving passthrough and stream
lifecycle observation. It is not intended to become a general-purpose event
processor, workflow engine, notification framework, or policy engine.

A feature being possible to implement is not enough reason to add it. Core
features should strengthen pipewisp's focused lifecycle model without creating
a second, more general framework inside the tool.

## Run hooks synchronously by default

Lifecycle hooks are synchronous: pipewisp waits for each hook invocation before
continuing the corresponding transition. This gives ordering and completion
clear meanings and keeps cleanup and exit behavior predictable.

Asynchronous execution would change lifecycle ordering, process ownership,
cleanup, timeout, and exit-status semantics. It should be considered only for a
concrete use case that cannot be handled by letting the external hook command
manage its own asynchronous work.

## Expose generic context, not domain-specific integrations

Notifications, LEDs, metrics, logging systems, and similar integrations belong
in external hook commands rather than in pipewisp. pipewisp exposes generic
lifecycle context through `PIPEWISP_*` environment variables:

- `PIPEWISP_EVENT`
- `PIPEWISP_BYTES`
- `PIPEWISP_DURATION_MILLISECONDS`
- `PIPEWISP_REASON` for applicable `shutdown` events

External commands can translate this context into domain-specific behavior.
Adding a new integration should not require pipewisp to know the integration's
protocol or policy.

## Add lifecycle events for lifecycle meaning

A new lifecycle event should represent a meaningful stream state or transition
that composition cannot express naturally. Events are not arbitrary periodic
callbacks, data-processing callbacks, or a generic event subscription system.

When evaluating a proposed event, ask:

1. Does it describe stream lifecycle rather than the contents of the stream?
2. Is the observation difficult or unnatural to express by composing existing
   pipewisp instances and ordinary pipeline tools?
3. Can its ordering, context, error handling, and exit behavior be defined
   without turning pipewisp into a general event processor?

## Documentation boundary

The README is user documentation. It should keep the information needed to
install, run, and operate pipewisp, including:

- the overview and core concept;
- install, build, and release download instructions;
- basic usage and lifecycle behavior;
- the CLI reference and examples;
- hook environment variables; and
- exit status, signals, cleanup, and other operational behavior.

Essential CLI and runtime reference material should not be moved out of the
README merely to make it shorter.

The Wiki holds contributor-oriented design rationale: why a behavior exists,
why the core intentionally omits some features, and how to decide between
composition and new built-in functionality. The README should link here without
requiring users to consult the Wiki to operate the tool correctly.

# Context and Observability Considerations

This page records deferred ideas that would expand hook context, instance
metadata, or diagnostic output.

See [Feature Considerations](Feature-Considerations) for the index and the
principles used to evaluate these ideas.

---

## `PIPEWISP_SIGNAL`

**Status:** Deferred

### Idea

Expose the handled signal to the `shutdown` hook when termination was caused by a
signal.

For example:

```text
PIPEWISP_EVENT=shutdown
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

There is currently no concrete use case requiring a `shutdown` hook to behave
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

## `--tag`

**Status:** Deferred

### Idea

Allow a pipewisp instance to carry one or more group labels in addition to its
identity, for example:

```sh
pipewisp --name camera-1 --tag camera --tag production
```

Tags could be exposed in diagnostics or hook context so output from multiple
instances could be grouped and filtered with tools such as `grep`.

### Why it could be useful

`--name` identifies a specific pipewisp instance. Tags could classify several
instances under shared labels, making it easier to search diagnostics or apply
common external behavior across a group.

### Why deferred

The current `--name` option provides sufficient identity for the demonstrated
diagnostic and hook use cases.

Tags would add more specification surface than a single label suggests. The
interface would need to define whether multiple values are allowed, how
duplicates are handled, whether order is significant, which characters are
valid, and how tags are represented in diagnostics and exposed to hook
commands.

There is currently no concrete demand that justifies establishing those
semantics as part of the public interface.

### Reconsider when

Reconsider `--tag` when users need to classify multiple named instances for a
specific diagnostic or hook workflow and external naming conventions are not
sufficient.

---

## `PIPEWISP_NAME`

**Status:** Deferred

### Idea

Expose the identity configured by `--name` to hook commands:

```text
PIPEWISP_NAME=relay
```

For example:

```sh
pipewisp --name relay --on-idle 'notify-idle'
```

The hook could then use the same instance identity that pipewisp uses in its
runtime diagnostic prefix.

### Why it could be useful

A shared hook command may be used by several named pipewisp instances. Passing
the configured name automatically would let that command identify its source
without repeating the identity in a separate environment variable or command
argument.

It could also prevent the diagnostic name and the identity supplied manually to
the hook from drifting apart.

### Why deferred

`--name` currently has one deliberately narrow purpose: identifying the source
of pipewisp-generated runtime diagnostics when several instances are composed.
It does not change hook commands, hook output, or hook context.

The existing environment behavior can already express the proposed hook input.
Unknown `PIPEWISP_*` variables are preserved, so a caller may explicitly use:

```sh
PIPEWISP_NAME=relay \
  pipewisp --name relay --on-idle 'notify-idle'
```

Making `PIPEWISP_NAME` owned context would also require compatibility decisions.
In particular, the interface would need to define whether a parent value is
replaced, preserved, or removed when `--name` is present or absent. Existing
callers may already use that currently unowned variable.

Avoiding a duplicated value alone does not yet justify expanding the public
hook context and changing the treatment of an inherited environment variable.

### Reconsider when

Reconsider `PIPEWISP_NAME` when a concrete workflow reuses one hook across
named instances and needs the diagnostic identity inside that hook, and
supplying the identity explicitly creates a practical mismatch or maintenance
problem.

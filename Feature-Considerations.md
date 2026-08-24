# Feature Considerations

This page indexes feature ideas that have been considered for pipewisp but are
not currently planned for implementation.

The purpose of this index is not to permanently reject these ideas. The linked
pages preserve the reasoning behind previous decisions so that the same design
questions do not need to be rediscovered from scratch.

Features should be reconsidered when a concrete use case demonstrates that the
current composition-oriented design is insufficient.

See [Design Principles](Design-Principles) for the principles used when
evaluating these ideas.

Detailed rationale is grouped into two pages:

- [Lifecycle and Hook Considerations](Lifecycle-and-Hook-Considerations)
- [Context and Observability Considerations](Context-and-Observability-Considerations)

The headings below preserve the original Feature Considerations anchors while
providing a concise index of the deferred ideas.

---

## Native multiple hooks

**Status:** Deferred

Allow more than one hook for the same lifecycle event. Composition already
expresses the behavior without adding ordering and failure-policy semantics to
one instance.

[Read the full rationale.](Lifecycle-and-Hook-Considerations#native-multiple-hooks)

---

## Asynchronous hooks

**Status:** Deferred

Run hooks without delaying stream processing. This would add overlapping hook
lifecycles, process ownership, cancellation, cleanup, and failure semantics.

[Read the full rationale.](Lifecycle-and-Hook-Considerations#asynchronous-hooks)

---

## First-data timeout

**Status:** Deferred

Observe a stream that starts but never produces its first data. No unattended
pipeline use case currently justifies a new lifecycle event and CLI surface.

[Read the full rationale.](Lifecycle-and-Hook-Considerations#first-data-timeout)

---

## State hooks / `--on-active`

**Status:** Deferred

Run one hook for both initial and resumed activity. Existing `first-data` and
`resume` events already describe the distinct transitions.

[Read the full rationale.](Lifecycle-and-Hook-Considerations#state-hooks----on-active)

---

## First-output hook

**Status:** Deferred

Run a hook after the first successful stdout write. The distinction from
`first-data` has no concrete use case yet and would add copy-path semantics.

[Read the full rationale.](Lifecycle-and-Hook-Considerations#first-output-hook)

---

## `PIPEWISP_SIGNAL`

**Status:** Deferred

Expose the exact handled signal to the shutdown hook. Current cleanup use cases
do not need to distinguish handled signals.

[Read the full rationale.](Context-and-Observability-Considerations#pipewisp_signal)

---

## Structured / JSON verbose output

**Status:** Deferred

Provide machine-readable diagnostics. This would create another schema with
compatibility obligations beyond the current human-oriented verbose output.

[Read the full rationale.](Context-and-Observability-Considerations#structured--json-verbose-output)

---

## `--tag`

**Status:** Deferred

Classify multiple named instances under shared labels. No concrete workflow
currently justifies the additional identity and representation semantics.

[Read the full rationale.](Context-and-Observability-Considerations#--tag)

---

## `PIPEWISP_NAME`

**Status:** Deferred

Expose the diagnostic identity to hook commands. Callers can currently pass an
explicit environment value, while owned context would introduce compatibility
decisions.

[Read the full rationale.](Context-and-Observability-Considerations#pipewisp_name)

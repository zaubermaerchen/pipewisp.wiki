# pipewisp Wiki

This Wiki records contributor-oriented design rationale for pipewisp: why the
tool has its current boundaries, which alternatives have been considered, and
what evidence would justify revisiting deferred ideas.

## Documentation

- [README](https://github.com/zaubermaerchen/pipewisp#readme) is the complete
  user-facing reference for installation, CLI usage, lifecycle behavior, hook
  context, diagnostics, signals, and exit status.
- [Design Principles](Design-Principles) explains how new behavior is evaluated
  and why pipewisp favors a small, composition-oriented core.
- [Feature Considerations](Feature-Considerations) records ideas that have been
  considered but are not currently planned, together with the conditions for
  reconsidering them.

## Project planning

Accepted proposals and implementation progress belong in the
[issue tracker](https://github.com/zaubermaerchen/pipewisp/issues) and
[milestones](https://github.com/zaubermaerchen/pipewisp/milestones), rather than
being duplicated in the Wiki.

The current operational-hardening and observability candidates are grouped in
the [v0.4 milestone](https://github.com/zaubermaerchen/pipewisp/milestone/4).

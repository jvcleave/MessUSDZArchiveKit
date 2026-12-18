# MessUSDZArchiveKit Agent Guidance

Start with the package's current source, tests, and public contract in the
[README](README.md). The [internal documentation index](docs/internal/INTERNAL_DOCUMENTATION.md)
routes to maintainer records. Check plans and handoffs against the current code.

## Package Boundary

- Keep archive writing in this package. Callers own USD authoring, staging,
  and publication of finished archives.
- Preserve member order, stored ZIP32 entries, payload alignment, and cleanup
  of incomplete output when changing the writer. Update the public contract
  when behavior changes.
- Work in this package's Git root and preserve unrelated working-tree changes.

## Verification

For documentation-only work, review the diff, run `git diff --check`, and check
changed links. For changes to writer behavior, run the narrowest relevant
existing SwiftPM tests with a stable scratch path outside the checkout.

```sh
swift test --scratch-path "${MESS_BUILD_CACHE_ROOT:-$HOME/Library/Developer/Xcode/DerivedData/MESS-LocalBuilds}/MessUSDZArchiveKit"
```

## Task Handoffs

For requested checkpoints or work likely to span multiple stages or be
interrupted, start a task-specific file at
`docs/internal/handoffs/<task-slug>.md` using the
[handoff template](docs/internal/handoffs/TEMPLATE.md).

- Record one bounded milestone, its completion criteria, the relevant files,
  and the current constraints.
- Update the handoff after a coherent stage or verification result and before
  pausing. Capture the outcome and the next concrete action.
- To resume, read the handoff and check `git status`, the scoped diff, and
  recent commits before taking the next action. Consult earlier discussion
  when the handoff and repository state lack a required decision, constraint,
  or authorization.

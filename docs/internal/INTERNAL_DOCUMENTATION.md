# Internal Documentation

Use the current source, tests, and adopted package contracts to verify behavior.
Keep the README current for package users. Use the repository guidance for
working rules and verification.

| Start here | Purpose |
| --- | --- |
| [Package README](../../README.md) | Requirements, public usage, and caller responsibilities |
| [Agent guidance](../../AGENTS.md) | Package boundaries, verification, and handoff workflow |
| [Archive writer](../../Sources/MessUSDZArchiveKit/USDZArchiveWriter.swift) | Current archive-writing implementation |
| [Archive writer tests](../../Tests/MessUSDZArchiveKitTests/USDZArchiveWriterTests.swift) | Existing checks for alignment, CRCs, input validation, and cancellation |
| [Package consumers](architecture/CONSUMERS.md) | Direct callers, downstream app dependencies, and the shared workspace pin |

## Documentation Layout

Follow the MessScene layout as material is added. Use `architecture/` for
adopted design and current implementation contracts, `todos/` for open plans,
and `reports/` for findings with lasting value. Link new references here.

## Task Handoffs

[Handoffs](handoffs/) hold task-specific milestones, verification outcomes, and
recovery steps. Use a short, descriptive filename and start from the
[handoff template](handoffs/TEMPLATE.md).

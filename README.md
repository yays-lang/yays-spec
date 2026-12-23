# YAYS Specification

YAYS ("YAYS: A YAML Subset", pronounced *yays*, rhymes with *days*) is the strict
subset of YAML 1.2 that lines up with JSON, plus end-of-line comments.

```yaml
# Comments are allowed, and carry no data.
name: example
port: 8080            # an integer
version: "1.10"       # a string: anything quoted is
enabled: true         # a boolean
country: no           # a string: YAML 1.2 has no yes/no booleans
tags: [web, api]
servers:
  - host: alpha.example.com
    roles: []
notes: |
  Multi-line text uses
  a block scalar.
```

- **Every YAYS document is a valid YAML 1.2 document.** YAYS adds no syntax.
- **The data model is JSON's**: mappings, sequences, strings, numbers, booleans and
  null. No anchors, aliases, tags, multiple documents or complex keys.
- **Plain scalars have YAML 1.2's core types.** `8080`, `3.14`, `true` and `null` load
  as a number, a float, a boolean and null, as keys too; everything else is a string.
  Data dumped and loaded again has the same types.
- **Differences are reported.** A loader logs every scalar that YAML 1.1 tools read
  differently (`yes`, `0777`, dates). A dumper warns when JSON output turns a key
  that is not a string into one.
- **Anything outside the subset is an error**, reported with its position.

## Documents

| File | Contents |
|------|----------|
| [SPEC.md](SPEC.md) | The normative specification: syntax subset, data model, loading, dumping, conformance, grammar, open questions. |
| [DESIGN.md](DESIGN.md) | Goals, non-goals and the reasoning behind each decision. |
| [IMPLEMENTING.md](IMPLEMENTING.md) | Informative guide for implementers: processing model, shared rules, pitfalls, testing. |
| [CHANGELOG.md](CHANGELOG.md) | Changes between spec versions. |

## Status

**Version 0.1.0, a draft.** Nothing is stable before 1.0: a minor version may change
any rule, and several questions are open (SPEC.md, Appendix B). Patch versions
(`0.1.x`) correct or clarify the text and change no requirement. Supported versions:
`0.1`.

## Implementations

| Implementation | Language | Status |
|----------------|----------|--------|
| [py-yays](https://github.com/yays-lang/py-yays) | Python | Implements `0.1.x` |

A shared conformance test suite is planned. Tests cite the spec section they check
(e.g. `SPEC §8.2 rule 4`).

## Contributing

The spec leads its implementations: behavior changes and clarifications land here
first. Each change is a topic on its own branch (`spec/<topic>`, `docs/<topic>`),
reviewed and then merged into `develop`; see `yays-project/DEVELOPMENT.md`, which
applies Back to the Drawing Board, for branching and releases. Planned work and open decisions are tracked in
`yays-project/yays-spec/`.

## License

Copyright 2026 K. Joni Harker.

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) and
[NOTICE](NOTICE).

SPDX-License-Identifier: Apache-2.0

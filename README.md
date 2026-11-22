# YAYS Specification

YAYS ("YAYS: A YAML Subset", pronounced *yays*, rhymes with *days*) is the strict
subset of YAML 1.2 that lines up with JSON, plus end-of-line comments.

```yaml
# Comments are allowed, and carry no data.
name: example
port: 8080            # loads as the string "8080"
enabled: true         # loads as the string "true"
tags: [web, api]
servers:
  - host: alpha.example.com
    roles: []
notes: |
  Multi-line text uses
  a block scalar.
```

- **Every YAYS document is a valid YAML 1.2 document.** YAYS adds no syntax.
- **The data model is JSON's**: mappings, sequences, strings and null. No anchors,
  aliases, tags, multiple documents or complex keys.
- **Every scalar loads as a string, except null.** `8080`, `3.14` and `true` load
  as `"8080"`, `"3.14"` and `"true"`; `null` (or an empty value) loads as null,
  distinct from `""`. Converting values is the application's job. A generic YAML
  parser sees the same structure and nulls, but typed numbers and booleans.
- **Casts are reported.** When a value would have been a number or boolean in
  YAML (on load), or is one in the input (on dump), the processor warns once per
  call and logs every cast.
- **Anything outside the subset is an error**, reported with its position.

## Documents

| File | Contents |
|------|----------|
| [SPEC.md](SPEC.md) | The normative specification: syntax subset, data model, loading, dumping, conformance, grammar, open questions. |
| [DESIGN.md](DESIGN.md) | Goals, non-goals and the reasoning behind each decision. |
| [IMPLEMENTING.md](IMPLEMENTING.md) | Informative guide for implementers: processing model, shared rules, pitfalls, testing. |
| [CHANGELOG.md](CHANGELOG.md) | Changes between spec versions. |

## Status

**Version 0.1, working draft.** Nothing is stable yet, and several questions are
open (SPEC.md, Appendix B). No version has been released, so no versions are
supported yet.

## Implementations

| Implementation | Language | Status |
|----------------|----------|--------|
| py-yays | Python | In development |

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

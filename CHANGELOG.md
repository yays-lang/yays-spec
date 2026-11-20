# Changelog

All notable changes to the JAML specification. Versions are `MAJOR.MINOR`; see
[DESIGN.md](DESIGN.md#how-the-spec-evolves).

## Unreleased

### Added

- First draft of the specification (SPEC.md, version 0.1): YAML 1.2.2 subset,
  JSON data model, strings-only schema, cast definition and reporting, loading,
  dumping, conformance, informative grammar, open questions Q1–Q8.
- DESIGN.md with goals, non-goals and rationale.
- README.md.

### Changed

- Flow collections allow a single trailing `,` (§8.1, §8.2); dumpers should not
  write one (§12.4).
- A document with no node is an error (§6.5). Decides open question Q1.
- Dumpers have two output modes, jaml (default) and json (§12.4–§12.6). In jaml
  mode, quoting strings that the core schema would type is an option, off by
  default; json mode quotes every scalar. Decides open question Q2.
- Dumpers cast integer, float, boolean and null mapping keys like values, and
  refuse mappings whose keys collide after casting (§12.1). Decides open
  question Q3.
- Dumpers refuse keys too long to write as JAML keys (§12.4 rule 6).

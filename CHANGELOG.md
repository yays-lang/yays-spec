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
- Dumpers cast integer, float and boolean mapping keys like values, and
  refuse mappings whose keys collide after casting (§12.1). Decides open
  question Q3.
- Null is kept as a value: plain `null`, `Null`, `NULL`, `~` and empty values load
  as null (e.g. Python `None`), distinct from `""`, and are no longer casts. Null
  values dump as `null` in both modes; null keys are refused. Strings that
  would load as null are always quoted on dump (§2.2, §3.1, §11, §12).
- Plain keys the core schema would type (`200:`, `true:`, `null:`) are permitted,
  loaded as strings and reported as casts (§9.5). Decides open question Q8.
- The text format for dumped floats is implementation-defined, with at least
  IEEE 754 binary16 precision (without binary16's range limits); dumpers should
  round-trip the host float type exactly (§12.2.1). Decides open question Q4.
- Directives, including `%YAML 1.2`, are not permitted (§6.3). Decides open
  question Q7.
- Files use the `.jaml` extension (§14.1). The media type remains open (Q6).
- `\u` surrogate pairs in double-quoted scalars are combined into one code point
  and reported (warning once per load, detail record per pair), with an option to
  reject them; lone surrogates are errors; dumpers never write surrogate escapes
  (§9.3, §11.5, §12.4). Decides open question Q5.
- Dumpers refuse keys too long to write as JAML keys (§12.4 rule 6).

# Changelog

All notable changes to the YAYS specification. Versions are `MAJOR.MINOR`; see
[DESIGN.md](DESIGN.md#how-the-spec-evolves).

## Unreleased

Version 0.1 has not been released. Until it is, this section describes the draft
as a whole; the commit history records how it changed while being written.

### Changed

- Plain, single-quoted and double-quoted values may continue on more lines, folded
  as in YAML; keys may not (§9.1–§9.3, §9.5, §9.6). Dumpers should not write them
  (§12.5 rule 6).
- A dumper that writes a loaded document back may quote typed-looking strings by
  default (§12.5 rule 4).
- LF line breaks and no byte order mark are required of json-mode output; yays-mode
  output may write back the CR LF line breaks and leading byte order mark of a
  document it writes back, such as in a round trip (§4.1, §4.3, §12.4 rule 3).
- The format is named YAYS ("YAYS: A YAML Subset"), replacing the working name
  JAML (see DESIGN.md, "Name").

### Added

- First draft of the specification (SPEC.md, version 0.1):
  - A YAML 1.2.2 subset with JSON's data model: mappings, sequences, strings and
    null. Exactly one document, which must have a node (§6.5); no directives,
    including `%YAML 1.2` (§6.3); UTF-8 only; LF or CRLF line breaks.
  - The YAYS schema: plain `null`, `Null`, `NULL`, `~` and empty values load as
    null, distinct from `""`; every other scalar, and every key, loads as a string
    (§2.2, §11.1).
  - Casts, and how loaders and dumpers report them: one warning per call and a
    detail record per cast (§11.2, §11.3, §12.3). Plain keys the core schema would
    type (`200:`, `true:`, `null:`) are permitted and reported as casts (§9.5).
  - Flow collections allow a single trailing `,` (§8.1, §8.2).
  - `\u` surrogate pairs in double-quoted scalars are combined into one code point
    and reported, with an option to reject them; lone surrogates are errors (§9.3,
    §11.5).
  - Dumping (§12): integer, float and boolean values and keys are cast to strings,
    and keys that collide after casting are refused. Float text is
    implementation-defined, with at least IEEE 754 binary16 precision. Null is
    written as `null`, and strings that would load as null are always quoted.
    Keys longer than 1024 characters are refused, and surrogate escapes are never
    written.
  - Two dumper output modes, yays (default) and json (§12.4–§12.6). In yays mode,
    quoting strings the core schema would type is an option, off by default; json
    mode writes every scalar except null as a JSON string.
  - How other YAML processors and JSON read YAYS documents (§2.3, §2.4).
  - The `.yays` file extension (§14.1).
  - An informative grammar (Appendix A) and open questions (Appendix B): Q1–Q5,
    Q7 and Q8 are decided; Q6 (media type) and Q9–Q14 are open.
- DESIGN.md with goals, non-goals and rationale.
- IMPLEMENTING.md, an informative guide for implementers.
- README.md.

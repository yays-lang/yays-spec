# Changelog

All notable changes to the YAYS specification. Versions are `MAJOR.MINOR`; see
[DESIGN.md](DESIGN.md#how-the-spec-evolves).

## Unreleased

Version 0.1 has not been released. Until it is, this section describes the draft
as a whole; the commit history records how it changed while being written.

### Changed

- Plain scalars, keys included, have the YAML 1.2 core schema's types: null, boolean,
  integer, float, else string. They were all strings but null (§2.2, §3, §9.5, §11.1,
  §11.2). Keys equal in value are duplicates (§3.2).
- Loading no longer casts or warns. Scalars that YAML 1.1 reads differently (`yes`,
  dates, `0777`) are logged (§11.3).
- Dumping keeps types. The json mode writes JSON numbers and booleans, refuses
  infinities, not-a-number and null keys, and casts only number and boolean keys
  (§12.1–§12.3, §12.6). Strings that look typed are always quoted (§12.4 rule 4), which
  replaces the option of §12.5 rule 4.
- A document written back may keep the text of what did not change (§12.4 rule 11), and
  a loader may offer every scalar as its text (§11.1).
- Plain, single-quoted and double-quoted values may continue on more lines, folded
  as in YAML; keys may not (§9.1–§9.3, §9.5, §9.6). Dumpers should not write them
  (§12.5 rule 6).
- LF line breaks and no byte order mark are required of json-mode output; yays-mode
  output may write back the CR LF line breaks and leading byte order mark of a
  document it writes back, such as in a round trip (§4.1, §4.3, §12.4 rule 3).
- The format is named YAYS ("YAYS: A YAML Subset"), replacing the working name
  JAML (see DESIGN.md, "Name").

### Added

- First draft of the specification (SPEC.md, version 0.1):
  - A YAML 1.2.2 subset with JSON's data model. Exactly one document, which must have
    a node (§6.5); no directives, including `%YAML 1.2` (§6.3); UTF-8 only; LF or CRLF
    line breaks.
  - Flow collections allow a single trailing `,` (§8.1, §8.2).
  - `\u` surrogate pairs in double-quoted scalars are combined into one code point
    and reported, with an option to reject them; lone surrogates are errors (§9.3,
    §11.5).
  - Dumping (§12). Float text is implementation-defined, with at least IEEE 754
    binary16 precision. Keys longer than 1024 characters are refused, and surrogate
    escapes are never written. Two output modes, yays (default) and json.
  - How other YAML processors and JSON read YAYS documents (§2.3, §2.4).
  - The `.yays` file extension (§14.1).
  - An informative grammar (Appendix A) and open questions (Appendix B): Q1–Q5
    and Q7–Q9 are decided; Q6 (media type) and Q10–Q14 are open.
- DESIGN.md with goals, non-goals and rationale.
- IMPLEMENTING.md, an informative guide for implementers.
- README.md.

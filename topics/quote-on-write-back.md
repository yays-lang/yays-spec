# Topic: quote-on-write-back

A dumper that writes a loaded document back may have the option to quote
typed-looking strings on by default (SPEC §12.5 rule 4; DESIGN.md, "Quoting
typed-looking strings is opt-in").

- Stages: `spec/quote-on-write-back` (a spec-only topic).
- Needs: none. py-yays's round-trip-identity topic needs it.
- Superseded by typed-scalars: such strings are always quoted (SPEC §12.4 rule 4).

# Topic: typed-scalars

Plain scalars, values and keys, have the YAML 1.2 core schema's types; YAML 1.1 forms
are strings and logged; the json mode writes JSON's own numbers and casts only keys
(SPEC §2.2, §2.3, §3.1, §3.2, §9.5 rule 4, §11.1–§11.3, §12.1–§12.6, §13.4; DESIGN.md,
"Plain scalars have the core schema's types" and the related sections).

- Stages: `spec/typed-scalars` (a spec-only topic).
- Needs: `multi-line-scalars` (§9.6 rule 7). py-yays's typed-scalars topic needs this
  one.

# Topic: tabs-after-block-scalars

A tab in the leading white space of the line after a block scalar is an error, before another
entry (where YAML has it so) and at the end of the document (SPEC §9.4 rule 5, §10,
Appendix A, Appendix B Q15; DESIGN.md, "No leading tab right after a block scalar").

- Stages: `spec/tabs-after-block-scalars` (a spec-only topic).
- Needs: none. py-yays's tabs-after-block-scalar topic needs it.

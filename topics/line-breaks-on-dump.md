# Topic: line-breaks-on-dump

LF line breaks and no byte order mark are required of json-mode output; yays-mode
output may write back the CR LF line breaks and leading byte order mark of a
document it writes back (SPEC §4.1, §4.3, §12.4 rule 3; DESIGN.md, "UTF-8 only,
LF or CRLF only").

- Stages: `spec/line-breaks-on-dump` (a spec-only topic).
- Needs: none. py-yays's round-trip-identity topic needs it.

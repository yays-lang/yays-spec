# Implementing YAYS

A guide for people writing a YAYS loader or dumper, in any language. It describes
a processing model that satisfies the specification, the rules worth
implementing once and sharing, and the places where implementations commonly go
wrong.

**This document is informative.** [SPEC.md](SPEC.md) is normative; if the two
disagree, the spec wins and this guide has a bug. It does not prescribe an
architecture: any structure that meets the spec conforms. Section references
(§11.3) point into SPEC.md, and open questions ([Q12]) are listed in its
Appendix B.

## Processing model

### Loading

1. **Decode.** Bytes become code points. Only UTF-8 is accepted; invalid UTF-8 is
   an error. A byte order mark is skipped at the start and is an error anywhere
   else. UTF-16 and UTF-32 input (recognizable by its byte order mark or by null
   bytes among the first characters) is refused with a clear message rather than
   a decoding error (§4.1).
2. **Check characters and lines.** Every character must be allowed raw (§4.2).
   Line breaks are LF or CRLF; a CR not followed by LF is an error (§4.3). Track
   the position of everything from here on (see [Positions](#positions)).
3. **Parse.** Recognize the restricted YAML grammar: document markers (§6.2),
   block collections by indentation (§7), flow collections (§8), and
   scalars (§9), which may continue on more lines (§9.6). Appendix A summarizes the grammar. Decode
   escapes in double-quoted scalars here, including surrogate pairs (§9.3), since
   this is where their position is known. Recognize the constructs YAYS excludes
   (anchors, tags, `?` keys, directives, ...) so errors can name them; the table
   in §10 is a checklist.
4. **Build the data.** A plain scalar that is not a key and matches the null
   pattern, or is empty, is null; every other scalar, and every key, is a string
   (§2.2). Check for duplicate keys after escape processing, comparing code
   points with no normalization (§3.2). Report casts (§11.2, §11.3) and surrogate
   pairs (§11.5).
5. **Return or fail.** A document that breaks any rule produces an error with the
   rule and position, and no data at all (§11.4).

### Dumping

1. **Validate and cast.** Walk the input. Accept only the kinds in §12.1, treating
   a boolean as a boolean even where the host's boolean is an integer type.
   Refuse reference cycles. Cast integers, floats and booleans (§12.2), keys as
   well as values; cast all keys of a mapping before checking them for collisions
   (§12.1 rule 4). Refuse strings that are not valid Unicode, such as those with
   unpaired surrogates (§12.4 rule 9). Report each cast with its path (§12.3).
2. **Choose a representation.** Pick the mode (§12.4 rule 7). In yays mode, choose
   each collection's style and each scalar's style (§12.5); in json mode, write
   JSON (§12.6). Escape what must be escaped (§12.4 rules 5 and 10).
3. **Write.** UTF-8. In json mode, LF line breaks and no byte order mark; in yays
   mode the same unless the implementation writes a loaded document back as it
   was (§12.4 rule 3).
   Check key lengths against the written form, after quoting and escaping (§12.4
   rule 6).

### The round-trip property

Loading a dumper's output with a conforming loader gives the input with the casts
applied (§12.4 rule 2). Testing this directly, on generated input and in both
modes, catches most dumper bugs, provided the loader under test is itself
strict.

## Share the scalar rules

Loaders and dumpers depend on the same few questions about a string:

- Can it be a plain scalar in this position: block value, block key, or inside a
  flow collection (§9.1, §9.5)?
- Would it, written plain, load as null (§2.2)? Only for values: keys never do.
- Would it be a cast, and with which core type (§11.2)?
- Would a line starting with it be read as a document marker (§6.2 rule 4)?

Implement each answer once and use it in both directions. A dumper that writes a
string plain only when the loader's own function says it loads back as that
string cannot break the round-trip property for scalars.

## Positions

- Lines and columns are 1-based. Columns count Unicode code points (§11.3), not
  bytes and not UTF-16 code units: in languages whose strings index by UTF-16
  units (JavaScript, Java, C#), a character above U+FFFF counts once, not twice.
- A tab counts as one column.
- Whether a leading byte order mark counts towards the first line's columns is
  open ([Q12]); the provisional answer is that it does not.
- A cast's position is the first character of its scalar; a surrogate pair's is
  its first `\u` (§11.5).

## Reporting

- Keep reporting state per call (per load or dump operation), not global, so
  "once per call" (§11.3 rule 1) holds when calls run concurrently or nest.
- Casts and surrogate pairs have separate summaries, so callers can filter or
  escalate either one alone (§11.5 rule 1).
- Use the host's warning mechanism for the summary: for example Python's
  `warnings`, or Node.js's `process.emitWarning`. Where the host has none
  (Rust and Go, for example), what conforms is open ([Q13]).
- Detail records go wherever the host's diagnostics usually go (a logging
  framework at an informational level, typically). Give them structured fields
  (position or path, original text or value, type) so tools need not parse
  messages.
- Reporting must never change the data (§11.3, §11.5 rule 4).
- The spec does not say whether casts found in a document that is then rejected
  are reported. Reporting them as they are found, or only after a successful
  parse, both satisfy §11.3. Document which one you do.

## Pitfalls

### Characters and lines

- **Don't use the host's line splitter.** Many treat more characters as line
  breaks than YAYS does, or accept a lone CR, which YAYS forbids. Python's
  `str.splitlines()` also splits on U+000B, U+000C, U+001C–U+001E, U+0085, U+2028
  and U+2029. Java's `BufferedReader.readLine()` ends a line at a lone CR, hiding
  an error. In YAYS, U+0085, U+2028 and U+2029 are content (§4.3).
- **U+FEFF** is allowed only as the very first character. Inside a quoted
  scalar it is still an error (§4.1, §4.2), and dumpers must escape it.

### Scalars and keys

- **Core-schema patterns match the whole scalar, in order** (§11.2): null, bool,
  int, float; `1` is an int, not a float. `0777`, `+1`, `.5`, `1e3` and `.inf` are
  casts. `yes`, `1_000` and `0b101` are not.
- **Scalars on several lines** (§9.6): a plain scalar's continuation line may begin
  with `- `, `? `, `&` or `[` and is still text. A continuation line with `: ` is an
  error, best reported as a mapping where none may start. An unclosed quote now
  runs to the end of the document, or to a line indented too little: report the
  position of the opening quote as well. Do not strip a line's end before looking
  for its `\`: `\` then a space is an escaped space, not an escaped line break. A tab
  in the indentation of a blank line is an error that common libraries miss.
- **Keys are always strings.** A plain `null:` or `~:` key is the string, reported
  as a cast; a plain `null` value is null (§2.2, §9.5 rule 4).
- **Duplicate keys** are compared as strings after escape processing: `1:` and
  `"1":` are the same key, `"\u00e9"` and `é` are the same key, and `é` and its
  decomposed form `e` + U+0301 are not (§3.2).
- **The key length limit** (§9.5 rule 2) counts code points, including any
  quotes and the whitespace before the `:`, and applies to flow keys too.
- **Flow mappings:** `{a:1}` is the plain key `a:1` with no value, an error;
  `{"a":1}` is fine (§8.2 rule 4). One trailing comma is allowed (§8.1, §8.2).
- **Empty documents** (nothing, comments only, or only `---`) are errors (§6.5).

### Escapes

- A `\u` surrogate pair is combined and reported; a lone or reversed surrogate,
  or a `\U` surrogate, is an error (§9.3 rule 4). `\U` above U+10FFFF is open
  ([Q11]); the provisional answer is an error.
- Escapes may produce characters that are not allowed raw (`\0`, `\x7F`): that is
  what escapes are for.

### Dumping

- **Booleans that are integers.** Where the host's boolean type is an integer
  subtype (Python's `bool`), test for it first (§12.1 rule 6).
- **Special floats.** Write `nan`, `inf` and `-inf` exactly (§12.2). Host
  defaults differ: JavaScript gives `NaN` and `Infinity`, Go `NaN` and `+Inf`,
  Rust `NaN` and `inf`.
- **Float precision.** Use the host's shortest round-trip formatting where it has
  one (§12.2.1 rule 3), and keep the sign of `-0.0`.
- **Host JSON encoders** are not json-mode emitters. They may escape characters
  above U+FFFF as surrogate pairs (Python's `json.dumps` by default), which
  §12.6 rule 5 forbids, or leave U+007F–U+009F, U+FEFF, U+FFFE and U+FFFF raw
  (Python's `json.dumps` with `ensure_ascii=False`), which §12.6 rule 4 forbids.
- **Unordered maps.** Dumpers should keep the input's order (§3.3). Where the
  host's map has none (Go's maps, for example), sort the keys so output is
  deterministic.
- **Host limits** on converting very large integers to text (Python limits it to
  4300 digits by default) are limits under §13.4: document them and report
  them as errors.

## Errors

- Stop at the first rule broken. Never return partial data (§11.4).
- Say which rule was broken, with its section where helpful, and give the
  position (§11.4 rule 2).
- Name excluded YAML features in the message ("anchors are not permitted")
  rather than reporting a generic syntax error.

## What an implementation must offer and document

Options the spec requires:

- a loader option that makes surrogate pairs errors (§11.5 rule 3);
- dumper output modes yays (the default) and json (§12.4 rule 7);
- a yays-mode dumper option, off by default, that quotes strings the core schema
  would type (§12.5 rule 4).

Behavior each implementation documents:

- its float format, and whether it meets §12.2.1 rule 3 (§12.2.1 rules 1 and 3);
- whether subclasses or wrappers of accepted kinds are accepted (§12.1 rule 5);
- its limits on size, depth, counts and lengths (§13.4);
- whether comments can be kept (§12.4 rule 8), and the json-mode layout (§12.6
  rule 7);
- what it does for each open question (Appendix B).

## Testing

- Cite the rule each test checks, e.g. `SPEC §8.2 rule 4` (DESIGN.md,
  "Traceability").
- Load every example in SPEC.md. Write an invalid document for each row of §10.
- Test the round trip in both modes, and count reports: one summary per call,
  one detail record per cast or pair.
- Valid YAYS documents are valid YAML 1.2, so a YAML 1.2 reference parser can
  cross-check their structure, allowing for the differences in §2.4.
- A shared conformance suite is planned; its test format will be defined there.

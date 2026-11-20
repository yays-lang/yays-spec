# JAML Design

Why JAML is shaped the way it is. The normative rules are in [SPEC.md](SPEC.md);
this document explains them. Section references like §7.2 point into SPEC.md.

## The problem

YAML is pleasant to write and hard to process safely. A short config file can
depend on anchors, tags, merge keys, multiple documents and type guessing that
differs between YAML 1.1 and 1.2 (`no` is `false` in one and `"no"` in the other).
JSON is predictable but has no comments and is tiring to write by hand.

JAML keeps the parts of YAML people use for configuration and data files, keeps
JSON's data model, and drops the rest.

## Goals

1. **A strict subset of YAML 1.2.** Every JAML document is a valid YAML 1.2
   document, so existing editors, linters and parsers keep working.
2. **JSON's data model.** Mappings, sequences and scalars. Nothing a JSON document
   could not hold, apart from comments.
3. **No type guessing.** Every scalar loads as a string. The document never decides
   whether `0755`, `1e3`, `no` or `2026-11-20` is a number, boolean or date.
4. **Loud casts.** Whenever a value changes type, on load or dump, the caller is
   told: once per call as a warning, and per value in the log.
5. **Strict errors.** Input outside the subset is rejected with a position, never
   accepted or reinterpreted.
6. **Easy to implement.** A conforming loader should be a small, auditable piece of
   code in any language, without a general YAML implementation behind it.

## Non-goals

- Representing every YAML document. YAML features outside the subset are errors.
- Round-tripping types. JAML stores strings; the application decides what they
  mean.
- Preserving formatting or comments through load and dump. Implementations may
  offer it; the spec does not require it.
- A new syntax. If YAML 1.2 can't express something, JAML can't either.

## Principles

- **Restrict, never extend.** Each rule in the spec removes YAML syntax; none adds
  any. For everything that remains, YAML's meaning applies unchanged (§2.1). This
  keeps the subset property easy to check and avoids restating YAML's hardest
  parts (block scalar folding, escapes).
- **The spec decides; silence is a question.** When JSON, YAML 1.2 and convenience
  disagree, the spec picks one and says why here. When the spec has no answer yet,
  it lists an open question (Appendix B) rather than letting implementations guess.
- **Keep what config files use.** Block mappings and sequences, comments, plain
  scalars, quoting and block scalars stay. Features rarely needed for data, and
  common sources of bugs, go.

## Key decisions

### All scalars are strings (§2.2, §11)

YAML's type resolution depends on the schema and the YAML version, and the same
document gives different data in different parsers (the "Norway problem": `NO` is
`false` in YAML 1.1). JAML removes resolution: every scalar is a string.

This is legitimate YAML. YAML 1.2 lets an application choose its schema, and
JAML's is the failsafe schema with plain scalars also resolved to strings. A YAML
processor using the core schema sees the same structure with some scalars typed.

The cost is that callers convert values themselves. Casts are reported (§11.3) so
that a scalar a YAML user would expect to be a number is never silently a string
without the caller being able to find out.

### Casts on load use the YAML 1.2 core schema (§11.2)

A cast is defined against the YAML 1.2 core schema, not YAML 1.1, because JAML is a
YAML 1.2 subset. So `yes` and `on` are not reported, while `true`, `42` and `~`
are. Reporting the YAML 1.1 forms too was considered and rejected: they are strings
in YAML 1.2, and reporting them would make the definition depend on two versions.

### Dumping casts to strings, with fixed rules (§12)

The dumper accepts the JSON-shaped types of the host language and converts
non-strings deterministically: integers as plain decimal, booleans as
`true`/`false`, null as the empty string, floats as a round-trippable decimal.
Everything else is refused, the same way PyYAML's `safe_dump` refuses unknown
types, because a silent `str()` would hide mistakes.

Null dumps as `""` rather than `null` because JAML has no null: the empty string
is the closest string, and it is what an empty value (`key:`) loads as.

### Non-string keys are cast like values (§12.1)

Host-language mappings often have integer or boolean keys (HTTP status codes,
numeric IDs). JAML keys are strings, so these keys are cast exactly as values are,
and reported the same way. One rule for keys and values is easier to predict than
refusing keys that would be accepted as values. Mappings and sequences as keys are
still refused, since no JSON key can hold them.

Casting can make two distinct keys equal (`1` and `"1"`). Dropping one would lose
data silently, so a collision is an error. (Decided for 0.1; was open question Q3.)

Loading such output back depends on plain keys like `8080:` being allowed, which
is open question Q8 (provisionally allowed and reported as casts).

### Two output modes: jaml and json (§12.4–§12.6)

Most output is for people, so the default **jaml** mode writes block style with
plain scalars. Some output is for programs that only read JSON, so the **json**
mode writes a JSON text that is also a JAML document. Both modes follow the same
casting rules, so the same data dumped either way loads back to the same strings.

In json mode every scalar is a JSON string: `8080` is written `"8080"`, never as a
JSON number. JAML has no numbers, and writing some values unquoted would make json
output load differently from jaml output. Characters above U+FFFF are written raw
because surrogate-pair escapes are an open question in YAML (Q5).

### Quoting typed-looking strings is opt-in (§12.5 rule 3)

A string such as `"8080"` or `"true"` can be written plain (`port: 8080`) or quoted
(`port: "8080"`). JAML loads both as the same string. The difference only matters
to generic YAML processors, which type the plain form.

Plain is the default because it is what people write by hand, and because the
values usually came from casts anyway (an integer port dumped as `8080` reads
naturally). Callers whose output is also read by other YAML tools can turn
quoting on, so those tools see strings too. JAML loaders report the plain forms as
casts, so nothing changes type silently. The empty string is always quoted,
because an empty plain value at the root would be an empty document, and
elsewhere would be reported as a cast from null. (Decided for 0.1; was open
question Q2.)

### Block style and flow style both stay (§7, §8)

Block style is why people choose YAML. Flow style stays because:

- empty collections can only be written in flow style (`[]`, `{}`);
- with flow style and double-quoted strings, almost any JSON text is a JAML
  document (§2.3), so JSON files can be read unchanged.

Flow style is restricted to the JSON-like core: no single-pair entries and no
entries without values.

### Trailing commas are allowed in flow style (§8.1, §8.2)

YAML 1.2 allows one `,` after the last entry, and it makes hand-edited lists easier
to reorder and diff. Allowing it costs a JSON-only reader nothing when reading
JSON, since JSON never has one. Dumpers should not write it, so their flow-style
output stays JSON-like.

### Empty values are allowed in block style but not in flow style (§7.2, §8.2)

`key:` with nothing after it is common in configuration files, and it is
unambiguous. In flow style, `{a}` and `{a: }` are YAML idioms no JSON user would
write, and they make the flow grammar larger. Empty values load as `""` and are
reported as casts from null, so they never go unnoticed.

### Single-line scalars, except block scalars (§9)

Multi-line plain and quoted scalars fold line breaks according to rules few users
know, and they make indentation errors hard to spot. Multi-line text uses a block
scalar (`|` or `>`), which states its folding explicitly, or escapes in a
double-quoted string. This also matches JSON, whose strings are single-line.

### Keys are single-line scalars (§9.5)

JSON keys are strings, so collection keys, explicit keys (`?`) and empty keys go.
Plain keys that look like numbers or booleans (`200:`, `true:`) are common in
real files, such as HTTP status maps. They are provisionally allowed and reported
as casts (open question Q8).

Duplicate keys are already invalid in YAML. In JAML, `1` and `"1"` are the same
key, because both are the string `"1"`.

### Empty documents are errors (§6.5)

A document with no node is valid YAML and loads as null in most YAML libraries.
JAML has no null, and the alternatives were worse: loading `""` would invent a
value the file doesn't contain, and returning "no document" (e.g. `None`) would
break the rule that every load returns strings, mappings and sequences. An empty
or comment-only file is far more often a mistake (a truncated write, the wrong
path) than an intended empty string, so it is rejected. A document that really is
an empty string is written `""`. (Decided for 0.1; was open question Q1.)

### One document, optional markers, no directives (§6)

Multiple documents don't fit the JSON data model. A single leading `---` is very
common (Kubernetes, Ansible) and harmless, so it is allowed. Directives are
dropped; whether `%YAML 1.2` should be allowed to steer YAML 1.1 parsers is open
(Q7).

### UTF-8 only, LF or CRLF only (§4)

JSON interchange requires UTF-8 (RFC 8259). UTF-16/32 support and lone-CR line
breaks add work to every implementation for files nobody writes.

### All YAML escapes in double quotes (§9.3)

Every YAML escape produces a string, so restricting them would add a rule without
removing any ambiguity. The JSON escapes are all among them.

## Interoperability notes

- **YAML 1.2 processors** read JAML documents with the same structure. With the
  core schema they type some scalars; with the failsafe schema they agree with JAML
  except that plain scalars may be left unresolved.
- **YAML 1.1 processors** (PyYAML, libyaml-based tools) also read JAML documents,
  with these known differences: YAML 1.1 types more scalars (`yes`, `no`, `on`,
  `off`, `0777`, `1_000`, `1:30`, timestamps); `<<` is a merge key; and some 1.2
  syntax is handled differently, for example tabs after the indentation inside flow
  collections and a closing bracket at the parent's indentation. Dumpers should
  prefer output that YAML 1.1 processors read with the same structure.
- **JSON** texts are JAML documents except for the cases listed in §2.3.

## How the spec evolves

- The spec is versioned `MAJOR.MINOR`. Before 1.0, any draft may change anything.
  From 1.0 on, a minor version may only relax rules or clarify them, and a change
  that rejects documents earlier versions accepted (or vice versa changes their
  meaning) needs a new major version.
- Branching and releases follow `jaml-project/DEVELOPMENT.md`. Every change is
  recorded in [CHANGELOG.md](CHANGELOG.md).
- Open questions get an ID (`Q1`, `Q2`, ...) that is never reused. When one is
  decided, the spec text is updated, the row moves out of Appendix B, and this
  document records the decision and why.
- Implementations follow the spec. If implementation work exposes a gap, it is
  raised here first.

## Traceability

Tests in every implementation, and the planned shared conformance suite, cite the
spec section they check, e.g. `SPEC §8.2 rule 4`. Section numbers are therefore
stable within a major version: new sections are appended, and removed ones are
left as "Reserved" rather than renumbered.

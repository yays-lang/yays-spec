# YAYS Design

Why YAYS is shaped the way it is. The normative rules are in [SPEC.md](SPEC.md);
this document explains them. Section references like §7.2 point into SPEC.md.

## The problem

YAML is pleasant to write and hard to process safely. A short config file can
depend on anchors, tags, merge keys, multiple documents and type guessing that
differs between YAML 1.1 and 1.2 (`no` is `false` in one and `"no"` in the other).
JSON is predictable but has no comments and is tiring to write by hand.

YAYS keeps the parts of YAML people use for configuration and data files, keeps
JSON's data model, and drops the rest.

## Goals

1. **A strict subset of YAML 1.2.** Every YAYS document is a valid YAML 1.2
   document, so existing editors, linters and parsers keep working.
2. **JSON's data model.** Mappings, sequences, strings and null. Nothing a JSON
   document could not hold, apart from comments.
3. **No type guessing.** Every scalar loads as a string, except an explicit or empty
   null. The document never decides whether `0755`, `1e3`, `no` or `2026-11-20` is
   a number, boolean or date.
4. **Loud casts.** Whenever a value changes type, on load or dump, the caller is
   told: once per call as a warning, and per value in the log.
5. **Strict errors.** Input outside the subset is rejected with a position, never
   accepted or reinterpreted.
6. **Easy to implement.** A conforming loader should be a small, auditable piece of
   code in any language, without a general YAML implementation behind it.
   [IMPLEMENTING.md](IMPLEMENTING.md) describes one way to build it.

## Non-goals

- Representing every YAML document. YAML features outside the subset are errors.
- Round-tripping types. YAYS stores strings; the application decides what they
  mean.
- Preserving formatting or comments through load and dump. Implementations may
  offer it; the spec does not require it.
- A new syntax. If YAML 1.2 can't express something, YAYS can't either.

## Principles

- **Restrict, never extend.** Each rule in the spec removes YAML syntax; none adds
  any. For everything that remains, YAML's meaning applies unchanged (§2.1). This
  keeps the subset property easy to check and avoids restating YAML's hardest
  parts (block scalar folding, escapes). Flow folding is restated (§9.6), because
  every loader meets it in files from other tools; YAML's text still decides.
- **The spec decides; silence is a question.** When JSON, YAML 1.2 and convenience
  disagree, the spec picks one and says why here. When the spec has no answer yet,
  it lists an open question (Appendix B) rather than letting implementations guess.
- **Keep what config files use.** Block mappings and sequences, comments, plain
  scalars, quoting and block scalars stay. Features rarely needed for data, and
  common sources of bugs, go.

## Name

The format is called YAYS, short for "YAYS: A YAML Subset" (a recursive acronym, as
in "YAML Ain't Markup Language"). The first name, JAML, was dropped because it was
already in use: `jaml` is taken on PyPI (a YAML and JSON parser), npm and crates.io,
GitHub has a user `jaml` and an organization `jaml-org`, and `jaml.org` is
registered. The expansion also described the format wrongly, since YAYS is not
markup. YAYS says what the format is, and its names were free on the package
registries and GitHub when it was chosen (2026-11-20).

## Key decisions

### Scalars are strings, apart from null (§2.2, §11)

YAML's type resolution depends on the schema and the YAML version, and the same
document gives different data in different parsers (the "Norway problem": `NO` is
`false` in YAML 1.1). YAYS removes resolution for booleans and numbers: those
scalars are strings.

This is legitimate YAML. YAML 1.2 lets an application choose its schema, and
YAYS's is the core schema without its boolean, integer and float types. A YAML
processor using the core schema sees the same structure and the same nulls, with
some other scalars typed.

The cost is that callers convert values themselves. Casts are reported (§11.3) so
that a scalar a YAML user would expect to be a number is never silently a string
without the caller being able to find out.

### Null is kept (§2.2, §3.1, §12)

Null is the one non-string scalar YAYS keeps, so that "no value" and "the empty
string" stay different values. Without it, a dumped `None` and a dumped `""`
would load back identically, losing information callers routinely depend on
(optional settings, cleared fields). Null is also unambiguous in a way numbers
and booleans are not: JSON, YAML 1.1 and the YAML 1.2 core schema all agree that
`null` (and in YAML, `~` and an empty value) is null, and the host type is
obvious in every language. Loading it involves no guessing about precision or
format.

Keys stay strings: a null key is not representable in JSON. A null key on dump
is refused rather than cast. Casting it to `"null"` would turn "no key" into a
real string key and could collide with one, and a null key in host data is far
more often a bug than an intent.

### Casts on load use the YAML 1.2 core schema (§11.2)

A cast is defined against the YAML 1.2 core schema, not YAML 1.1, because YAYS is a
YAML 1.2 subset. So `yes` and `on` are not reported, while `true` and `42`
are. Reporting the YAML 1.1 forms too was considered and rejected: they are strings
in YAML 1.2, and reporting them would make the definition depend on two versions.

### Dumping casts to strings, with fixed rules (§12)

The dumper accepts the JSON-shaped types of the host language and converts
numbers and booleans deterministically: integers as plain decimal, booleans as
`true`/`false`, floats as a decimal (see below). Null is written as `null`.
Everything else is refused, the same way PyYAML's `safe_dump` refuses unknown
types, because a silent `str()` would hide mistakes.

### Float text is implementation-defined, with an f16 floor (§12.2.1)

Languages format floats differently (`1e+100` in Python, `1e100` in Rust; `100.0`
versus `100`), and their float types range from 16 to 64 bits or more. Pinning one
exact format would force every implementation to reimplement another language's
float printer, for no gain: YAYS loads the text back as a string either way, and
the caller converts it.

So the format is the implementation's, within limits. The text must be a number
the core schema recognizes, so any consumer can parse it. It must carry at least
IEEE 754 binary16 precision, the smallest common float width, so even an
implementation on a half-precision platform conforms; the floor is on precision
only, never range, so large and tiny values keep their magnitude. Implementations
should round-trip their native type exactly (Python's `repr()` does), and must
document it when they don't. `nan`, `inf` and `-inf` stay fixed so special values
read the same everywhere. (Decided for 0.1; was open question Q4.)

### Non-string keys are cast like values (§12.1)

Host-language mappings often have integer or boolean keys (HTTP status codes,
numeric IDs). YAYS keys are strings, so these keys are cast exactly as values are,
and reported the same way. One rule for keys and values is easier to predict than
refusing keys that would be accepted as values. Null, mappings and sequences as keys are
refused, since no JSON key can hold them.

Casting can make two distinct keys equal (`1` and `"1"`). Dropping one would lose
data silently, so a collision is an error. (Decided for 0.1; was open question Q3.)

Loading such output back relies on plain keys like `8080:` being allowed, which
they are (see "Keys are single-line scalars").

### Two output modes: yays and json (§12.4–§12.6)

Most output is for people, so the default **yays** mode writes block style with
plain scalars. Some output is for programs that only read JSON, so the **json**
mode writes a JSON text that is also a YAYS document. Both modes follow the same
casting rules, so the same data dumped either way loads back to the same strings.

In json mode every scalar except null is a JSON string: `8080` is written
`"8080"`, never as a JSON number, while null is JSON `null`. YAYS has no numbers, and writing some values unquoted would make json
output load differently from yays output. Characters above U+FFFF are written raw,
never as surrogate pairs (see below).

### Quoting typed-looking strings is opt-in (§12.5 rule 4)

A string such as `"8080"` or `"true"` can be written plain (`port: 8080`) or quoted
(`port: "8080"`). YAYS loads both as the same string. The difference only matters
to generic YAML processors, which type the plain form.

Plain is the default because it is what people write by hand, and because the
values usually came from casts anyway (an integer port dumped as `8080` reads
naturally). Callers whose output is also read by other YAML tools can turn
quoting on, so those tools see strings too. YAYS loaders report the plain forms as
casts, so nothing changes type silently. Strings that would load as null (`""`,
`"null"`, `"~"`) are always quoted, because written plain they would come back as
null. (Decided for 0.1; was open
question Q2.)

A dumper that writes a loaded document back, such as a round trip that keeps
comments, may default to quoting instead (§12.5 rule 4). Its output goes back into
files that other tools also read, and the values it writes are usually strings
edited in place rather than casts, so a changed `"3.10"` written plain would
become the float 3.10 for those tools. Only the values it writes are quoted; the
text it keeps stays as it was, so no untouched line changes. The cost: two
conforming dumpers can differ in this default. Alternatives: leaving it to the
caller (every round-trip program would have to remember it, and the one that
forgets turns a version string into a float); making quoting a SHOULD or MUST for
write-backs (stricter than the cases need: a dumper writing back JSON-shaped
data from another source has no reason to quote). Decided by the owner,
2026-11-23, for py-yays's round-trip mode.

### Block style and flow style both stay (§7, §8)

Block style is why people choose YAML. Flow style stays because:

- empty collections can only be written in flow style (`[]`, `{}`);
- with flow style and double-quoted strings, almost any JSON text is a YAYS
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
write, and they make the flow grammar larger. Empty values load as null, as in
YAML; in flow style, write `null`.

### Values may be on several lines, keys may not (§9.5, §9.6)

Loaders read plain and quoted values that continue on more lines, folded as YAML
folds them; dumpers should not write them.

The first draft refused them: they fold line breaks by rules few users know, they
hide indentation errors, and JSON's strings are on one line. The owner reversed that
on 2026-12-22 ("lets spec fixes for the long lines and multilines"), because the
tools people move from write them unasked. PyYAML and ruamel.yaml wrap every string
with spaces that is longer than about 80 columns, and PyYAML writes a string with line breaks as a
single-quoted scalar on several lines, so a file whose data was plain strings was
refused only because a program had saved it. Of 9,563 YAML files on one developer's
machine, 876 were refused, about 560 of them for this.

- *Cost:* folding, in every loader, and a forgotten quote is found later in the
  file. Dumpers still write one line or a block scalar, whose folding is explicit.
- *Alternatives:* a converter for existing files (another step in a migration that
  should be a changed import, repeated each time the other tool saves the file);
  quoted scalars only (PyYAML and ruamel.yaml wrap plain ones too).
- Keys stay on one line. YAML requires it in block mappings, and neither PyYAML nor
  ruamel.yaml writes flow mapping keys on several.
- Escaped line breaks are read because PyYAML writes them when it wraps a
  double-quoted string.
- A continuation line with too little indentation is an error, although PyYAML and
  ruamel.yaml read it: it is not valid YAML 1.2, and it is how a forgotten quote is
  caught before the end of the file. The cost is some hand-written files that those
  tools accept; the alternative, reading it, would break the subset rule.
- Tabs after the indentation are dropped, as in YAML and in flow collections (§8.3
  rule 2). They cannot change the data there.

### Keys are single-line scalars (§9.5)

JSON keys are strings, so collection keys, explicit keys (`?`) and empty keys go.
Plain keys that look like numbers or booleans (`200:`, `true:`) are common in
real files, such as HTTP status maps, and the yays dumper writes cast keys plain
by default. So they are allowed, loaded as strings and reported as casts, exactly
like typed-looking values. Refusing them would break those files and force
dumpers to always quote such keys. (Decided for 0.1; was open question Q8.)

Duplicate keys are already invalid in YAML. In YAYS, `1` and `"1"` are the same
key, because both are the string `"1"`.

YAML limits implicit keys to one line and 1024 characters, so a parser can find
the `:` with bounded lookahead. YAML 1.2 does not apply that limit to keys inside
flow mappings, and it allows a line break before their `:`, but libyaml and PyYAML
reject both. YAYS applies the block-mapping rule to every key: one rule is simpler,
and those documents stay readable by common tools. The cost is a few unusual JSON
texts that are not YAYS documents (SPEC §2.3).

### Empty documents are errors (§6.5)

A document with no node is valid YAML and loads as null in most YAML libraries.
YAYS rejects it instead: an empty or comment-only file is far more often a mistake
(a truncated write, the wrong path) than an intended value, and loading null (or
`""`) would hide that. A document whose value really is null is written `null`,
and one that is the empty string `""`. (Decided for 0.1; was open question Q1.)

### One document, optional markers, no directives (§6)

Multiple documents don't fit the JSON data model. A single leading `---` is very
common (Kubernetes, Ansible) and harmless, so it is allowed. Directives are not
allowed at all. `%YAML 1.2` was considered, to tell YAML 1.1 parsers which version
applies, but it doesn't change how they type scalars in practice, older parsers
handle it inconsistently, and allowing one directive would invite the rest. YAYS
documents are YAML 1.2 by definition. (Decided for 0.1; was open question Q7.)

### `.yays` file extension (§14.1)

A dedicated extension tells people and tools that a file follows YAYS's rules
(strings-only scalars, no anchors or tags), not general YAML. Because every YAYS
document is valid YAML, `.yaml` remains allowed where a tool insists on it. Using
the name in the extension is deliberate. The media type is still open (Q6).

### UTF-8 only, LF or CRLF only (§4)

JSON interchange requires UTF-8 (RFC 8259). UTF-16/32 support and lone-CR line
breaks add work to every implementation for files nobody writes.

On output, json mode is held to JSON's conventions: LF line breaks and no byte
order mark, MUST (§4.1, §4.3, §12.4 rule 3; RFC 8259 §8.1). In yays mode they are
SHOULD: the reason to differ is writing a document back as it was, so that a round
trip that keeps comments leaves a CRLF file, or one with a byte order mark, as it
was, line for line (decided by the owner, 2026-11-23: the rule "applies to json
dumping"). Both forms are valid YAML 1.2, and YAYS loaders already accept them, so
nothing a reader sees changes. The cost: yays-mode output is no longer fixed byte
for byte across conforming dumpers, so a conformance test of yays output compares
line breaks loosely, or what the output loads as. Alternatives: LF always (every
round trip of a CRLF file rewrites every line); a MAY for write-backs only, under
a MUST (a write-back is not something a test can see, so the rule could not be
checked); a caller option (it moves the same choice to every API).

### All YAML escapes in double quotes (§9.3)

Every YAML escape produces a string, so restricting them would add a rule without
removing any ambiguity. The JSON escapes are all among them.

### Surrogate pairs: accept, report, never write (§9.3, §11.5, §12.4)

JSON writes characters above U+FFFF as `\u` surrogate pairs (`"\ud83d\ude00"`), and
common JSON writers do so by default (Python's `json.dumps`, for one). YAML 1.2.2
does not define these escapes, and processors disagree: libyaml rejects them, and
pure-Python PyYAML produces two lone surrogates, which are not valid text.

Rejecting pairs would make every YAML tool agree, but would exclude many real JSON
files. YAYS instead follows JSON and combines valid pairs into one character. Lone
surrogates stay errors, so every loaded string is valid Unicode. Because a
document with pairs is not portable to every YAML tool, loaders report each pair
the way they report casts, and offer an option to reject them. Dumpers never
write surrogate escapes, so YAYS output never carries the ambiguity onward.
(Decided for 0.1; was open question Q5.)

Considered and rejected: rejecting all surrogate escapes (excludes common JSON);
passing surrogates through unchanged (produces invalid strings); a loader option
with rejection as the default (splits behavior for the common JSON case).

## Interoperability

How YAML 1.2 and YAML 1.1 processors and JSON read YAYS documents is described in
SPEC §2.3 and §2.4, because implementers and users need it as reference. Dumpers
prefer output that YAML 1.1 processors read with the same structure (§12.4 rule
10): widely used libraries such as PyYAML and libyaml still implement YAML 1.1,
and output that only YAML 1.2 tools read correctly would undermine the goal of
keeping existing tools working.

## How the spec evolves

- The spec is versioned `MAJOR.MINOR`. Before 1.0, any draft may change anything.
  From 1.0 on, a minor version may only relax rules or clarify them, and a change
  that rejects documents earlier versions accepted (or vice versa changes their
  meaning) needs a new major version.
- Branching and releases follow `yays-project/DEVELOPMENT.md`. Every change is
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

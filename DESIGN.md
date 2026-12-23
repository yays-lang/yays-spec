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
2. **JSON's data model.** Mappings, sequences, strings, numbers, booleans and null.
   Beyond JSON there are only comments, typed keys, integers and floats as two types,
   and the floats JSON cannot write (§2.3).
3. **One small set of types.** Plain scalars have YAML 1.2's core types and no others:
   `no` and `2026-11-20` are strings in every YAYS document. What YAML 1.1 readers
   see differently is logged.
4. **What goes in comes out.** Data dumped and loaded again has the same types. Where
   the output cannot hold a type (JSON's keys), the caller is told: once per call as
   a warning, and per key in the log. (Float precision has a floor, not a guarantee:
   see "Float text" below.)
5. **Strict errors.** Input outside the subset is rejected with a position, never
   accepted or reinterpreted.
6. **Easy to implement.** A conforming loader should be a small, auditable piece of
   code in any language, without a general YAML implementation behind it.
   [IMPLEMENTING.md](IMPLEMENTING.md) describes one way to build it.

## Non-goals

- Representing every YAML document. YAML features outside the subset are errors.
- Types beyond JSON's. Dates and the rest are strings, and a decimal that needs its
  exact digits must be quoted; the application decides what they mean.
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

### Plain scalars have the core schema's types (§2.2, §11)

`8080` loads as an integer, `false` as a boolean, `1.5` as a float, and `null` as
null; anything quoted is a string. This is YAML 1.2's core schema, unchanged, so
every YAML 1.2 tool reads the same data from a YAYS file, and the types JSON has
survive.

The first draft loaded every scalar but null as a string, and reported the numbers
and booleans as casts. Its aim was that the document never decides a type. The owner
reversed it on 2026-12-22 ("Load real types"), on the evidence of a program moved from
PyYAML by changing its import. Code that needs a number raised an error, but other
code ran and was wrong: `if config["debug"]` was true for `debug: false`,
`config["port"] == 8080` was false, and `config["max"] > config["min"]` compared text.
The one warning per load named only the first such value, and nothing at the wrong
line. A format whose purpose is predictable data cannot make the most common change to
it a silent one.

- *Cost:* the text of a number is not part of the data: `version: 1.10` is the float
  1.1, as in every YAML tool, and must be quoted to stay `1.10`. A loader needs number
  parsing, and hosts differ in their number types.
- *Alternatives:* refusing typed plain values unless the caller allows them (loud and
  simple, but every file with an unquoted number, and most JSON, would need the
  option); strings that raise when used as a number or in a condition (keeps files
  loading, but `is False` and lookups in a set still fail silently, and each language
  would need its own trick).

A loader may still offer every scalar as its text, as an option (§11.1), because
PyYAML and ruamel.yaml have one (`BaseLoader`) and programs that chose it want strings.
It is not the default, so nobody gets it unasked.

### A number the host cannot hold is an error (§11.2, §13.4)

`1e999` is an error where the float type is binary64, and so is an integer too large
for a host with fixed-size integers. PyYAML and Python's `json` load `1e999` as
infinity, a different value from the one written, with no report, and it could not
then be written as JSON. A document that means infinity says `.inf`.

- *Cost:* a file those libraries accept is refused; none was found among the JSON and
  YAML files this was tried on.
- *Alternatives:* infinity, as they do (silent); infinity with a warning (a third kind
  of report for a rare case); rounding is still allowed, since almost no decimal has an
  exact binary float.

### Null is kept (§2.2, §3.1, §12)

Null keeps "no value" and "the empty string" different values. Without it, a dumped
`None` and a dumped `""` would load back identically, losing information callers
routinely depend on (optional settings, cleared fields). JSON, YAML 1.1 and the core
schema agree on it.

### YAML 1.1 forms are strings, and logged (§11.3)

`yes`, `no`, `on`, `off`, dates, `1_000` and `1:30` are strings in YAML 1.2, so they
are in YAYS: typing them would bring back the "Norway problem", where the country
`NO` is false. But a program that moves from a YAML 1.1 library sees them change
(`legacy: no` was false and becomes a non-empty string), and with no report it could
not find out. So a loader logs each one, and also the numbers the two versions read
differently (`0777`, `08`, `1e3`).

The log is informational and there is no warning (the owner, 2026-12-22: "Keep as
strings", "log at info"): the data is right, and `country: no` is not a mistake. The
first draft rejected such reports because they make a definition depend on two
versions; now only a report depends on YAML 1.1, never the data.

- *Cost:* a second table of patterns in every loader.
- *Alternatives:* typing `yes` and `no` (the Norway problem, and not YAML 1.2);
  counting them as casts with a warning (noise for every file with a date); reporting
  only the boolean words (dates and octal numbers would still change unseen).

### Float text is implementation-defined, with an f16 floor (§12.2.1)

Languages format floats differently (`1e+100` in Python, `1e100` in Rust), and their
float types range from 16 to 64 bits or more. Pinning one exact format would force
every implementation to reimplement another language's float printer.

So the format is the implementation's, within limits. The text must load as a float,
so `100.0` is not written `100`, and it should be one that YAML 1.1 reads as a float
too (`1.0e+100`, since `1e+100` is a string there). It must carry at least IEEE 754
binary16 precision, the smallest common float width, so even an implementation on a
half-precision platform conforms; the floor is on precision only, never range, so
large and tiny values keep their magnitude. Implementations should round-trip their
native type exactly (Python's `repr()` does), and must document it when they don't.

The cost of the floor grew when floats got a type: a conforming dumper may write
3.14159265 as `3.1416`, and the loaded float then differs. It stays because the exact
form is a SHOULD that any implementation with a shortest-digits printer meets, and one
that does not must say so.
(Decided for 0.1; was open question Q4.)

### Keys have types too (§3.2, §9.5, §12.1)

`200: OK` has the integer key 200 and `"200": OK` a string key, as in YAML. While
values had types and keys did not, `codes[200]` would fail and `codes.get(200)` would
silently find nothing, the failure that typed values remove (the owner, 2026-12-22:
"Real types too"). A plain `null:` key is null by the same rule.

Keys with the same value are duplicates however they are written (`1` and `01`, `1`
and `1.0`), which decides Q9: a generic YAML tool would drop one of them. Integers and
floats compare by value because JSON and several languages do not tell them apart.

- *Cost:* the data model has keys that JSON does not. The json mode casts them to
  strings and warns, except null, which it refuses, as the first draft did in both
  modes: a null key in a program's data is more often a bug than an intent, and the
  string `"null"` would hide it. In yays mode null keys are written, or a loaded
  document could not be written back. Keys that collide after the cast (`1` and `"1"`)
  are an error, since dropping one would lose data (the owner, 2026-12-22). Some hosts
  cannot hold every pair of keys: in Python `1 == True`, so a mapping with both is
  refused (§3.2 rule 4).
- *Alternative:* string keys, as in JSON and in the first draft (Q3, Q8), simpler for
  JSON but wrong for programs that use numbers as keys.

### Two output modes: yays and json (§12.4–§12.6)

Most output is for people, so the default **yays** mode writes block style with
plain scalars, and casts nothing. Some output is for programs that only read JSON, so
the **json** mode writes a JSON text that is also a YAYS document.

In json mode numbers, booleans and null are JSON's own, so JSON that is loaded and
written again keeps its types, and only keys that JSON cannot hold are cast (the
owner, 2026-12-22: "Real JSON numbers"). JSON has no infinity or not-a-number, and
writing them as strings would change a number's type in one value of a list, so they
are refused. The first draft wrote every scalar but null as a string, because YAYS had
no numbers. Characters above U+FFFF are written raw, never as surrogate pairs (see
below).

### Strings that look typed are quoted (§12.4 rules 4 and 10)

The string `"8080"` is written `'8080'` and the integer `8080` plain; otherwise a
string would come back as a number. The same holds for keys. Quoting was an option
(Q2) while both forms loaded as the same string; with typed scalars it is the only
correct output, so there is no option.

Strings that only YAML 1.1 types (`yes`, `2026-12-22`) should be quoted as well, as
PyYAML does, so that YAML 1.1 tools read them as strings too. The cost is quotes that
YAML 1.2 tools do not need.

A document written back keeps the text of what the program did not change (§12.4 rule
11), whatever these rules would write: `0x1F`, `True`, `~` and an unquoted `yes` stay as
they are, so that a round trip is byte-identical (the owner, 2026-12-22: "we need to
make sure we stay byte identical with round trips"). The text still has to load as the
same value, so no reader is misled.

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
tools people move from write them unasked. PyYAML and ruamel.yaml wrap a string with
spaces that is longer than about 80 columns, and PyYAML writes a string with line
breaks as a single-quoted scalar on several lines, so a file whose data was plain
strings was refused only because a program had saved it. Of 9,563 YAML files on one
developer's machine, 876 were refused, about 560 of them for this.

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

### No leading tab right after a block scalar (§9.4)

Between entries, YAML has no place for a blank or comment line with a tab in its
leading white space right after a block scalar: the scalar's empty lines hold only
spaces, and the first comment line after them is indented with spaces. At the end of
the document it allows the same line, because the stream may end with any comment
lines. YAYS rejects it in both places. One rule is easier to state and to implement
than one that depends on what follows, PyYAML, libyaml and ruamel.yaml reject the line
everywhere, and it is invisible in an editor. The cost is that a few valid YAML
documents, ending with such a line, are not YAYS. (Decided for 0.1 on 2026-12-22,
Q15.)

Elsewhere, such as after a plain value, the line is YAML and stays YAYS, although
those three processors mostly reject it there too: the subset leaves out what is
costly or surprising, and a stray tab on an empty line changes nothing there.

### Keys are single-line scalars (§9.5)

Collection keys, explicit keys (`?`) and empty keys go: no JSON key resembles them.
Plain keys that look like numbers or booleans (`200:`, `true:`) are common in real
files, such as HTTP status maps, and are allowed (see "Keys have types too").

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
(the core types only, no anchors or tags), not general YAML. Because every YAYS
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
with a warning and a record, and offer an option to reject them. Dumpers never
write surrogate escapes, so YAYS output never carries the ambiguity onward.
(Decided for 0.1; was open question Q5.)

Considered and rejected: rejecting all surrogate escapes (excludes common JSON);
passing surrogates through unchanged (produces invalid strings); a loader option
with rejection as the default (splits behavior for the common JSON case).

## Interoperability

How YAML 1.2 and YAML 1.1 processors and JSON read YAYS documents is described in
SPEC §2.3 and §2.4, because implementers and users need it as reference. Dumpers
prefer output that YAML 1.1 processors read as the same data (§12.4 rule
10): widely used libraries such as PyYAML and libyaml still implement YAML 1.1,
and output that only YAML 1.2 tools read correctly would undermine the goal of
keeping existing tools working.

## How the spec evolves

- The spec is versioned `MAJOR.MINOR.PATCH`, and a release's tag is its version
  (`0.1.0`). A patch version corrects or clarifies the text and changes no
  requirement on documents, loaders or dumpers, so an implementation can say that it
  implements `0.1.x`. Deciding an open question (Appendix B) needs a minor version,
  unless it confirms the provisional answer.
- Before 1.0, any minor version may change anything. From 1.0 on, a minor version may
  only relax rules or clarify them, and a change that rejects documents earlier
  versions accepted, or changes their meaning, needs a new major version.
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

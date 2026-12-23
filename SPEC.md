# YAYS Specification

**Version:** 0.1.0 (draft) · **Date:** 2026-12-22 · **Status:** working draft, not stable

> YAYS stands for "YAYS: A YAML Subset" and is pronounced *yays*, like "days".
> This document is the source of truth for every YAYS implementation. Rationale for the choices made here is in
> [DESIGN.md](DESIGN.md). Open questions are marked **[Q*n*]** and listed in
> [Appendix B](#appendix-b-open-questions).

---

## 1. Introduction

### 1.1 Scope

YAYS is a strict subset of YAML 1.2 whose data model is JSON's with a few additions,
such as typed keys (§2.3), plus end-of-line comments. This document defines:

- which YAML 1.2 syntax a YAYS document may use (§4–§10),
- how a YAYS document is turned into data (loading, §11),
- how data is turned into a YAYS document (dumping, §12),
- what conforming documents, loaders and dumpers must do (§13),
- file naming (§14).

### 1.2 Notational conventions

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this
document are to be interpreted as described in BCP 14 [RFC 2119] [RFC 8174] when,
and only when, they appear in all capitals, as shown here.

Unless stated otherwise, "YAML" means YAML 1.2.2 [YAML], and "§Y*n*" refers to a
section of that specification. Examples are informative. Characters are written as
`U+XXXX`. "Whitespace" means space (U+0020) and tab (U+0009) only.

### 1.3 Normative references

- **[YAML]** O. Ben-Kiki, C. Evans, I. döt Net, T. Müller, P. Antoniou, E. Aro,
  T. Smith. *YAML Ain't Markup Language (YAML™) revision 1.2.2*, 2021-10-01.
  <https://yaml.org/spec/1.2.2/>
- **[RFC 8259]** T. Bray, Ed. *The JavaScript Object Notation (JSON) Data
  Interchange Format*, 2017.
- **[RFC 3629]** F. Yergeau. *UTF-8, a transformation format of ISO 10646*, 2003.
- **[RFC 2119]**, **[RFC 8174]** Key words for use in RFCs to indicate requirement
  levels.
- **[Unicode]** The Unicode Standard, current version.

### 1.4 Terminology

- **Document**: a character stream that is checked against this specification. A
  *YAYS document* is one that conforms to it.
- **Node**: a mapping, a sequence or a scalar (§3).
- **Loader**: software that reads a document and produces data (§11).
- **Dumper**: software that writes data as a document (§12). Also called an
  *emitter*.
- **Processor**: a loader, a dumper, or both.
- **Core schema**: the YAML 1.2 Core Schema (§Y10.3).
- **Cast**: a change of type made because the output cannot hold the input's type.
  The only cast is a number or boolean mapping key written as a string in the json
  output mode (§12.6 rule 8). Loading casts nothing.
- **YAML 1.1 difference**: a plain scalar that YAML 1.1 reads as another type or
  value than the core schema does (§11.3).

---

## 2. Relationship to YAML and JSON

### 2.1 Subset of YAML

Every YAYS document MUST be a valid YAML 1.2.2 stream containing exactly one
document, and that document MUST have a node (§6.5). YAYS adds no syntax that YAML
lacks. It only restricts which YAML constructs may appear.

For every construct YAYS permits, its meaning (structure, scalar content, line
folding, escaping, chomping, and so on) is exactly the meaning YAML gives it, with
the core schema (§2.2).

### 2.2 The YAYS schema

YAML lets an application choose the schema that resolves untagged nodes (§Y10).
YAYS uses YAML 1.2's **core schema** (§Y10.3), for values and for mapping keys:

- A mapping resolves to a mapping, and a sequence to a sequence.
- A **plain** scalar resolves to null, a boolean, an integer or a float if the whole
  scalar matches that type's pattern (§11.2). The empty scalar resolves to null.
- **Every other scalar resolves to a string.** This includes every quoted scalar and
  every block scalar, whatever its content: `8080` is an integer and `"8080"` is a
  string.

A generic YAML 1.2 processor that uses the core schema therefore reads the same
data from a YAYS document. YAML 1.1 processors type some plain scalars differently
(§2.4, §11.3).

### 2.3 Relationship to JSON

The YAYS data model is the JSON data model [RFC 8259], with these additions (§3): a
mapping key may be null, a boolean or a number as well as a string; integers and
floats are different types; and a float may be infinite or not a number. A JSON
number with a fraction or an exponent is a float, and any other an integer.

YAYS permits JSON-style flow collections (§8) and double-quoted strings (§9.3), so
a JSON text is normally also a YAYS document with the same structure. The
exceptions are JSON texts that:

1. contain duplicate object keys (§3.2);
2. contain a key longer than 1024 characters (§9.5 rule 2);
3. put a line break between an object key and its `:` (§8.2 rule 3);
4. contain, inside a string, a raw character that YAYS does not allow: U+007F,
   U+0080–U+009F other than U+0085, U+FEFF, U+FFFE or U+FFFF (§4.1, §4.2, [Q10]);
5. use a lone carriage return as whitespace (§4.3);
6. contain `\u` escapes that form a lone surrogate (§9.3 rule 4). Surrogate pairs
   are accepted, but reported (§11.5).

YAML 1.2 itself allows items 2 and 3 in flow mappings, and item 4 inside quoted
scalars. YAYS excludes items 2 and 3 because common YAML processors reject them
(§2.4); whether to keep excluding item 4 is open ([Q10]).

### 2.4 Other YAML processors (informative)

- **YAML 1.2 processors** that use the core schema read YAYS documents as the same
  data, except as noted here. Some add YAML 1.1 types to it (dates, `1_000`,
  `0b101`). Documents with `\u` surrogate pairs may be rejected or read differently
  (§11.5). Some count a root block scalar's indentation indicator as YAML 1.1
  processors do (below).
- **YAML 1.1 processors** (PyYAML, libyaml-based tools) also read YAYS documents,
  with these known differences:
  - YAML 1.1 types more plain scalars (`yes`, `no`, `on`, `off`, `1_000`, `1:30`,
    timestamps), reads some as other values (`0777` is octal 511, not 777), and
    reads some of YAML 1.2's numbers as strings (`1e3`, `0o17`, `08`). YAYS loaders
    log every such scalar (§11.3).
  - `<<` is a merge key.
  - U+0085, U+2028 and U+2029 are line breaks, so a scalar that contains them raw
    may be read differently or rejected.
  - Syntax is handled differently in places: some YAML 1.1 processors reject
    tabs after the indentation inside flow collections, or a tab after `:` or `-`
    in block collections, and they accept a closing bracket at the parent's
    indentation, which YAML 1.2 rejects. They also accept two things inside scalars
    on several lines that YAML 1.2 and YAYS reject: a continuation line of a quoted
    scalar with too little indentation, and a tab in the indentation of a blank line.
    And they reject a tab after the indentation of a plain scalar's continuation line
    (§9.6 rule 2). Most reject a blank or comment line outside a scalar whose leading
    white space has a tab, between entries or at the end of the document, as do some
    YAML 1.2 processors.
  - In flow collections, some end a plain scalar at any `?`, some read a leading `?`
    as an explicit key (`[?x]`), and some reject a plain scalar that starts with `:`.
  - For a block scalar that is the root node, they count the indentation indicator
    from 0, where YAML 1.2 and YAYS count it from −1 (§9.4 rule 4): `|1` with the
    content line ` x` (one space) is `" x\n"` in YAYS and `"x\n"` there. They also
    reject a root block scalar, with or without an indicator, whose content starts in
    the first column.

  Dumpers avoid these differences where they can (§12.4 rule 10).
- **JSON** texts are YAYS documents except in the cases listed in §2.3.

---

## 3. Data model

### 3.1 Nodes

A YAYS document represents exactly one node. A document with no node is an
error (§6.5). A node is one of:

- **Mapping**: a collection of key/value pairs. Each key is a scalar; each value is a
  node.
- **Sequence**: an ordered list of nodes.
- **Scalar**: one of
  - a **string**, a sequence of zero or more Unicode code points;
  - an **integer**, of any size (§13.4);
  - a **float**, a number with a fraction or exponent, positive or negative infinity,
    or not a number;
  - a **boolean**, true or false;
  - **null**. Null and the empty string are different values.

There are no other node types. In particular there are no binary values,
timestamps, sets, ordered maps or references. Nodes carry no
properties: tags and anchors are not permitted, and neither are aliases (§10).

### 3.2 Mapping keys

1. Every key MUST be a scalar. Mappings and sequences MUST NOT be used as keys.
2. Keys MUST be unique within a mapping. Two keys are the same if they are
   - strings with the same sequence of code points, after quote removal and escape
     processing; no Unicode normalization is applied;
   - numbers with the same value, integer or float, where the value of a float is the
     IEEE 754 binary64 number nearest to its text (§11.2). So `1`, `01` and `1.0` are
     the same key, as are `0.0` and `-0.0`, `0.1` and `0.10000000000000001`, and two
     keys that are not a number (`.nan`). `9007199254740993` and
     `9007199254740993.0` are different, since the float is 9007199254740992;
   - the same boolean, or both null: `true` and `True`, `null` and `~`.

   Keys of different types are otherwise different: `1` and `"1"` are two keys, as
   are `true` and `'true'`.
3. A document with a duplicate key is not a YAYS document.
4. A loader whose host mapping type cannot hold two different keys at once (in
   Python, `1` and `true` are equal) MUST refuse a mapping that has both, with an
   error (§13.4). It MUST NOT drop either entry.

### 3.3 Order

Mapping order is not part of the data model, as in JSON and YAML. Loaders SHOULD
preserve the order of mapping entries as written, where the host language's
mapping type allows it. Dumpers SHOULD write entries in the order the input
mapping provides them, unless the caller asks for another order (e.g. sorted keys).

Sequence order is significant and MUST be preserved.

---

## 4. Character stream

### 4.1 Encoding

A YAYS document MUST be encoded in UTF-8 [RFC 3629]. UTF-16 and UTF-32, which YAML
also allows, are not permitted.

A document MAY begin with a byte order mark (U+FEFF). Loaders MUST accept and
ignore it. A dumper MUST NOT write one in the json output mode (§12.6), and
SHOULD NOT in the yays output mode (§12.4 rule 3). A byte order mark anywhere else
is an error.

### 4.2 Characters

A document MUST contain only these characters (YAML's `c-printable`, §Y5.1):

    U+0009, U+000A, U+000D, U+0020–U+007E, U+0085,
    U+00A0–U+D7FF, U+E000–U+FFFD, U+10000–U+10FFFF

U+FEFF is in this range, but is allowed only as a byte order mark (§4.1).
Characters not allowed raw can appear in string values only through escape
sequences in double-quoted scalars (§9.3).

YAML 1.2 is more permissive inside quoted scalars: for JSON compatibility it allows
every character except C0 controls there (`nb-json`, §Y5.1), including U+FEFF
(§Y5.2). YAYS does not ([Q10]).

### 4.3 Line breaks

A line break is either LF (U+000A) or CR LF (U+000D U+000A). A CR that is not
followed by LF is an error. (YAML also allows a lone CR; YAYS does not.)

A line break that is part of a scalar's content is loaded as LF, as YAML specifies
(§Y5.4); one that is folded or escaped follows §9.4 rule 4 and §9.6.
In the json output mode (§12.6) a dumper MUST write LF line breaks, and in the
yays output mode (§12.5) it SHOULD (§12.4 rule 3). Dumpers SHOULD end the document
with a line break.

U+0085, U+2028 and U+2029 are not line breaks. They are ordinary content
characters.

### 4.4 Indentation

Indentation is made of spaces (U+0020) only. A tab MUST NOT be used as
indentation (§Y6.1). Tabs MAY appear as separation whitespace where YAML allows
them, such as before a comment or between flow tokens (§8.3).

The indentation of a line is the number of spaces it begins with. Each block
collection chooses its own indentation (§7.1); YAYS does not require a fixed
number of spaces per level.

---

## 5. Comments

1. A comment begins with `#` and ends at the end of the line. Its text MUST NOT be
   loaded as data.
2. A `#` begins a comment only if it is at the start of a line or follows
   whitespace, and is not inside a quoted scalar or a block scalar. `#` elsewhere is
   part of a scalar (e.g. `a#b`, `"#tag"`).
3. A comment MAY occupy a whole line, at any indentation, or follow content on a
   line. These are both end-of-line comments.
4. A comment MAY follow a block scalar header (`| # note`). Lines inside a block
   scalar's content are content, not comments, even if they begin with `#`.
5. A comment MAY appear inside a multi-line flow collection (§8.3).

There are no block comments or inline comments that end before the line does.

---

## 6. Document structure

### 6.1 One document

A YAYS stream contains exactly one document, and that document has a node (§6.5).
Multiple documents are not permitted.

### 6.2 Document markers

1. A document MAY begin with a document start marker `---` on a line of its own,
   at column 1, optionally followed by whitespace and a comment. Only comment lines
   and blank lines may come before it. Content MUST NOT follow `---` on the same
   line.
2. A document MAY end with a document end marker `...` on a line of its own, at
   column 1, optionally followed by whitespace and a comment. Only comment lines and
   blank lines may follow it.
3. Each marker MAY appear at most once.
4. A line that begins at column 1 with `---` or `...` followed by whitespace or the
   end of the line is always a marker, never content.
5. Dumpers SHOULD NOT write either marker unless the caller asks for it.

### 6.3 Directives

Directives (`%YAML`, `%TAG` and reserved directives, §Y6.8) are not permitted,
including `%YAML 1.2`. A `%` at column 1 before the document start is an error.

### 6.4 Root node

The root node MAY be a block mapping, a block sequence, a flow collection, a
flow scalar or a block scalar. Its first line MAY be indented (as YAML allows), and
all of its block content is then indented relative to that line.

### 6.5 Empty documents

A document that contains no node (nothing at all, or only blank lines, comments, a
byte order mark and markers) is valid YAML but is **not** a YAYS document. Loaders
MUST reject it (§11.4). A document whose root is null is written `null`; one whose
root is the empty string is written `""`.

---

## 7. Block collections

### 7.1 Indentation rules

A block collection's entries all start at the same indentation, which MUST be
greater than the indentation of the node that contains it. The exception is a
block sequence that is the value of a mapping entry (§7.2 rule 6), which MAY start
at the same indentation as its key. A line indented less than the current
collection's entries ends that collection.

### 7.2 Block mappings

```yaml
name: example        # plain key and value
"quoted key": 'value'
nested:
  inner: value
list:
- a                  # sequence at the key's indentation
- b
empty:               # loads as null
```

1. Each entry is a key, optional whitespace, `:` and then the value.
2. The key MUST be a single-line plain, single-quoted or double-quoted scalar
   (§9.5). Explicit keys (`? key`) and empty keys are not permitted.
3. The `:` MUST be followed by whitespace or the end of the line.
4. The value MAY start on the same line: a flow node (§8, §9.1–§9.3) followed only
   by optional whitespace and a comment, or a block scalar header (§9.4).
5. The value MAY instead start on a following line indented more than the key: a
   block collection, or a flow node followed only by optional whitespace and a
   comment.
6. A block sequence value MAY be indented the same as its key.
7. If no value follows (the next content line is not more indented, and is not a
   sequence entry at the key's indentation), the value is the empty scalar, which
   loads as null (§2.2), the same as `null`.
8. `a: b: c` is an error, as in YAML: a mapping cannot start on the same line as the
   key of its parent mapping.

### 7.3 Block sequences

```yaml
- plain
- "quoted"
- key: value         # compact mapping
  other: value
- - nested           # compact sequence
  - sequence
-
  key: value         # nested collection on the following line
- [flow, sequence]
- |
  block scalar
-                    # loads as null
```

1. Each entry is `-` followed by whitespace or the end of the line, then the value.
2. The value MAY be any of the forms in §7.2 rules 4 and 5.
3. **Compact collections.** The value MAY be a block mapping or block sequence that
   starts on the same line as the `-`. Its indentation is the column of its first
   character. The `-` and the collection MUST then be separated by spaces only.
4. A nested block collection that starts on a following line MUST be indented more
   than the `-`.
5. An entry with no value is the empty scalar, as in §7.2 rule 7.

---

## 8. Flow collections

### 8.1 Flow sequences

```yaml
[a, "b", 'c', [nested], {k: v}]
```

1. A flow sequence is `[`, zero or more nodes separated by `,`, then `]`.
2. A single `,` MAY follow the last entry (`[a, b,]`), as YAML allows. An empty
   sequence with a comma (`[,]`) and repeated commas (`[a,,]`) are not permitted.
3. Each entry MUST be a flow node. Single-pair entries (`[a: b]`, §Y7.4.2) and
   empty entries are not permitted.

### 8.2 Flow mappings

```yaml
- {a: 1, "b": "two", 'c': [3]}
- {"json":"style","n":-1}     # JSON style: value directly after ":"
```

1. A flow mapping is `{`, zero or more key/value pairs separated by `,`, then `}`.
2. A single `,` MAY follow the last pair (`{a: 1,}`), as YAML allows. `{,}` and
   repeated commas are not permitted.
3. Each pair is a key, optional whitespace, `:` and a value. Keys follow §9.5. The
   key and its `:` MUST be on the same line. (YAML allows a line break between them
   in flow mappings; YAYS does not, §2.3.)
4. After a quoted key, the value MAY directly follow the `:` (`{"a":1}`), as in
   JSON. After a plain key, the `:` MUST be followed by whitespace or a line break.
   (`{a:1}` is a plain key `a:1` with no value, and is therefore an error.)
5. Every pair MUST have a value. `{a}`, `{a: }` and `{a:,}` are not permitted.
   (Use `{a: null}` or `{a: ""}`.)

### 8.3 Separation and multi-line flow collections

1. Tokens inside a flow collection MAY be separated by whitespace, line breaks,
   comments and blank lines.
2. Each continuation line of a flow collection MUST be indented at least one space
   more than the block indentation that contains it. At the root, any indentation
   (including none) is allowed. After that required indentation, a line MAY
   continue with further spaces or tabs.
3. A flow collection MUST NOT contain a block collection or block scalar.

```yaml
servers: [
    "alpha",          # continuation lines indented more than "servers"
    "beta"
  ]
```

---

## 9. Scalars

A plain scalar is null, a boolean, a number or a string, by its text (§2.2, §11.2).
A scalar in any other style is a string, and the style chosen only affects how the
string is written.

### 9.1 Plain scalars

1. A plain scalar that is not a key MAY continue on the following
   lines (§9.6). A plain key MUST be on a single line (§9.5).
2. It MUST NOT start with an indicator character (`-` `?` `:` `,` `[` `]` `{` `}`
   `#` `&` `*` `!` `|` `>` `'` `"` `%` `@` `` ` ``), except that `-`, `?` and `:`
   MAY start it when followed by a non-whitespace character that is allowed in a
   plain scalar (so `-1`, `-x` and `:path` are plain scalars, but `- x` is not).
3. It MUST NOT contain `: ` (colon followed by whitespace) or ` #` (whitespace
   followed by `#`), and MUST NOT end with `:`.
4. Inside a flow collection it MUST NOT contain `,` `[` `]` `{` `}`.
5. Leading and trailing whitespace is not part of the value.
6. It MUST NOT be empty. An absent value is described in §7.2 rule 7.

```yaml
plain: hello world
url: https://example.com/a#b
negative: -1
version: 1.2.3
```

### 9.2 Single-quoted scalars

1. A single-quoted scalar that is not a key MAY continue on the
   following lines (§9.6). A key MUST be on a single line (§9.5).
2. Inside the quotes, `''` stands for one `'`. There are no other escapes; `\` is an
   ordinary character.

```yaml
- 'it''s'          # it's
- 'C:\path'        # C:\path
```

### 9.3 Double-quoted scalars

1. A double-quoted scalar that is not a key MAY continue on the
   following lines, with escaped line breaks (§9.6 rule 5). A key MUST be on a single
   line (§9.5).
2. Escape sequences have the meaning YAML gives them (§Y5.7). All of YAML's
   escapes are permitted; a `\` at the end of a line is the subject of §9.6 rule 5,
   and the others are:

   | Escape        | Code point        | Escape       | Code point |
   |---------------|-------------------|--------------|------------|
   | `\0`          | U+0000            | `\"`         | U+0022     |
   | `\a`          | U+0007            | `\/`         | U+002F     |
   | `\b`          | U+0008            | `\\`         | U+005C     |
   | `\t`, `\`TAB  | U+0009            | `\N`         | U+0085     |
   | `\n`          | U+000A            | `\_`         | U+00A0     |
   | `\v`          | U+000B            | `\L`         | U+2028     |
   | `\f`          | U+000C            | `\P`         | U+2029     |
   | `\r`          | U+000D            | `\xHH`       | 8-bit      |
   | `\e`          | U+001B            | `\uHHHH`     | 16-bit     |
   | `\` SPACE     | U+0020            | `\UHHHHHHHH` | 32-bit     |

3. Any other character after `\` in the same line is an error.
4. **Surrogate escapes.** YAML 1.2.2 does not say what a `\u` escape in the
   surrogate range (U+D800–U+DFFF) means. YAYS follows JSON:
   - A `\u` escape for a high surrogate (U+D800–U+DBFF) immediately followed by a
     `\u` escape for a low surrogate (U+DC00–U+DFFF) is a **surrogate pair**. Together
     they stand for the single code point they encode in UTF-16: `"\ud83d\ude00"`
     is U+1F600. Loaders MUST report every pair they combine (§11.5).
   - Any other escape for a surrogate code point is an error: a lone high or low
     surrogate, a low surrogate before a high one, or `\U0000D800`–`\U0000DFFF`.
   - Other YAML processors may reject surrogate pairs or load them differently.
     Writing the character raw, or as `\UHHHHHHHH`, avoids this, and dumpers
     always do so (§12.4 rule 9).
5. A `\U` escape above U+10FFFF (`\U00110000`–`\UFFFFFFFF`) does not denote a code
   point, and YAML 1.2.2 does not say what it means. How YAYS treats it is open
   ([Q11]).

### 9.4 Block scalars

```yaml
literal: |
  line one
  line two
folded: >-
  folded into
  one line
```

1. Literal (`|`) and folded (`>`) block scalars are permitted, with the optional
   indentation indicator (`1`–`9`) and chomping indicator (`-`, `+`) in either
   order (§Y8.1.1).
2. The header MAY be followed by whitespace and a comment, and by nothing else.
3. A block scalar MUST start on the line of its key or `-` (or be the root node).
4. Content, indentation detection, folding and chomping follow YAML exactly
   (§Y8.1). Content lines are not checked for comments, quotes or indicators.
5. The white space that begins the first line after the content and the empty lines
   that follow it (which hold only spaces) MUST NOT contain a tab, even if the line is
   otherwise blank or holds only a comment. YAML requires this where another entry
   follows (§Y8.1.1.2); YAYS requires it at the end of the document too. After a
   comment line that ends the scalar, tabs are allowed again, as before any comment
   (§4.4). A line that has the content's indentation in spaces before the tab is
   content (rule 4).

### 9.5 Keys

1. A key MUST be a plain, single-quoted or double-quoted scalar on a single line,
   in flow mappings too (where YAML allows several lines).
   Block scalars and flow collections MUST NOT be used as keys.
2. The key, from its first character up to and including any whitespace before the
   `:`, MUST NOT be longer than 1024 Unicode characters. This is YAML's limit on
   implicit keys (§Y7.4.2, §Y8.2.2). YAML does not apply it to keys in flow
   mappings; YAYS applies it to every key.
3. A quoted key MAY be empty (`"": value`). A plain key cannot be empty.
4. Keys have types as values do (§2.2): `200:` is an integer key, `true:` a boolean,
   `null:` and `~:` null, and `"200":` a string.

### 9.6 Scalars on several lines

```yaml
plain: a long sentence that
  continues here            # a long sentence that continues here
quoted: 'first paragraph

  second paragraph'         # a line break between the paragraphs
escaped: "no space be\
  tween"                    # no space between
```

A plain, single-quoted or double-quoted scalar outside a key may be written on
several lines. Its line breaks are folded exactly as YAML folds them (§Y6.5, §Y7.3);
the rules below restate that, and where they differ from YAML, YAML decides:

1. **Folding.** The unescaped whitespace around each line break is dropped. A single
   line break becomes one space; a line break followed by *k* blank lines becomes *k*
   line feeds. All other whitespace inside quotes is kept.
2. **Indentation.** Each continuation line that is not blank MUST be indented at
   least one space more than the block collection that contains the scalar, as for
   flow collections (§8.3 rule 2). At the root, any indentation (including none) is
   allowed. Whitespace after the required indentation, tabs included, is dropped. A
   blank line may have any number of spaces, but a tab only after the required
   indentation.
3. **Where a plain scalar ends.** A plain scalar continues on the next line that is
   not blank if that line is indented as rule 2 requires, is not a document marker
   (§6.2) and does not begin with a comment, or, inside a flow collection, with `,`
   `[` `]` `{` or `}`. A continuation line MAY begin with any other character, even
   one that could not start a plain scalar: `a: b`, then `  - c`, is the string
   `b - c`. §9.1 rules 3–5 apply to every line, so a continuation line that contains
   `: ` is an error, as in YAML. Blank lines after the last line are not part of it.
4. **Comments.** A comment ends a plain scalar, and nothing may continue it after
   the comment. Inside quotes, `#` is content on every line.
5. **Escaped line breaks.** In a double-quoted scalar, a `\` just before a line break
   joins the next line without a space. Whitespace before the `\` is kept, and
   whitespace at the start of the next line is dropped; a `\` before a space or tab
   there keeps the rest of the line's whitespace. A `\` followed by a space and then
   the line break is an escaped space, and the line break is folded. Blank lines after
   an escaped line break each give a line feed.
6. **Document markers.** A line inside a quoted scalar MUST NOT be a document marker
   (§6.2 rule 4), as in YAML.
7. The scalar is a string. A quoted scalar always is, and a plain scalar on several
   lines contains a space or a line feed, so it matches none of the patterns of §11.2:
   `a: null`, then `  x`, is the string `null x`.

---

## 10. YAML features not in YAYS

A document that uses any of these is not a YAYS document. Loaders MUST reject it
(§11.4).

| Feature                                     | YAML        | YAYS rule |
|---------------------------------------------|-------------|-----------|
| Encodings other than UTF-8                  | §Y5.2       | §4.1      |
| Byte order marks other than at the start, including inside quoted scalars | §Y5.2 | §4.1 |
| Raw characters outside `c-printable` inside quoted scalars (`nb-json`) | §Y5.1 | §4.2 |
| Lone CR line breaks                         | §Y5.4       | §4.3      |
| Tabs in indentation (already invalid YAML)  | §Y6.1       | §4.4      |
| Directives (`%YAML`, `%TAG`, reserved)      | §Y6.8       | §6.3      |
| Multiple documents; repeated `---` / `...`  | §Y9.2       | §6.1, §6.2|
| Empty documents (no node)                   | §Y9.1       | §6.5      |
| Content on the `---` line                   | §Y9.1.4     | §6.2      |
| Node tags (`!foo`, `!!str`, `!<...>`)       | §Y6.9.1     | §3.1      |
| Anchors (`&a`) and aliases (`*a`)           | §Y6.9.2, §Y7.1 | §3.1   |
| Explicit keys (`? key`)                     | §Y8.2.2     | §7.2      |
| Collection keys and empty keys              | §Y7.4, §Y8.2.2 | §3.2, §7.2 |
| Keys longer than 1024 characters in flow mappings | §Y7.4.2 | §9.5  |
| A line break between a flow mapping key and its `:` | §Y7.4.2 | §8.2 |
| Duplicate keys (already invalid YAML)       | §Y3.2.1.1   | §3.2      |
| Keys on several lines in flow mappings      | §Y7.4.2     | §9.5      |
| `\u` escapes for lone surrogates (undefined in YAML) | §Y5.7 | §9.3 |
| Block scalars that start on the line after their key or `-` | §Y8.2.3 | §9.4 |
| A tab in the leading white space of the line after a block scalar (already invalid YAML, except at the end of the document) | §Y8.1.1.2 | §9.4 |
| Flow single-pair entries (`[a: b]`)         | §Y7.4.2     | §8.1      |
| Flow entries without a value (`{a}`, `{a: }`) | §Y7.4    | §8.2      |
| Repeated `,` or a `,` alone in flow collections (already invalid YAML) | §Y7.4 | §8.1, §8.2 |
| Block collections or block scalars inside flow (already invalid YAML) | §Y7 | §8.3 |

Notes:

- §4–§9 are normative and this table summarizes them. A construct they exclude is
  not permitted even if the table leaves it out.
- The `<<` merge key is a YAML 1.1 type and is not part of YAML 1.2. In YAYS, `<<`
  is an ordinary string key with no special meaning (and since aliases are not
  permitted, the usual `<<: *base` form cannot be written).
- Features marked "already invalid YAML" are listed so implementations give a clear
  error for them.

---

## 11. Loading

### 11.1 Result

A loader reads a YAYS document and returns its root node as host-language data:

- mapping → the host's mapping/dictionary type;
- sequence → the host's list/array type;
- null, boolean, integer, float and string → the host's type for each (e.g. Python's
  `None`, `bool`, `int`, `float` and `str`).

Loaders MUST NOT return any other type for a node. Dates and other types are the
caller's to make from strings. Where a host has one type for all numbers, it is used
for both integers and floats.

A loader MAY offer an option, off by default, that returns every scalar as a string
with the text it was written with (after quote removal, escapes and folding), null
included (as PyYAML's `BaseLoader` does). With it, the loader still MUST reject every
document that is not a YAYS document, duplicate keys by type and value included (`1` and
`01`, §3.2 rule 2). Two different keys that become the same string (`1` and `"1"`) are an
error too, since the result cannot hold both (§3.2 rule 4). Nothing is reported under
§11.3.

### 11.2 Types of plain scalars

A plain scalar, value or key, has the type of the first row whose pattern matches
the entire scalar, and is a string if none does:

| Type  | Matches (the entire scalar)                                                     |
|-------|---------------------------------------------------------------------------------|
| null  | `null` `Null` `NULL` `~`, or the empty scalar (never a key, §9.5 rule 3)        |
| bool  | `true` `True` `TRUE` `false` `False` `FALSE`                                    |
| int   | `[-+]?[0-9]+` · `0o[0-7]+` · `0x[0-9a-fA-F]+`                                  |
| float | `[-+]?(\.[0-9]+\|[0-9]+(\.[0-9]*)?)([eE][-+]?[0-9]+)?` · `[-+]?(\.inf\|\.Inf\|\.INF)` · `\.nan\|\.NaN\|\.NAN` |

This is YAML 1.2.2 §10.3.2 exactly, with these values:

1. An integer is decimal, whatever zeros it begins with (`0777` is 777); after `0o`
   it is octal, and after `0x` hexadecimal. Its value MUST be exact (§13.4).
2. A float is the host float nearest to the number written. A host with several float
   types SHOULD use one at least as precise as IEEE 754 binary64. A number too large
   for it MUST NOT become infinity (§13.4).
3. The text itself is not part of the data: `1.10` is the float 1.1, and `0x1F` the
   integer 31. Text that must be kept is quoted. (A dumper that writes a loaded
   document back can keep it: §12.4 rule 11.)

### 11.3 Reporting YAML 1.1 differences

Many programs and libraries still read YAML 1.1, which gives some plain scalars
another type or value. A loader MUST emit a diagnostic record (e.g. a log record at
an informational level) for each such scalar, value or key. It MUST NOT issue a
warning for them, and reporting MUST NOT change the loaded data.

The YAML 1.1 type of a plain scalar is that of the first row that matches the entire
scalar, and string if none does:

| YAML 1.1 type | Matches (the entire scalar) |
|-----------|---------------------------------------------------------------------------------|
| null      | as in §11.2 |
| bool      | `yes` `Yes` `YES` `no` `No` `NO` `on` `On` `ON` `off` `Off` `OFF`, and as in §11.2 |
| int       | `[-+]?0b[01_]+` · `[-+]?0[0-7_]+` (octal) · `[-+]?(0\|[1-9][0-9_]*)` · `[-+]?0x[0-9a-fA-F_]+` · `[-+]?[1-9][0-9_]*(:[0-5]?[0-9])+` |
| float     | `[-+]?[0-9][0-9_]*\.[0-9_]*([eE][-+][0-9]+)?` · `\.[0-9][0-9_]*([eE][-+][0-9]+)?` · `[-+]?[0-9][0-9_]*(:[0-5]?[0-9])+\.[0-9_]*` · `[-+]?(\.inf\|\.Inf\|\.INF)` · `\.nan\|\.NaN\|\.NAN` |
| timestamp | `[0-9]{4}-[0-9]{2}-[0-9]{2}` · `[0-9]{4}-[0-9]{1,2}-[0-9]{1,2}([Tt]\|[ \t]+)[0-9]{1,2}:[0-9]{2}:[0-9]{2}(\.[0-9]*)?([ \t]*(Z\|[-+][0-9]{1,2}(:[0-9]{2})?))?` |
| merge     | `<<` |
| value     | `=` |

These are the patterns PyYAML uses. A scalar differs if its YAML 1.1 type is not its
type under §11.2, or if it is an integer in both with another value (`0777`, but not
`00`). So `yes`, `2026-12-22`, `1_000`, `0777`, `08`, `1e3`, `0o17` and `<<` are reported,
and `8080`, `true` and `1.5` are not.

The record contains:

- the position of the scalar: 1-based line and column, columns counted in Unicode
  code points (whether a leading byte order mark counts is open, [Q12]);
- the scalar's text;
- the type it has under YAML 1.1, and the type it loaded as.

### 11.4 Errors

1. A loader MUST reject a document that is not a YAYS document. It MUST NOT
   silently accept, repair or reinterpret it.
2. The error SHOULD state which rule was broken and SHOULD give the position as a
   1-based line and column.
3. A loader MUST NOT return partial data for a rejected document.

### 11.5 Surrogate pairs

Surrogate pairs (§9.3 rule 4) are accepted for JSON compatibility, but a document
that contains them is not read the same way by every YAML processor. Loaders
therefore make them observable:

1. **Summary.** Once per load operation, if at least one surrogate pair was
   combined, the loader MUST issue a single warning through the host language's
   warning mechanism. It MUST be possible for the caller to filter the warning or
   turn it into an error. (What conforms in a host language with no warning
   mechanism is open, [Q13].) The warning MUST be distinguishable from the cast
   warning (§12.3), so a caller can filter or escalate either one alone.
2. **Detail.** For every surrogate pair, the loader MUST emit a diagnostic record
   (e.g. a log record at an informational level) containing the 1-based line and
   column of the pair's first `\u`, the escape text as written, and the resulting
   code point.
3. **Opt-out.** A loader MUST offer an option that makes a surrogate pair an error
   (§11.4) instead. By default, pairs are accepted and reported.
4. Reporting MUST NOT change the loaded data.

---

## 12. Dumping

### 12.1 Accepted input

A dumper accepts these kinds of host-language value:

| Kind      | Written as                         |
|-----------|------------------------------------|
| string    | string (§12.4 rule 4)              |
| integer   | integer (§12.2)                    |
| float     | float (§12.2)                      |
| boolean   | `true` or `false`                  |
| null      | `null`                             |
| mapping   | mapping                            |
| sequence (including fixed-length tuples) | sequence |

1. A dumper MUST refuse every other kind of value (decimal and arbitrary-precision
   numbers other than integers, dates and times, byte strings, sets, custom objects,
   ...) with an error. It MUST NOT convert them to strings implicitly.
2. A mapping key MUST be a string, integer, float, boolean or, in the yays mode only,
   null. A key of any other kind, including a mapping, a sequence or a tuple, and a
   null key in the json mode, MUST be refused with an error.
3. In the yays mode keys keep their types: the integer key `8080` is written `8080:`
   and the string key `"8080"` is written `"8080":`. In the json mode, number
   and boolean keys are cast (§12.6 rule 8).
4. If two keys of one mapping would be the same key in the output (§3.2), the dumper
   MUST refuse the input with an error naming the mapping's path and the colliding
   keys. It MUST NOT drop or merge either entry. In the json mode `1` and `"1"`
   collide, as do `true` and `"true"`.
5. Whether subclasses or wrappers of accepted kinds are accepted is left to each
   implementation, and MUST be documented by it.
6. Where a language's boolean type is also an integer type, a dumper MUST treat a
   boolean as a boolean.
7. Input containing a reference cycle MUST be refused with an error.

### 12.2 Numbers

| Input     | Text written, plain                                                   |
|-----------|-----------------------------------------------------------------------|
| integer   | Decimal digits, with a leading `-` if negative; no `+`, no leading zeros, no separators. |
| float     | An implementation-defined decimal representation (§12.2.1). In the yays mode, not a number is `.nan`, and the infinities are `.inf` and `-.inf`. |

Notes:

- `-0.0` SHOULD keep its sign (`-0.0`).
- A host with one type for all numbers writes a number with an integer value as an
  integer and any other as a float. The value is kept; an integer-valued float loaded
  from a document may come back as an integer.
- JSON has no infinities and no not-a-number, so the json mode refuses them (§12.6
  rule 3).

#### 12.2.1 Float format

The text written for a finite float is **implementation-defined**, within these
limits:

1. It MUST be a decimal number that loads as a float, not an integer (§11.2), and it
   SHOULD be a float in YAML 1.1 too (§11.3): `3.14`, `100.0`, `1.0e+100`,
   `-2.5E-3`. In the json mode it MUST also be a JSON number. Implementations MUST
   document their format.
2. **Minimum precision: IEEE 754 binary16 (f16).** If `x` is the value dumped and
   `d` the value of the written text, then `|d − x| ≤ 2⁻¹¹ · |x|`: the relative
   error is at most 2⁻¹¹, the unit roundoff of binary16's 11-bit significand. (Five
   significant decimal digits always suffice.) This sets a floor on precision
   only, not on range: values outside binary16's range MUST keep their magnitude,
   never overflow to `inf` or underflow to `0`.
3. A dumper SHOULD write the fewest significant digits that convert back to exactly the
   same value in the host's float type, in a form that rule 1 allows (e.g. the digits
   of Python's `repr()`, with `.0` added to `1e+100`). A dumper that writes fewer
   digits than that MUST document it, and SHOULD offer a way to get the exact form.

Consumers can therefore rely on at least binary16 precision from any YAYS dumper,
and on the exact value from dumpers that follow rule 3.

### 12.3 Reporting casts

A dumper that casts keys (§12.6 rule 8) MUST make the casts observable, in two ways:

1. **Summary.** Once per dump operation, if at least one key was cast, the dumper MUST
   issue a single warning through the host language's warning mechanism. It MUST be
   possible for the caller to filter the warning or turn it into an error. ([Q13]
   applies here too.)
2. **Detail.** For every cast key, the dumper MUST emit a diagnostic record (e.g. a
   log record at an informational level) containing the path of its mapping from the
   root (the mapping keys and sequence indexes that lead to it), in a form that
   identifies it unambiguously; the original key; and its original type.

### 12.4 Output requirements (all modes)

1. Output MUST be a YAYS document (and therefore valid YAML 1.2.2).
2. Loading the output with a conforming loader MUST give the input data with the same
   types, apart from mapping order (§3.3), the precision of floats (§12.2.1), and in
   the json mode the casts of §12.6 rule 8. In particular, strings load back as
   strings and numbers as numbers.
3. Output MUST be UTF-8. In the json mode it MUST have LF line breaks and no byte
   order mark. In the yays mode it SHOULD have them too; the reason to differ that
   this rule has in view is writing a loaded document back as it was, CR LF line
   breaks and leading byte order mark included (such as a round trip that keeps
   comments, rule 8). Which line break the new lines of a document written back
   that way get is implementation-defined. Both forms are valid YAYS and YAML 1.2
   (§4.1, §4.3).
4. A dumper MUST choose a scalar style that loads back as the exact string. A
   string, value or key, may be written plain only if it is a valid plain scalar in
   its position (§9.1, §9.5) and loads as a string (§11.2). So a dumper MUST quote
   (or, where §9.4 allows, write as a block scalar) strings that are empty, that
   would load as another type (`null`, `~`, `true`, `42`, `3.14`), have leading or
   trailing whitespace, start with an indicator that §9.1 rule 2 does not allow there
   (`- x`, `#x`, `[x`), contain `: ` or ` #`, end with `:`, contain line breaks, or
   would be read as a document marker.
5. A dumper MUST escape, in double quotes, any character not allowed raw by §4.1
   or §4.2, including U+FEFF (a leading byte order mark under rule 3 aside).
6. A dumper MUST refuse, with an error, a mapping key whose written form would
   exceed the 1024-character key limit (§9.5), since YAYS has no other way to write
   it.
7. A dumper MUST support two output modes, **yays** (§12.5) and **json** (§12.6),
   selected by the caller. The default is yays.
8. Comments are not part of the data and are not written unless an implementation
   offers a way to keep them (implementation-defined).
9. A dumper MUST NOT write a `\u` escape for a surrogate code point, in any mode.
   Characters above U+FFFF are written raw, or in yays mode MAY be written as
   `\UHHHHHHHH` in a double-quoted scalar. Host strings that contain unpaired
   surrogates are not valid Unicode text and MUST be refused with an error.
10. A dumper SHOULD prefer output that YAML 1.1 processors also read with the same
    data (§2.4). In particular, it SHOULD escape U+0085, U+2028 and U+2029
    in double-quoted scalars (`\N`, `\L`, `\P`, or `\u0085`, `\u2028`, `\u2029`
    in json mode), because YAML 1.1 treats them as line breaks, and it SHOULD quote
    strings that are not strings in YAML 1.1 (`yes`, `2026-12-22`, `1_000`, §11.3).
11. **Text kept as loaded.** A dumper that writes a loaded document back MAY keep the
    source text of any node the caller did not change (`0x1F`, `+1`, `True`, `~`, `yes`,
    a scalar on several lines), instead of the text that §12.1, §12.2, rules 4 and 10
    and §12.5 give, if the text still loads as the same value and type. This applies
    to the yays mode only.

### 12.5 The yays output mode

The yays mode writes conventional, hand-editable YAYS.

1. Non-empty mappings and sequences SHOULD be written in block style unless the
   caller asks for flow style. Empty ones MUST be written as `{}` and `[]`.
2. Scalars SHOULD be written plain where §12.4 rule 4 allows it and rule 10 does not
   ask for quotes, and quoted or as block scalars otherwise.
3. Null is written as the plain scalar `null`.
4. Reserved. (It was an option to quote strings that look typed; §12.4 rule 4 now
   requires the quotes.)
5. A dumper SHOULD NOT write a trailing `,` in flow collections.
6. A dumper SHOULD NOT write a plain or quoted scalar on several lines (§9.6), except
   one it keeps as loaded (§12.4 rule 11).

### 12.6 The json mode

The json mode writes a document that is both a YAYS document and a JSON text
[RFC 8259], for consumers that only read JSON.

1. Output MUST be a JSON text as defined by RFC 8259, and MUST satisfy §12.4.
2. Every mapping is written as a JSON object and every sequence as a JSON array.
3. Null, booleans, integers and floats are written as JSON `null`, `true`, `false` and
   numbers, and strings as JSON strings (double-quoted). An infinity or a
   not-a-number, value or key, MUST be refused with an error, since JSON has none.
4. Only escapes that JSON and YAML share are used: `\"`, `\\`, `\/`, `\b`, `\f`,
   `\n`, `\r`, `\t` and `\uHHHH`. Characters U+0000–U+001F, U+007F–U+0084,
   U+0086–U+009F, U+FEFF, U+FFFE and U+FFFF MUST be escaped with `\uHHHH` (or
   the short form where one exists). Other BMP characters MAY be escaped with
   `\uHHHH`.
5. Characters above U+FFFF MUST be written as raw UTF-8, never as surrogate-pair
   escapes (§12.4 rule 9). JSON has no `\U` escape.
6. No trailing commas, comments, document markers or block scalars are written.
7. Whitespace between tokens (compact or indented layout) is implementation-defined
   and MAY be chosen by the caller. Indentation MUST use spaces.
8. **Casts.** JSON keys are strings. A number or boolean key is written as the string
   of the text the value would have (`"8080"`, `"1.5"`, `"true"`), and reported
   (§12.3). A null key is refused (§12.1 rule 2). Keys that collide after casting are
   an error (§12.1 rule 4).

---

## 13. Conformance

### 13.1 Conforming documents

A document conforms to this specification if it is a valid YAML 1.2.2 stream that
satisfies every rule in §3–§10. The grammar in Appendix A summarizes the syntax
rules.

### 13.2 Conforming loaders

A conforming loader accepts every conforming document within its limits (§13.4),
produces the data §11.1 describes, reports YAML 1.1 differences and surrogate pairs
as §11.3 and §11.5 describe, and rejects every non-conforming document as §11.4 describes.

### 13.3 Conforming dumpers

A conforming dumper accepts and refuses input as §12.1 describes, writes numbers as
§12.2 describes, reports casts as §12.3 describes, and only produces output that
meets §12.4–§12.6.

### 13.4 Limits

A processor MAY limit document size, nesting depth, key count and scalar length.
It MUST document its limits and MUST report exceeding one as an error, never by
truncating or dropping data.

The host's types are limits too: an integer the host cannot hold exactly, a finite
number too large for its float type, and two different keys its mapping type cannot
hold at once (§3.2 rule 4) are errors. Rounding a float to the nearest host value is
not (§11.2).

---

## 14. Files

### 14.1 File name extension

A file that contains a YAYS document SHOULD use the extension `.yays`. Because a
YAYS document is also a YAML document, it MAY be stored with a YAML extension
(`.yaml`, `.yml`) where a tool requires one. Loaders MUST NOT change their
behavior based on a file's name.

### 14.2 Media type

The media type is **open** (**[Q6]**).

---

## Appendix A. Grammar

**Status: informative draft.** This grammar summarizes the syntax rules of §4–§9.
If it disagrees with the prose, the prose wins and the grammar has a bug. Every
production here matches a subset of the corresponding YAML 1.2.2 production, and a
YAYS document MUST parse to the same structure under both. Scalar content
(folding, chomping, escapes) is computed as YAML specifies.

Notation: W3C EBNF. `A - B` matches `A` but not `B`. `n` is the indentation of the
enclosing block node (−1 at the root). `s-indent(n)` is exactly `n` spaces;
`s-indent(<n)` and `s-indent(>n)` are fewer or more spaces. Comments in `/* */`
state constraints the EBNF cannot express.

### A.1 Characters

```ebnf
c-printable     ::= #x9 | #xA | #xD | [#x20-#x7E] | #x85
                  | [#xA0-#xD7FF] | [#xE000-#xFFFD] | [#x10000-#x10FFFF]
c-bom           ::= #xFEFF
b-break         ::= #xD #xA | #xA
nb-char         ::= c-printable - #xA - #xD - c-bom
s-white         ::= #x20 | #x9
ns-char         ::= nb-char - s-white
ns-hex          ::= [0-9a-fA-F]
c-indicator     ::= "-" | "?" | ":" | "," | "[" | "]" | "{" | "}" | "#"
                  | "&" | "*" | "!" | "|" | ">" | "'" | '"' | "%" | "@" | "`"
c-flow-ind      ::= "," | "[" | "]" | "{" | "}"
```

### A.2 Lines and comments

```ebnf
c-comment       ::= "#" nb-char*
b-end           ::= b-break | EOF            /* EOF only at the end of the stream */
s-b-comment     ::= ( s-white+ c-comment? )? b-end   /* ends a line that has content */
l-comment       ::= s-white* c-comment? b-end        /* blank or comment-only line;
                                                        EOF only on a last, non-empty line */
```

### A.3 Stream

```ebnf
l-stream        ::= c-bom? l-comment*
                    ( "---" s-b-comment l-comment* )?
                    root-node l-comment*              /* required: §6.5 */
                    ( "..." s-b-comment l-comment* )?
root-node       ::= block-mapping(-1) | block-sequence(-1)
                  | s-indent(m) flow-node(-1) s-b-comment     /* any m >= 0 */
                  | s-indent(m) block-scalar(-1)
/* "---" and "..." are at column 1. A line starting with "---" or "..." followed by
   whitespace or b-end is never content. */
```

### A.4 Block collections

```ebnf
block-mapping(n)  ::= /* for one m > n, the same for every entry: */
                      ( s-indent(m) map-entry(m) l-comment* )+
map-entry(m)      ::= implicit-key s-white* ":" block-value(m, map)

block-sequence(n) ::= /* for one m > n, the same for every entry: */
                      ( s-indent(m) "-" seq-value(m) l-comment* )+
seq-value(m)      ::= s-indent(k) compact-collection(m+1+k)    /* k >= 1 */
                    | block-value(m, seq)

compact-collection(i) ::= map-entry(i) l-comment* ( s-indent(i) map-entry(i) l-comment* )*
                        | "-" seq-value(i) l-comment* ( s-indent(i) "-" seq-value(i) l-comment* )*

block-value(m, c) ::= s-white+ flow-node(m) s-b-comment        /* same line */
                    | s-white+ block-scalar(m)                  /* same line */
                    | s-b-comment l-comment* next-line-value(m, c)
                    | s-b-comment                              /* empty scalar: null */

next-line-value(m, map) ::= block-mapping(m) | block-sequence(m - 1)   /* compact: seq at key's indentation */
                          | s-indent(>m) flow-node(m) s-b-comment
next-line-value(m, seq) ::= block-mapping(m) | block-sequence(m)
                          | s-indent(>m) flow-node(m) s-b-comment
```

### A.5 Flow collections

```ebnf
flow-node(n)     ::= flow-sequence(n) | flow-mapping(n)
                   | double-multi(n) | single-multi(n) | plain-multi(n, flow-or-block)
                   /* c is block outside any flow collection, flow inside one */
flow-sequence(n) ::= "[" sep(n)* ( flow-node(n) sep(n)* ( "," sep(n)* flow-node(n) sep(n)* )*
                       ( "," sep(n)* )? )? "]"                /* optional trailing "," */
flow-mapping(n)  ::= "{" sep(n)* ( flow-pair(n) sep(n)* ( "," sep(n)* flow-pair(n) sep(n)* )*
                       ( "," sep(n)* )? )? "}"
flow-pair(n)     ::= ( double-quoted | single-quoted ) s-white* ":" sep(n)* flow-node(n)
                   | plain(flow) s-white* ":" sep(n)+ flow-node(n)
                   /* the key, its ":" and the 1024-character limit: see §9.5 */
sep(n)           ::= s-white
                   | ( s-white+ c-comment )? b-break l-comment* s-indent(n+1) s-white*
                   /* at the root, n+1 = 0; a comment at the start of a line is l-comment */
```

### A.6 Scalars

```ebnf
implicit-key     ::= plain(block-key) | single-quoted | double-quoted

/* Scalars that are not keys may continue on more lines (§9.6). n is the indentation
   of the enclosing block node; at the root, n+1 = 0. */
s-fold(n)        ::= s-white* b-break l-empty(n)* s-indent(n+1) s-white*
                   /* the line it leads to is not a document marker */
l-empty(n)       ::= ( #x20* | s-indent(n+1) s-white* ) b-break
plain-multi(n,c) ::= plain(c) ( s-fold(n) plain-char(c) ( s-white* plain-char(c) )* )*
                   /* a "#" that starts a line is a comment, not a plain-char */
single-multi(n)  ::= "'" ( nb-char - "'" | "''" | s-fold(n) )* "'"
double-multi(n)  ::= '"' ( nb-char - '"' - "\" | escape | s-fold(n)
                         | "\" b-break l-empty(n)* s-indent(n+1) s-white* )* '"'

plain(c)         ::= plain-first(c) ( s-white* plain-char(c) )*
plain-first(c)   ::= ( ns-char - c-indicator )
                   | ( "?" | ":" | "-" ) /* followed by a plain-safe(c) */
plain-safe(c)    ::= ns-char                     /* c = block, block-key */
                   | ns-char - c-flow-ind        /* c = flow */
plain-char(c)    ::= ( plain-safe(c) - ":" - "#" )
                   | "#"  /* preceded by an ns-char */
                   | ":"  /* followed by a plain-safe(c) */

single-quoted    ::= "'" ( ( nb-char - "'" ) | "''" )* "'"
double-quoted    ::= '"' ( ( nb-char - '"' - "\" ) | escape )* '"'
escape           ::= "\" ( "0" | "a" | "b" | "t" | #x9 | "n" | "v" | "f" | "r"
                         | "e" | #x20 | '"' | "/" | "\" | "N" | "_" | "L" | "P"
                         | "x" ns-hex{2} | "u" ns-hex{4} | "U" ns-hex{8} )

block-scalar(n)  ::= ( "|" | ">" ) block-header s-b-comment block-content(n)
                     /* if an l-comment follows, the first has no tab before its
                        c-comment or b-end: §9.4 rule 5 */
block-header     ::= ( [1-9] [+-]? | [+-] [1-9]? )?
block-content(n) ::= /* lines indented more than n, as YAML §8.1 l-literal-content
                        and l-folded-content */
```

---

## Appendix B. Open questions

These are not yet decided. Until they are, processors SHOULD follow the
provisional answer where one is given, and MUST document what they do. They are
tracked under "Decisions needed" in `yays-project/yays-spec/TODO.md`.

| ID   | Question | Provisional answer |
|------|----------|--------------------|
| Q6   | Media type: register a dedicated one, or use YAML's `application/yaml` (RFC 9512)? (The file extension is decided: §14.1.) | None. |
| Q10  | Raw U+007F, C1 controls other than U+0085, U+FEFF, U+FFFE and U+FFFF inside quoted scalars: YAML 1.2 allows them there for JSON compatibility (`nb-json`, §Y5.1, §Y5.2), and JSON allows them in strings. PyYAML and libyaml reject all of them except U+FEFF. Keep rejecting them (§4.1, §4.2), or allow them inside quoted scalars? | Rejected. |
| Q11  | `\U` escapes above U+10FFFF (§9.3 rule 5): an error, or something else? | An error (§11.4). |
| Q12  | Positions (§11.3, §11.4, §11.5): does a leading byte order mark count towards the columns of line 1? | No: the first character after it is column 1. |
| Q13  | Host languages with no warning mechanism (Rust, Go, ...): what satisfies the summary warning of §11.5 rule 1 and §12.3 rule 1? | The closest idiom, such as diagnostics returned with the data or a handler supplied by the caller, that the caller can filter or turn into an error. |
| Q14  | Tabs after the indentation of a line that holds a block mapping or sequence value written as a flow node on a following line (`key:`, then a line of two spaces, a tab and `value`). YAML 1.2 allows them (`s-flow-line-prefix`, §Y6.3, via `s-l+flow-in-block`, §Y8.2.3), §4.4 permits tabs "as separation whitespace where YAML allows them", but §7.2 rule 5 and Appendix A (`s-indent(>m)`) admit only spaces before the node. A scalar's continuation lines do permit them (§9.6 rule 2). Permit or reject? | Rejected (§4.4). |

Decided questions (IDs are not reused):

- **Q1** Empty documents: an error (§6.5). Decided in 0.1.
- **Q2** Strings that look typed, on dump: always quoted (§12.4 rule 4). Decided in
  0.1 as an option, off by default; superseded 2026-12-22, when plain scalars got
  types.
- **Q3** Non-string keys on dump: written with their types in the yays mode, numbers and
  booleans cast in the json mode, null refused there; collisions are errors (§12.1 rules 2–4, §12.6 rule 8). Decided in 0.1
  as cast in both modes; changed 2026-12-22.
- **Q4** Float format on dump: implementation-defined, with at least binary16
  precision; SHOULD round-trip the host type exactly (§12.2.1). Decided in 0.1.
- **Q5** Surrogate escapes: loaders combine valid `\u` pairs, report each one and
  offer an option to reject them; lone surrogates are errors; dumpers never write
  surrogate escapes (§9.3 rule 4, §11.5, §12.4 rule 9). Decided in 0.1.
- **Q7** Directives: none are permitted, including `%YAML 1.2` (§6.3). Decided in
  0.1.
- **Q8** Plain keys the core schema types (`200:`, `true:`, `null:`): permitted, and
  loaded with their types (§9.5 rule 4). Decided in 0.1 as loaded as strings and
  reported; changed 2026-12-22.
- **Q9** Keys equal under the core schema (`1:` and `01:`, `true:` and `True:`,
  `null:` and `~:`): duplicates, an error (§3.2 rule 2). Decided 2026-12-22, with
  typed keys.
- **Q15** A tab in the leading white space of the line after a block scalar, at the end
  of the document, where YAML allows it: an error, as it is before another entry (§9.4
  rule 5). Decided 2026-12-22.

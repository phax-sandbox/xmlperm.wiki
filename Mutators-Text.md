# Text Mutators

These mutators change how character content is written - whitespace, case, special characters, Unicode
normalisation, character references and CDATA sections. Many of them keep the content the same for every XML
processor and test the robustness of the consuming software.

In the example tables, **Decl.** is the number of the declaration in the example, **Variant** the name the
mutator gives the variant (also used in the report), and **Result** the changed line(s) of the created document
(`⏎` separates lines, invisible characters are shown as `[U+XXXX]`). **Expectation** is the XML Schema expectation the
mutator derives on its own (see [[Expectations and Validation]]) - "-" means none. **XSD verdict** is the result of
validating the created document against the example schema with phoxtrot. All examples were created with the command
line client, so the values are exactly what XMLPerm produces.

| Mutator | Description |
|---------|-------------|
| [`whitespace`](#whitespace) | Adds whitespace as prefix or suffix of the character content, or replaces the content with whitespace |
| [`case`](#case) | Changes the character content to upper case and/or lower case |
| [`chars`](#chars) | Adds special characters to the character content or replaces the content with them |
| [`unicode-normalization`](#unicode-normalization) | Replaces the character content with its Unicode normalisation forms NFC, NFD, NFKC and NFKD |
| [`char-ref`](#char-ref) | Writes the characters of a text or attribute value as decimal and hexadecimal character references |
| [`to-cdata`](#to-cdata) | Turns a text node or the text content of an element into a CDATA section |
| [`to-text`](#to-text) | Turns a CDATA section or all CDATA sections of an element into text nodes |
| [`split-cdata`](#split-cdata) | Splits a CDATA section into two adjacent CDATA sections |
| [`split-text`](#split-text) | Splits a text node by a comment, a processing instruction or a CDATA section, keeping the character content |

## whitespace

Adds whitespace before or after the character content, or replaces the content with whitespace. It
tests the whitespace facet of the schema type and the trimming of the processing software.

* **Targets:** element, attribute, text, cdata, comment

| Parameter | Description |
|-----------|-------------|
| `position` | *(repeatable)* Comma separated positions: prefix, suffix, replace or mix (all three, the default) |
| `list` | *(repeatable)* Comma separated whitespace characters to use: space, tab, newline. Default is all three |
| `length` | The number of whitespace characters. Default is 5 |

* The whitespace has the given length and cycles through the selected characters in order (space, tab,
  newline, space, tab for the default length 5), so the result is reproducible.
* `mix` is the shortcut for all three positions and the default.

### Example

Two spaces only - for an `xs:NCName` (whitespace collapse) leading and trailing spaces are allowed, only whitespace is not:

```xml
<Order>
  <?xmlperm mutator="whitespace" list="space" length="2"?>
  <Code>ABC</Code>
</Order>
```

<details><summary>XML Schema used for the verdicts</summary>

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="Order">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="Code" type="xs:NCName"/>
      </xs:sequence>
    </xs:complexType>
  </xs:element>
</xs:schema>
```

</details>

Created documents:

| Decl. | Variant | Result | Expectation | XSD verdict |
|---|---|---|---|---|
| 1 | whitespace prefix '  ' | `<Code>  ABC</Code>` | - | valid |
| 1 | whitespace suffix '  ' | `<Code>ABC  </Code>` | - | valid |
| 1 | whitespace replace '  ' | `<Code>  </Code>` | - | invalid |

## case

Changes the character content to upper and/or lower case, using locale independent case mapping.

* **Targets:** element, attribute, text, cdata, comment

| Parameter | Description |
|-----------|-------------|
| `mode` | *(repeatable)* Comma separated modes: upper, lower. Default is both |

* A mode that does not change the content still creates a document.

### Example

```xml
<Order>
  <?xmlperm mutator="case"?>
  <Currency>Eur</Currency>
</Order>
```

<details><summary>XML Schema used for the verdicts</summary>

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="Order">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="Currency">
          <xs:simpleType>
            <xs:restriction base="xs:token">
              <xs:enumeration value="EUR"/>
              <xs:enumeration value="Eur"/>
            </xs:restriction>
          </xs:simpleType>
        </xs:element>
      </xs:sequence>
    </xs:complexType>
  </xs:element>
</xs:schema>
```

</details>

Created documents:

| Decl. | Variant | Result | Expectation | XSD verdict |
|---|---|---|---|---|
| 1 | upper case | `<Currency>EUR</Currency>` | - | valid |
| 1 | lower case | `<Currency>eur</Currency>` | - | invalid |

## chars

Adds special characters to the character content or replaces the content with them. It tests escaping,
character handling and display in the processing software.

* **Targets:** element, attribute, text, cdata, comment

| Parameter | Description |
|-----------|-------------|
| `set` | *(repeatable)* Comma separated character sets: [amp, lt, gt, quot, apos, nbsp, zwsp, bom, rtl, combining, latin1, cjk, emoji]. Default is all |
| `position` | *(repeatable)* Comma separated positions: prefix, suffix (default), replace |

The character sets:

| Set | Characters |
|-----|------------|
| `amp`, `lt`, `gt`, `quot`, `apos` | `&`, `<`, `>`, `"`, `'` (escaped by the serialiser where needed) |
| `nbsp` | No-break space U+00A0 |
| `zwsp` | Zero width space U+200B |
| `bom` | Zero width no-break space / byte order mark U+FEFF |
| `rtl` | Right-to-left override U+202E |
| `combining` | `e` followed by the combining acute accent U+0301 |
| `latin1` | `äöüß` |
| `cjk` | `中` |
| `emoji` | 😀 U+1F600 (written as character reference, like every character outside the BMP) |

* Only characters allowed in XML 1.0 are used.

### Example

All sets as suffix (the default position):

```xml
<Order>
  <?xmlperm mutator="chars"?>
  <Name>ACME</Name>
</Order>
```

Created documents:

| Decl. | Variant | Result | Expectation |
|---|---|---|---|
| 1 | chars amp suffix | `<Name>ACME&amp;</Name>` | - |
| 1 | chars lt suffix | `<Name>ACME&lt;</Name>` | - |
| 1 | chars gt suffix | `<Name>ACME&gt;</Name>` | - |
| 1 | chars quot suffix | `<Name>ACME"</Name>` | - |
| 1 | chars apos suffix | `<Name>ACME'</Name>` | - |
| 1 | chars nbsp suffix | `<Name>ACME[U+00A0]</Name>` | - |
| 1 | chars zwsp suffix | `<Name>ACME[U+200B]</Name>` | - |
| 1 | chars bom suffix | `<Name>ACME[U+FEFF]</Name>` | - |
| 1 | chars rtl suffix | `<Name>ACME[U+202E]</Name>` | - |
| 1 | chars combining suffix | `<Name>ACMEe[U+0301]</Name>` | - |
| 1 | chars latin1 suffix | `<Name>ACMEäöüß</Name>` | - |
| 1 | chars cjk suffix | `<Name>ACME中</Name>` | - |
| 1 | chars emoji suffix | `<Name>ACME&#128512;</Name>` | - |

## unicode-normalization

Replaces the character content with its Unicode normalisation forms NFC, NFD, NFKC and NFKD, where they
differ from the current content - e.g. `é` as one character and as `e` plus combining accent. It tests consumers
that compare strings, e.g. against code lists.

* **Targets:** element, attribute, text, cdata, comment

No parameters besides the [common keys](Declaration-Notation#common-keys).

* Forms equal to the current content are skipped - here NFC.

### Example

The content contains a composed `é` and the ligature `ﬁ`:

```xml
<Order>
  <?xmlperm mutator="unicode-normalization"?>
  <Name>Café ﬁne</Name>
</Order>
```

Created documents:

| Decl. | Variant | Result | Expectation |
|---|---|---|---|
| 1 | NFD | `<Name>Cafe[U+0301] ﬁne</Name>` | - |
| 1 | NFKD | `<Name>Cafe[U+0301] fine</Name>` | - |
| 1 | NFKC | `<Name>Café fine</Name>` | - |

## char-ref

Writes every character of the text of an element, of a text node or of an attribute value as decimal and
as hexadecimal character reference. The content stays the same for every XML processor, so the XML Schema verdict
does not change.

* **Targets:** element, attribute, text

No parameters besides the [common keys](Declaration-Notation#common-keys).

### Example

```xml
<Order>
  <?xmlperm mutator="char-ref"?>
  <Name>Aé</Name>
</Order>
```

Created documents:

| Decl. | Variant | Result | Expectation |
|---|---|---|---|
| 1 | decimal | `<Name>&#65;&#233;</Name>` | - |
| 1 | hex | `<Name>&#x41;&#xE9;</Name>` | - |

## to-cdata

Turns text into a CDATA section with the same content.

* **Targets:** element, text

No parameters besides the [common keys](Declaration-Notation#common-keys).

* For a text node target the node is replaced. For an element target without child elements all text and
  CDATA children are replaced by one CDATA section with the whole text content.
* Content containing `]]>` is written as two adjacent CDATA sections.

### Example

```xml
<Order>
  <?xmlperm mutator="to-cdata"?>
  <Note>a &lt; b</Note>
</Order>
```

Created documents:

| Decl. | Variant | Result | Expectation |
|---|---|---|---|
| 1 | to CDATA | `<Note><![CDATA[a < b]]></Note>` | - |

## to-text

Turns CDATA sections into text nodes with the same content, so the special characters are escaped
instead.

* **Targets:** element, cdata

No parameters besides the [common keys](Declaration-Notation#common-keys).

* For a CDATA target the section is replaced, for an element target all its CDATA children.

### Example

```xml
<Order>
  <?xmlperm mutator="to-text"?>
  <Note><![CDATA[a < b]]></Note>
</Order>
```

Created documents:

| Decl. | Variant | Result | Expectation |
|---|---|---|---|
| 1 | to text | `<Note>a &lt; b</Note>` | - |

## split-cdata

Splits a CDATA section into two adjacent CDATA sections. The content stays the same.

* **Targets:** element, cdata

| Parameter | Description |
|-----------|-------------|
| `at` | *(repeatable)* Comma separated split positions (number of characters in the first section). Default is the middle |

* The target is a CDATA section or an element with exactly one CDATA child.
* `at` is the number of characters in the first section; the default is the middle.

### Example

```xml
<Order>
  <?xmlperm mutator="split-cdata" at="1, 3"?>
  <Note><![CDATA[a < b]]></Note>
</Order>
```

Created documents:

| Decl. | Variant | Result | Expectation |
|---|---|---|---|
| 1 | split CDATA at 1 | `<Note><![CDATA[a]]><![CDATA[ < b]]></Note>` | - |
| 1 | split CDATA at 3 | `<Note><![CDATA[a <]]><![CDATA[ b]]></Note>` | - |

## split-text

Splits a text node into two parts, separated by an empty comment or a processing instruction, or
continued as CDATA section. The character content stays the same, so the XML Schema verdict does not change; it
tests consumers that read only the first text node.

* **Targets:** element, text

| Parameter | Description |
|-----------|-------------|
| `at` | *(repeatable)* Comma separated split positions (number of characters in the first part). Default is the middle |
| `with` | *(repeatable)* Comma separated separators: comment, pi, cdata (default: all) |

* `at` is the number of characters in the first part; the default is the middle.

### Example

```xml
<Order>
  <?xmlperm mutator="split-text"?>
  <Name>ACME</Name>
</Order>
```

Created documents:

| Decl. | Variant | Result | Expectation |
|---|---|---|---|
| 1 | split at 2 by comment | `<Name>AC<!---->ME</Name>` | - |
| 1 | split at 2 by pi | `<Name>AC<?split?>ME</Name>` | - |
| 1 | split at 2 by cdata | `<Name>AC<![CDATA[ME]]></Name>` | - |

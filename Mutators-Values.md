# Value Mutators

These mutators replace the character content of a target - the text of an element without child elements, an
attribute value, or the data of a text node, CDATA section or comment - with values that test data types,
facets and code lists. Most of them know which of their values are invalid and derive the XML Schema expectation
(see [[Expectations and Validation]]); with an XML Schema they take the type and the facets from the schema.

In the example tables, **Decl.** is the number of the declaration in the example, **Variant** the name the
mutator gives the variant (also used in the report), and **Result** the changed line(s) of the created document
(`⏎` separates lines, invisible characters are shown as `[U+XXXX]`). **Expectation** is the XML Schema expectation the
mutator derives on its own (see [[Expectations and Validation]]) - "-" means none. **XSD verdict** is the result of
validating the created document against the example schema with phoxtrot. All examples were created with the command
line client, so the values are exactly what XMLPerm produces.

| Mutator | Description |
|---------|-------------|
| [`values`](#values) | Replaces the character content with each of the given values |
| [`length`](#length) | Replaces the character content with random text of certain lengths |
| [`number`](#number) | Replaces numeric character content with boundary, precision, lexical, invalid and relative values |
| [`datetime`](#datetime) | Replaces date and time character content with boundary, lexical, invalid and relative values |
| [`boolean`](#boolean) | Replaces boolean character content with other spellings, the negated value and invalid values |
| [`enumeration`](#enumeration) | Replaces the character content with codes of a code list and with derived codes that are not in it |
| [`pattern`](#pattern) | Replaces the character content with values that match or violate XSD pattern facets |
| [`regex`](#regex) | Replaces matches of regular expressions (sed style /pattern/replacement/flags) in the character content |
| [`id-ref`](#id-ref) | Creates duplicate IDs, dangling ID references and values that are no NCName |
| [`fixed-default`](#fixed-default) | Sets, changes and leaves out values with a fixed or default value constraint |

## values

Replaces the character content with each of the given values - the simplest way to test a list of
known good and bad values, e.g. code values.

* **Targets:** element, attribute, text, cdata, comment
* **Aliases:** `code`, `text`

| Parameter | Description |
|-----------|-------------|
| `values` | *(required, repeatable)* The values, separated by the separator |
| `separator` | The separator of the values. Default is ',' |
| `trim` | 'true' (default) to trim each value, 'false' to keep surrounding whitespace |

* The values are separated by commas; `separator` sets another separator for values that contain commas
  themselves.
* Each value is trimmed unless `trim="false"`, so `values="EUR, USD"` creates `EUR` and `USD`.
* A value equal to the current content still creates a document.
* The mutator does not know which values are valid. Declare the expectation with `schema-valid` /
  `schema-invalid`, or use separate declarations for the good and the bad values.

### Example

The currency code as attribute, and values containing commas with another separator:

```xml
<Order>
  <?xmlperm mutator="values" attribute="currencyID" values="EUR, USD, XXX"?>
  <Amount currencyID="EUR">100.00</Amount>
  <?xmlperm mutator="values" values="1,5|2,5" separator="|"?>
  <Note>-</Note>
</Order>
```

<details><summary>XML Schema used for the verdicts</summary>

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="Order">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="Amount">
          <xs:complexType>
            <xs:simpleContent>
              <xs:extension base="xs:decimal">
                <xs:attribute name="currencyID" use="required">
                  <xs:simpleType>
                    <xs:restriction base="xs:token">
                      <xs:enumeration value="EUR"/>
                      <xs:enumeration value="USD"/>
                    </xs:restriction>
                  </xs:simpleType>
                </xs:attribute>
              </xs:extension>
            </xs:simpleContent>
          </xs:complexType>
        </xs:element>
        <xs:element name="Note" type="xs:string"/>
      </xs:sequence>
    </xs:complexType>
  </xs:element>
</xs:schema>
```

</details>

Created documents:

| Decl. | Variant | Result | Expectation | XSD verdict |
|---|---|---|---|---|
| 1 | value 'EUR' | unchanged | - | valid |
| 1 | value 'USD' | `<Amount currencyID="USD">100.00</Amount>` | - | valid |
| 1 | value 'XXX' | `<Amount currencyID="XXX">100.00</Amount>` | - | invalid |
| 2 | value '1,5' | `<Note>1,5</Note>` | - | valid |
| 2 | value '2,5' | `<Note>2,5</Note>` | - | valid |

## length

Replaces the character content with random text of certain lengths. Use it to test length facets
(`length`, `minLength`, `maxLength`) and the length limits of the processing software.

* **Targets:** element, attribute, text, cdata, comment

| Parameter | Description |
|-----------|-------------|
| `lengths` | *(repeatable)* Comma separated exact lengths |
| `min-length` | The minimum length: creates min - 1 (if >= 0) and min |
| `max-length` | The maximum length: creates max and max + 1 |
| `charset` | The characters to use: alpha, alnum (default) or numeric |

* The lengths are the ones of `lengths`, plus min - 1 and min for `min-length` and max and max + 1 for
  `max-length`. Duplicate lengths create one document.
* Without any of the three keys, the length facets of the schema type of the target are used - only for atomic
  string based types (for list types the facets count items, for binary types octets).
* Lengths below `min-length` and above `max-length` are known to be invalid.
* The random text is reproducible via the seed (see [Declaration Notation](Declaration-Notation#document-declaration)).

### Example

The first declaration takes the limits from the schema (`minLength` 2, `maxLength` 5), the second one uses fixed numeric lengths:

```xml
<Order>
  <?xmlperm mutator="length"?>
  <Name>ACME</Name>
  <?xmlperm mutator="length" lengths="3, 8" charset="numeric"?>
  <Ref>X</Ref>
</Order>
```

<details><summary>XML Schema used for the verdicts</summary>

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="Order">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="Name">
          <xs:simpleType>
            <xs:restriction base="xs:string">
              <xs:minLength value="2"/>
              <xs:maxLength value="5"/>
            </xs:restriction>
          </xs:simpleType>
        </xs:element>
        <xs:element name="Ref" type="xs:string"/>
      </xs:sequence>
    </xs:complexType>
  </xs:element>
</xs:schema>
```

</details>

Created documents:

| Decl. | Variant | Result | Expectation | XSD verdict |
|---|---|---|---|---|
| 1 | length 1 | `<Name>n</Name>` | invalid (derived) | invalid |
| 1 | length 2 | `<Name>aV</Name>` | - | valid |
| 1 | length 5 | `<Name>zUges</Name>` | - | valid |
| 1 | length 6 | `<Name>Oij7HB</Name>` | invalid (derived) | invalid |
| 2 | length 3 | `<Ref>820</Ref>` | - | valid |
| 2 | length 8 | `<Ref>79069784</Ref>` | - | valid |

## number

Replaces numeric character content with values at and beyond its limits, with more digits than
allowed, with other spellings of the same value, with values that are no number, and with values derived from the
current value. The limits are named like the XML Schema facets.

* **Targets:** element, attribute, text, cdata, comment

| Parameter | Description |
|-----------|-------------|
| `mode` | *(repeatable)* Comma separated variant kinds: boundary, precision, lexical, invalid, relative (default: all applicable) |
| `type` | The number type: decimal (default), integer or double (also for float) |
| `min-inclusive` | The inclusive lower limit |
| `max-inclusive` | The inclusive upper limit |
| `min-exclusive` | The exclusive lower limit |
| `max-exclusive` | The exclusive upper limit |
| `total-digits` | The maximum number of digits |
| `fraction-digits` | The maximum number of fraction digits |

The variant kinds (`mode`):

| Mode | Needs | Variants |
|------|-------|----------|
| `boundary` | a limit | Each limit and the next value beyond it (inclusive limits) or inside it (exclusive limits), one unit of the last fraction digit away (`fraction-digits`, else the scale of the limit); for `double` also `-INF`, `INF` and `NaN` |
| `precision` | `total-digits` or `fraction-digits` | Values with exactly the allowed number of fraction or total digits, and with one more |
| `lexical` | a current value of the type | The current value spelled differently: leading zeros, `+`, `-0`, trailing zeros, `.5`, `5.`, and for `double` the exponent forms |
| `invalid` | - | Values that are no number of the type: `1,5`, `1,000`, `0x1A`, non-ASCII digits, the empty string, and type specific ones such as `1E3` for `decimal` |
| `relative` | a current value of the type | The current value plus one, minus one, times ten, negated, and zero |

* Without `mode`, all applicable kinds are created; requesting `boundary` or `precision` without the keys
  they need is an error. Values equal to the current content or to an earlier variant are skipped.
* With an XML Schema, the type, the bounds and the digit facets come from the type that governs the target,
  including the bounds of built-in types such as `xs:byte` or `xs:positiveInteger`. Parameters win: `type`
  replaces the schema type, and a bound parameter replaces the schema bounds of its side. For a target whose
  schema type is not numeric a warning is reported and only the parameters are used.
* Values beyond a bound, an exclusive bound itself, too many digits and the invalid values of a stated or
  schema type are known to be invalid. Without a stated `type` and without a schema the default type
  `decimal` is only assumed, so the invalid values carry no expectation.

### Example 1

Without parameters, everything comes from the schema type (`xs:decimal`, 0 to 1000, two fraction digits). Note that `negated` is valid for the mutator - it cannot prove the opposite - but invalid for the schema:

```xml
<Order>
  <?xmlperm mutator="number"?>
  <Amount>10.50</Amount>
</Order>
```

<details><summary>XML Schema used for the verdicts</summary>

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="Order">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="Amount">
          <xs:simpleType>
            <xs:restriction base="xs:decimal">
              <xs:minInclusive value="0"/>
              <xs:maxInclusive value="1000"/>
              <xs:fractionDigits value="2"/>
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
| 1 | min-inclusive | `<Amount>0</Amount>` | - | valid |
| 1 | below min-inclusive | `<Amount>-0.01</Amount>` | invalid (derived) | invalid |
| 1 | max-inclusive | `<Amount>1000</Amount>` | - | valid |
| 1 | above max-inclusive | `<Amount>1000.01</Amount>` | invalid (derived) | invalid |
| 1 | fraction-digits 2 | `<Amount>10.01</Amount>` | - | valid |
| 1 | fraction-digits 3 | `<Amount>10.001</Amount>` | invalid (derived) | invalid |
| 1 | leading zeros | `<Amount>0010.50</Amount>` | - | valid |
| 1 | plus sign | `<Amount>+10.50</Amount>` | - | valid |
| 1 | trailing zeros | `<Amount>10.5000</Amount>` | - | valid |
| 1 | decimal comma | `<Amount>1,5</Amount>` | invalid (derived) | invalid |
| 1 | thousands separator | `<Amount>1,000</Amount>` | invalid (derived) | invalid |
| 1 | space separator | `<Amount>1 000</Amount>` | invalid (derived) | invalid |
| 1 | double sign | `<Amount>+-1</Amount>` | invalid (derived) | invalid |
| 1 | trailing sign | `<Amount>1+</Amount>` | invalid (derived) | invalid |
| 1 | letter | `<Amount>1a</Amount>` | invalid (derived) | invalid |
| 1 | hexadecimal | `<Amount>0x1A</Amount>` | invalid (derived) | invalid |
| 1 | arabic-indic digits | `<Amount>١٢٣</Amount>` | invalid (derived) | invalid |
| 1 | fullwidth digits | `<Amount>１２３</Amount>` | invalid (derived) | invalid |
| 1 | empty | `<Amount/>` | invalid (derived) | invalid |
| 1 | exponent | `<Amount>1E3</Amount>` | invalid (derived) | invalid |
| 1 | infinity | `<Amount>INF</Amount>` | invalid (derived) | invalid |
| 1 | not a number | `<Amount>NaN</Amount>` | invalid (derived) | invalid |
| 1 | plus one | `<Amount>11.50</Amount>` | - | valid |
| 1 | minus one | `<Amount>9.50</Amount>` | - | valid |
| 1 | times ten | `<Amount>105.00</Amount>` | - | valid |
| 1 | negated | `<Amount>-10.50</Amount>` | - | invalid |
| 1 | zero | `<Amount>0.00</Amount>` | - | valid |

### Example 2

Without a schema, with the limits as parameters and only two modes:

```xml
<Order>
  <?xmlperm mutator="number" type="integer" min-exclusive="0" max-inclusive="99" mode="boundary, relative"?>
  <Quantity>5</Quantity>
</Order>
```

Created documents:

| Decl. | Variant | Result | Expectation |
|---|---|---|---|
| 1 | min-exclusive | `<Quantity>0</Quantity>` | invalid (derived) |
| 1 | above min-exclusive | `<Quantity>1</Quantity>` | - |
| 1 | max-inclusive | `<Quantity>99</Quantity>` | - |
| 1 | above max-inclusive | `<Quantity>100</Quantity>` | invalid (derived) |
| 1 | plus one | `<Quantity>6</Quantity>` | - |
| 1 | minus one | `<Quantity>4</Quantity>` | - |
| 1 | times ten | `<Quantity>50</Quantity>` | - |
| 1 | negated | `<Quantity>-5</Quantity>` | - |

## datetime

Replaces date and time character content - `xs:date`, `xs:dateTime`, `xs:time`, `xs:gYear` and
`xs:gYearMonth` - with values at and beyond its limits, other spellings, timezone variants, impossible values and
values derived from the current value.

* **Targets:** element, attribute, text, cdata, comment

| Parameter | Description |
|-----------|-------------|
| `mode` | *(repeatable)* Comma separated variant kinds: boundary, lexical, timezone, invalid, relative (default: all applicable) |
| `type` | The type: date, dateTime, time, gYear or gYearMonth (default: from the schema, else guessed from the current value) |
| `min-inclusive` | The inclusive lower limit |
| `max-inclusive` | The inclusive upper limit |
| `min-exclusive` | The exclusive lower limit |
| `max-exclusive` | The exclusive upper limit |
| `explicit-timezone` | required, prohibited or optional, like the XSD 1.1 facet explicitTimezone (default: from the schema) |

The variant kinds (`mode`):

| Mode | Variants |
|------|----------|
| `boundary` | Each limit and the next value beyond (inclusive) or inside (exclusive) it, one day, second, year or month away, with the timezone form of the limit |
| `lexical` | The same value spelled differently: `Z` and `+00:00`, fractional seconds `.0`/`.000` or trailing zeros, midnight as `T24:00:00` of the previous day |
| `timezone` | A value with timezone without it; a value without timezone with `Z`, `+01:00`, `-05:00`, `+14:00` and `-14:00` |
| `invalid` | Impossible dates (`2023-02-29`), out of range parts, missing leading zeros, other separators and formats, timezones without colon or beyond 14:00 |
| `relative` | Plus/minus one day or second, plus one month or year, end of month, leap day, midnight |

* The type and the limits come from the parameters or the schema type; without them the type is guessed from
  the current value and the invalid values carry no expectation.
* `explicit-timezone` works like the XSD 1.1 facet `explicitTimezone`: the forbidden form is known to be
  invalid. Without the parameter it is taken from the schema.

### Example 1

An `xs:date` with a lower limit from the schema:

```xml
<Order>
  <?xmlperm mutator="datetime"?>
  <IssueDate>2024-01-31</IssueDate>
</Order>
```

<details><summary>XML Schema used for the verdicts</summary>

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="Order">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="IssueDate">
          <xs:simpleType>
            <xs:restriction base="xs:date">
              <xs:minInclusive value="2024-01-01"/>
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
| 1 | min-inclusive | `<IssueDate>2024-01-01</IssueDate>` | - | valid |
| 1 | below min-inclusive | `<IssueDate>2023-12-31</IssueDate>` | invalid (derived) | invalid |
| 1 | timezone Z | `<IssueDate>2024-01-31Z</IssueDate>` | - | valid |
| 1 | timezone +01:00 | `<IssueDate>2024-01-31+01:00</IssueDate>` | - | valid |
| 1 | timezone -05:00 | `<IssueDate>2024-01-31-05:00</IssueDate>` | - | valid |
| 1 | timezone +14:00 | `<IssueDate>2024-01-31+14:00</IssueDate>` | - | valid |
| 1 | timezone -14:00 | `<IssueDate>2024-01-31-14:00</IssueDate>` | - | valid |
| 1 | invalid '2023-02-29' | `<IssueDate>2023-02-29</IssueDate>` | invalid (derived) | invalid |
| 1 | invalid '2024-02-30' | `<IssueDate>2024-02-30</IssueDate>` | invalid (derived) | invalid |
| 1 | invalid '2024-13-01' | `<IssueDate>2024-13-01</IssueDate>` | invalid (derived) | invalid |
| 1 | invalid '2024-00-10' | `<IssueDate>2024-00-10</IssueDate>` | invalid (derived) | invalid |
| 1 | invalid '2024-01-32' | `<IssueDate>2024-01-32</IssueDate>` | invalid (derived) | invalid |
| 1 | invalid '2024-1-1' | `<IssueDate>2024-1-1</IssueDate>` | invalid (derived) | invalid |
| 1 | invalid '24-01-01' | `<IssueDate>24-01-01</IssueDate>` | invalid (derived) | invalid |
| 1 | invalid '2024/01/01' | `<IssueDate>2024/01/01</IssueDate>` | invalid (derived) | invalid |
| 1 | invalid '01.01.2024' | `<IssueDate>01.01.2024</IssueDate>` | invalid (derived) | invalid |
| 1 | invalid '20240101' | `<IssueDate>20240101</IssueDate>` | invalid (derived) | invalid |
| 1 | invalid '2024-01-01T00:00:00' | `<IssueDate>2024-01-01T00:00:00</IssueDate>` | invalid (derived) | invalid |
| 1 | invalid '2024-01-01+15:00' | `<IssueDate>2024-01-01+15:00</IssueDate>` | invalid (derived) | invalid |
| 1 | invalid '2024-01-01+0100' | `<IssueDate>2024-01-01+0100</IssueDate>` | invalid (derived) | invalid |
| 1 | invalid '2024-W01-1' | `<IssueDate>2024-W01-1</IssueDate>` | invalid (derived) | invalid |
| 1 | invalid '+2024-01-01' | `<IssueDate>+2024-01-01</IssueDate>` | invalid (derived) | invalid |
| 1 | invalid '' | `<IssueDate/>` | invalid (derived) | invalid |
| 1 | plus one day | `<IssueDate>2024-02-01</IssueDate>` | - | valid |
| 1 | minus one day | `<IssueDate>2024-01-30</IssueDate>` | - | valid |
| 1 | plus one month | `<IssueDate>2024-02-29</IssueDate>` | - | valid |
| 1 | plus one year | `<IssueDate>2025-01-31</IssueDate>` | - | valid |

### Example 2

Timezone presence and absence with `explicit-timezone` - required for the first value, prohibited for the second:

```xml
<Order>
  <?xmlperm mutator="datetime" mode="timezone" explicit-timezone="required"?>
  <Created>2024-01-31T10:00:00Z</Created>
  <?xmlperm mutator="datetime" mode="timezone" explicit-timezone="prohibited"?>
  <Time>10:00:00</Time>
</Order>
```

Created documents:

| Decl. | Variant | Result | Expectation |
|---|---|---|---|
| 1 | without timezone | `<Created>2024-01-31T10:00:00</Created>` | invalid (derived) |
| 2 | timezone Z | `<Time>10:00:00Z</Time>` | invalid (derived) |
| 2 | timezone +01:00 | `<Time>10:00:00+01:00</Time>` | invalid (derived) |
| 2 | timezone -05:00 | `<Time>10:00:00-05:00</Time>` | invalid (derived) |
| 2 | timezone +14:00 | `<Time>10:00:00+14:00</Time>` | invalid (derived) |
| 2 | timezone -14:00 | `<Time>10:00:00-14:00</Time>` | invalid (derived) |

## boolean

Replaces `xs:boolean` character content with the other spelling of the same value (`true`/`1`,
`false`/`0`), the negated value in the same spelling and values that are no `xs:boolean`.

* **Targets:** element, attribute, text, cdata, comment

| Parameter | Description |
|-----------|-------------|
| `mode` | *(repeatable)* Comma separated variant kinds: lexical, negated, invalid (default: all) |

* Using this mutator states that the content is an `xs:boolean`, so the invalid values are known to be
  invalid - unless the schema type of the target is not boolean, which is reported as a warning.

### Example

```xml
<Order>
  <?xmlperm mutator="boolean"?>
  <Paid>true</Paid>
</Order>
```

<details><summary>XML Schema used for the verdicts</summary>

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="Order">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="Paid" type="xs:boolean"/>
      </xs:sequence>
    </xs:complexType>
  </xs:element>
</xs:schema>
```

</details>

Created documents:

| Decl. | Variant | Result | Expectation | XSD verdict |
|---|---|---|---|---|
| 1 | other spelling | `<Paid>1</Paid>` | - | valid |
| 1 | negated | `<Paid>false</Paid>` | - | valid |
| 1 | invalid 'TRUE' | `<Paid>TRUE</Paid>` | invalid (derived) | invalid |
| 1 | invalid 'True' | `<Paid>True</Paid>` | invalid (derived) | invalid |
| 1 | invalid 'FALSE' | `<Paid>FALSE</Paid>` | invalid (derived) | invalid |
| 1 | invalid 'yes' | `<Paid>yes</Paid>` | invalid (derived) | invalid |
| 1 | invalid 'no' | `<Paid>no</Paid>` | invalid (derived) | invalid |
| 1 | invalid 'on' | `<Paid>on</Paid>` | invalid (derived) | invalid |
| 1 | invalid 'off' | `<Paid>off</Paid>` | invalid (derived) | invalid |
| 1 | invalid 't' | `<Paid>t</Paid>` | invalid (derived) | invalid |
| 1 | invalid 'f' | `<Paid>f</Paid>` | invalid (derived) | invalid |
| 1 | invalid '01' | `<Paid>01</Paid>` | invalid (derived) | invalid |
| 1 | invalid '2' | `<Paid>2</Paid>` | invalid (derived) | invalid |
| 1 | invalid '-1' | `<Paid>-1</Paid>` | invalid (derived) | invalid |
| 1 | invalid 'true false' | `<Paid>true false</Paid>` | invalid (derived) | invalid |
| 1 | invalid '' | `<Paid/>` | invalid (derived) | invalid |

## enumeration

Replaces the character content with other codes of a code list and with values derived from a code that
are not in the list.

* **Targets:** element, attribute, text, cdata, comment
* **Aliases:** `codelist`

| Parameter | Description |
|-----------|-------------|
| `codes` | *(repeatable)* The codes, separated by the separator (default: the enumeration of the schema type) |
| `genericode` | A genericode 1.0 file with the codes, relative to the folder of the input (needs ph-xmlperm-genericode) |
| `column` | The column of the genericode file with the codes (default: the first key column) |
| `separator` | The separator of the codes. Default is ',' |
| `mode` | *(repeatable)* Comma separated variant kinds: valid, invalid (default: both) |
| `max` | The maximum number of valid codes (default 10); the first and the last code are always included, the others are chosen randomly |

* The codes come from `codes`, from a genericode 1.0 file (`genericode`, needs `ph-xmlperm-genericode`) or,
  without both, from the enumeration of the schema type of the target.
* `valid` creates up to `max` other codes: the first and the last one, the others chosen randomly (reproducible
  via the seed). The current value is skipped.
* `invalid` creates values derived from the current code that are not in the list: other case, one character
  changed, truncated, extended, empty and a placeholder. They are known to be invalid for string based types,
  whose enumerations compare the characters exactly.
* Stated codes (`codes`, `genericode`) are compared as strings. If the schema type of the target is not string
  based - numbers, dates and other types compare by value, e.g. `1.` equals `1.0` - the invalid values are not
  known to be invalid, and a warning is reported. Without a schema the mutator cannot know the type, so it treats
  stated codes as strings: use them without a schema only for string based types.
* The genericode file is resolved like every file referenced by a declaration: relative to the folder of the
  input or to a configured resource folder, never outside of them (see
  [Declaration Notation](Declaration-Notation#files-referenced-by-declarations)). The column is selected by its
  ID; the default is the first key column.

### Example 1

The codes come from the schema enumeration (`EUR`, `USD`, `GBP`):

```xml
<Order>
  <?xmlperm mutator="enumeration"?>
  <Currency>EUR</Currency>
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
              <xs:enumeration value="USD"/>
              <xs:enumeration value="GBP"/>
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
| 1 | code 'USD' | `<Currency>USD</Currency>` | - | valid |
| 1 | code 'GBP' | `<Currency>GBP</Currency>` | - | valid |
| 1 | invalid lower case 'eur' | `<Currency>eur</Currency>` | invalid (derived) | invalid |
| 1 | invalid changed character 'EUS' | `<Currency>EUS</Currency>` | invalid (derived) | invalid |
| 1 | invalid truncated 'EU' | `<Currency>EU</Currency>` | invalid (derived) | invalid |
| 1 | invalid extended 'EURX' | `<Currency>EURX</Currency>` | invalid (derived) | invalid |
| 1 | invalid empty '' | `<Currency/>` | invalid (derived) | invalid |
| 1 | invalid placeholder 'XXX-INVALID' | `<Currency>XXX-INVALID</Currency>` | invalid (derived) | invalid |

### Example 2

Valid codes only - from the genericode file `currency.gc` next to the input (codes `EUR`, `USD`, `GBP`), and from the declaration with another separator:

```xml
<Order>
  <?xmlperm mutator="codelist" genericode="currency.gc" mode="valid"?>
  <Currency>EUR</Currency>
  <?xmlperm mutator="enumeration" codes="A;B;C" separator=";" mode="valid"?>
  <Class>A</Class>
</Order>
```

Created documents:

| Decl. | Variant | Result | Expectation |
|---|---|---|---|
| 1 | code 'USD' | `<Currency>USD</Currency>` | - |
| 1 | code 'GBP' | `<Currency>GBP</Currency>` | - |
| 2 | code 'B' | `<Class>B</Class>` | - |
| 2 | code 'C' | `<Class>C</Class>` | - |

## pattern

Replaces the character content with values generated from XSD regular expressions: values that match
and values that violate the pattern facets.

* **Targets:** element, attribute, text, cdata, comment
* **Module:** `ph-xmlperm-xsd` (available whenever it is on the class path, always in the command line client)

| Parameter | Description |
|-----------|-------------|
| `pattern` | *(repeatable)* An XSD regular expression; several keys are alternatives (default: the patterns of the schema type) |
| `mode` | *(repeatable)* Comma separated variant kinds: match, violate (default: both) |

* Matching values are the shortest, a typical and the longest value (repetitions at the minimum, random, and at
  the maximum or minimum + 10). Identical values are created once.
* Violating values have one repetition too few or too many, a character outside a class, or are empty.
* Several `pattern` keys are alternatives, like the patterns of one XSD restriction step; without the key, the
  pattern facets of the schema type of the target are used (all restriction steps). The schema must be compiled
  with the documentation kept, which the XMLPerm XSD classes and the command line client do.
* Patterns of more than one restriction step (a type that restricts another type with a pattern) can only come
  from the schema - all steps must match, while the `pattern` keys state the alternatives of one step.
* Every value is verified with the XSD pattern matcher of phoxtrot, so violating values are known to be invalid -
  except values that whitespace normalisation could change.
* Unicode categories and blocks are approximated; a pattern whose characters cannot be found creates fewer
  values.

### Example 1

The pattern comes from the schema:

```xml
<Order>
  <?xmlperm mutator="pattern"?>
  <ID>AB123</ID>
</Order>
```

<details><summary>XML Schema used for the verdicts</summary>

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="Order">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="ID">
          <xs:simpleType>
            <xs:restriction base="xs:token">
              <xs:pattern value="[A-Z]{2}[0-9]{3}"/>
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
| 1 | match shortest '[A-Z]{2}[0-9]{3}' | `<ID>AA000</ID>` | - | valid |
| 1 | match typical '[A-Z]{2}[0-9]{3}' | `<ID>MZ050</ID>` | - | valid |
| 1 | violation empty | `<ID/>` | invalid (derived) | invalid |
| 1 | violation too few [A-Z]{2} | `<ID>A000</ID>` | invalid (derived) | invalid |
| 1 | violation too many [A-Z]{2} | `<ID>AAA000</ID>` | invalid (derived) | invalid |
| 1 | violation other character than [A-Z] | `<ID>aa000</ID>` | invalid (derived) | invalid |
| 1 | violation too few [0-9]{3} | `<ID>AA00</ID>` | invalid (derived) | invalid |
| 1 | violation too many [0-9]{3} | `<ID>AA0000</ID>` | invalid (derived) | invalid |
| 1 | violation other character than [0-9] | `<ID>AAaaa</ID>` | invalid (derived) | invalid |

### Example 2

The pattern as parameter, without a schema. The violations are known to be invalid, because the declaration states the pattern:

```xml
<Order>
  <?xmlperm mutator="pattern" pattern="[0-9]{4}-[0-9]{2}"?>
  <Period>2024-01</Period>
</Order>
```

Created documents:

| Decl. | Variant | Result | Expectation |
|---|---|---|---|
| 1 | match shortest '[0-9]{4}-[0-9]{2}' | `<Period>0000-00</Period>` | - |
| 1 | match typical '[0-9]{4}-[0-9]{2}' | `<Period>5910-55</Period>` | - |
| 1 | violation empty | `<Period/>` | invalid (derived) |
| 1 | violation too few [0-9]{4} | `<Period>000-00</Period>` | invalid (derived) |
| 1 | violation too many [0-9]{4} | `<Period>00000-00</Period>` | invalid (derived) |
| 1 | violation other character than [0-9] | `<Period>aaaa-00</Period>` | invalid (derived) |
| 1 | violation other character than - | `<Period>0000a00</Period>` | invalid (derived) |
| 1 | violation too few [0-9]{2} | `<Period>0000-0</Period>` | invalid (derived) |
| 1 | violation too many [0-9]{2} | `<Period>0000-000</Period>` | invalid (derived) |
| 1 | violation other character than [0-9] | `<Period>0000-aa</Period>` | invalid (derived) |

## regex

Replaces matches of regular expressions in the character content, written like in sed:
`/pattern/replacement/flags`. One document per expression.

* **Targets:** element, attribute, text, cdata, comment

| Parameter | Description |
|-----------|-------------|
| `expression` | *(required, repeatable)* An expression /pattern/replacement/flags with the flags g (all matches), i (ignore case), m (multi-line) and s (dot matches line breaks); one variant per expression |

* The first character is the delimiter - any character that is neither a letter, a digit, whitespace nor a
  backslash. Choose one that is not in the pattern, e.g. `#[0-9]+#X#g`; `\/` escapes the delimiter.
* Pattern and replacement use the Java syntax; `$1` refers to a group.
* Flags: `g` replaces all matches (default: the first only), `i` ignores the case, `m` lets `^`/`$` match at line
  breaks, `s` lets `.` match line breaks.
* An expression that does not match the current content creates no document and a warning.

### Example

The third expression does not match and creates the warning `The expression '/X/Y/' does not match the content 'DE89 3704 0044' of element 'IBAN'`:

```xml
<Order>
  <?xmlperm mutator="regex" expression="/ //g" expression="#^DE#AT#" expression="/X/Y/"?>
  <IBAN>DE89 3704 0044</IBAN>
</Order>
```

Created documents:

| Decl. | Variant | Result | Expectation |
|---|---|---|---|
| 1 | regex '/ //g' | `<IBAN>DE8937040044</IBAN>` | - |
| 1 | regex '#^DE#AT#' | `<IBAN>AT89 3704 0044</IBAN>` | - |

## id-ref

Breaks the identity constraints of `xs:ID` and `xs:IDREF` values: duplicate IDs, dangling references,
and values that are no NCName.

* **Targets:** element, attribute, text, cdata, comment

| Parameter | Description |
|-----------|-------------|
| `kind` | id or idref (default: from the schema type, else both) |

* For an ID, the duplicate is the value of another attribute or element with the same name in the document.
* For an IDREF, the dangling reference is a value that is no ID of the document.
* The kind comes from `kind` or the schema type; only then the values are known to be invalid. Without both,
  the variants of both kinds are created.

### Example

```xml
<Order>
  <?xmlperm mutator="id-ref" attribute="id"?>
  <Line id="L1"/>
  <Line id="L2"/>
  <?xmlperm mutator="id-ref" attribute="ref"?>
  <Discount ref="L1"/>
</Order>
```

<details><summary>XML Schema used for the verdicts</summary>

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="Order">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="Line" maxOccurs="unbounded">
          <xs:complexType>
            <xs:attribute name="id" type="xs:ID"/>
          </xs:complexType>
        </xs:element>
        <xs:element name="Discount">
          <xs:complexType>
            <xs:attribute name="ref" type="xs:IDREF"/>
          </xs:complexType>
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
| 1 | duplicate ID 'L2' | `<Line id="L2"/>` | invalid (derived) | invalid |
| 1 | no NCName '1abc' | `<Line id="1abc"/>` | invalid (derived) | invalid |
| 1 | no NCName 'a b' | `<Line id="a b"/>` | invalid (derived) | invalid |
| 1 | no NCName 'a:b' | `<Line id="a:b"/>` | invalid (derived) | invalid |
| 1 | no NCName '' | `<Line id=""/>` | invalid (derived) | invalid |
| 2 | dangling reference | `<Discount ref="xmlperm-missing-id"/>` | invalid (derived) | invalid |
| 2 | no NCName '1abc' | `<Discount ref="1abc"/>` | invalid (derived) | invalid |
| 2 | no NCName 'a b' | `<Discount ref="a b"/>` | invalid (derived) | invalid |
| 2 | no NCName 'a:b' | `<Discount ref="a:b"/>` | invalid (derived) | invalid |
| 2 | no NCName '' | `<Discount ref=""/>` | invalid (derived) | invalid |

## fixed-default

Tests the fixed and default value constraints of an attribute or of the content of an element.

* **Targets:** element, attribute

| Parameter | Description |
|-----------|-------------|
| `fixed` | The fixed value (default: from the schema) |
| `default` | The default value (default: from the schema) |

* For a fixed value: the fixed value, another value (known to be invalid) and the value left out (empty content
  for an element, so that the fixed value applies; the attribute removed).
* For a default value: the default value and the value left out, so that the default applies.
* Variants equal to the current document are skipped - in the example the fixed value is already there.
* The constraints come from `fixed` and `default` or from the schema. The attribute does not need to be present.

### Example

A fixed element value and an attribute with a default value from the schema:

```xml
<Order>
  <?xmlperm mutator="fixed-default"?>
  <Version>2.1</Version>
  <?xmlperm mutator="fixed-default" attribute="unit"?>
  <Quantity unit="PCS">5</Quantity>
</Order>
```

<details><summary>XML Schema used for the verdicts</summary>

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="Order">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="Version" type="xs:string" fixed="2.1" minOccurs="0"/>
        <xs:element name="Quantity">
          <xs:complexType>
            <xs:simpleContent>
              <xs:extension base="xs:integer">
                <xs:attribute name="unit" type="xs:string" default="EA"/>
              </xs:extension>
            </xs:simpleContent>
          </xs:complexType>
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
| 1 | other than fixed value | `<Version>X2.1</Version>` | invalid (derived) | invalid |
| 1 | empty content | `<Version/>` | - | valid |
| 2 | default value | `<Quantity unit="EA">5</Quantity>` | - | valid |
| 2 | attribute left out | `<Quantity>5</Quantity>` | - | valid |

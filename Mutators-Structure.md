# Structure Mutators

These mutators change the element structure of a document: they remove, insert, copy, move, reorder, wrap and
rename nodes.

In the example tables, **Decl.** is the number of the declaration in the example, **Variant** the name the
mutator gives the variant (also used in the report), and **Result** the changed line(s) of the created document
(`⏎` separates lines, invisible characters are shown as `[U+XXXX]`). **Expectation** is the XML Schema expectation the
mutator derives on its own (see [[Expectations and Validation]]) - "-" means none. **XSD verdict** is the result of
validating the created document against the example schema with phoxtrot. All examples were created with the command
line client, so the values are exactly what XMLPerm produces.

| Mutator | Description |
|---------|-------------|
| [`identity`](#identity) | Creates the unchanged document |
| [`remove`](#remove) | Removes the target element, attribute, text node, CDATA section or comment |
| [`empty`](#empty) | Removes all content of an element, or empties an attribute value, text node, CDATA section or comment |
| [`insert`](#insert) | Inserts XML fragments relative to the target, or adds a missing attribute |
| [`replace`](#replace) | Replaces the target node with an XML fragment |
| [`duplicate`](#duplicate) | Inserts copies of the target element or comment directly after it |
| [`occurrence`](#occurrence) | Changes the number of sibling elements with the name of the target element |
| [`move`](#move) | Moves the target element to another position among its sibling elements |
| [`reorder`](#reorder) | Changes the order of the child elements of the target element |
| [`wrap`](#wrap) | Wraps the target element in a new element |
| [`unwrap`](#unwrap) | Replaces the target element with its child nodes |
| [`nesting`](#nesting) | Wraps the target element in many nested elements |
| [`alternative`](#alternative) | Replaces the target element with the XML fragments contained in its child comments |
| [`rename`](#rename) | Changes the name and/or namespace of the target element or attribute |

## identity

Creates the unchanged document (without the declarations). Useful to test the expectations on the
original document, e.g. with `schematron-valid`.

* **Targets:** element, attribute, text, cdata, comment
* **Aliases:** `noop`

No parameters besides the [common keys](Declaration-Notation#common-keys).

### Example

```xml
<Order>
  <?xmlperm mutator="identity" description="The unchanged document"?>
  <ID>A1</ID>
</Order>
```

Created documents:

| Decl. | Variant | Result | Expectation |
|---|---|---|---|
| 1 | identity | unchanged | - |

## remove

Removes the target element, attribute, text node, CDATA section or comment.

* **Targets:** element, attribute, text, cdata, comment

No parameters besides the [common keys](Declaration-Notation#common-keys).

* An element, text node, CDATA section or comment is removed together with the whitespace directly before it,
  so no empty line remains.
* The root element cannot be removed.
* The mutator does not know whether the target is required, so it derives no expectation. Declare it, e.g.
  `<?xmlperm mutator="remove" schema-invalid?>` for a required element. The
  [[Schema Coverage]] generator does that for required attributes.

### Example

A required element, an optional element and a required attribute:

```xml
<Order>
  <?xmlperm mutator="remove"?>
  <ID>A1</ID>
  <?xmlperm mutator="remove"?>
  <Note>Urgent</Note>
  <?xmlperm mutator="remove" attribute="unit"?>
  <Quantity unit="EA">5</Quantity>
</Order>
```

<details><summary>XML Schema used for the verdicts</summary>

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="Order">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="ID" type="xs:string"/>
        <xs:element name="Note" type="xs:string" minOccurs="0"/>
        <xs:element name="Quantity">
          <xs:complexType>
            <xs:simpleContent>
              <xs:extension base="xs:integer">
                <xs:attribute name="unit" type="xs:string" use="required"/>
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
| 1 | remove | removed: `<ID>A1</ID>` | - | invalid |
| 2 | remove | removed: `<Note>Urgent</Note>` | - | valid |
| 3 | remove | `<Quantity>5</Quantity>` | - | invalid |

## empty

Removes all content of an element, or sets the content of an attribute, text node, CDATA section or
comment to the empty string.

* **Targets:** element, attribute, text, cdata, comment

| Parameter | Description |
|-----------|-------------|
| `remove-attributes` | Elements only: 'true' to remove the attributes as well. Default is 'false' |

* With `remove-attributes="true"` the attributes of an element are removed as well (namespace declarations are
  kept).
* An empty CDATA section is not written by the serialiser.

### Example

```xml
<Order>
  <?xmlperm mutator="empty"?>
  <Name>ACME</Name>
  <?xmlperm mutator="empty" remove-attributes="true"?>
  <Address country="DE"><City>Vienna</City></Address>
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
              <xs:minLength value="1"/>
            </xs:restriction>
          </xs:simpleType>
        </xs:element>
        <xs:element name="Address">
          <xs:complexType>
            <xs:sequence>
              <xs:element name="City" type="xs:string" minOccurs="0"/>
            </xs:sequence>
            <xs:attribute name="country" type="xs:string"/>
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
| 1 | empty | `<Name/>` | - | invalid |
| 2 | empty with attributes | `<Address/>` | - | valid |

## insert

Inserts XML fragments relative to the target, or adds a missing attribute.

* **Targets:** element, attribute, text, cdata, comment
* **Aliases:** `add`

| Parameter | Description |
|-----------|-------------|
| `xml` | *(repeatable)* The XML fragment to insert. The key may be repeated |
| `position` | *(repeatable)* Comma separated positions: before, after (default), first-child, last-child |
| `value` | *(repeatable)* Attributes only: the value of the new attribute. The key may be repeated |

* For an element, text node, CDATA section or comment target, the fragments of `xml` are inserted `before` or
  `after` the target (default `after`), or as `first-child` or `last-child` of an element. One document per
  fragment and position.
* For `before` and `after`, the whitespace before the target is copied, so the indentation is kept.
* For an attribute target, the attribute must not exist yet. It is added with each `value` (default: the empty
  string).
* Fragments may use all namespace prefixes in scope at the declaration. Characters like `<` are written
  literally in the declaration (processing instructions know no entities). Nothing can be inserted before or
  after the root element.

### Example 1

An element fragment at all positions:

```xml
<Order>
  <?xmlperm mutator="insert" xml="<Extra/>" position="before, after, first-child, last-child"?>
  <Note>Urgent</Note>
</Order>
```

Created documents:

**insert before '<Extra/>'**:

```xml
<Order>
  <Extra/>
  <Note>Urgent</Note>
</Order>
```

**insert after '<Extra/>'**:

```xml
<Order>
  <Note>Urgent</Note>
  <Extra/>
</Order>
```

**insert first-child '<Extra/>'**:

```xml
<Order>
  <Note><Extra/>Urgent</Note>
</Order>
```

**insert last-child '<Extra/>'**:

```xml
<Order>
  <Note>Urgent<Extra/></Note>
</Order>
```

### Example 2

A missing attribute (the `attribute` key names an attribute that does not exist yet):

```xml
<Order>
  <?xmlperm mutator="insert" attribute="lang" value="en" value="xx"?>
  <Text>Hello</Text>
</Order>
```

Created documents:

| Decl. | Variant | Result | Expectation |
|---|---|---|---|
| 1 | add attribute lang='en' | `<Text lang="en">Hello</Text>` | - |
| 1 | add attribute lang='xx' | `<Text lang="xx">Hello</Text>` | - |

## replace

Replaces the target node with an XML fragment, one document per fragment.

* **Targets:** element, text, cdata, comment

| Parameter | Description |
|-----------|-------------|
| `xml` | *(required, repeatable)* The replacement XML fragment. The key may be repeated |

* The root element can only be replaced by a fragment with exactly one element and no text.

### Example

```xml
<Order>
  <?xmlperm mutator="replace" xml="<Remark>Urgent</Remark>" xml="<!-- removed -->"?>
  <Note>Urgent</Note>
</Order>
```

Created documents:

| Decl. | Variant | Result | Expectation |
|---|---|---|---|
| 1 | replace with '<Remark>Urgent</Remark>' | `<Remark>Urgent</Remark>` | - |
| 1 | replace with '<!-- removed -->' | `<!-- removed -->` | - |

## duplicate

Inserts copies of the target element or comment directly after it, one document per count.

* **Targets:** element, comment

| Parameter | Description |
|-----------|-------------|
| `count` | *(repeatable)* Comma separated numbers of copies to add. Default is 1 |

* Each copy is preceded by a copy of the whitespace before the target, so the indentation is kept.
* The root element cannot be duplicated.
* To test cardinalities, [`occurrence`](#occurrence) is usually the better choice: it knows the limits and
  derives the expectation.

### Example

With `maxOccurs="2"`:

```xml
<Order>
  <?xmlperm mutator="duplicate" count="1, 2"?>
  <Line>1</Line>
</Order>
```

<details><summary>XML Schema used for the verdicts</summary>

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="Order">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="Line" type="xs:integer" maxOccurs="2"/>
      </xs:sequence>
    </xs:complexType>
  </xs:element>
</xs:schema>
```

</details>

Created documents:

**duplicate 1x** - XSD verdict valid:

```xml
<Order>
  <Line>1</Line>
  <Line>1</Line>
</Order>
```

**duplicate 2x** - XSD verdict invalid:

```xml
<Order>
  <Line>1</Line>
  <Line>1</Line>
  <Line>1</Line>
</Order>
```

## occurrence

Changes the number of sibling elements with the name of the target element (same namespace and local
name, same parent) to the values around minOccurs and maxOccurs and to given counts.

* **Targets:** element

| Parameter | Description |
|-----------|-------------|
| `min` | The minimum number (minOccurs): creates min - 1 (if >= 0) and min |
| `max` | The maximum number (maxOccurs) or 'unbounded': creates max and max + 1 |
| `counts` | *(repeatable)* Comma separated exact numbers |

* The counts are min - 1 (if not negative) and min, max and max + 1, and those of `counts`.
* Elements are removed from the end; new ones are copies of the last element, inserted after it with its
  indentation.
* Counts below `min` or above `max` are known to be invalid.
* Without `min` and `max`, minOccurs and maxOccurs come from the schema - only if they are known exactly: when
  every enclosing group occurs once and is no choice with alternatives.
* Not for the root element.

### Example

The limits come from the schema (`minOccurs="1" maxOccurs="3"`):

```xml
<Order>
  <?xmlperm mutator="occurrence"?>
  <Line>1</Line>
  <Line>2</Line>
</Order>
```

<details><summary>XML Schema used for the verdicts</summary>

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="Order">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="Line" type="xs:integer" minOccurs="1" maxOccurs="3"/>
      </xs:sequence>
    </xs:complexType>
  </xs:element>
</xs:schema>
```

</details>

Created documents:

**count 0** - expectation invalid (derived), XSD verdict invalid:

```xml
<Order>
</Order>
```

**count 1** - XSD verdict valid:

```xml
<Order>
  <Line>1</Line>
</Order>
```

**count 3** - XSD verdict valid:

```xml
<Order>
  <Line>1</Line>
  <Line>2</Line>
  <Line>2</Line>
</Order>
```

**count 4** - expectation invalid (derived), XSD verdict invalid:

```xml
<Order>
  <Line>1</Line>
  <Line>2</Line>
  <Line>2</Line>
  <Line>2</Line>
</Order>
```

## move

Moves the target element to another position among its sibling elements.

* **Targets:** element

| Parameter | Description |
|-----------|-------------|
| `position` | *(repeatable)* Comma separated positions: first, last, before-previous, after-next. Default is all applicable |

* Positions: `first` (before the first sibling element), `last` (after the last one), `before-previous` (swap
  with the previous sibling element) and `after-next` (swap with the next one).
* Without `position`, all positions that change the document are used; an explicitly requested position that
  does not change it is an error.
* The element is moved together with its unit: the whitespace, comments and processing instructions directly
  before it.

### Example

```xml
<Order>
  <ID>A1</ID>
  <Date>2024-01-31</Date>
  <?xmlperm mutator="move"?>
  <Note>Urgent</Note>
  <Total>10</Total>
</Order>
```

<details><summary>XML Schema used for the verdicts</summary>

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="Order">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="ID" type="xs:string"/>
        <xs:element name="Date" type="xs:date"/>
        <xs:element name="Note" type="xs:string"/>
        <xs:element name="Total" type="xs:decimal"/>
      </xs:sequence>
    </xs:complexType>
  </xs:element>
</xs:schema>
```

</details>

Created documents:

**move first** - XSD verdict invalid:

```xml
<Order>
  <Note>Urgent</Note>
  <ID>A1</ID>
  <Date>2024-01-31</Date>
  <Total>10</Total>
</Order>
```

**move last** - XSD verdict invalid:

```xml
<Order>
  <ID>A1</ID>
  <Date>2024-01-31</Date>
  <Total>10</Total>
  <Note>Urgent</Note>
</Order>
```

**move before-previous** - XSD verdict invalid:

```xml
<Order>
  <ID>A1</ID>
  <Note>Urgent</Note>
  <Date>2024-01-31</Date>
  <Total>10</Total>
</Order>
```

**move after-next** - XSD verdict invalid:

```xml
<Order>
  <ID>A1</ID>
  <Date>2024-01-31</Date>
  <Total>10</Total>
  <Note>Urgent</Note>
</Order>
```

## reorder

Changes the order of the child elements of the target element. The original order is never created.

* **Targets:** element

| Parameter | Description |
|-----------|-------------|
| `mode` | all (default), reverse or random |
| `max` | Mode all: the maximum number of permutations. Default is 100 |
| `count` | Mode random: the number of permutations. Default is 10 |

* Modes: `all` (default) creates all permutations in lexicographic order, at most `max` (default 100, a warning
  is reported if there are more); `reverse` only the reversed order; `random` `count` distinct random
  permutations (reproducible via the seed).
* Each child element is moved together with its unit (the whitespace, comments and processing instructions
  directly before it).
* The target must have at least two child elements and no text content other than whitespace.

### Example

The declaration before the root element targets the root element. The variant names list the original positions:

```xml
<?xmlperm mutator="reorder"?>
<Order>
  <ID>A1</ID>
  <Date>2024-01-31</Date>
  <Note>Urgent</Note>
</Order>
```

<details><summary>XML Schema used for the verdicts</summary>

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="Order">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="ID" type="xs:string"/>
        <xs:element name="Date" type="xs:date"/>
        <xs:element name="Note" type="xs:string"/>
      </xs:sequence>
    </xs:complexType>
  </xs:element>
</xs:schema>
```

</details>

Created documents:

**reorder 1,3,2** - XSD verdict invalid:

```xml
<Order>
  <ID>A1</ID>
  <Note>Urgent</Note>
  <Date>2024-01-31</Date>
</Order>
```

**reorder 2,1,3** - XSD verdict invalid:

```xml
<Order>
  <Date>2024-01-31</Date>
  <ID>A1</ID>
  <Note>Urgent</Note>
</Order>
```

**reorder 2,3,1** - XSD verdict invalid:

```xml
<Order>
  <Date>2024-01-31</Date>
  <Note>Urgent</Note>
  <ID>A1</ID>
</Order>
```

**reorder 3,1,2** - XSD verdict invalid:

```xml
<Order>
  <Note>Urgent</Note>
  <ID>A1</ID>
  <Date>2024-01-31</Date>
</Order>
```

**reorder 3,2,1** - XSD verdict invalid:

```xml
<Order>
  <Note>Urgent</Note>
  <Date>2024-01-31</Date>
  <ID>A1</ID>
</Order>
```

## wrap

Wraps the target element in a new element, one document per name.

* **Targets:** element

| Parameter | Description |
|-----------|-------------|
| `name` | *(required, repeatable)* Comma separated qualified names of the wrapping element |

* An unprefixed name is in the default namespace in scope at the declaration; a prefix must be bound there.

### Example

```xml
<Order>
  <?xmlperm mutator="wrap" name="Notes"?>
  <Note>Urgent</Note>
</Order>
```

Created documents:

| Decl. | Variant | Result | Expectation |
|---|---|---|---|
| 1 | wrap in Notes | `<Notes><Note>Urgent</Note></Notes>` | - |

## unwrap

Replaces the target element with its child nodes: the tags and attributes disappear, the content stays.

* **Targets:** element

No parameters besides the [common keys](Declaration-Notation#common-keys).

* The root element cannot be unwrapped.

### Example

```xml
<Order>
  <?xmlperm mutator="unwrap"?>
  <Notes><Note>Urgent</Note></Notes>
</Order>
```

Created documents:

| Decl. | Variant | Result | Expectation |
|---|---|---|---|
| 1 | unwrap | `<Note>Urgent</Note>` | - |

## nesting

Wraps the target element in many nested elements, to test the depth limits of parsers, validators and
other processors.

* **Targets:** element

| Parameter | Description |
|-----------|-------------|
| `depths` | *(repeatable)* Comma separated numbers of wrapping elements (default 10, 100, 1000; at most 2000) |
| `name` | The qualified name of the wrapping elements (default 'nest') |

* At most 2000 levels per variant.

### Example

A small depth for the example - the defaults are 10, 100 and 1000:

```xml
<Order>
  <?xmlperm mutator="nesting" depths="3"?>
  <Note>Urgent</Note>
</Order>
```

Created documents:

**depth 3**:

```xml
<Order>
  <nest><nest><nest><Note>Urgent</Note></nest></nest></nest>
</Order>
```

## alternative

Replaces the target element with the XML fragment in each of its child comments, one document per
comment. The alternatives are kept in the base document as comments, where they do no harm.

* **Targets:** element

No parameters besides the [common keys](Declaration-Notation#common-keys).

* The root element can only be replaced by a fragment with exactly one element.

### Example

```xml
<Order>
  <?xmlperm mutator="alternative"?>
  <Party>
    <!--<Person>Jane</Person>-->
    <!--<Company>ACME</Company>-->
  </Party>
</Order>
```

Created documents:

**alternative 1 '<Person>Jane</Person>'**:

```xml
<Order>
  <Person>Jane</Person>
</Order>
```

**alternative 2 '<Company>ACME</Company>'**:

```xml
<Order>
  <Company>ACME</Company>
</Order>
```

## rename

Changes the name and/or the namespace of the target element or attribute.

* **Targets:** element, attribute

| Parameter | Description |
|-----------|-------------|
| `name` | *(repeatable)* Comma separated new qualified names |
| `namespace` | *(repeatable)* New namespace URI, keeping the name. The key may be repeated |
| `no-namespace` | 'true' to remove the namespace, keeping the local name |

* One document per new name, per new namespace, and one for `no-namespace`.
* A new name is resolved like in XML: a prefix must be bound at the declaration, an unprefixed element name is in
  the default namespace in scope, an unprefixed attribute name has no namespace.
* A new namespace keeps the qualified name; an unprefixed attribute gets a generated prefix, because only
  unprefixed attributes have no namespace. The namespace declarations are added as needed.

### Example

```xml
<Order xmlns:x="urn:x">
  <?xmlperm mutator="rename" name="Remark, x:Remark" namespace="urn:other" no-namespace="true"?>
  <x:Note>Urgent</x:Note>
</Order>
```

Created documents:

| Decl. | Variant | Result | Expectation |
|---|---|---|---|
| 1 | rename to Remark (no namespace) | `<Remark>Urgent</Remark>` | - |
| 1 | rename to x:Remark {urn:x} | `<x:Remark>Urgent</x:Remark>` | - |
| 1 | rename to x:Note {urn:other} | `<x:Note xmlns:x="urn:other">Urgent</x:Note>` | - |
| 1 | rename to Note (no namespace) | `<Note>Urgent</Note>` | - |

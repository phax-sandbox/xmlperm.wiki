# Namespace and Attribute Mutators

These mutators work with namespaces, the attributes of the XML Schema instance namespace (`xsi:nil`,
`xsi:type`), the attributes of the XML namespace and the attribute order.

In the example tables, **Decl.** is the number of the declaration in the example, **Variant** the name the
mutator gives the variant (also used in the report), and **Result** the changed line(s) of the created document
(`⏎` separates lines, invisible characters are shown as `[U+XXXX]`). **Expectation** is the XML Schema expectation the
mutator derives on its own (see [[Expectations and Validation]]) - "-" means none. **XSD verdict** is the result of
validating the created document against the example schema with phoxtrot. All examples were created with the command
line client, so the values are exactly what XMLPerm produces.

| Mutator | Description |
|---------|-------------|
| [`namespace`](#namespace) | Writes the namespace of the target element differently, or moves it into another namespace |
| [`nil`](#nil) | Adds xsi:nil to the target element: true without content, true with content, false |
| [`xsi-type`](#xsi-type) | Sets xsi:type to given types and to an unknown type, and removes an existing xsi:type |
| [`xml-attributes`](#xml-attributes) | Adds or removes xml:lang, xml:space, xml:base and xml:id |
| [`attribute-order`](#attribute-order) | Writes the attributes of the target element in reverse and in a random order |

## namespace

Writes the namespace of the target element differently without changing its expanded name, and, as
counterpart, moves it into another namespace.

* **Targets:** element

No parameters besides the [common keys](Declaration-Notation#common-keys).

* Variants with the same expanded name: another prefix, the default namespace instead of a prefix (or a prefix
  instead of the default namespace), the declaration moved to the root element (if it is not declared there).
* The counterpart: the namespace URI with a trailing `/`, or `urn:xmlperm:other` for an element without
  namespace.
* The serialiser declares namespaces as needed, so all other names keep their namespaces.

### Example

```xml
<o:Order xmlns:o="urn:order">
  <?xmlperm mutator="namespace"?>
  <o:ID>A1</o:ID>
</o:Order>
```

<details><summary>XML Schema used for the verdicts</summary>

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" targetNamespace="urn:order" elementFormDefault="qualified">
  <xs:element name="Order">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="ID" type="xs:string"/>
      </xs:sequence>
    </xs:complexType>
  </xs:element>
</xs:schema>
```

</details>

Created documents:

**prefix 'ns1'** - XSD verdict valid:

```xml
<o:Order xmlns:o="urn:order">
  <ns1:ID xmlns:ns1="urn:order">A1</ns1:ID>
</o:Order>
```

**default namespace** - XSD verdict valid:

```xml
<o:Order xmlns:o="urn:order">
  <ID xmlns="urn:order">A1</ID>
</o:Order>
```

**other namespace 'urn:order/'** - XSD verdict invalid:

```xml
<o:Order xmlns:o="urn:order">
  <o:ID xmlns:o="urn:order/">A1</o:ID>
</o:Order>
```

## nil

Adds `xsi:nil` to the target element: `true` without content, `true` with the content kept and
`false`.

* **Targets:** element

| Parameter | Description |
|-----------|-------------|
| `nillable` | 'true' or 'false' if the element is nillable (default: from the schema, else unknown) |

* `true` with content is always invalid - a nilled element must be empty.
* Whether the element is nillable comes from `nillable` or the schema. For a non-nillable element every variant
  is known to be invalid, for a nillable one with a fixed value the nilled empty element too.
* The fixed value is only known from the schema - without it, the nilled empty element of a nillable element with
  a fixed value is not known to be invalid.
* The `xsi` namespace is declared if needed.

### Example

A nillable and a non-nillable element:

```xml
<Order xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <?xmlperm mutator="nil"?>
  <Note>Urgent</Note>
  <?xmlperm mutator="nil"?>
  <ID>A1</ID>
</Order>
```

<details><summary>XML Schema used for the verdicts</summary>

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="Order">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="Note" type="xs:string" nillable="true"/>
        <xs:element name="ID" type="xs:string"/>
      </xs:sequence>
    </xs:complexType>
  </xs:element>
</xs:schema>
```

</details>

Created documents:

| Decl. | Variant | Result | Expectation | XSD verdict |
|---|---|---|---|---|
| 1 | nil | `<Note xsi:nil="true"/>` | - | valid |
| 1 | nil with content | `<Note xsi:nil="true">Urgent</Note>` | invalid (derived) | invalid |
| 1 | nil false | `<Note xsi:nil="false">Urgent</Note>` | - | valid |
| 2 | nil | `<ID xsi:nil="true"/>` | invalid (derived) | invalid |
| 2 | nil with content | `<ID xsi:nil="true">A1</ID>` | invalid (derived) | invalid |
| 2 | nil false | `<ID xsi:nil="false">A1</ID>` | invalid (derived) | invalid |

## xsi-type

Sets `xsi:type` on the target element to given types and to an unknown type, and removes an existing
`xsi:type`.

* **Targets:** element

| Parameter | Description |
|-----------|-------------|
| `types` | *(repeatable)* Comma separated qualified type names, e.g. xs:string or cac:PartyType |

* Type names are qualified names, resolved with the namespaces in scope at the declaration; their prefixes are
  declared on the element if needed.
* Without `types`, the types come from the schema type hierarchy of the declared element type: the global derived
  types, and the base types and abstract derived types, which are known to be invalid. Built-in base types such
  as `xs:anyType` are not listed.
* The unknown type is known to be invalid for an element the schema declares.
* **Needs an XML Schema** for its main purpose: without a schema there is no type hierarchy, so only the given
  `types` and the unknown type are created, and none of them is known to be invalid. No parameter can state the
  base and abstract types instead. With `types` the mutator works without a schema, but derives no expectation -
  declare it with `schema-valid` / `schema-invalid`.

### Example 1

The types come from the schema - `TaxParty` extends `Party`, `AbstractParty` is abstract:

```xml
<Order>
  <?xmlperm mutator="xsi-type"?>
  <Seller><Name>ACME</Name></Seller>
</Order>
```

<details><summary>XML Schema used for the verdicts</summary>

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:complexType name="Party">
    <xs:sequence>
      <xs:element name="Name" type="xs:string"/>
    </xs:sequence>
  </xs:complexType>
  <xs:complexType name="TaxParty">
    <xs:complexContent>
      <xs:extension base="Party">
        <xs:sequence>
          <xs:element name="TaxID" type="xs:string" minOccurs="0"/>
        </xs:sequence>
      </xs:extension>
    </xs:complexContent>
  </xs:complexType>
  <xs:complexType name="AbstractParty" abstract="true">
    <xs:complexContent>
      <xs:extension base="Party"/>
    </xs:complexContent>
  </xs:complexType>
  <xs:element name="Order">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="Seller" type="Party"/>
      </xs:sequence>
    </xs:complexType>
  </xs:element>
</xs:schema>
```

</details>

Created documents:

| Decl. | Variant | Result | Expectation | XSD verdict |
|---|---|---|---|---|
| 1 | derived type TaxParty | `<Seller xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="TaxParty"><Name>ACME</Name></Seller>` | - | valid |
| 1 | forbidden type AbstractParty | `<Seller xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="AbstractParty"><Name>ACME</Name></Seller>` | invalid (derived) | invalid |
| 1 | unknown type | `<Seller xmlns:t="urn:xmlperm:unknown" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="t:UnknownType"><Name>ACME</Name></Seller>` | invalid (derived) | invalid |

### Example 2

Given types, without a schema:

```xml
<Order xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <?xmlperm mutator="xsi-type" types="xs:string, xs:token"?>
  <Name>ACME</Name>
</Order>
```

Created documents:

| Decl. | Variant | Result | Expectation |
|---|---|---|---|
| 1 | type 'xs:string' | `<Name xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="xs:string">ACME</Name>` | - |
| 1 | type 'xs:token' | `<Name xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="xs:token">ACME</Name>` | - |
| 1 | unknown type | `<Name xmlns:t="urn:xmlperm:unknown" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="t:UnknownType">ACME</Name>` | - |

## xml-attributes

Adds the attributes of the XML namespace that XML allows on every element - `xml:lang`, `xml:space`,
`xml:base` and `xml:id` - or removes them if present. Strict schemas often do not allow them.

* **Targets:** element

| Parameter | Description |
|-----------|-------------|
| `attributes` | *(repeatable)* Comma separated local names: lang, space, base, id (default: all) |

### Example

```xml
<Order>
  <?xmlperm mutator="xml-attributes"?>
  <Note>Urgent</Note>
</Order>
```

Created documents:

| Decl. | Variant | Result | Expectation |
|---|---|---|---|
| 1 | xml:lang added | `<Note xml:lang="en">Urgent</Note>` | - |
| 1 | xml:space added | `<Note xml:space="preserve">Urgent</Note>` | - |
| 1 | xml:base added | `<Note xml:base="urn:xmlperm:base">Urgent</Note>` | - |
| 1 | xml:id added | `<Note xml:id="xmlperm-id-1">Urgent</Note>` | - |

## attribute-order

Writes the attributes of the target element in reverse and in a random order. The order of attributes
has no meaning in XML, so the document stays the same for every XML processor; it tests consumers, signatures
and comparisons that depend on the order.

* **Targets:** element

No parameters besides the [common keys](Declaration-Notation#common-keys).

* Namespace declarations keep their place.
* The random order is reproducible via the seed.

### Example

```xml
<Order>
  <?xmlperm mutator="attribute-order"?>
  <Amount a="1" b="2" c="3">100</Amount>
</Order>
```

Created documents:

| Decl. | Variant | Result | Expectation |
|---|---|---|---|
| 1 | reverse | `<Amount c="3" b="2" a="1">100</Amount>` | - |
| 1 | random | `<Amount b="2" c="3" a="1">100</Amount>` | - |

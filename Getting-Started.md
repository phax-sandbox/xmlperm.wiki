# Getting Started

This page walks through a complete run with the [[Command Line Client]]: declare mutations, check them, create the
documents and validate them against an XML Schema.

## 1. Declare the mutations

Start with a valid document and put a declaration before each node you want to mutate. Without further keys a
declaration targets the next sibling element.

`invoice.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Invoice>
  <?xmlperm mutator="remove" schema-invalid?>
  <ID>INV-1</ID>
  <?xmlperm mutator="number" mode="boundary, invalid"?>
  <?xmlperm mutator="values" attribute="currencyID" values="USD" schema-valid?>
  <?xmlperm mutator="values" attribute="currencyID" values="XXX" schema-invalid?>
  <Amount currencyID="EUR">100.00</Amount>
  <Note>Thank you</Note>
</Invoice>
```

* Declaration 1 removes the `ID` and expects the result to be invalid.
* Declaration 2 creates numbers at the boundaries and values that are no numbers.
* Declarations 3 and 4 set the attribute `currencyID` - once to a valid, once to an invalid value. Several
  declarations may target the same node.

`invoice.xsd` (excerpt): `ID` is required, `Amount` is an `xs:decimal` with `minInclusive` 0 and `fractionDigits`
2, `currencyID` is `EUR` or `USD`.

<details><summary>Complete schema</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="Invoice">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="ID" type="xs:string"/>
        <xs:element name="Amount">
          <xs:complexType>
            <xs:simpleContent>
              <xs:extension base="AmountType">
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
        <xs:element name="Note" type="xs:string" minOccurs="0"/>
      </xs:sequence>
    </xs:complexType>
  </xs:element>
  <xs:simpleType name="AmountType">
    <xs:restriction base="xs:decimal">
      <xs:minInclusive value="0"/>
      <xs:fractionDigits value="2"/>
    </xs:restriction>
  </xs:simpleType>
</xs:schema>
```

</details>

## 2. Check the declarations

`check` parses the declarations and resolves the targets without writing anything:

```
$ java -jar ph-xmlperm-cli-x.y.z-shaded.jar check invoice.xml
[error] @ invoice.xml(5:?) Declaration 2: The mode 'boundary' requires at least one of the keys 'min-inclusive', 'max-inclusive', 'min-exclusive' and 'max-exclusive', or a schema type with bounds
[error] The input 'invoice.xml' has errors - no documents are created
```

Without a schema the `number` mutator does not know any bounds. Either state them in the declaration
(`min-inclusive="0"`) or pass the schema - then the mutator reads the type, the bounds and the digits from it:

```
$ java -jar ph-xmlperm-cli-x.y.z-shaded.jar check --xsd invoice.xsd invoice.xml
Analysed 'invoice.xml': 4 declaration(s), 18 document(s)
  Declaration 1 (line 3, mutator 'remove'): 1 variant, schema invalid
  Declaration 2 (line 5, mutator 'number'): 15 variants
  Declaration 3 (line 6, mutator 'values'): 1 variant, schema valid
  Declaration 4 (line 7, mutator 'values'): 1 variant, schema invalid
All 18 document(s) of 'invoice.xml' meet their expectations
```

With `--xsd`, `check` creates the documents in memory and validates each of them.

## 3. Create the documents

```
$ java -jar ph-xmlperm-cli-x.y.z-shaded.jar generate --xsd invoice.xsd -o out invoice.xml
Analysed 'invoice.xml': 4 declaration(s), 18 document(s)
Wrote 18 document(s) of 'invoice.xml' to 'out'
All 18 document(s) of 'invoice.xml' meet their expectations
Wrote the report 'out/xmlperm-report.json'
```

The documents are named `<input>-<declaration>-<variant>.xml`. Each contains exactly one mutation and none of
the declarations. `out/invoice-2-1.xml`, the first variant of the `number` declaration, is the lower bound:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Invoice>
  <ID>INV-1</ID>
  <Amount currencyID="EUR">0</Amount>
  <Note>Thank you</Note>
</Invoice>
```

The [[Report]] lists every document with its mutation and expectation, and the validation result:

| Document | Mutation | Expectation | Source | XSD verdict |
|----------|----------|-------------|--------|-------------|
| `invoice-1-1.xml` | remove | invalid | declared | invalid |
| `invoice-2-1.xml` | min-inclusive | - | - | valid |
| `invoice-2-2.xml` | below min-inclusive | invalid | derived | invalid |
| `invoice-2-3.xml` | decimal comma | invalid | derived | invalid |
| ... (12 further invalid numbers) | | | | |
| `invoice-3-1.xml` | value 'USD' | valid | declared | valid |
| `invoice-4-1.xml` | value 'XXX' | invalid | declared | invalid |

The `number` mutator *derives* that `-0.01` and `1,5` are invalid; `remove` and `values` cannot know that, so their
expectations are *declared*. See [[Expectations and Validation]].

## 4. Let XMLPerm write the declarations

For a document without declarations, `coverage` creates the declarations that test what the schema says about
each element - see [[Schema Coverage]]:

```
$ java -jar ph-xmlperm-cli-x.y.z-shaded.jar coverage --xsd invoice.xsd -o covered.xml plain.xml
Wrote 'covered.xml' with 6 declaration(s)
```

## Next steps

* [[Declaration Notation]] - all keys, target selection with `xpath`, the document declaration
* [[Mutators]] - what each mutator does, with examples
* [[Java API]] - the same with the library

## Maven

To use XMLPerm as library, add the modules you need, e.g.:

```xml
<dependency>
  <groupId>com.helger.xmlperm</groupId>
  <artifactId>ph-xmlperm-core</artifactId>
  <version>x.y.z</version>
</dependency>
```

or import the BOM in the `<dependencyManagement>` section and omit the versions of the XMLPerm dependencies:

```xml
<dependency>
  <groupId>com.helger.xmlperm</groupId>
  <artifactId>ph-xmlperm-bom</artifactId>
  <version>x.y.z</version>
  <type>pom</type>
  <scope>import</scope>
</dependency>
```

# Schema Coverage

Instead of writing declarations by hand, `ph-xmlperm-coverage` creates them from an XML Schema. It assesses a
valid instance with the schema and inserts before every element the declarations that test what the schema says
about it. The result can be run directly with the same schema: the mutators derive which variants are invalid,
and the validation confirms them.

## Example

`plain.xml` - a valid instance without declarations (the schema is the one of [[Getting Started]]):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Invoice>
  <ID>INV-1</ID>
  <Amount currencyID="EUR">100.00</Amount>
  <Note>Thank you</Note>
</Invoice>
```

```
$ java -jar ph-xmlperm-cli-x.y.z-shaded.jar coverage --xsd invoice.xsd -o covered.xml plain.xml
Wrote 'covered.xml' with 6 declaration(s)
```

`covered.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<?xmlperm generated-from="invoice.xsd"?>
<Invoice>
  <?xmlperm mutator="occurrence" min="1" max="1" id="coverage-1"?>
  <ID>INV-1</ID>
  <?xmlperm mutator="occurrence" min="1" max="1" id="coverage-2"?>
  <?xmlperm mutator="number" type="decimal" min-inclusive="0" fraction-digits="2" description="schema type AmountType (xs:decimal)" id="coverage-3"?>
  <?xmlperm mutator="enumeration" attribute="currencyID" codes="EUR, USD" description="Attribute currencyID: schema type anonymous (xs:token)" id="coverage-4"?>
  <?xmlperm mutator="remove" attribute="currencyID" schema-invalid description="Required attribute" id="coverage-5"?>
  <Amount currencyID="EUR">100.00</Amount>
  <?xmlperm mutator="occurrence" min="0" max="1" id="coverage-6"?>
  <Note>Thank you</Note>
</Invoice>
```

```
$ java -jar ph-xmlperm-cli-x.y.z-shaded.jar check --xsd invoice.xsd covered.xml
Analysed 'covered.xml': 6 declaration(s), 40 document(s)
  Declaration 1 (line 4, mutator 'occurrence'): 2 variants
  Declaration 2 (line 6, mutator 'occurrence'): 2 variants
  Declaration 3 (line 7, mutator 'number'): 26 variants - schema type AmountType (xs:decimal)
  Declaration 4 (line 8, mutator 'enumeration'): 7 variants - Attribute currencyID: schema type anonymous (xs:token)
  Declaration 5 (line 9, mutator 'remove'): 1 variant, schema invalid - Required attribute
  Declaration 6 (line 11, mutator 'occurrence'): 2 variants
All 40 document(s) of 'covered.xml' meet their expectations
```

`check covered.xml` without `--xsd` creates the same 40 documents with the same expectations.

## Self-contained declarations

What the schema says is written into the declarations as parameters, so the covered document shows what is
tested and also works without the schema (e.g. when the documents are created where the schema is not
available):

| Mutator | Parameters from the schema |
|---------|----------------------------|
| [`occurrence`](Mutators-Structure#occurrence) | `min`, `max` (`unbounded`) |
| [`nil`](Mutators-Namespaces-and-Attributes#nil) | `nillable` |
| [`fixed-default`](Mutators-Values#fixed-default) | `fixed` or `default` |
| [`number`](Mutators-Values#number) | `type`, the bounds (also those of built-in types like `xs:byte`), `total-digits`, `fraction-digits` |
| [`datetime`](Mutators-Values#datetime) | `type`, the bounds, `explicit-timezone` |
| [`id-ref`](Mutators-Values#id-ref) | `kind` |
| [`length`](Mutators-Values#length) | `min-length`, `max-length` |
| [`enumeration`](Mutators-Values#enumeration) | `codes` (and `separator` if a code contains a comma) |
| [`pattern`](Mutators-Values#pattern) | `pattern` |

The `description` of the value mutators names the schema type. Where a parameter cannot state what the mutator
takes from the schema, the description ends with "needs the schema" - without the schema such a declaration
creates fewer variants or proves fewer of them invalid:

* `xsi-type` - base and abstract types are only known to be invalid from the schema hierarchy
* `pattern` with pattern facets in more than one restriction step (the `pattern` key states the alternatives of
  one step)
* `enumeration` of a type that is not based on a string type (stated codes count as the complete list)
* `nil` of a nillable element with a fixed value, `fixed-default` with a value that cannot be quoted

The schema files are named in the `generated-from` key of the [document declaration](Declaration-Notation);
an existing document declaration is extended.

## What is covered

| Schema information | Declaration |
|--------------------|-------------|
| minOccurs/maxOccurs of the element (once per group of same-named siblings, only if known exactly) | [`occurrence`](Mutators-Structure#occurrence) |
| `nillable="true"` | [`nil`](Mutators-Namespaces-and-Attributes#nil) |
| fixed or default value of the element or of an attribute (also of absent attributes) | [`fixed-default`](Mutators-Values#fixed-default) |
| numeric simple type | [`number`](Mutators-Values#number) |
| `xs:date`, `xs:dateTime`, `xs:time`, `xs:gYear`, `xs:gYearMonth` | [`datetime`](Mutators-Values#datetime) |
| `xs:boolean` | [`boolean`](Mutators-Values#boolean) |
| `xs:ID`, `xs:IDREF` | [`id-ref`](Mutators-Values#id-ref) |
| named element type with derived types or base types in the schema | [`xsi-type`](Mutators-Namespaces-and-Attributes#xsi-type) |
| enumeration | [`enumeration`](Mutators-Values#enumeration) |
| pattern facets | [`pattern`](Mutators-Values#pattern) |
| length facets of a string type | [`length`](Mutators-Values#length) |
| required attribute | [`remove`](Mutators-Structure#remove) with `schema-invalid` |

* The value mutators apply to the simple content of an element and to every attribute.
* The generator only adds declarations whose expectations the mutators prove themselves; it never claims
  `schema-valid`.
* The declarations carry an `id` (`coverage-1`, ...) and use the processing instruction target of existing
  declarations (`xmlperm` if there are none), so existing declarations stay valid.
* Attributes whose namespace prefix is declared on the element itself cannot be addressed by a declaration before
  it; they are reported as warnings and not covered.
* The instance should be valid - the schema types are taken from the assessment of the instance.

## Command line

```
java -jar ph-xmlperm-cli-x.y.z-shaded.jar coverage --xsd FILE [--xsd-version 1.0|1.1] -o FILE FILE
```

`--xsd` may be repeated for schemas with several entry documents. See [[Command Line Client]].

## Java

```java
final XsdSchema aSchema = XsdSchema.compileFiles (List.of (Path.of ("invoice.xsd")),
                                                  EXsdVersion.V10,
                                                  new XsdCompileOptions ().setKeepDocumentation (true));
final XmlPermCoverageResult aResult = new XmlPermCoverageGenerator (aSchema).generate (Files.readAllBytes (aInput),
                                                                                       "plain.xml");
if (aResult.document () != null)
  Files.write (Path.of ("covered.xml"), XmlPermSerializer.getAsBytes (aResult.document ()));
```

* `declarations ()` lists the added declarations (element, mutator, attribute, processing instruction data).
* `errors ()` contains parse errors and warnings for nodes that cannot be covered.
* The schema should be compiled with the documentation kept, so the pattern facets are available for the
  `pattern` mutator.

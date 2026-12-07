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

## Schematron coverage

`ph-xmlperm-schematron-coverage` adds the rules of Schematrons: the declarations get the IDs of the rules their
documents must fire (`schematron-invalid`) or must not fire (`schematron-valid`). An XML Schema is required - the
Schematron expects schema-valid input, and mutations the schema coverage already creates are not created a second
time. The input must not fire any rule; a rule that fires for it is reported and not covered.

The example: `invoice.xsd` declares `Doc` in the namespace `urn:test` with `ID`, `Amount` (`xs:decimal` with a
required `currencyID` of `EUR` or `USD`) and an optional `Note`; `plain.xml` is

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Doc xmlns="urn:test">
  <ID>1</ID>
  <Amount currencyID="EUR">100.00</Amount>
  <Note>Hello</Note>
</Doc>
```

and `rules.sch`:

```xml
<schema xmlns="http://purl.oclc.org/dsdl/schematron" queryBinding="xslt2">
  <ns prefix="t" uri="urn:test"/>
  <pattern>
    <rule context="t:Doc">
      <assert id="DOC-01" test="exists(t:Note)">A note is required</assert>
      <assert id="DOC-02" test="t:Amount &gt;= 0">The amount must not be negative</assert>
      <assert id="DOC-03" test="t:ID = '1' or t:Note">Not supported</assert>
    </rule>
  </pattern>
</schema>
```

```
$ java -jar ph-xmlperm-cli-x.y.z-shaded.jar coverage --xsd invoice.xsd --sch rules.sch --sch-converter iso -v -o covered.xml plain.xml
Schematron coverage of 3 rule(s): covered 2, no id 0, fires on base 0, not reachable 0, unsupported 1, schema invalid 0, not confirmed 0
[debug]   DOC-01: covered by 1 document(s)
[debug]   DOC-02: covered by 2 document(s)
[debug]   DOC-03: unsupported - The form of the test is not supported
Wrote 'covered.xml'
```

`covered.xml` (the Schematron claims are the `schematron-*` keys):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<?xmlperm generated-from="invoice.xsd"?>
<Doc xmlns="urn:test">
  <?xmlperm mutator="occurrence" min="1" max="1" id="coverage-1"?>
  <ID>1</ID>
  <?xmlperm mutator="occurrence" min="1" max="1" id="coverage-2"?>
  <?xmlperm mutator="number" type="decimal" description="schema type decimal (xs:decimal)" id="coverage-3"?>
  <?xmlperm mutator="enumeration" attribute="currencyID" codes="EUR, USD" description="Attribute currencyID: schema type anonymous (xs:string)" id="coverage-4"?>
  <?xmlperm mutator="remove" attribute="currencyID" schema-invalid description="Required attribute" id="coverage-5"?>
  <?xmlperm mutator="values" values="-1" schematron-invalid="DOC-02" description="DOC-02: The amount must not be negative" id="sch-coverage-1"?>
  <?xmlperm mutator="values" values="0" schematron-valid="DOC-02" description="DOC-02: The amount must not be negative" id="sch-coverage-2"?>
  <Amount currencyID="EUR">100.00</Amount>
  <?xmlperm mutator="occurrence" min="0" max="1" variants="count 0" schematron-invalid="DOC-01" id="coverage-6a"?>
  <?xmlperm mutator="occurrence" min="0" max="1" variants="count 2" id="coverage-6b"?>
  <Note>Hello</Note>
</Doc>
```

The removal of the note is already a variant of the schema coverage (`occurrence`, count 0), so that declaration is
split with [`variants`](Declaration-Notation): the claim goes to the variant that fires `DOC-01`. The values for
`DOC-02` are new declarations. `check --xsd invoice.xsd --sch rules.sch --sch-converter iso covered.xml` meets all 38
expectations.

The example uses `--sch-converter iso`; since ph-schematron 11.1.0 the default SchXslt2 works as well. (With ph-schematron 11.0.0 the
SVRL that SchXslt2 writes for a fired rule with an `id` on its rule or pattern could not be read; XMLPerm uses 11.1.0,
where this is fixed.)

How it works:

1. The Schematron is read with the ph-schematron object model and preprocessed; the context of every rule is
   evaluated on the instance (XPath 3.1 with phoxtrot; only the first matching rule of a pattern counts).
2. From the test, mutations are derived at the first context node:

   | Test | Mutations | Claim |
   |------|-----------|-------|
   | `exists(p)`, `p` | [`remove`](Mutators-Structure#remove) of the node and of its ancestors below the context | fires |
   | `normalize-space(p) != ''` | as above, and [`empty`](Mutators-Structure#empty) | fires |
   | `count(p) <= n` (`<`, `=`) | [`duplicate`](Mutators-Structure#duplicate) to one more than allowed (`=`: also one less) | fires |
   | `contains(' A B ', concat(' ', normalize-space(p), ' '))`, with or without the guard `not(contains(normalize-space(p), ' '))` | [`values`](Mutators-Values#values) with codes of the list; `values` with values derived from the current code that are not in the list, and `empty` | must not fire / fires |
   | `string-length(substring-after(p, '.')) <= n` | the value with one decimal too many (trailing zeros) | fires |
   | `p >= n` (`>`, `<=`, `<`), also `xs:decimal(p) >= n` | the value beyond the limit / at the limit | fires / must not fire |
   | `not(p)` - child element steps, a step may be a union `(a\|b)`, the first may start with `//`, optionally a final `@a` | [`insert`](Mutators-Structure#insert) of the missing rest of the path at its deepest existing element, built from the XML Schema (see below), or of the missing attribute | fires |
   | `xs:decimal(p) = expression` or `p = expression` - alone, or as the equation of a branch `(guard and p = expression) or ...`; no variables | for the branch whose equation holds for the instance: [`values`](Mutators-Values#values) + 1 on the first number whose change changes the expression (found by trying) - as it is, and with `p` [recomputed](Declaration-Notation#recomputed-values) from the expression at the rule context; the document declaration gets `xpath-version="3.1"` | fires / must not fire |
   | Compound: `A or B ...`, `A and B ...` (also nested, e.g. `(self::x and <code list>) or (self::y and <code list>)`) | if exactly one branch of the `or` holds for the instance: the mutations of its parts (joined with `and`) that have one of the forms above - breaking a part makes the test false, keeping it keeps the test true | as for the part |

   The forms are recognised in the test text. Other tests, reports and tests with variables are reported as not
   supported, and so are count limits above 1000 and decimal limits above 100 (the violating content would be too
   large). A warning names rule IDs used by more than one assertion - fired rules are compared by ID, so a claim
   does not tell which of them fired - and Schematrons without assertions.
3. Every document of these mutations is created and validated. A schema-invalid document gets no Schematron claim,
   and a claim is only written if the Schematron confirms it - a test that only looks like one of the forms creates
   no wrong claim.
4. A confirmed document that is byte-identical to a document of the schema coverage becomes a claim of that
   declaration, split with `variants` where its variants differ (`coverage-6a`, `coverage-6b`). The other documents
   become new declarations `sch-coverage-1`, ..., described with the message of the rule.

The coverage of every assertion and report is one of: covered (with the number of documents), no ID, fires for the
input, not reachable (the context matches no node, or an earlier rule of the pattern does), not supported, only
schema-invalid documents, not confirmed (a gap of the analysis or of the rule). Not yet supported: arithmetic rules
with variables (`every $x in ...`) or tolerances (`abs(...) - 1 < ...`) instead of an equation. For a compound
test, a change of a part can make another branch hold (`(a and not(b)) or (not(a) and b) or (not(a) and not(b))` -
"not both"); then nothing is claimed, and the test is reported as not supported with that reason.

### Content built from the XML Schema

For a rule that forbids an element (`not(p)`), the missing elements are built from the XML Schema
(`XmlPermXsdInstanceBuilder` in `ph-xmlperm-xsd`) and inserted with `insert`:

* The first missing element of the path is inserted into the deepest existing one, before the first child element
  that comes later in its content model (else after the last child element). The rest of the path is built into
  it.
* Every element gets its smallest valid content: the required attributes, each required child element
  `minOccurs` times, the first choice alternative that can be built (the one with the path, if the path goes
  through a choice), and for every simple type a value that the type accepts - the fixed or default value, the first
  enumeration value, a value generated from the pattern, or a common value (`1`, `x`, `2026-01-01`, ...). Each value
  is checked against the type.
* An abstract element is replaced by the first member of its substitution group that is not abstract. A required
  wildcard with `processContents="lax"` or `"skip"` gets an empty element `XmlPermWildcard` of the namespace
  `urn:xmlperm:wildcard` (or of the first namespace a namespace list allows).
* A union step uses the alternative that exists in the instance; for the first missing element the first
  alternative that the content model declares, below it simply the first alternative. With a leading `//` an element of the path must exist in the instance, otherwise the place is unknown.
* Prefixes in scope are reused; other namespaces are declared on the inserted element.

Like every other candidate, the document is validated before a claim is written, so content the builder gets wrong
costs coverage, never a wrong claim. The builder is meant for XML Schema 1.0. Not supported - the rule is reported
as not supported, or the document is schema-invalid and gets no claim:

| Feature | Effect |
|---------|--------|
| XML Schema 1.1 (assertions, conditional type assignment, open content, ...) | not considered - the document may be schema-invalid |
| Identity constraints (`xs:key`, `xs:keyref`, `xs:unique`) | not considered - the document may be schema-invalid |
| Abstract complex types (they need `xsi:type`) | the document is schema-invalid |
| An element of the path that is only allowed as a member of a substitution group or by a wildcard | not supported |
| A required wildcard with `processContents="strict"` | not supported |
| Values of the types `IDREF`, `IDREFS`, `ENTITY`, `ENTITIES`, `NOTATION` and `QName` | not supported |
| An element without namespace where a default namespace is in scope | not supported |
| Required content nested deeper than 32 levels (e.g. required recursion) | not supported |
| A forced attribute that the element does not declare (attribute wildcards are not used) | not supported |
| Inserting an element where an alternative of a choice already exists | the document is schema-invalid |

The path itself: no predicates, no `.`/`..`/`*`, no `//` after the first step.

On the EN 16931 example invoice (`examples/en16931-ubl` in the repository) this covers 661 of the 678 `UBL-CR-*`
warnings; three of the others name elements that UBL 2.1 does not allow at that place, so they can never fire.

## Command line

```
java -jar ph-xmlperm-cli-x.y.z-shaded.jar coverage --xsd FILE [--xsd-version 1.0|1.1] [--sch FILE [--sch-converter schxslt2|iso]] -o FILE FILE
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

With Schematrons (`ph-xmlperm-schematron-coverage`):

```java
final PSSchema aRules = XmlPermSchematronRules.read (new FileSystemResource ("rules.sch"), System.err::println);
final XmlPermSchematronValidator aValidator = new XmlPermSchematronValidator (List.of (SchematronResourceSCH.builderFromFile ("rules.sch")
                                                                                                                 .build ()));
final XmlPermSchematronCoverageResult aResult = new XmlPermSchematronCoverageGenerator (aSchema,
                                                                                       List.of ("invoice.xsd"),
                                                                                       List.of (aRules),
                                                                                       aValidator).generate (Files.readAllBytes (aInput),
                                                                                                             "plain.xml");
for (final SchematronAssertCoverage aAssert : aResult.asserts ())
  System.out.println (aAssert.id () + ": " + aAssert.status ());
```

If only the failing documents are needed, not the covered instance with its declarations,
`XmlPermSchematronMutantGenerator` runs the coverage and the engine in one step. It keeps the schema-valid documents:
first one per distinct set of rules to fire, then those that only change values within their types. With
`setMaxMutants` each group is taken evenly spread over the instance, the failing ones first:

```java
final XmlPermMutantsResult aMutants = new XmlPermSchematronMutantGenerator (aSchema,
                                                                            List.of ("invoice.xsd"),
                                                                            List.of (aRules),
                                                                            aValidator).setMaxMutants (100)
                                                                                       .generate (Files.readAllBytes (aInput),
                                                                                                  "plain.xml");
for (final XmlPermMutant aMutant : aMutants.mutants ())
  Files.write (Path.of (aMutant.filename ()), aMutant.bytes ());
```

`schematronRuleIDsToFire ()` of a mutant lists the rules it makes fire (empty for changed values only);
`failingCount ()` and `otherCount ()` give the numbers before the selection.

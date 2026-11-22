# Expectations and Validation

A created document is only useful as test case if you know what the result should be. XMLPerm records an
expectation per document and can check it with an XML Schema (`ph-xmlperm-xsd`) and with Schematron
(`ph-xmlperm-schematron`).

## XML Schema expectations

### Declared expectations

The flags `schema-valid` and `schema-invalid` declare whether a document with this mutation is expected to be
valid against the XML Schema. They apply to all variants of the declaration:

```xml
<?xmlperm mutator="remove" schema-invalid?>
<ID>INV-1</ID>
```

To declare different expectations for different values, use one declaration per group:

```xml
<?xmlperm mutator="values" attribute="currencyID" values="USD" schema-valid?>
<?xmlperm mutator="values" attribute="currencyID" values="XXX" schema-invalid?>
<Amount currencyID="EUR">100.00</Amount>
```

### Derived expectations

A declaration without either flag gets an expectation per variant where the mutator can prove one. A mutator
only ever derives "invalid", and only for a constraint that the declaration states or the schema type of the
target defines:

| Mutator | Known to be invalid |
|---------|---------------------|
| [`number`](Mutators-Values#number) | Values beyond a bound, an exclusive bound itself, too many digits, values that are no number of a stated or schema type |
| [`length`](Mutators-Values#length) | Lengths below `min-length` or above `max-length` |
| [`datetime`](Mutators-Values#datetime) | Values beyond a bound, impossible values of a stated or schema type, the forbidden timezone form |
| [`boolean`](Mutators-Values#boolean) | The values that are no `xs:boolean` |
| [`enumeration`](Mutators-Values#enumeration) | Derived codes that are not in the list (string based types) |
| [`pattern`](Mutators-Values#pattern) | Values that violate the pattern (verified with the phoxtrot pattern matcher) |
| [`id-ref`](Mutators-Values#id-ref) | Duplicate IDs, dangling references, values that are no NCName - if the kind is known |
| [`fixed-default`](Mutators-Values#fixed-default) | A value other than the fixed value |
| [`occurrence`](Mutators-Structure#occurrence) | Counts below minOccurs or above maxOccurs |
| [`nil`](Mutators-Namespaces-and-Attributes#nil) | `xsi:nil="true"` with content; all variants for a non-nillable element |
| [`xsi-type`](Mutators-Namespaces-and-Attributes#xsi-type) | An unknown type, base types and abstract types of the schema |

Mutators never derive "valid", because constraints they do not know (other facets, assertions, identity
constraints) may still apply - all other variants have no expectation. So a single `number` declaration covers
both sides of a bound without splitting it. The [[Report]] tells declared and derived expectations apart
(`schemaExpectationSource`).

Without a schema and without stated parameters, a mutator only assumes a type (e.g. `number` assumes `decimal`) and
derives nothing from that assumption.

### Combine mode

In combine mode a document is expected to be invalid if at least one of its mutations expects invalid, valid if
all of its mutations expect valid, and has no expectation otherwise.

## XML Schema validation

`ph-xmlperm-xsd` validates each created document - exactly the serialised bytes that are written - with the native
XSD 1.0/1.1 validator of [phoxtrot](https://github.com/phax/phoxtrot) and compares the verdict with the expectation:

| Expectation | Met by verdict |
|-------------|----------------|
| valid | valid |
| invalid | invalid |
| none | every verdict |

* The validator compiles the schema once and is thread-safe.
* Referenced schema documents (`xs:include`, `xs:import`) are read from local files only; `xsi:schemaLocation`
  hints of the documents are ignored.
* If the validator cannot decide because a construct is not implemented, the verdict is `no-verdict`, which only
  meets "no expectation".
* The input without mutations (and without declarations) is validated too and is expected to be valid.
* With a schema, the mutators also get the schema type of their target: `number`, `datetime`, `boolean`,
  `length`, `pattern`, `enumeration`, `occurrence`, `nil`, `fixed-default`, `id-ref` and `xsi-type` read their
  limits from it, and their parameters still win.

With the command line client, `--xsd` enables both. A document that does not meet its expectation is reported
with the validation errors (line and column refer to the created document) and the exit code is 1:

```
$ java -jar ph-xmlperm-cli-x.y.z-shaded.jar check --xsd invoice.xsd wrong.xml
...
[error] 'wrong-4-1.xml' is expected to be valid, but it is invalid
[error]   [4:28] cvc-enumeration-valid: value "XXX" is not in the enumeration
[error] 1 of 18 document(s) of 'wrong.xml' do not meet their expectations
```

In Java:

```java
final XmlPermXsdValidator aValidator = XmlPermXsdValidator.createFromFiles (List.of (Path.of ("invoice.xsd")),
                                                                           EXsdVersion.V10);
aEngine.generate (aAnalysis, aResult -> {
  final XsdCheckResult aCheck = aValidator.check (aResult);
  if (!aCheck.isExpectationMet ())
    System.err.println (aResult.getSuggestedFilename ("invoice") + ": " + aCheck.verdict () + " " + aCheck.errors ());
});
```

To give the mutators the schema types, set the type source in the settings:
`new XmlPermSettings ().setSchemaTypeSource (new XmlPermXsdTypeSource (aSchema))`.

## Schematron expectations

`schematron-invalid` lists the IDs of the Schematron rules (assertions or reports) that must fire for a document
with this mutation, `schematron-valid` the IDs that must not fire. Both are separated by whitespace (rule IDs are
`xs:ID` values). Rules that are not listed may fire or not.

The flag `schematron-unchanged` claims instead that exactly the rules that fire for the document without mutations
fire (compared by ID, a rule without ID by its test) - the natural claim of mutations that only change how the
content is written:

```xml
<?xmlperm mutator="encoding" encodings="utf-16, iso-8859-1" schema-valid schematron-unchanged?>
```

It also works for inputs that already fire rules and cannot be combined with `schematron-valid`/`schematron-invalid`.
In combine mode a document expects it only if all its mutations declare it; next to other mutations it adds no
expectation.

```xml
<Invoice>
  <?xmlperm mutator="values" values="0, -1" schematron-invalid="BR-02" schematron-valid="BR-01"?>
  <Amount>100.00</Amount>
  <?xmlperm mutator="remove" schematron-invalid="BR-01"?>
  <Note>Thank you</Note>
</Invoice>
```

with the Schematron

```xml
<schema xmlns="http://purl.oclc.org/dsdl/schematron" queryBinding="xslt2">
  <pattern>
    <rule context="Invoice">
      <assert id="BR-01" test="Note">An invoice must have a note.</assert>
      <assert id="BR-02" test="number(Amount) &gt; 0">The amount must be positive.</assert>
    </rule>
  </pattern>
</schema>
```

```
$ java -jar ph-xmlperm-cli-x.y.z-shaded.jar generate --sch rules.sch -o out invoice.xml
Analysed 'invoice.xml': 2 declaration(s), 3 document(s)
Wrote 3 document(s) of 'invoice.xml' to 'out'
All 3 document(s) of 'invoice.xml' meet their expectations
```

The [[Report]] contains the fired rules of each document:

```json
{
  "file": "invoice-1-1.xml",
  "mutations": [ { "declaration": 1, "variant": 1, "name": "value '0'" } ],
  "schemaExpectation": "unspecified",
  "schematron": {
    "toFire": [ "BR-02" ],
    "notToFire": [ "BR-01" ],
    "expectationMet": true,
    "fired": [ { "id": "BR-02", "flag": "error", "location": "/Q{}Invoice[1]",
                 "test": "number(Amount) > 0", "text": "The amount must be positive." } ]
  }
}
```

A wrong expectation is reported like this:

```
[error] 'wrong-2-1.xml' is expected not to fire the Schematron rule(s) [BR-01], but they fired
```

* Fired rules are the failed assertions and the successful reports of the SVRL.
* In combine mode the lists of all mutations of a document are joined; an ID that one mutation expects to fire is
  not expected to stay silent.
* The input without mutations is validated too, for information.
* The Schematron expects schema-valid input: with `--xsd`, the command line client checks the Schematron only
  for documents that are not invalid against the XML Schema; the Schematron expectations of a schema-invalid
  document are not checked.
* A Schematron that cannot be applied to a document (e.g. a dynamic XPath error such as `xs:decimal('1,5')`) never
  meets the expectation, also for a document without Schematron expectations.

### Schematron in Java

`ph-xmlperm-schematron` only depends on the API of [ph-schematron](https://github.com/phax/ph-schematron) and takes
ready `ISchematronResource`s. The application chooses the conversion (`ph-schematron-schxslt2`, `-isosch`,
`-schxslt`, or `-xslt` for precompiled XSLT) and the XSLT processor (`ph-schematron-phoxtrot` or `-saxon`):

```java
final ISchematronResource aSch = SchematronResourceSchXslt2.builderFromFile ("rules.sch").build ();
final XmlPermSchematronValidator aValidator = new XmlPermSchematronValidator (List.of (aSch));
final SchematronCheckResult aCheck = aValidator.check (aResult, aResult.getAsBytes ());
```

The command line client converts Schematron files with SchXslt2 (default) or the ISO skeleton
(`--sch-converter iso`), or takes precompiled XSLT (`--sch-xslt`), and runs them with phoxtrot. It contains no
Saxon.

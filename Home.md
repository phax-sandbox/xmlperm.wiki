# Welcome to the XMLPerm wiki

> **Disclaimer:** this project is experimental and not yet ready for production usage. APIs, the declaration
> notation and the output may still change without notice.

XMLPerm - **XML** **Perm**utations - creates mutated variants of XML documents for testing XML Schemas, Schematron
rules and XML processing software.

You take a valid example document and declare the mutations directly in it, with processing instructions:

```xml
<Invoice>
  <?xmlperm mutator="remove" schema-invalid?>
  <ID>INV-1</ID>
  <?xmlperm mutator="number"?>
  <Amount currencyID="EUR">100.00</Amount>
</Invoice>
```

XMLPerm creates one document per variant - here one without the `ID` and one per interesting number
(boundaries, too many digits, `1,5`, `1E3`, ...). Each document can be validated with an XML Schema and Schematron,
and XMLPerm compares the result with the expectation: declared in the declaration, or derived by the mutator,
which knows that `1E3` is no `xs:decimal`. With an XML Schema, XMLPerm can even write the declarations for you
([[Schema Coverage]]).

The notation is compatible with [xml-mutate](https://github.com/itplr-kosit/xml-mutate) (`<?xmute ...?>`).

## Table of Contents

* [News and noteworthy](News-and-noteworthy)
* [Getting Started](Getting-Started)
* [Declaration Notation](Declaration-Notation) - how mutations are declared and how targets are selected
* [Mutators](Mutators) - the overview of all 41 mutators
  * [Value Mutators](Mutators-Values) - values, lengths, numbers, dates and times, booleans, code lists, patterns, regular expressions, IDs, fixed and default values
  * [Text Mutators](Mutators-Text) - whitespace, case, special characters, Unicode normalisation, character references, CDATA
  * [Structure Mutators](Mutators-Structure) - remove, insert, copy, cardinality, move, reorder, wrap, rename
  * [Namespace and Attribute Mutators](Mutators-Namespaces-and-Attributes) - namespaces, `xsi:nil`, `xsi:type`, `xml:*` attributes, attribute order
  * [Document Mutators](Mutators-Document) - XML declaration, character encoding, DOCTYPE
* [Expectations and Validation](Expectations-and-Validation) - XML Schema and Schematron expectations
* [Schema Coverage](Schema-Coverage) - creating the declarations from an XML Schema and a Schematron
* [Schematron Rule Development](Schematron-Rule-Development) - testing Schematron rules while writing them
* [Command Line Client](Command-Line-Client)
* [Report](Report) - the JSON/XML report of a run
* [Java API](Java-API) - using XMLPerm as library, custom mutators
* [Serialisation](Serialisation) - how the created documents are written

## Modules

| Module | Content |
|--------|---------|
| `ph-xmlperm-bom` | The Bill of Materials with the versions of all library modules |
| `ph-xmlperm-api` | The mutation model and the mutator SPI |
| `ph-xmlperm-core` | The declaration parser, target resolution, all built-in mutators except `pattern`, and the engine `XmlPermEngine` |
| `ph-xmlperm-xsd` | XML Schema validation of the created documents and the schema types of the targets, with [phoxtrot](https://github.com/phax/phoxtrot); XPath 3.1; the `pattern` mutator |
| `ph-xmlperm-coverage` | Creates the declarations that cover the checks of an XML Schema |
| `ph-xmlperm-schematron-coverage` | Adds the declarations that cover the rules of Schematrons (rule claims confirmed by running them) |
| `ph-xmlperm-schematron` | Schematron validation of the created documents; depends only on the [ph-schematron](https://github.com/phax/ph-schematron) API |
| `ph-xmlperm-genericode` | genericode 1.0 code lists for the `enumeration` mutator, with [ph-genericode](https://github.com/phax/ph-genericode) |
| `ph-xmlperm-report` | The report of a run and its JSON and XML writers |
| `ph-xmlperm-cli` | The command line client (an executable JAR, not part of the BOM) |

Dependency flow: `api` <- `core` <- `xsd`, `report`, `genericode`, `schematron`; `coverage` builds on `xsd`,
`schematron-coverage` on `coverage` and `schematron`; the command line client uses all of them.

Java 21 or later is required.

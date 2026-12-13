# Releases

v1.0.0 - work in progress
* Requires at least ph-commons 12.9.2
* Initial version
* `XmlPermRepeatableElements` (`ph-xmlperm-xsd`): finds the elements the XML Schema allows to repeat often (maxOccurs unbounded or above a limit) and creates documents with one of them repeated by a factor, e.g. for scalability measurements
* `XmlPermSchematronMutantGenerator`: schema-valid failing variants of an instance (Schematron coverage and generation in one step), optionally limited and evenly spread; with a limit the memory does not grow with the number of mutants
* Built against ph-commons 12.9.2, ph-schematron 11.2.1 and phoxtrot 0.6.1
* The command line client validates the created documents on several threads (`--threads`, default 4): `check` of the EN 16931 example about 2x faster, with the same output
* Faster reading: one XML parser per thread is reused for the inputs, fragments and the Schematron input instead of a new one per document
* The expectation flag `schematron-unchanged`: exactly the Schematron rules of the document without mutations fire (for mutations that only change how the content is written)
* Mutation declarations as `xmute` (xml-mutate compatible) and `xmlperm` processing instructions
* Target selection via next sibling, `node`, `xpath` (with `$pi`; XPath 1.0, or XPath 3.1 with the default namespace via `xpath-version` in the document declaration) and `attribute`
* Optional document declaration before the root element (`<?xmlperm notation="xmute" seed="4711"?>`) to process only one of the two targets and to set the seed
* XML Schema expectations derived per variant (only "invalid", and only where the mutator can prove it) for declarations without `schema-valid`/`schema-invalid`
* The `pattern` mutator (`ph-xmlperm-xsd`) creates values matching and violating XSD pattern facets, from a parameter or the schema type
* The `xsi-type` mutator takes the derived, base and abstract types from the schema type hierarchy if no `types` are given
* The `length` mutator takes the length facets of a string schema type if no lengths are given
* Schema coverage: the declarations covering the checks of an XML Schema are created for an instance (`ph-xmlperm-coverage`, CLI command `coverage`)
* Schema coverage writes what the schema says as mutator parameters and names the schema files in the new document declaration key `generated-from`, so the covered document also works without the schema
* Schematron coverage (`ph-xmlperm-schematron-coverage`, CLI `coverage --sch`): declarations with the IDs of the Schematron rules their documents must fire or must not fire, each confirmed by running the Schematron, and the coverage of every rule; count and decimal limits are capped, duplicate rule IDs and Schematrons without assertions are reported
* Schematron coverage of compound tests (`or`/`and`): the parts of the branch that holds for the instance get the mutations of their form
* Schematron coverage of arithmetic rules with an equation `p = expression` (also as guarded branches): a changed input as it is (the rule fires) and with `p` recomputed from the rule's expression (it does not fire)
* Schematron coverage of absence rules (`not(p)`): the missing elements are built from the XML Schema 1.0 with their required content (`XmlPermXsdInstanceBuilder` in `ph-xmlperm-xsd`) and inserted with `insert`; the unsupported XML Schema features are listed on [[Schema Coverage]]
* The common key `variants` selects variants of a declaration by name
* Updated to ph-schematron 11.1.0: the SchXslt2 converter (default of the command line client) works for Schematrons with `id` on rules and patterns
* Docker image `phelger/xmlperm` of the command line client (blocks the 16 compromised eMudhra intermediate CA certificates, contains an AOT cache of JDK 25 for a faster start, sets the label `org.opencontainers.image.version` and `-XX:MinRAMPercentage=50 -XX:MaxRAMPercentage=80`), built with `docker/build-all.sh <version>` from the JAR of the GitHub release only
* New wiki page [[Schematron Rule Development]]: testing Schematron rules while writing them
* Schematron coverage: comparisons of the decimal value (`xs:decimal(p) > 0`) are recognised
* `check` lists the declarations only with `-v`; by default one summary line per input
* `check --report-dir DIR` writes the report of the run (with `--report-format`), without writing the documents
* The common keys `recompute-xpath` and `recompute-value` recompute dependent values (e.g. totals) after a mutation, so that arithmetic rules can be shown to hold; the report lists the recomputed values
* The command line client checks the Schematron only for documents that are not invalid against the XML Schema; a Schematron that cannot be applied fails the document
* Schematron validation against the `schematron-valid`/`schematron-invalid` rule expectations (`ph-xmlperm-schematron`, only the ph-schematron API; the CLI uses SchXslt2 or the ISO skeleton with phoxtrot)
* The `boolean` mutator for `xs:boolean` values
* The `enumeration` (`codelist`) mutator for code lists, from a parameter, a genericode file (`ph-xmlperm-genericode`) or the schema enumeration
* Files referenced by declarations are confined to the folder of the input and configured resource folders
* The `occurrence` mutator for cardinalities (minOccurs/maxOccurs)
* The `nil` mutator for `xsi:nil`
* The `fixed-default` mutator for fixed and default value constraints
* The `datetime` mutator for date and time values
* The `namespace` mutator for prefix and declaration variants that keep the infoset
* The `split-text` mutator for text interrupted by comments, processing instructions or CDATA sections
* The `encoding` mutator writes documents in other character encodings
* The `doctype` mutator adds document type declarations with harmless DTD and entity payloads
* The `xsi-type` mutator for type substitution
* The `id-ref` mutator for duplicate IDs and dangling references
* The `xml-declaration` mutator for variants of the XML declaration
* The `attribute-order` mutator writes attributes in other orders
* The `unicode-normalization` mutator for Unicode normalisation forms
* The `xml-attributes` mutator for the attributes of the XML namespace
* The `nesting` mutator for deeply nested documents
* The `char-ref` mutator writes values as character references
* 40 built-in mutators for elements, attributes, text, CDATA and comments, including `number` for numeric values (boundaries, precision, lexical forms, invalid values) and `regex` for sed style replacements (`/pattern/replacement/flags`)
* Single mode (one mutation per document) and combine mode (cartesian product with limit)
* Reproducible random values via a seed
* Optional XML Schema validation against the `schema-valid`/`schema-invalid` expectations with phoxtrot (`ph-xmlperm-xsd`)
* Optional schema types for the targets: with an XML Schema, `number` takes the type, bounds and digits from the type that governs the target
* Command line client with the commands `generate`, `check` and `mutators`, and a report of each run as JSON and/or XML (`ph-xmlperm-report`, with XML Schema)
* Own DOM serialiser, about twice as fast as the JDK identity transformer with the same output

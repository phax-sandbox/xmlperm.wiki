# Report

`generate` writes the report of the run into the output directory, `check` into the directory of `--report-dir`:
`xmlperm-report.json`, `xmlperm-report.xml` or both (`--report-format`). The report of `check` lists documents only if
they were validated (`--xsd`, `--sch`); their file names are those `generate` would write. It records the effective settings and what was
created, so that test harnesses can pick the documents and their expectations without parsing the
declarations again, and so that a run can be reviewed and reproduced afterwards. It contains no
timestamp, so repeated runs with the same seed create the same report. Excerpt of the JSON form of
a run over the test file `ph-xmlperm-cli/src/test/resources/external/simple.xml` of the repository with
`--xsd simple.xsd`:

```json
{
  "xmlperm": "0.0.1",
  "settings": { "combine": false, "xsd": [ "simple.xsd" ], "xsdVersion": "1.0",
                "mutators": [ { "name": "alternative" }, ..., { "name": "identity", "aliases": [ "noop" ] }, ... ] },
  "inputs": [ {
    "file": "simple.xml",
    "baseName": "simple",
    "seed": 0,
    "seedSource": "default",
    "declarations": [ ..., {
      "index": 2, "line": 5, "pi": "xmute", "mutator": "values", "schemaExpectation": "invalid",
      "parameters": [ { "key": "mutator", "value": "values" }, { "key": "values", "value": "XXX" },
                      { "key": "attribute", "value": "currencyID" }, { "key": "schema-invalid" } ],
      "targets": [ { "node": "attribute 'currencyID' of element 'Amount'", "variants": 1 } ],
      "variants": 1
    }, ... ],
    "baseDocument": { "xsd": { "expected": "valid", "verdict": "valid", "expectationMet": true } },
    "documents": [ ..., {
      "file": "simple-2-1.xml",
      "mutations": [ { "declaration": 2, "variant": 1, "name": "value 'XXX'" } ],
      "schemaExpectation": "invalid", "schemaExpectationSource": "declared",
      "xsd": { "expected": "invalid", "verdict": "invalid", "expectationMet": true,
               "errors": [ { "line": 4, "column": 28, "code": "cvc-enumeration-valid",
                             "message": "value \"XXX\" is not in the enumeration", "path": "/Doc[1]/Amount[1]" } ] }
    }, ... ]
  } ],
  "summary": { "inputs": 1, "failedInputs": 0, "documents": 5, "expectationsNotMet": 1 }
}
```

## Fields

* `settings` - the effective options of the run: `combine`, `maxCombinations` (combine mode only),
  `seed` (only if `--seed` was given), `xsd` and `xsdVersion` (only with `--xsd`), and the
  registered `mutators` with their aliases, and the `resourceDirectories` (only if given).
* `file` - the input path as given on the command line; `baseName` the prefix of its documents.
* `seed` - the seed used for the input (see "Generated documents") and `seedSource` where it comes
  from (`parameter`, `document` or `default`); `notation` - the target selected by the document
  declaration, if any; `xpathVersion` - the XPath version of the `xpath` expressions.
* `declarations` - every declaration of the input with its 1-based index (the number in the file
  names), the line of the processing instruction, all key/value pairs as written (flags have no
  `value`), the resolved targets and the number of variants. `id` and `description` are copied
  to the top level if present.
* `messages` - the warnings and errors of the analysis (`level`, `line` if known, `text`), if any.
  An input with errors has no `documents`.
* `baseDocument` - only with `--xsd` or `--sch`: the validations of the input without mutations.
* `schematron` (in documents and `baseDocument`) - only with `--sch`/`--sch-xslt`: the rule IDs that
  must fire (`toFire`) and must not fire (`notToFire`), `unchanged` for `schematron-unchanged` (then `toFire`
  are the rules of the document without mutations and no other rule may fire), whether the expectation is met, an `error` if
  the validation failed, and every fired rule (`id`, `report` for successful reports, `flag`,
  `location`, `test`, `text`). The `settings` contain the Schematron `files` and the `converter`. A
  document that is invalid against the XML Schema has no `schematron` - it is not checked.
* `documents` - every created document with its file name (relative to the output directory),
  the applied mutation(s) (several in combine mode; `knownInvalid` marks a variant the mutator
  knows to be invalid, `recomputed` lists the values recomputed by `recompute-xpath`/`recompute-value` as
  `xpath = 'value'`), the expectation with its source (`declared` or `derived`, only if there is
  an expectation) and, with `--xsd`, the validation result. `verdict` is `valid`, `invalid` or `no-verdict`; `line` and `column` of an
  error refer to the generated document.
* `summary` - the number of inputs, of inputs with errors, of created documents and of documents
  that do not meet their XML Schema expectation.

## Conventions and XML form

Fields without a value are omitted, `false` flags too. The XML form has the same structure in the
namespace `urn:fdc:helger.com:2026:xmlperm:report:1`: scalar values are attributes, lists are
repeated child elements (`input`, `declaration`, `parameter`, `target`, `document`, `mutation`,
`error`, `mutator`, `alias`, `xsd` for a schema file), and the texts of messages and validation
errors are element content. It is described by the XML Schema `schemas/xmlperm-report-1.xsd` in
`ph-xmlperm-report`:

```xml
<report xmlns="urn:fdc:helger.com:2026:xmlperm:report:1" xmlperm="0.0.1">
  <settings combine="false" xsdVersion="1.0">
    <xsd>simple.xsd</xsd>
    <mutator name="alternative" />
    ...
  </settings>
  <input file="simple.xml" baseName="simple" seed="0" seedSource="default">
    <declaration index="2" line="5" pi="xmute" mutator="values" schemaExpectation="invalid" variants="1">
      <parameter key="mutator" value="values" />
      ...
    </declaration>
    ...
    <document file="simple-2-1.xml" schemaExpectation="invalid" schemaExpectationSource="declared">
      <mutation declaration="2" variant="1" name="value 'XXX'" />
      <xsd expected="invalid" verdict="invalid" expectationMet="true">
        <error line="4" column="28" code="cvc-enumeration-valid" path="/Doc[1]/Amount[1]">value "XXX" is not in the enumeration</error>
      </xsd>
    </document>
  </input>
  <summary inputs="1" failedInputs="0" documents="5" expectationsNotMet="1" />
</report>
```

## Java

The report model is `XmlPermReport` in `ph-xmlperm-report`; `XmlPermReportJsonWriter` (ph-json) and
`XmlPermReportXmlWriter` write it. The module does not depend on the validation modules: validation results are
stored in its own records, which the caller fills (the command line client converts the results of
`ph-xmlperm-xsd` and `ph-xmlperm-schematron`).


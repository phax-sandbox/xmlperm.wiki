# Schematron Rule Development

When you write Schematron rules, XMLPerm gives every rule test documents: documents in which the rule must
fire, and - just as important - documents in which it must not fire. XMLPerm creates most of them itself from a
valid sample instance, the XML Schema and the Schematron, tells you which rules it could not test and why, and
runs everything again after each change of the rules. Along the way it points out rules that can never fire.

In the commands below, `xmlperm` stands for `java -jar ph-xmlperm-cli-x.y.z-shaded.jar` (see
[[Command Line Client]]). All files of the example are in the folder `examples/basic1` of the repository, with one
script per step, to play with.

## What you need

* **A sample instance** that is valid against the XML Schema and for which no rule of the Schematron fires. Every
  test document is a small change of it. Several samples cover more rules - e.g. one with allowances and one
  without, an invoice and a credit note.
* **The XML Schema.** The Schematron is only checked for documents that are valid against it (that is what a
  Schematron expects), and the schema tells XMLPerm which elements it may insert and which values are allowed.
* **The Schematron source** (`.sch`), not only a compiled XSLT, because XMLPerm analyses the rules.
  * Give every `assert` and `report` an `id` - expectations are rule IDs, and a rule without ID gets no test.
  * Declare every prefix with `<ns>`, also `xs` if the tests use `xs:decimal(...)`.

## The example

An order with nine rules, each showing a typical situation. `order.xsd` declares `Order` (namespace
`urn:example:order`) with `ID`, `Currency` (`xs:token`), an optional `Buyer` (`Name`, optional `Email`), one or more
`Line` (`Qty` and `Amount`, both `xs:decimal`), `Total` (`xs:decimal`) and an optional `Note`. The sample
`order.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Order xmlns="urn:example:order">
  <ID>O-1</ID>
  <Currency>EUR</Currency>
  <Buyer>
    <Name>ACME</Name>
  </Buyer>
  <Line>
    <Qty>2</Qty>
    <Amount>10.00</Amount>
  </Line>
  <Line>
    <Qty>1</Qty>
    <Amount>5.50</Amount>
  </Line>
  <Total>15.50</Total>
  <Note>Deliver on Monday</Note>
</Order>
```

The rules, `order.sch`:

```xml
<schema xmlns="http://purl.oclc.org/dsdl/schematron" queryBinding="xslt2">
  <ns prefix="o" uri="urn:example:order"/>
  <ns prefix="xs" uri="http://www.w3.org/2001/XMLSchema"/>
  <pattern id="order">
    <rule context="o:Order">
      <assert id="ORD-01" test="exists(o:Buyer)">An order must have a buyer</assert>
      <assert id="ORD-02" test="contains(' EUR USD ', concat(' ', normalize-space(o:Currency), ' '))">The currency must be EUR or USD</assert>
      <assert id="ORD-03" test="xs:decimal(o:Total) = sum(o:Line/xs:decimal(o:Amount))">The total must be the sum of the line amounts</assert>
      <assert id="ORD-04" test="not(o:Discount)">Discounts are not supported</assert>
      <assert id="ORD-05" test="not(o:Buyer/o:Email)">The buyer e-mail must not be sent</assert>
      <assert id="ORD-06" test="not(o:Note) or string-length(o:Note) &lt;= 20">A note has at most 20 characters</assert>
    </rule>
    <rule context="o:Order">
      <assert id="ORD-07" test="count(o:Line) &lt;= 100">At most 100 lines</assert>
    </rule>
  </pattern>
  <pattern id="line">
    <rule context="o:Line">
      <assert id="ORD-08" test="xs:decimal(o:Qty) &gt; 0">The quantity must be positive</assert>
      <assert id="ORD-09" test="normalize-space(o:Amount) != ''">The amount must not be empty</assert>
    </rule>
  </pattern>
</schema>
```

## Step 1 - A clean sample

Check the sample against both:

```
$ xmlperm check --xsd order.xsd --sch order.sch order.xml
[warn] @ order.xml The document contains no mutation declaration
Analysed 'order.xml': 0 declaration(s), 0 document(s)
All 0 document(s) of 'order.xml' meet their expectations
```

The warning is expected - the sample has no declarations yet. If a rule fired for the sample, a warning
`The document ... without mutations fires the Schematron rule(s) [...]` would follow: fix the sample or the rule
first. A rule that fires anyway cannot be tested - a claim that it fires would prove nothing.

## Step 2 - Let XMLPerm write the tests

```
$ xmlperm coverage --xsd order.xsd --sch order.sch -v -o order-covered.xml order.xml
Schematron coverage of 9 rule(s): covered 5, no id 0, fires on base 0, not reachable 1, unsupported 2, schema invalid 1, not confirmed 0
[debug]   ORD-01: covered by 1 document(s)
[debug]   ORD-02: covered by 7 document(s)
[debug]   ORD-03: covered by 2 document(s)
[debug]   ORD-04: unsupported - The element 'o:Discount' is not declared in the content of 'Order'
[debug]   ORD-05: covered by 1 document(s)
[debug]   ORD-06: unsupported - No part of the branch that holds has a supported form
[debug]   ORD-07: not reachable
[debug]   ORD-08: covered by 2 document(s)
[debug]   ORD-09: schema invalid
Wrote 'order-covered.xml'
```

`order-covered.xml` is the sample with the declarations of the [[Schema Coverage]] and the Schematron claims.
Excerpt:

```xml
<?xmlperm generated-from="order.xsd" xpath-version="3.1"?>
<Order xmlns="urn:example:order">
  ...
  <?xmlperm mutator="values" values="USD" schematron-valid="ORD-02" description="ORD-02: The currency must be EUR or USD" id="sch-coverage-1"?>
  <?xmlperm mutator="values" values="eur, EUX, EU, EURX, XXX-INVALID" schematron-invalid="ORD-02" description="ORD-02: The currency must be EUR or USD" id="sch-coverage-2"?>
  <?xmlperm mutator="empty" schematron-invalid="ORD-02" description="ORD-02: The currency must be EUR or USD" id="sch-coverage-3"?>
  <Currency>EUR</Currency>
  <?xmlperm mutator="occurrence" min="0" max="1" variants="count 0" schematron-invalid="ORD-01" id="coverage-3a"?>
  <?xmlperm mutator="occurrence" min="0" max="1" variants="count 2" id="coverage-3b"?>
  <Buyer>
    <?xmlperm mutator="occurrence" min="1" max="1" id="coverage-4"?>
    <?xmlperm mutator="insert" xml="<Email>1</Email>" position="after" schematron-invalid="ORD-05" description="ORD-05: The buyer e-mail must not be sent" id="sch-coverage-5"?>
    <Name>ACME</Name>
  </Buyer>
  ...
    <?xmlperm mutator="values" values="11.00" recompute-xpath="/Order/Total" recompute-value="/Order ! (sum(Q{urn:example:order}Line/xs:decimal(Q{urn:example:order}Amount)))" schematron-valid="ORD-03" description="ORD-03: The total must be the sum of the line amounts" id="sch-coverage-4"?>
    <Amount>10.00</Amount>
```

* **ORD-02** (a code list): the other code must not fire the rule; other case, changed, truncated, extended and
  empty values must fire it.
* **ORD-01** (presence): the schema coverage already removes the optional `Buyer` (`occurrence`, count 0), so that
  declaration is split with `variants` and the claim goes to the variant without the buyer.
* **ORD-05** (absence): the missing `Email` is built from the XML Schema and inserted where the schema allows it.
* **ORD-03** (a sum): an amount + 1 as it is must fire the rule (another declaration); the same change with the
  total [recomputed](Declaration-Notation#recomputed-values) from the rule's own expression must not fire it.

Every claim was confirmed: XMLPerm created the document, validated it against the schema and the Schematron, and
only wrote the claim if the rule really fired (or really did not). Running the result again meets all
expectations:

```
$ xmlperm check --xsd order.xsd --sch order.sch order-covered.xml
Analysed 'order-covered.xml': 25 declaration(s), 138 document(s)
All 138 document(s) of 'order-covered.xml' meet their expectations
```

**Review the claims.** They describe what the rules *do*, not what the specification says. If lower case
currency codes were allowed, `eur` firing ORD-02 would be a bug of the rule - and the generated claim would happily
confirm it. Read the claims of each rule against its specification once; from then on they guard the behaviour.

### What the coverage of a rule tells you

| Coverage | Meaning | What to do |
|----------|---------|------------|
| covered | Test documents exist and are confirmed | Review the claims |
| not reachable | The context of the rule matches no node of the sample - or an earlier rule of the same pattern matches the same nodes | Add a sample with such nodes. If an earlier rule matches: Schematron applies only the first matching rule of a pattern to a node, so the rule never fires - move it into its own pattern (ORD-07) |
| unsupported | The test has a form the analysis does not understand (variables, tolerances, parts of a compound test without a known form, ...) | Write the tests by hand (step 3). Read the reason: `The element ... is not declared in the content of ...` means the rule names an element the XML Schema does not allow there - the rule can never fire for a valid document (ORD-04) |
| schema invalid | Every document that would make the rule fire is invalid against the XML Schema | The rule only repeats a constraint of the schema (ORD-09: `Amount` is a required `xs:decimal`, so it is never empty in a valid document). Remove it, or keep it deliberately |
| fires on base | The rule fires for the sample | Fix the sample or the rule (step 1) |
| no ID | The assertion has no `id` | Add one |
| not confirmed | XMLPerm expected the rule to fire (or not), but the Schematron disagreed | Look at the rule: either a gap of the analysis, or the rule does something else than its test suggests |

A warning names rule IDs used by more than one assertion (an expectation cannot tell which of them fired) and
Schematrons without assertions. See [Schematron coverage](Schema-Coverage#schematron-coverage) for which test forms
are understood.

## Step 3 - Hand declarations for the rest

Write the tests for the rules the coverage cannot handle into a second copy of the sample - `coverage` writes its
output file anew each time, your own declarations belong into a file of their own. ORD-06 needs a note with exactly
20 characters (must not fire) and a longer one (must fire), `order-hand.xml`:

```xml
  <?xmlperm mutator="values" values="Deliver on Monday at" description="Exactly 20 characters" schematron-valid="ORD-06"?>
  <?xmlperm mutator="values" values="Deliver on Monday at 9" description="22 characters" schematron-invalid="ORD-06"?>
  <Note>Deliver on Monday</Note>
```

```
$ xmlperm check --xsd order.xsd --sch order.sch order-hand.xml
Analysed 'order-hand.xml': 2 declaration(s), 2 document(s)
All 2 document(s) of 'order-hand.xml' meet their expectations
```

Useful for hand declarations:

* Always test both sides of a limit - `schematron-valid` (must not fire) catches rules that are too strict,
  `schematron-invalid` (must fire) rules that are too lax.
* [[Mutators]] create the typical changes: [`values`](Mutators-Values#values), [`number`](Mutators-Values#number),
  [`datetime`](Mutators-Values#datetime), [`length`](Mutators-Values#length), [`remove`](Mutators-Structure#remove),
  [`duplicate`](Mutators-Structure#duplicate), [`insert`](Mutators-Structure#insert), ...
* For sums and other dependent values, [`recompute-xpath` and `recompute-value`](Declaration-Notation#recomputed-values)
  keep the totals consistent, so that only the rule under test is affected.
* A claim lists only the rules that must (or must not) fire; other rules may fire too. A claim on a document that
  is invalid against the XML Schema is not checked, because the Schematron is not run for it (see
  [[Expectations and Validation]]).

## Step 4 - Run the tests after every change

Run both files after each change of the rules - locally or in a CI build:

```
$ xmlperm check --xsd order.xsd --sch order.sch order-covered.xml order-hand.xml
```

The exit code is `0` if all expectations are met and `1` if one is not (`2` for a wrong command line, `3` for a
technical error, e.g. a Schematron that cannot be compiled). Suppose ORD-08 is changed by mistake to
`xs:decimal(o:Qty) &gt;= 0`:

```
$ xmlperm check --xsd order.xsd --sch order-changed.sch order-covered.xml order-hand.xml
Analysed 'order-covered.xml': 25 declaration(s), 138 document(s)
[error] 'order-covered-14-1.xml' is expected to fire the Schematron rule(s) [ORD-08], but they did not fire
[error] 1 of 138 document(s) of 'order-covered.xml' do not meet their expectations
Analysed 'order-hand.xml': 2 declaration(s), 2 document(s)
All 2 document(s) of 'order-hand.xml' meet their expectations
```

`order-covered-14-1.xml` is declaration 14, variant 1 - the quantity `0`. To look at the documents, create them
with `generate`; the [[Report]] lists for each document the mutation, the expectations and every fired rule with its
location, test and message:

```
$ xmlperm generate -o out --xsd order.xsd --sch order.sch order-covered.xml order-hand.xml
```

```json
{
  "file": "order-hand-2-1.xml",
  "mutations": [ { "declaration": 2, "variant": 1, "name": "value 'Deliver on Monday at 9'" } ],
  "schemaExpectation": "unspecified",
  "xsd": { "expected": "unspecified", "verdict": "valid", "expectationMet": true },
  "schematron": {
    "toFire": [ "ORD-06" ],
    "expectationMet": true,
    "fired": [ { "id": "ORD-06", "flag": "error", "location": "/Q{urn:example:order}Order[1]",
                 "test": "not(o:Note) or string-length(o:Note) <= 20", "text": "A note has at most 20 characters" } ]
  }
}
```

`check --report-dir DIR` writes the same report without writing the documents; `-v` also lists every declaration
and every met expectation.

## Step 5 - When the rules or the schema change

1. Run the existing tests first (step 4). A failure is a change of behaviour - intended or not - and the document
   name tells you which test.
2. Fix the rule, or the claim if the change was intended.
3. Create the coverage again (step 2) to cover new rules. Keep `order-covered.xml` under version control: the output
   has no timestamps, so a diff shows exactly which claims changed.
4. Add samples when rules stay "not reachable" because the sample lacks the nodes they check.

## Tips

* The command line client converts Schematrons with SchXslt2 by default; `--sch-converter iso` uses the ISO
  skeleton. Use the one your production validation uses.
* Recomputed values are XPath 3.1 expressions; the coverage output declares `xpath-version="3.1"` for them.
* The repository contains a real use case in `examples/en16931-ubl`: the EN 16931 UBL Schematron (982 rules)
  against the UBL 2.1 XML Schema. The coverage covers 707 rules of an example invoice, including 661 absence rules
  and the sums with an equation, and found three rules that name elements UBL does not allow at that place. Its
  scripts `annotate.sh` (coverage) and `check.sh` (check covered instances, report in the current folder) are a
  starting point for your own project; `examples/basic1` contains the example of this page.

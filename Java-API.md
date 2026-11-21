# Java API

XMLPerm is a set of libraries; the [[Command Line Client]] is just one user of them. Add `ph-xmlperm-core`, plus
`ph-xmlperm-xsd` for XML Schema support (see [[Getting Started]] for the Maven coordinates).

## Analyse and generate

Processing works in two steps: `analyze` parses the input once, finds and checks all declarations and resolves the
targets; `generate` creates the documents one by one and passes them to a consumer.

```java
final XmlPermEngine aEngine = new XmlPermEngine (new XmlPermSettings ().setSeed (42));
final XmlPermAnalysis aAnalysis = aEngine.analyze (Path.of ("invoice.xml"));
if (aAnalysis.hasErrors ())
  aAnalysis.getErrorList ().forEach (System.err::println);
else
{
  final long nCount = aEngine.generate (aAnalysis, aResult -> {
    try (final OutputStream aOS = Files.newOutputStream (aTargetDir.resolve (aResult.getSuggestedFilename ("invoice"))))
    {
      aResult.writeTo (aOS);
    }
  });
}
```

* `analyze` also accepts bytes: `analyze (byte[], String sResourceID)`, and with a base folder for referenced files.
* `XmlPermAnalysis` provides the declarations (`getAllDeclarations`), the number of documents
  (`getTotalVariantCount`, `getCombinationCount`), the effective seed and its source, the notation and XPath version
  of the document declaration, and the errors and warnings.
* Each `MutationResult` provides the applied mutation(s) (`getAllAppliedMutations`), the XML Schema expectation
  (`getSchemaExpectation`, `isSchemaExpectationDerived`), the Schematron rule IDs to fire and not to fire, the DOM
  (`getDocument`), the suggested file name, and the serialised bytes (`getAsBytes`, `writeTo`).
* The consumer may throw a checked exception, which `generate` passes on.
* `generateAll (byte[], String)` analyses and generates in one call and returns all results - convenient for tests.

## Settings

| Method of `XmlPermSettings` | Description |
|-----------------------------|-------------|
| `setSeed (long)` | The seed for random values; overrides the `seed` of the document declaration (default: that seed, else 0) |
| `setCombine (boolean)` | Combine mode: the cartesian product of the variants of all declarations |
| `setMaxCombinations (long)` | The maximum number of documents per input in combine mode (default 10000) |
| `setMutatorRegistry (MutatorRegistry)` | The available mutators (default: all registered via ServiceLoader) |
| `setSchemaTypeSource (ISchemaTypeSource)` | The schema types of the targets for the schema-aware mutators, e.g. `new XmlPermXsdTypeSource (aSchema)` |
| `setXPath31Evaluator (IXPathEvaluator)` | The evaluator for `xpath-version="3.1"`, e.g. `new XmlPermXPath31Evaluator ()` from `ph-xmlperm-xsd` |
| `addResourceDirectory (Path)` | A further folder from which declarations may read files (see [Declaration Notation](Declaration-Notation#files-referenced-by-declarations)) |

## With an XML Schema

```java
final XmlPermXsdValidator aValidator = XmlPermXsdValidator.createFromFiles (List.of (Path.of ("invoice.xsd")),
                                                                           EXsdVersion.V10);
final XmlPermSettings aSettings = new XmlPermSettings ().setSchemaTypeSource (new XmlPermXsdTypeSource (aValidator.getSchema ()))
                                                        .setXPath31Evaluator (new XmlPermXPath31Evaluator ());
final XmlPermEngine aEngine = new XmlPermEngine (aSettings);
final XmlPermAnalysis aAnalysis = aEngine.analyze (Path.of ("invoice.xml"));
aEngine.generate (aAnalysis, aResult -> {
  final XsdCheckResult aCheck = aValidator.check (aResult);
  if (!aCheck.isExpectationMet ())
    System.err.println (aResult.getSuggestedFilename ("invoice") + ": " + aCheck.verdict () + " " + aCheck.errors ());
});
```

* `XmlPermXsdValidator.createFromFiles` compiles the schema once (with the documentation kept for the `pattern`
  mutator); the validator is thread-safe. `checkBaseDocument (aAnalysis)` validates the input without mutations.
* The type source gives the mutators the schema types of their targets, see
  [[Expectations and Validation]].
* For Schematron see [Expectations and Validation](Expectations-and-Validation#schematron-in-java).

## Custom mutators

A mutator implements `IMutatorSpi` from `ph-xmlperm-api` and is registered via the ServiceLoader file
`META-INF/services/com.helger.xmlperm.api.IMutatorSpi`. For character content the base class
`AbstractCharacterDataMutator` from `ph-xmlperm-core` does the work - a mutator only computes the new strings:

```java
package com.example;

public final class ReverseMutator extends AbstractCharacterDataMutator
{
  public ReverseMutator ()
  {
    super ("reverse", new CommonsArrayList <> (), "Reverses the character content", new CommonsArrayList <> ());
  }

  @Override
  @Nullable
  protected ICommonsList <NewValue> getNewValues (@NonNull final IMutationContext aCtx,
                                                  @NonNull final IMutationTarget aTarget,
                                                  @NonNull final String sCurrentValue)
  {
    return new CommonsArrayList <> (new NewValue ("reversed", new StringBuilder (sCurrentValue).reverse ().toString ()));
  }
}
```

`META-INF/services/com.helger.xmlperm.api.IMutatorSpi`:

```
com.example.ReverseMutator
```

`<?xmlperm mutator="reverse"?>` before `<ID>abc</ID>` then creates `<ID>cba</ID>`. With the JAR on the class
path, the command line client knows the mutator too (`java -cp my-mutators.jar:ph-xmlperm-cli-x.y.z-shaded.jar
com.helger.xmlperm.cli.XmlPermCli mutators reverse`).

Rules for mutators:

* The constructor arguments are the name, the aliases, the description and the parameters (`MutatorParam`); keys
  that are not declared as parameters are rejected.
* `NewValue` has a third argument `knownInvalid` - set it only for a value that provably violates a constraint
  the declaration states or the schema type defines (see [[Expectations and Validation]]).
* Report problems with `aCtx.error (...)` (no documents are created) or `aCtx.warn (...)`.
* Variants are created from the original document but applied to a copy: a variant must never keep references to
  nodes of the original - only precomputed values (strings, indices, fragments parsed into a separate document).
* The schema type of the target is available via `aCtx.getSchemaTypeInfo (aTarget)` and
  `aCtx.getSchemaElementInfo (aTarget)`; both are `null` without a schema, and a mutator must keep working
  without one.
* Files are read only via `aCtx.resolveResource (...)`, which confines them to the allowed folders.
* Random values come from `aCtx.getRandom ()`, which is seeded, so runs stay reproducible.
* XML fragments are parsed with `aCtx.parseFragment (...)`, with the namespaces in scope at the declaration.

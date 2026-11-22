# Declaration Notation

A mutation declaration is a processing instruction with the target `xmute` (compatible with
[xml-mutate](https://github.com/itplr-kosit/xml-mutate)) or `xmlperm` (same syntax). Its data is a list of
`key="value"` pairs and bare flag keys:

```xml
<?xmute mutator="empty" description="Empty name" schema-valid schematron-invalid="BR-DE-5"?>
```

## Syntax

* Keys are case insensitive; some keys may be repeated (e.g. `attribute="a" attribute="b"`).
* Values are enclosed in double or single quotes. There are no escape sequences - a value containing a double
  quote uses single quotes.
* Processing instructions know no entities, so characters like `<` and `&` are written literally:
  `values="a & b"` sets the text `a & b`, and `xml="<Note/>"` inserts an element. An XML fragment (`xml`) is parsed
  as XML itself, so it escapes like XML: `xml="<Note>a &amp; b</Note>"` inserts a `Note` with the text `a & b`.
* Whitespace around `=` is allowed.
* List values (e.g. of `values`) are separated by commas. Mutators with free text values have a `separator` key
  for values that contain commas themselves: `values="1,5|2,5" separator="|"`.

## Common keys

These keys are valid for every mutator; the mutator specific parameters are described on the [[Mutators]] pages.

| Key | Description |
|-----|-------------|
| `mutator` | Required. The name or alias of the mutator (case insensitive) |
| `id` | Optional user defined ID, copied to the [[Report]] |
| `description` | Optional description, copied to the [[Report]] |
| `tags` | Optional tags |
| `xpath` | XPath expression selecting the targets (see "Target selection") |
| `node` | Kind of the next sibling to select: `element` (default), `text`, `cdata` or `comment` |
| `attribute` | Attribute name(s) on the selected element(s). May be repeated |
| `variants` | Only create the variant of this name, e.g. `variants="count 0"` - the names the mutator gives its variants, as listed in the [[Report]]. May be repeated, one name per key (names may contain commas). A name the mutator does not create is an error. The [Schematron coverage](Schema-Coverage#schematron-coverage) uses it to put claims on single variants |
| `schema-valid`, `schema-invalid` | Expected XML Schema validation result of all variants (see [[Expectations and Validation]]) |
| `schematron-valid`, `schematron-invalid` | Schematron rule IDs, separated by whitespace, that must not fire / must fire, e.g. `schematron-invalid="BR-DE-5 BR-DE-6"` |

Unknown keys are errors, so a typo is reported instead of being ignored:
`The key 'typo' is not supported by mutator 'values'`.

## Target selection

### Next sibling

Without `xpath`, the target is the first following sibling of the declaration of the kind given by `node`:

| `node` | Target |
|--------|--------|
| `element` (default) | The next element |
| `text` | The next text node that is not only whitespace |
| `cdata` | The next CDATA section |
| `comment` | The next comment |

A declaration directly before the root element (outside of it) targets the root element - this is how the
[document mutators](Mutators-Document) are used.

### XPath

With `xpath`, the expression is evaluated with the parent of the declaration as context node (the document for a
declaration outside the root element). Each selected node is a separate target with its own variants, so one
declaration can mutate many nodes - in single mode one document per target and variant. A selected node must be an
element, attribute, text node, CDATA section or comment.

```xml
<Invoice>
  <?xmlperm mutator="values" values="0" xpath="Line/Quantity"?>
  <Line><Quantity>1</Quantity></Line>
  <Line><Quantity>2</Quantity></Line>
</Invoice>
```

This creates two documents: one with the first `Quantity` set to `0`, one with the second.

* The variable `$pi` refers to the declaration itself, e.g. `xpath="$pi/following-sibling::*[2]"`.
* Prefixes are resolved with the namespace declarations in scope at the declaration.
* XPath 1.0 (the default) has no default namespace: an unprefixed name means no namespace.
* With `xpath-version="3.1"` in the document declaration, the expressions are XPath 3.1 (evaluated with
  phoxtrot): the default namespace in scope is used for unprefixed element names (like `xpath-default-namespace`
  in XSLT), and all XPath 3.1 functions and expressions are available, e.g. `xpath="b[xs:integer(@n) gt 10]"`.
  Functions that read resources, like `doc()`, find nothing. XPath 3.1 sees adjacent text and CDATA nodes as one
  text node; it selects the first of them. XPath 3.1 needs `ph-xmlperm-xsd` (always available in the command line
  client).

### Attributes

With `attribute`, the targets are the attributes of that name on the selected element(s):

```xml
<?xmlperm mutator="values" attribute="currencyID" values="USD, XXX"?>
<Amount currencyID="EUR">100.00</Amount>
```

* An unprefixed name means an attribute without namespace; a prefix must be bound at the declaration.
* The attribute must exist, except for the mutators that can add it (`insert`, `fixed-default`).

## Document declaration

Settings for the whole document are given in an optional document declaration before the root element:

```xml
<?xmlperm notation="xmute" seed="4711" xpath-version="3.1"?>
<Invoice>
  ...
</Invoice>
```

| Key | Description |
|-----|-------------|
| `notation` | `xmute` or `xmlperm`. Only declarations with that target are processed; processing instructions with the other target stay unchanged in the created documents. Without it, both targets are processed, but a document must not use both |
| `seed` | The seed for random values (an integer). A seed set by the caller (`--seed`, `XmlPermSettings.setSeed`) overrides it |
| `xpath-version` | The version of the `xpath` expressions of the document: `1.0` (default) or `3.1` |
| `generated-from` | Where the declarations of the document were generated from, e.g. the XML Schema files of the [[Schema Coverage]] (`generated-from="invoice.xsd"`). Information only, no effect on the processing |

* All keys are optional, but at least one is needed - a processing instruction with `notation`, `seed`,
  `xpath-version` or `generated-from` is the document declaration. Other keys are not allowed in it.
* It must be placed before the root element and appear at most once. It is removed from the created documents.

## Files referenced by declarations

Some keys reference files, e.g. `genericode` of the [`enumeration`](Mutators-Values#enumeration) mutator:

* A relative path is resolved against the folder of the input document, then against the resource folders of
  the settings (`XmlPermSettings.addResourceDirectory`, command line option `--resource-dir`).
* An absolute path is accepted only inside one of these folders.
* The real path of the file (after symbolic links) must stay inside the folder, so a document cannot read
  arbitrary files.
* An input given as bytes without a path can only use the resource folders.

## Created documents

* Each variant creates one document. The declarations are removed from all created documents, together with the
  whitespace directly before them.
* **Single mode** (default): each document contains exactly one mutation. The suggested file name is
  `<base>-<declaration>-<variant>.xml` with 1-based numbers.
* **Combine mode**: the cartesian product of the variants of all declarations is created, with a configurable
  limit (default 10000 per input). The file name is `<base>-c<index>.xml`.
* Random values (of `length`, `reorder`, `enumeration`, `attribute-order` and `pattern`) are created with a seeded random
  generator, so repeated runs create the same documents. The seed is the one set by the caller, else the `seed`
  of the document declaration, else 0.

## Errors

A document with errors in its declarations - an unknown mutator or key, a missing required parameter, a target
that does not exist or does not fit the mutator - creates no documents at all. All errors of a document are
reported together, with the line of the declaration:

```
[error] @ invoice.xml(7:?) Declaration 3: The attribute 'currencyID' of element 'Note' does not exist
[error] The input 'invoice.xml' has errors - no documents are created
```

Warnings (e.g. a `regex` expression that does not match) do not stop the creation.

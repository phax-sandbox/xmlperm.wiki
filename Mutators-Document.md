# Document Mutators

These mutators change how the whole document is written: the XML declaration, the character encoding and a
document type declaration. Their target must be the root element, so the declaration is usually placed directly
before it.

In the example tables, **Decl.** is the number of the declaration in the example, **Variant** the name the
mutator gives the variant (also used in the report), and **Result** the changed line(s) of the created document
(`⏎` separates lines, invisible characters are shown as `[U+XXXX]`). **Expectation** is the XML Schema expectation the
mutator derives on its own (see [[Expectations and Validation]]) - "-" means none. **XSD verdict** is the result of
validating the created document against the example schema with phoxtrot. All examples were created with the command
line client, so the values are exactly what XMLPerm produces.

| Mutator | Description |
|---------|-------------|
| [`xml-declaration`](#xml-declaration) | Writes the XML declaration differently: none, without encoding, single quotes, standalone, version 1.1 |
| [`encoding`](#encoding) | Writes the document in another character encoding |
| [`doctype`](#doctype) | Adds a document type declaration with harmless static payloads |

## xml-declaration

Writes the XML declaration differently: none at all, without encoding, with single quotes, with
`standalone="yes"` and `standalone="no"`, and with `version="1.1"`. The content stays the same.

* **Targets:** element

No parameters besides the [common keys](Declaration-Notation#common-keys).

* The target must be the root element, e.g. with a declaration directly before it.

### Example

```xml
<?xmlperm mutator="xml-declaration"?>
<Order>
  <ID>A1</ID>
</Order>
```

Created documents:

**no XML declaration**:

```xml
<Order>
```

**without encoding**:

```xml
<?xml version="1.0"?>
<Order>
```

**single quotes**:

```xml
<?xml version='1.0' encoding='UTF-8'?>
<Order>
```

**standalone yes**:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<Order>
```

**standalone no**:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<Order>
```

**version 1.1**:

```xml
<?xml version="1.1" encoding="UTF-8"?>
<Order>
```

## encoding

Writes the whole document in another character encoding.

* **Targets:** element

| Parameter | Description |
|-----------|-------------|
| `encodings` | *(repeatable)* Comma separated encodings: utf-16, utf-16le, utf-8-bom, iso-8859-1, us-ascii, wrong-declaration (default: all) |

| Encoding | Bytes |
|----------|-------|
| `utf-16` | UTF-16 with byte order mark |
| `utf-16le` | UTF-16LE without byte order mark |
| `utf-8-bom` | UTF-8 with byte order mark |
| `iso-8859-1` | ISO-8859-1, other characters as character references |
| `us-ascii` | US-ASCII, other characters as character references |
| `wrong-declaration` | UTF-8 bytes declared as ISO-8859-1 (only for documents with non-ASCII characters) |

* The target must be the root element.
* An encoding that cannot represent a character of a name, comment, processing instruction or CDATA section
  (where no character reference is possible) is skipped with a warning.
* The content stays the same, except for the wrong declaration.
* Validators and the command line client decode the created bytes according to their encoding.

### Example

The documents as a parser decodes them (`wrong-declaration` shows how a consumer that trusts the declaration reads the UTF-8 bytes):

```xml
<?xmlperm mutator="encoding"?>
<Order>
  <Name>Café</Name>
</Order>
```

Created documents:

**encoding utf-16** (UTF-16 BOM FE FF):

```xml
<?xml version="1.0" encoding="UTF-16"?>
<Order>
  <Name>Café</Name>
</Order>
```

**encoding utf-16le** (no BOM, UTF-16LE):

```xml
<?xml version="1.0" encoding="UTF-16LE"?>
<Order>
  <Name>Café</Name>
</Order>
```

**encoding utf-8-bom** (UTF-8 BOM):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Order>
  <Name>Café</Name>
</Order>
```

**encoding iso-8859-1**:

```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
<Order>
  <Name>Café</Name>
</Order>
```

**encoding us-ascii**:

```xml
<?xml version="1.0" encoding="US-ASCII"?>
<Order>
  <Name>Caf&#233;</Name>
</Order>
```

**encoding wrong-declaration**:

```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
<Order>
  <Name>CafÃ©</Name>
</Order>
```

## doctype

Adds a document type declaration, to test that consumers reject DTDs (most e-invoicing profiles forbid
them) and do not resolve external entities.

* **Targets:** element

| Parameter | Description |
|-----------|-------------|
| `payloads` | *(repeatable)* Comma separated payloads: doctype, internal-subset, internal-entity, external-entity, external-dtd, parameter-entity (default: all) |

* The payloads are static and harmless: external identifiers are unresolvable `urn:xmlperm:...` URNs (no network
  access), and there are no entity expansion bombs.
* The target must be the root element.
* XMLPerm itself does not accept a `DOCTYPE` in its input.

### Example

Only the start of each document is shown:

```xml
<?xmlperm mutator="doctype"?>
<Order>
  <ID>A1</ID>
</Order>
```

Created documents:

**doctype**:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE Order>
<Order>
```

**internal-subset**:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE Order [<!ELEMENT Order ANY>]>
<Order>
```

**internal-entity**:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE Order [<!ENTITY xmlperm "xmlperm">]>
<Order>&xmlperm;
```

**external-entity**:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE Order [<!ENTITY xmlperm SYSTEM "urn:xmlperm:xxe-probe">]>
<Order>&xmlperm;
```

**external-dtd**:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE Order SYSTEM "urn:xmlperm:dtd-probe">
<Order>
```

**parameter-entity**:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE Order [<!ENTITY % xmlperm "">%xmlperm;]>
<Order>
```

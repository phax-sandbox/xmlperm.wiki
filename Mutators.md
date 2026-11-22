# Mutators

A mutator creates the variants of a target. XMLPerm has 41 built-in mutators; custom ones can be added (see
[[Java API]]). The command line client lists them with `mutators` (see [[Command Line Client]]).

"Character content" is the text content of an element without child elements, the value of an attribute, or the
data of a text node, CDATA section or comment. Mutators for character content accept all these targets.

Each mutator page describes the parameters (as reported by the code) and shows at least one example with the
documents XMLPerm creates for it - for the value mutators with the values that match and the values that violate the
example schema.

## All mutators

| Mutator | Aliases | Targets | Description |
|---------|---------|---------|-------------|
| [`alternative`](Mutators-Structure#alternative) |  | element | Replaces the target element with the XML fragments contained in its child comments |
| [`attribute-order`](Mutators-Namespaces-and-Attributes#attribute-order) |  | element | Writes the attributes of the target element in reverse and in a random order |
| [`boolean`](Mutators-Values#boolean) |  | element, attribute, text, cdata, comment | Replaces boolean character content with other spellings, the negated value and invalid values |
| [`case`](Mutators-Text#case) |  | element, attribute, text, cdata, comment | Changes the character content to upper case and/or lower case |
| [`char-ref`](Mutators-Text#char-ref) |  | element, attribute, text | Writes the characters of a text or attribute value as decimal and hexadecimal character references |
| [`chars`](Mutators-Text#chars) |  | element, attribute, text, cdata, comment | Adds special characters to the character content or replaces the content with them |
| [`datetime`](Mutators-Values#datetime) |  | element, attribute, text, cdata, comment | Replaces date and time character content with boundary, lexical, invalid and relative values |
| [`doctype`](Mutators-Document#doctype) |  | element | Adds a document type declaration with harmless static payloads |
| [`duplicate`](Mutators-Structure#duplicate) |  | element, comment | Inserts copies of the target element or comment directly after it |
| [`empty`](Mutators-Structure#empty) |  | element, attribute, text, cdata, comment | Removes all content of an element, or empties an attribute value, text node, CDATA section or comment |
| [`encoding`](Mutators-Document#encoding) |  | element | Writes the document in another character encoding |
| [`enumeration`](Mutators-Values#enumeration) | `codelist` | element, attribute, text, cdata, comment | Replaces the character content with codes of a code list and with derived codes that are not in it |
| [`fixed-default`](Mutators-Values#fixed-default) |  | element, attribute | Sets, changes and leaves out values with a fixed or default value constraint |
| [`id-ref`](Mutators-Values#id-ref) |  | element, attribute, text, cdata, comment | Creates duplicate IDs, dangling ID references and values that are no NCName |
| [`identity`](Mutators-Structure#identity) | `noop` | element, attribute, text, cdata, comment | Creates the unchanged document |
| [`insert`](Mutators-Structure#insert) | `add` | element, attribute, text, cdata, comment | Inserts XML fragments relative to the target, or adds a missing attribute |
| [`length`](Mutators-Values#length) |  | element, attribute, text, cdata, comment | Replaces the character content with random text of certain lengths |
| [`move`](Mutators-Structure#move) |  | element | Moves the target element to another position among its sibling elements |
| [`namespace`](Mutators-Namespaces-and-Attributes#namespace) |  | element | Writes the namespace of the target element differently, or moves it into another namespace |
| [`nesting`](Mutators-Structure#nesting) |  | element | Wraps the target element in many nested elements |
| [`nil`](Mutators-Namespaces-and-Attributes#nil) |  | element | Adds xsi:nil to the target element: true without content, true with content, false |
| [`number`](Mutators-Values#number) |  | element, attribute, text, cdata, comment | Replaces numeric character content with boundary, precision, lexical, invalid and relative values |
| [`occurrence`](Mutators-Structure#occurrence) |  | element | Changes the number of sibling elements with the name of the target element |
| [`pattern`](Mutators-Values#pattern) |  | element, attribute, text, cdata, comment | Replaces the character content with values that match or violate XSD pattern facets |
| [`regex`](Mutators-Values#regex) |  | element, attribute, text, cdata, comment | Replaces matches of regular expressions (sed style /pattern/replacement/flags) in the character content |
| [`remove`](Mutators-Structure#remove) |  | element, attribute, text, cdata, comment | Removes the target element, attribute, text node, CDATA section or comment |
| [`rename`](Mutators-Structure#rename) |  | element, attribute | Changes the name and/or namespace of the target element or attribute |
| [`reorder`](Mutators-Structure#reorder) |  | element | Changes the order of the child elements of the target element |
| [`replace`](Mutators-Structure#replace) |  | element, text, cdata, comment | Replaces the target node with an XML fragment |
| [`split-cdata`](Mutators-Text#split-cdata) |  | element, cdata | Splits a CDATA section into two adjacent CDATA sections |
| [`split-text`](Mutators-Text#split-text) |  | element, text | Splits a text node by a comment, a processing instruction or a CDATA section, keeping the character content |
| [`to-cdata`](Mutators-Text#to-cdata) |  | element, text | Turns a text node or the text content of an element into a CDATA section |
| [`to-text`](Mutators-Text#to-text) |  | element, cdata | Turns a CDATA section or all CDATA sections of an element into text nodes |
| [`unicode-normalization`](Mutators-Text#unicode-normalization) |  | element, attribute, text, cdata, comment | Replaces the character content with its Unicode normalisation forms NFC, NFD, NFKC and NFKD |
| [`unwrap`](Mutators-Structure#unwrap) |  | element | Replaces the target element with its child nodes |
| [`values`](Mutators-Values#values) | `code`, `text` | element, attribute, text, cdata, comment | Replaces the character content with each of the given values |
| [`whitespace`](Mutators-Text#whitespace) |  | element, attribute, text, cdata, comment | Adds whitespace as prefix or suffix of the character content, or replaces the content with whitespace |
| [`wrap`](Mutators-Structure#wrap) |  | element | Wraps the target element in a new element |
| [`xml-attributes`](Mutators-Namespaces-and-Attributes#xml-attributes) |  | element | Adds or removes xml:lang, xml:space, xml:base and xml:id |
| [`xml-declaration`](Mutators-Document#xml-declaration) |  | element | Writes the XML declaration differently: none, without encoding, single quotes, standalone, version 1.1 |
| [`xsi-type`](Mutators-Namespaces-and-Attributes#xsi-type) |  | element | Sets xsi:type to given types and to an unknown type, and removes an existing xsi:type |

## Which mutator for which test

| You want to test ... | Mutators |
|----------------------|----------|
| Data types and facets of an XML Schema | [`number`](Mutators-Values#number), [`datetime`](Mutators-Values#datetime), [`boolean`](Mutators-Values#boolean), [`length`](Mutators-Values#length), [`pattern`](Mutators-Values#pattern), [`enumeration`](Mutators-Values#enumeration), [`id-ref`](Mutators-Values#id-ref), [`fixed-default`](Mutators-Values#fixed-default), [`whitespace`](Mutators-Text#whitespace) |
| Cardinalities and the content model | [`occurrence`](Mutators-Structure#occurrence), [`remove`](Mutators-Structure#remove), [`duplicate`](Mutators-Structure#duplicate), [`move`](Mutators-Structure#move), [`reorder`](Mutators-Structure#reorder), [`insert`](Mutators-Structure#insert), [`rename`](Mutators-Structure#rename), [`wrap`](Mutators-Structure#wrap), [`unwrap`](Mutators-Structure#unwrap) |
| Instance attributes of XML Schema | [`nil`](Mutators-Namespaces-and-Attributes#nil), [`xsi-type`](Mutators-Namespaces-and-Attributes#xsi-type) |
| Business rules (Schematron) with specific values | [`values`](Mutators-Values#values), [`enumeration`](Mutators-Values#enumeration), [`empty`](Mutators-Structure#empty), [`remove`](Mutators-Structure#remove), [`alternative`](Mutators-Structure#alternative), [`replace`](Mutators-Structure#replace) |
| Robustness of XML processing - the same content written differently | [`char-ref`](Mutators-Text#char-ref), [`to-cdata`](Mutators-Text#to-cdata), [`to-text`](Mutators-Text#to-text), [`split-text`](Mutators-Text#split-text), [`split-cdata`](Mutators-Text#split-cdata), [`namespace`](Mutators-Namespaces-and-Attributes#namespace), [`attribute-order`](Mutators-Namespaces-and-Attributes#attribute-order), [`xml-declaration`](Mutators-Document#xml-declaration), [`encoding`](Mutators-Document#encoding) |
| Text handling of the consuming software | [`chars`](Mutators-Text#chars), [`case`](Mutators-Text#case), [`unicode-normalization`](Mutators-Text#unicode-normalization), [`whitespace`](Mutators-Text#whitespace), [`length`](Mutators-Values#length), [`regex`](Mutators-Values#regex) |
| Security and limits of parsers | [`doctype`](Mutators-Document#doctype), [`nesting`](Mutators-Structure#nesting), [`xml-attributes`](Mutators-Namespaces-and-Attributes#xml-attributes) |

"Same content written differently" means: every XML processor sees the same information, so the XML Schema verdict
does not change - a consumer that reacts differently has a bug.

## Mutators and the XML Schema

Most mutators do not use an XML Schema at all. Those that do take from it what their parameters leave open, and
everything they take can also be stated as a parameter - except the cases in this table. The
[[Schema Coverage]] writes all other schema information as parameters, so its documents also work without the
schema.

| Mutator | Needs the schema for |
|---------|----------------------|
| [`xsi-type`](Mutators-Namespaces-and-Attributes#xsi-type) | Its main purpose: the types of the hierarchy (derived, base and abstract types) and every derived expectation. Without a schema only given `types` and an unknown type are set, none known to be invalid |
| [`pattern`](Mutators-Values#pattern) | Patterns of more than one restriction step |
| [`enumeration`](Mutators-Values#enumeration) | Code lists of types that are not string based (numbers, dates, ...): without a schema, stated codes are treated as strings, so their invalid values are claimed to be invalid |
| [`nil`](Mutators-Namespaces-and-Attributes#nil) | The fixed value of a nillable element, which makes the nilled empty element invalid |

Fully stated by parameters: [`occurrence`](Mutators-Structure#occurrence) (`min`, `max`),
[`fixed-default`](Mutators-Values#fixed-default) (`fixed`, `default`), [`number`](Mutators-Values#number) and
[`datetime`](Mutators-Values#datetime) (`type`, bounds, digits, `explicit-timezone`),
[`length`](Mutators-Values#length) (`min-length`, `max-length`), [`id-ref`](Mutators-Values#id-ref) (`kind`); the
[`boolean`](Mutators-Values#boolean) mutator needs nothing from the schema.

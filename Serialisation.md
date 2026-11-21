# Serialisation

XMLPerm parses each input once into a DOM and writes the created documents with an own serialiser that writes the
DOM directly as UTF-8. Its output is the same as the one of the JDK identity transformer, at about twice the speed.

## What stays and what changes

The output is UTF-8 with the declaration `<?xml version="1.0" encoding="UTF-8"?>`, and every top-level node on its
own line. Everything inside the root element - including indentation and comments - is kept, except what the DOM
does not preserve:

* attribute quotes become double quotes, and attributes may be reordered;
* empty elements are written as `<x/>`;
* character and entity references are written as characters, escaped where needed; U+007F to U+009F and
  characters outside the BMP are written as decimal character references (`&#128512;`);
* an empty CDATA section is not written;
* missing namespace declarations of mutated nodes are added.

A `DOCTYPE` is not allowed in the input (the [`doctype`](Mutators-Document#doctype) mutator adds one to the
output).

Because of this normalisation, compare created documents with the input as written by XMLPerm (e.g. the
[`identity`](Mutators-Structure#identity) variant), not with the original file.

## Document level options

Some mutators change how the whole document is written rather than its content:
[`xml-declaration`](Mutators-Document#xml-declaration), [`encoding`](Mutators-Document#encoding) and
[`doctype`](Mutators-Document#doctype). Others give hints for single nodes:
[`attribute-order`](Mutators-Namespaces-and-Attributes#attribute-order) and
[`char-ref`](Mutators-Text#char-ref). These are only applied when the document is serialised - the DOM of a
`MutationResult` is the same, so always validate and write the serialised bytes (`getAsBytes`, `writeTo`), as the
validators of XMLPerm do.

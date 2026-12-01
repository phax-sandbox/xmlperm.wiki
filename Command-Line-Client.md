# Command Line Client

`ph-xmlperm-cli` builds an executable JAR (`ph-xmlperm-cli-x.y.z-shaded.jar`, Java 21) that contains everything:
XML Schema validation and XPath 3.1 with phoxtrot, Schematron with SchXslt2 or the ISO skeleton on phoxtrot (no
Saxon), genericode code lists and the report writers.

```
java -jar ph-xmlperm-cli-x.y.z-shaded.jar <command> [options]
```

Every command first prints the headline `XMLPerm x.y.z` (to standard error for `mutators`, whose list is the
result); it is left out in the examples of this wiki.

## Commands

| Command | Description |
|---------|-------------|
| `generate -o DIR FILE...` | Create the documents of all inputs in `DIR` (created if needed, existing files are overwritten) together with the [[Report]]. Inputs must have different base names |
| `check FILE...` | Check the declarations (with `-v` each is listed with its variant count), without writing documents; with `--report-dir DIR` the [[Report]] is written to `DIR`. With `--xsd` or `--sch` the documents are created in memory and validated |
| `coverage --xsd FILE [--sch FILE] -o FILE FILE` | Write the input with the declarations that cover the checks of the XML Schema and, with `--sch`, the rules of the Schematron (see [[Schema Coverage]]) |
| `mutators [NAME...]` | List all or the named mutators with their targets and parameters |
| `help [COMMAND]` | Show the help of a command |
| `generate-completion` | Create a bash/zsh completion script |

## Options of `generate` and `check`

| Option | Description |
|--------|-------------|
| `--resource-dir DIR` | A further folder from which declarations may read files, e.g. code lists (besides the folder of each input). May be repeated |
| `--seed NUMBER` | The seed for random values. Overrides the `seed` of the document declaration (default: that seed, else 0). The same seed creates the same documents |
| `--combine` | Combine mode: the cartesian product of the variants of all declarations, instead of one document per variant |
| `--max-combinations NUMBER` | The maximum number of documents per input in combine mode (default 10000) |
| `--xsd FILE` | Validate every document against this XML Schema and compare the result with the expectation. May be repeated for schemas with several entry documents. Also gives the mutators the schema types of their targets |
| `--xsd-version VERSION` | `1.0` (default) or `1.1` |
| `--sch FILE` | Validate every document against this Schematron and compare the fired rules with the declared expectations. May be repeated |
| `--sch-converter CONVERTER` | How `--sch` files are converted to XSLT: `schxslt2` (default) or `iso` (ISO skeleton) |
| `--sch-xslt FILE` | Like `--sch`, with a Schematron already converted to XSLT. May be repeated |
| `--threads N` | The number of threads that serialise, write and validate the created documents (default 4); `1` processes them one after another. The output and the report are the same for any number |
| `--no-report` | (`generate` only) Do not write the report |
| `--report-dir DIR` | (`check` only) Write the report of the run to this directory (created if needed). Documents are only listed if they were validated (`--xsd`, `--sch`) |
| `--report-format FORMAT` | The format of the report: `json` (default, `xmlperm-report.json`), `xml` (`xmlperm-report.xml`) or `both` |
| `-q`, `--quiet` | Only print warnings and errors |
| `-v`, `--verbose` | Also print debug messages (e.g. every met expectation), the info messages of the libraries and stack traces |

`coverage` takes `--xsd`, `--xsd-version`, `--sch`, `--sch-converter`, `-o` (the output file), `-q` and `-v` (with
`--sch`, `-v` lists the coverage of every rule). `--sch-xslt` cannot be used, because the rules are analysed.

## Exit codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | An input has errors in its declarations, or a document does not meet its expectation |
| `2` | Invalid command line |
| `3` | Technical error (I/O, unusable XML Schema) |

## Docker

The command line client is also available as Docker image [`phelger/xmlperm`](https://hub.docker.com/r/phelger/xmlperm)
(Java 25 JRE, linux/amd64 and linux/arm64), tagged with the version, `latest` (the newest release) and `snapshot`
(the current development version). The arguments of `docker run` after the image name are passed to the client.
The working directory in the container is `/data`. The recommended way: run it from the directory with your files,
mount that directory with `-v "$PWD:/data"`, and use paths relative to it:

```
docker run --rm -v "$PWD:/data" phelger/xmlperm check --xsd invoice.xsd --sch rules.sch invoice.xml
```

Files outside the mounted directory are not visible in the container - an absolute path of the host, or `../`
out of the mounted directory, does not work; mount a common parent directory instead. Files referenced by
declarations (e.g. code lists) must be inside it too. The exit code of the client is the exit code of the
container. On Linux add `--user "$(id -u):$(id -g)"`, so that the files written to `/data` (documents, reports)
belong to you and not to root.

`docker/build-all.sh [version]` (run from `docker/`) builds the image `phelger/xmlperm` of a released version from
`ph-xmlperm-cli/Dockerfile` for linux/amd64 and linux/arm64 and pushes it, tagged `<version>` and `latest`; without the
parameter, the version set in the script is used. The `Dockerfile` (build argument `VERSION`, required) always downloads
`ph-xmlperm-cli-<version>-shaded.jar` from the GitHub release of the tag `ph-xmlperm-parent-pom-<version>`. A local build
is never used, so that no local files end up in the image. Pushing needs a `docker login` first. The image contains an AOT cache of JDK 25 (classes loaded and linked ahead of time), created when the image is built
by a training run (a check of `examples/basic1` of the release) - every run starts considerably faster.

## Examples

Check the declarations of a document:

```
$ java -jar ph-xmlperm-cli-x.y.z-shaded.jar check --xsd invoice.xsd invoice.xml
Analysed 'invoice.xml': 4 declaration(s), 18 document(s)
All 18 document(s) of 'invoice.xml' meet their expectations
```

With `-v` every declaration is listed too (as debug message), e.g.
`[debug]   Declaration 2 (line 5, mutator 'number'): 15 variants`.

Create the documents, validate them with an XML Schema and a Schematron, and write the report as JSON and XML:

```
java -jar ph-xmlperm-cli-x.y.z-shaded.jar generate --xsd invoice.xsd --sch rules.sch --report-format both -o out invoice.xml
```

All combinations of the variants, with a fixed seed:

```
java -jar ph-xmlperm-cli-x.y.z-shaded.jar generate --combine --max-combinations 500 --seed 42 -o out invoice.xml
```

Code lists in a shared folder:

```
java -jar ph-xmlperm-cli-x.y.z-shaded.jar generate --resource-dir codelists -o out invoice.xml
```

Show a mutator:

```
$ java -jar ph-xmlperm-cli-x.y.z-shaded.jar mutators case
case
  Changes the character content to upper case and/or lower case
  Targets: element, attribute, text, cdata, comment
  mode (repeatable): Comma separated modes: upper, lower. Default is both
```

# YAMLSchema demo: k0s ClusterConfig

[YAMLSchema](https://yamlschema.org) is a compact YAML notation for JSON
Schema.
Its `ysd` command converts between the two formats and checks that schemas
survive a roundtrip without losing any information at all.

This repository demonstrates it with the configuration schema for a
[k0s](https://k0sproject.io/) Kubernetes cluster:

- [k0s.schema.json](k0s.schema.json) (1,892 lines): the JSON Schema generated
  by k0s.
- [k0s.ysd.yaml](k0s.ysd.yaml) (738 lines): the same schema expressed as
  YAMLSchema.

Open the files side by side to compare the representations.
YAMLSchema uses compact type expressions such as `+Str` and `+Int32`,
while retaining descriptions, constraints, and other schema metadata.
The conversions and roundtrip checks below were verified with `ysd` 0.2.0.

## Try it in your browser

Open the [interactive k0s demo](https://yamlschema.org/demo/k0s/) to explore
the schema, edit either representation, and check roundtrips without
installing anything.

The converter is written in [YAMLScript](https://yamlscript.org).
[Gloat](https://gloathub.org) compiles the
[same YAMLScript converter source][converter-source] to Go code.
The Go toolchain then compiles that code into native `ysd` executables for
different operating systems and architectures, or into the WebAssembly
(Wasm) module that powers the yamlschema.org demo runner.
Go provides the portability that lets the same YAMLScript implementation
run across those platforms, including in a browser.
The browser runs the conversion and roundtrip logic locally, using the
same implementation as the CLI examples below.

[converter-source]: https://github.com/yaml/yamlschema/blob/main/lib/ysd/core.ys

## Install ysd

Install with [in-1](https://in-1.cc) in Bash or Zsh:

```bash
source <(curl -sL in-1.cc) yamlschema
ysd --version
```

The `yamlschema` package provides the `ysd` command.
Add `--tmp` for a temporary installation, as in the k0s example below.

Run the following examples from this repository's directory.

## Where the JSON Schema came from

First, install k0s temporarily using [in-1](https://in-1.cc):

```bash
source <(curl -sL in-1.cc) k0s --tmp
```

Then ask k0s to generate its `k0s.k0sproject.io/v1beta1` `ClusterConfig`
schema:

```bash
k0s docs json-schema generate \
  k0s.k0sproject.io/v1beta1 ClusterConfig > k0s.schema.json
```

The included JSON file was generated with this command.
Running it with a different k0s version may produce a different schema.

## Convert to YAMLSchema

```bash
ysd k0s.schema.json > k0s.ysd.yaml
```

`ysd` detects the input format and converts to the other representation.
To convert back to JSON Schema, run:

```bash
ysd k0s.ysd.yaml > k0s.roundtripped.schema.json
```

## Prove the schemas roundtrip

The `-R` option converts a schema to the other format and back, then
compares the normalized schemas.
Both original schema files pass:

```console
$ ysd -R k0s.schema.json
OK
$ ysd -R k0s.ysd.yaml
OK
```

The first check verifies JSON Schema to YAMLSchema to JSON Schema.
The second verifies YAMLSchema to JSON Schema to YAMLSchema.
`OK` means the schema information survives the roundtrip perfectly under
`ysd`'s normalization rules.
It does not mean the files have identical whitespace, key ordering, or
schema-dialect spelling.

These checks verify schema conversion, rather than validating a particular
cluster configuration.
Use `k0s config validate` for k0s configuration validation.

## See a failing roundtrip

[k0s-invalid.schema.json](k0s-invalid.schema.json) deliberately changes two
names in `required` lists: `chartname` becomes `cartname`, and `image`
becomes `rummage`.
The corresponding property definitions remain unchanged.

The current conversion does not preserve these unmatched required names.
Instead of printing `OK`, `-R` shows exactly what was lost:

```console
$ ysd -R k0s-invalid.schema.json
--- original
+++ roundtrip
@@ -133,8 +133,7 @@
                     "additionalProperties": false,
                     "required": [
                       "name",
-                      "namespace",
-                      "cartname"
+                      "namespace"
                     ],
                     "properties": {
                       "chartname": {
@@ -298,8 +297,7 @@
                   "type": "object",
                   "additionalProperties": false,
                   "required": [
-                    "version",
-                    "rummage"
+                    "version"
                   ],
                   "properties": {
                     "image": {
$ echo $?
1
```

The `-` lines belong to the original normalized schema; the `+` lines show
the schema after the roundtrip.
The missing `cartname` and `rummage` entries cause the check to fail.
The exit status of `1` also lets scripts and CI detect the mismatch.
This demonstrates a conversion mismatch, not a general JSON Schema
validation check.

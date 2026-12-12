# jcli 0.1.0

## Install from GitHub

From a Ject 1.0 application directory:

```sh
ject add jcli --git https://github.com/riffifi/jcli --branch main
ject install --locked
```

A source-only command-line argument parser for Ject 1.0.

```sh
ject add jcli --path ../jcli
```

```ject
import "jcli" as cli
import "system" as system

let schema = [
    {name: "verbose", short: "v", help: "Print more details"},
    {name: "output", short: "o", kind: "value", default: "out.csv"}
]
let args = cli.parse(system.args(), schema)
print args.options.output, args.positionals
```

`parse(argv, schema)` returns `{options, positionals}`. Options accept `--name`, `-n`,
`--name=value`, and `--name value` as applicable. A bare `--` ends option parsing;
a bare `-` is positional. Use `--name=VALUE` for option values beginning with a dash.
Unknown options, duplicates, and missing values throw. There are no short-option
clusters or automatic type conversions. A `flag` defaults to false and a `value`
option defaults to nil unless its schema supplies a default.

`usage(command, schema, positional_hint="")` formats help; define your own help
flag if you want to show it automatically. Run `ject check` and `ject test` here.

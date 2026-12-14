# jcli 0.2.0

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
Unknown options, duplicate single-use options, and missing values throw. There are no short-option
clusters or automatic type conversions. A `flag` defaults to false and a `value`
option defaults to nil unless its schema supplies a default.

`usage(command, schema, positional_hint="")` formats help; define your own help
flag if you want to show it automatically. Run `ject check` and `ject test` here.

### Repeatable options

Use `kind: "multi"` for ordered lists such as include paths or tags.

```ject
let opts = [{name: "tag", short: "t", kind: "multi", default: ["local"]}]
let selected = cli.parse(["-t=work", "--tag", "today"], opts)
assert(selected.options.tag == ["work", "today"])
```

A multi option defaults to `[]` unless given an array of strings. The
first occurrence replaces the default; later occurrences append in input
order, even when long and short forms are mixed. Other option kinds still
reject repeated occurrences.

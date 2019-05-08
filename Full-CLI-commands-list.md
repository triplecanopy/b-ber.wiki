# Full CLI commands list

The supported **b-ber** commands are:

| Command | Description |
|---|---|
| new | Create a new project |
| generate | Create a new chapter |
| serve | Preview a project in the browser |
| build | Build a project |
| deploy | Deploy a project remotely |
| theme | Manage a project's theme |

A reference can be printed out at any time by running

```
$ bber -h
```

More information can be found about a specific command by running

```
$ bber <command> -h
```

## Logging output

b-ber supports flags to change the verbosity of output during build. These can be set with the `log-level` flag, from `0` (quiet) to `4` (verbose).

```
$ bber build epub --log-level=0 # quiet
$ bber build epub --log-level=1 # error
$ bber build epub --log-level=2 # warn
$ bber build epub --log-level=3 # info
$ bber build epub --log-level=4 # verbose
```

b-ber also accepts some common aliases.

```
$ bber build epub --verbose # same as --log-level=4
$ bber build epub --quiet # same as --log-level=0
```

A summary can be printed out at the end of the build process by using the `summarize` flag. The summary contains information about the build time, metadata, and pagination.

```
$ bber build epub --summarize
```

Flags can also be used in combination with one another.

```
$ bber build epub --summarize --quiet
```

## Build flags

To build a project's output directory and omit compiliation, pass the `--no-compile` flag

```
$ bber build epub --no-compile
```

## Under development

As b-ber is still in active development, some commands are not fully implemented or can't be run directly from the CLI, e.g., they depend on prior sequence of commands which are called internally.


::: chapter:bber-cli

# B-ber Command Line

Generally, making a book will only really consist of the `create`, `generate`, and `build` commands. For more granular control, it's possible to run helper commands from the CLI.

## Logging Output

`b-ber` supports flags to change the verbosity of output during build.  

These can be set with the `log-level` flag, from `0` (quiet) to `4` (verbose).

```console
$ bber build --epub --log-level=0 # quiet
$ bber build --epub --log-level=1 # error
$ bber build --epub --log-level=2 # warn
$ bber build --epub --log-level=3 # info (default)
$ bber build --epub --log-level=4 # verbose
```

`b-ber` also accepts some common aliases.

```console
$ bber build --epub --verbose # same as --log-level=4
$ bber build --epub --quiet # same as --log-level=0
```

A summary can be printed out at the end of the build process by using the `summarize` flag. The summary contains information about the build time, metadata, and pagination.

```console
$ bber build --epub --summarize
```

Flags can also be used in combination with one another.

```console
$ bber build --epub --summarize --quiet
```


## Under Development

As `b-ber` is still in active development, some commands are not fully implemented, or are, but can not be run directly from the CLI (e.g., they depend on prior sequence of commands which are called internally).

As of June 9th, 2017, the following commands **cannot** be invoked directly from the command line:

- `editor` (Due to issues with the editor not shutting down properly)
- `publish` (Incomplete. See [`src/bber-output/publish.es6`](https://github.com/triplecanopy/b-ber-creator/blob/master/src/bber-output/publish.es6) for details)
- `serve` (Depends on `site` task)
- `site` (Incomplete due to questions about `bber-reader` integration)

The following commands can be called from the CLI, but require arguments to function properly. Enter `$ bber <command> --help` for details.

- `clean`
- `copy`
- `create`
- `generate`
- `create`
- `inject`
- `footnotes`
- `opf`
- `pdf`
- `render`
- `scripts`
- `sass`
- `theme`
- `watch`
- `xml`

## Complete Command List

- `build`
- `clean`
- `copy`
- `container`
- `cover`
- `generate`
- `init`
- `inject`
- `opf`
- `pdf`
- `footnotes`
- `publish`
- `render`
- `scripts`
- `sass`
- `serve`
- `site`
- `theme`
- `watch`
- `xml`
- `create`

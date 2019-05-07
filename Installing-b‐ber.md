# Installing b-ber

These instructions are for installing **b-ber** via [npm](https://www.npmjs.com/). For instructions on how to install **b-ber** for development, please see [here](https://github.com/triplecanopy/b-ber/wiki/Installing-b%E2%80%90ber-for-Development).

1. Remove any existing **b-ber** installations.

```
$ npm rm -g @canopycanopycanopy/b-ber-cli \
            @canopycanopycanopy/b-ber-grammar \
            @canopycanopycanopy/b-ber-lib \
            @canopycanopycanopy/b-ber-logger \
            @canopycanopycanopy/b-ber-reader \
            @canopycanopycanopy/b-ber-resources \
            @canopycanopycanopy/b-ber-shapes \
            @canopycanopycanopy/b-ber-tasks \
            @canopycanopycanopy/b-ber-templates \
            @canopycanopycanopy/b-ber-themes
```

2. Install the latest **b-ber** packages. For testing out new features, it may be necessary to install `canary` versions. This can be done by replacing `@latest` with `@canary` before executing the commands.

```
$ npm i -g @canopycanopycanopy/b-ber-cli@latest \
           @canopycanopycanopy/b-ber-grammar@latest \
           @canopycanopycanopy/b-ber-lib@latest \
           @canopycanopycanopy/b-ber-logger@latest \
           @canopycanopycanopy/b-ber-reader@latest \
           @canopycanopycanopy/b-ber-resources@latest \
           @canopycanopycanopy/b-ber-shapes@latest \
           @canopycanopycanopy/b-ber-tasks@latest \
           @canopycanopycanopy/b-ber-templates@latest \
           @canopycanopycanopy/b-ber-themes@latest
```

3. Test that `bber` is available on the command line.

```
$ bber
```

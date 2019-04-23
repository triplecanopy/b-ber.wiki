## Installing `b-ber` TEST

1. Remove any existing `b-ber`s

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

2. Install the latest `b-ber`. For testing out new features, it may be necessary to install `canary` versions. Do so by replacing `@latest` with `@canary` below.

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

3. Test that `bber` is available on the command line

```
$ bber
```

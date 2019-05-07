# Building Your Project

To output a project use the `build` command. Detailed information on each format can be found in [Output Formats](/triplecanopy/b-ber/wiki/output-formats).

## All formats

The following command will build an EPUB 3.0, Mobi, PDF, Web, Reader, and XML.

```sh
$ bber build
```

## EPUB 3.0

```sh
$ bber build epub
```

## Reader

```sh
$ bber build reader
```

## Mobi

This creates a Mobi file using Calibre's `ebook-convert` tool. The `ebook-convert` command must be available in the console. Once Calibre is installed, linking can either be done in Calibre's settings, or by symlinking the `ebook-convert` command in the console. Find out more about installing the Calibre CLI [here](https://github.com/triplecanopy/b-ber/wiki/getting-started#dependencies). The Mobi file is created using Calibre's `--mobi-file-type=both` flag, so it contains both the Mobi 7 and KF8 formats.

```sh
$ bber build mobi
```

## PDF

```sh
$ bber build pdf
```

## Web

```sh
$ bber build web
```

## XML

```sh
$ bber xml
```

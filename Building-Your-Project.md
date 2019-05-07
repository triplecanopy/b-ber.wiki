# Building Your Project

To output a project to various formats, you will use the `build` command.

## All formats

The following command will build an EPUB 3.0, Mobi, PDF, Web, Reader, and XML. More information about the output formats can be found in [Output Formats](/triplecanopy/b-ber/wiki/output-formats).

```sh
$ bber build
```

## EPUB 3.0

This will create an Epub 3.0 file, and validate the book with the latest version of [Epubcheck](https://github.com/w3c/epubcheck). Epubcheck is bundled with the core **b-ber** library, so does not need to be installed separately.

```sh
$ bber build epub
```

## Reader

This creates a deployment-ready website that renders content in a horizontally scrolling reading application.

```sh
$ bber build reader
```

## Mobi

This creates a Mobi file using Calibre's `ebook-convert` tool. The `ebook-convert` command must be available in the console. Once calibre is installed, linking can either be done in calibre's settings, or by symlinking the `ebook-convert` command in the console. Find out more about installing the Calibre CLI [here](https://github.com/triplecanopy/b-ber/wiki/getting-started#dependencies)

The Mobi file is created using calibre's `--mobi-file-type=both` flag, so it contains both the Mobi 7 and KF8 formats.

```sh
$ bber build mobi
```

## PDF

This creates a PDF file using PhantomJS, which comes bundled with **b-ber**.

```sh
$ bber build pdf
```

## Web

This creates a deployment-ready vertically scrolling website. **b-ber** creates an additional `index.html` file as an entry point to the publication and inserts the navigation and some base styles into each XHTML page.

```sh
$ bber build web
```

## XML

This creates an Adobe InDesign optimized XML file. The `xml` command will create a new `project-epub` directory with the compiled contents, and then create an `Export-<timestamp>.xml` file in the project's root directory.

**b-ber** removes any HTML that will cause issues during import to Adobe Indesign, and inserts `pagebreak` XML elements into the document where they occur in the original flow of the project.

```sh
$ bber xml
```

# Publishing Your Project

To output a project to various formats, you will use the `build` command.

## All formats

The following command will build an EPUB 3.0, Mobi, and PDF file. It will also create a `project-web` folder with a deployment-ready site, and a `project-sample` folder that contains an unzipped Epub based on the contents of the `sample.yml` file.

```sh
$ bber build
```

## EPUB 3.0

This will build an Epub 3.0 file, and validate the book with the latest version of Epubcheck. Epubcheck is bundled with the core `b-ber` library, so does not need to be installed separately.

```sh
$ bber build --epub
```

## Mobi

This creates a Mobi file using [calibre](https://calibre-ebook.com/)'s `ebook-convert` tool. *calibre must be installed separately*, and the `ebook-convert` command must be available in the console. Once calibre is installed, linking can either be done in calibre's settings, or by symlinking the `ebook-convert` command in the console.

The Mobi file is created using calibre's `--mobi-file-type=both` flag, so it contains both the Mobi 7 and KF8 formats.

```sh
$ bber build --mobi
```

## PDF

Generate a PDF file with the following. The PDF is created using PhantomJS, which comes bundled with `b-ber`.

```sh
$ bber build --pdf
```

## WEB

Create a deployment-ready site. `b-ber` creates an additional `index.html` file as an entry point to the publication, and inserts the navigation and some base styles into each XHTML page.

```sh
$ bber build --web
```

## XML/IDML

An Adobe InDesign-optimized XML file can be generated using the `xml` command. The `xml` command will create a new `project-epub` directory with the compiled contents, and then create an `Export-<timestamp>.xml` file in the project's root directory.

`b-ber` removes any HTML that will cuase issues during import to Indesign, and inserts `pagebreak` XML elements into the document where they occur in the original flow of the publication.

```sh
$ bber xml
```

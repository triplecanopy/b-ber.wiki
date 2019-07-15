# Output formats

## EPUB
The EPUB build produces an [EPUB 3.0](http://idpf.org/epub/30) file that is validated with the latest version of [Epubcheck](https://github.com/w3c/epubcheck). Epubcheck is bundled with the core b-ber library, so does not need to be installed separately.

## Reader
The Reader build is a deployment-ready website that renders content in a horizontally scrolling reading application.

## Mobi
The Mobi build produces a file with the extension `.mobi`. The Mobi file is a bundle that contains both the Mobi 7 and KF8 formats, which can be read by both older and newer Amazon devices.

## PDF
The PDF build produces a PDF file that is created using PhantomJS, which comes bundled with b-ber.

## Web
The Web build produces a deployment-ready vertically scrolling website. b-ber creates an additional `index.html` file as an entry point to the project and inserts the navigation and some base styles into each XHTML page.

## XML/IDML
The XML build produces an Adobe InDesign optimized XML file. The `xml` command will create a new `project-epub` directory with the compiled contents, and then creates an `Export-<timestamp>.xml` file in the project's root directory. b-ber removes any HTML that will cause issues during import to Adobe InDesign, and inserts `pagebreak` XML elements into the document where they occur in the original flow of the project.

# Build Errors

Errors will either be thrown by **b-ber**, or by third-party tools such as [Epubcheck](https://github.com/triplecanopy/b-ber/wiki/Epub-Validation) when creating an EPUB, or `ebook-convert` when creating a Mobi file.

## b-ber Errors

**b-ber** will notify the user that an error was encountered, along with the line number in the Markdown, and a description of what went wrong. The following tells us that we have a duplicate `id` for our directive in `project-name-chapter-01.md` at line 14.

```
$ bber build epub

b-ber ERR! Duplicate id attribute project-name_chapter-one. id must be unique at project-name-chapter-01.md:14

```

## EPUBcheck Errors

EPUBcheck errors will include the name of the file where the error was encountered, the line number where the error was encountered in parenthesis, and a description of what went wrong:

```
$ bber build epub

Validating against EpubCheck 4.0.2
Messages: 0 fatal / 1 errors

epubcheck completed

Command failed: java -jar epubcheck.jar -e 123456789.epub
ERROR(RSC-007): 123456789.epub/OPS/text/project-name-colophon.xhtml(31,101): Referenced resource 'OPS/images/b-ber-logo.png' could not be found in the EPUB.

Check finished with errors
```


## `ebook-convert` Errors

If `ebook-convert` throws errors, it's likely due to an improperly installed version of Calibre, or un-linked/improperly linked version of Calibre's `ebook-convert`. Ensure that Calibre is [installed](/triplecanopy/b-ber/wiki/getting-started#dependencies) and the `ebook-convert` command is available in the console:

```
$ ebook-convert

Usage: ebook-convert input_file output_file [options]
```

If you receive `command not found` after running `ebook-convert`

1. Ensure calibre is installed;
1. Ensure the command line tools are installed either by: 
    * Selecting Calibre > Misc > Install Command Line Tool in the calibre app, or
    * If you're using macOS, by creating a symlink to calibre's `ebook-convert` with the following: 

```
$ ln -s /Applications/calibre.app/Contents/MacOS/ebook-convert /usr/local/bin
```

# Build Errors

Errors will either be thrown by **b-ber**, or by third-party tools such as [Epubcheck](https://github.com/triplecanopy/b-ber/wiki/Epub-Validation) when creating an EPUB, or `ebook-convert` when creating a Mobi file.

## b-ber Errors

**b-ber** will notify the user that an error was encountered, along with the line number in the Markdown, and a description of what went wrong. The following tells us that we've omitted an `id` for our directive in `project-name-chapter-01.md` at line 8.

```console
$ bber build epub

    ...
    
    Starting [render]
    Using [bber-output/render]

    ERROR  Missing [id] attribute for directive at project-name-chapter-01.md:8

```

## EPUBcheck Errors

EPUBcheck errors will include the name of the file where the error was encountered, the line number where the error was encountered in parenthesis, and a description of what went wrong:

```console
$ bber build epub

    ...

    Validating against EpubCheck 4.0.2
    Messages: 0 fatal / 2 errors

    epubcheck completed

    Command failed: java -jar /Users/maxwellsimmer/Sites/ccc/b-ber/packages/b-ber-create/node_modules/epub-zipper/vendor/epubcheck.jar -e 2017-10-20T18-59-51.172Z.epub
    ERROR(RSC-007): 2017-10-20T18-59-51.172Z.epub/OPS/text/project-name-chapter-01.xhtml(15,165): Referenced resource 'OPS/text/broken-link' could not be found in the EPUB.
    ERROR(RSC-007): 2017-10-20T18-59-51.172Z.epub/OPS/text/project-name_colophon.xhtml(31,101): Referenced resource 'OPS/images/b-ber-logo.png' could not be found in the EPUB.
```


## `ebook-convert` Errors

If `ebook-convert` throws errors, it's likely due to an improperly installed version of Calibre, or un-linked/improperly linked version of Calibre's `ebook-convert`. Ensure that Calibre is [installed](/triplecanopy/b-ber/wiki/getting-started#dependencies) and the `ebook-convert` command is available in the console:

```console
$ ebook-convert # Should produce the following output

    Usage: ebook-convert input_file output_file [options]

    Convert an e-book from one format to another.

    ...

```

If you receive `command not found` after running `ebook-convert`

1. Ensure calibre is installed;
1. Ensure the command line tools are installed either by: 
    * Selecting Calibre > Misc > Install Command Line Tool in the calibre app, or
    * If you're using macOS, by creating a symlink to calibre's `ebook-convert` with the following: 

```console
$ ln -s /Applications/calibre.app/Contents/MacOS/ebook-convert /usr/local/bin
```

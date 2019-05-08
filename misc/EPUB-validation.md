# EPUB validation

After building an EPUB with `bber build epub`, **b-ber** will run the compiled EPUB through the [EPUBcheck validator](https://github.com/IDPF/epubcheck).

EPUBcheck is an open source tool developed by the [International Digital Publishing Forum (IDPF)](http://idpf.org/) that is used to ensure the quality of EPUB files. Third party vendors will almost always require that any EPUB files submitted to them pass EPUBcheck without errors.

Detailed information about how EPUBcheck works can be found [here](https://github.com/IDPF/epubcheck/wiki/Process).

Error messages have been made much clearer since the early EPUBcheck 1.x versions, but it's good to know that every error message is preceded by the resource name and the line number where the error occurred.

See more about errors [here](/triplecanopy/b-ber/wiki/Build-Errors).

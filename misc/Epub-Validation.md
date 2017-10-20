# Epub-Validation

After building an Epub with `bber build --epub`, **b-ber** will run the compiled Epub through the [Epubcheck validator](https://github.com/IDPF/epubcheck).

Epubcheck is an open source tool developed by the [International Digital Publishing Forum (IDPF)](http://idpf.org/) that's used to ensure the quality of Epub files. Third party vendors will almost always require that any Epub files submitted to them pass Epubcheck without errors.

Detailed information about how Epubcheck works can be found [here](https://github.com/IDPF/epubcheck/wiki/Process).

Error messages have been made much clearer since the early Epubcheck 1.x versions, but it's good to know that every error message is preceded by the resource name and the line number where the error occured.

See more about errors [here](/triplecanopy/b-ber/wiki/Build-Errors).
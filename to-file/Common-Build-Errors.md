
::: chapter:build-errors

# Common Build Errors

## Epub

```
$ yarn start -- build --epub

Item id 'toc.ncx' was not found in the manifest.
Error while parsing file 'Exactly one manifest item must declare the 'nav' property (number of 'nav' items: 0).'.
Error while parsing file 'spine element toc attribute must reference the NCX manifest item (referenced media type was '')'.
```

__Resolution__:

The `toc.ncx` is malformed. There will be more informative errors below these in the console.

```
$ yarn start -- build --epub

Found a reference to a resource that is not a spine item.
```

or

```
$ yarn start -- build --epub

Error while parsing file 'element "spine" incomplete; missing required element "itemref"'.
Error while parsing file 'element "guide" incomplete; missing required element "reference"'.
Error while parsing file 'element "navMap" incomplete; missing required element "navPoint"'.
```

__Resolution__:

Check that all the files aren't just listed under `nonLinear` in the `epub.yml`

## Mobi

```
$ yarn start -- build --mobi

{ Error: Command failed: ebook-convert /OPS/content.opf "/2017-05-31T15-06-25.852Z.mobi" --mobi-file-type=both --disable-font-rescaling --no-inline-toc
Python function terminated unexpectedly: Spine is empty
```

__Resolution__:

Check that all the files aren't just listed under `nonLinear` in the `epub.yml`

::: exit:build-errors

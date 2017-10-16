# Cover Image

A `cover.xhtml` file is created by **b-ber** and added to the output folder (`book-epub`, `book-mobi`, etc.) during build.  An entry for the cover image page is also added to the `<type>.yml` file so that it appears in the book's flow.

If there is no cover image specified, one will be generated automatically. To add a new cover image,

1. Add the cover image any image format to the `_book/_images` folder
2. Update `_book/metadata.yml` with the new cover entry:

```yaml
-
  term: cover
  value: my-new-cover.jpg
```

See [here](/triplecanopy/b-ber/wiki/Image-Formatting-Guidelines) for cover image formatting guidelines.
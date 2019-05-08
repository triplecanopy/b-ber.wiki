# Adding a cover image

A `cover.xhtml` file is created by b-ber and added to the output folder (`project-<type>`) during the build.  An entry for the cover image page is also added to the `<type>.yml` file so that it appears in the project's flow.

If there is no cover image specified, one will be generated automatically.

To add a new cover image:

1. Add the cover image any image format to the `_project/_images` folder;
2. Update `_project/metadata.yml` with the new cover entry:

```yaml
-
  term: cover
  value: my-new-cover.jpg
```

See the [Image-Formatting-Guidelines](/triplecanopy/b-ber/wiki/Image-Formatting-Guidelines) for cover image guidelines.

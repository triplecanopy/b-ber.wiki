# FAQ

TK this could be fleshed out a lot. 

## The cover isn't showing up in iBooks

Make sure you've added a cover image as outlined [here](https://github.com/triplecanopy/b-ber-creator/wiki/Adding-a-Cover-Image).

If that checks out, make sure that the entry for the cover image in `_book/metadata.yml` does not contain spaces, colons, or start with a number:

```yaml
-
  term: cover
  value: my great cover.jpg # bad
```

```yaml
-
  term: cover
  value: My-Great-Cover.jpg # good
```


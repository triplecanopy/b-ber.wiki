# Publisher's logo directive

The `publishers-logo` directive is designed to be used in the [colophon](https://github.com/triplecanopy/b-ber/blob/master/demos/basic/_project/_markdown/project-name-colophon.md).

## Input
```
::: logo:publishers-logo source:default-publishers-logo.jpg alt:"My Logo"
```

## Output

```html
<figure id="publishers-logo" class="logo">
  <img style="width:120px;" src="../images/default-publishers-logo.png" alt="default-publishers-logo.png" />
</figure>
```

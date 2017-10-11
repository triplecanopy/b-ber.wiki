::: chapter:adding-images

# Adding Images

Images must be added to the `_book/_images` directory, and referenced in the Markdown files using CommonMark syntax.

#### Input

```md
![My Image](../images/my-image.jpg)
```

#### Output

```html
<p>
  <img src="../images/my-image.jpg" alt="My Image" />
</p>
```

::: exit:adding-images

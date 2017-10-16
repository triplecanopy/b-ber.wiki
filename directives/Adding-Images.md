# Adding Images

If you don't wish to use the `figure` or `figure-inline` directive, you can use the default Markdown syntax. Images must be added to the `_book/_images` directory.

## Input

```md
![My Image](../images/my-image.jpg)
```

## Output

```html
<p>
  <img src="../images/my-image.jpg" alt="My Image" />
</p>
```


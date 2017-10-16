# Figures & Images

## Figures

In addition to the CommonMark Markdown syntax for adding image elements, **b-ber** uses a directive to include a Figures section.

#### Input

```md
::: figure:foo source:my-image.jpg
```

#### Output

```html
<div class="portrait figure-sm">
  <figure id="ref_foo">
    <a href="figure-1001.xhtml#_foo">
      <img src="../images/my-image.jpg" alt="my-image.jpg"/>
    </a>
  </figure>
</div>
```

Since **b-ber** found a `figure` directive, it will create a Figures.xhtml, and a separate figure-0000.xhtml page for the full-size image as well. Read more about using the `figure` directive here **_TK: link_**

## Adding Images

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


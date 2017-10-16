# Figures & Images

## Figures

## `figure` Directive

The `figure` directive will create new XHTML pages for each of the figures encountered in the Markdown, and add these new pages to the `<type>.yml` files automatically during build.

## Without Caption

### Input
```
::: figure:figure-ID source:figure.jpg alt:"My Image"
```

## With Caption

### Input
```
::: figure:figure-ID source:figure.jpg alt:"My Image"
:: Figure Caption
::
```

### Output (Inline)
```html
<div class="landscape figure-sm">
  <figure id="figure-ID">
    <a href="loi-1001.xhtml#_figure-ID">
      <img src="../images/figure.jpg" alt="My Image" />
    </a>
  </figure>
</div>
```

### Output (Figures Page)
```html
<div class="figure-lg">
  <figure id="figure-ID">
    <div class="img-wrap">
      <a href="001_chapter-one_figures.xhtml#ref_figure-ID">
        <img class="landscape" alt="My Image" src="../images/figure.jpg" style="max-width: 100%;"/>
      </a>
      <div class="figcaption" style="max-width: 100%;">
        <p class="small"><em>Figure Caption</em></p>
      </div>
    </div>
  </figure>
</div>
```

### `inline-figure` Directive

TK

### Including Images via Markdown

If you don't wish to use the `figure` or `inline-figure` directive, you can use the default Markdown syntax. Images must be added to the `_book/_images` directory.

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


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

### `figure-inline` Directive

The `figure-inline` will render a full-size image directly in the HTML without creating a link to the figures section of the publication.

#### Input

```md
::: figure-inline:figure-ID source:figure.jpg
```

#### Output

```html
<div class="figure__large figure__inline">
  <figure id="figure-ID">
    <div class="img-wrap" style="width: 70%; margin: 0 auto;">
      <img class="portrait" alt="figure.jpg" src="../images/figure.jpg" style="width: 100%; max-width: 100%; height: auto;" />
      <div class="figcaption" style="width: 100%; max-width: 100%; height: auto;">
        <p class="small"></p>
      </div>
    </div>
  </figure>
</div>
```

### Fullbleed Images (`b-ber-reader` only)

A fullbleed image (one that stretches the entire width and height of the screen) can be added by adding the `figure__fullbleed` class to the image. 

```
::: figure-inline:figure-ID source:figure.jpg classes:figure__fullbleed
```


### Including Images via Markdown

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


# Figure Directives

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

## `figure-inline` Directive

### Input

```md
::: figure-inline:figure-ID source:figure.jpg
```

### Output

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

::: chapter:figure-directive

# `figure` Directive

**Note**: The `figure` directive will create new XHTML pages for each of the figures encountered in the Markdown, and add these new pages to the `<type>.yml` files automatically during build.

### Without Caption

#### Input
```
::: image:foo source:foo.jpg alt:"My Image" classes:"foo bar baz"
```

### With Caption

#### Input
```
::: image:foo source:foo.jpg alt:"My Image" classes:"foo bar baz"
:: _foo bar_
::
```

#### Output (Inline)
```html
<div class="foo bar baz landscape figure-sm">
  <figure id="ref_foo">
    <a href="loi-1001.xhtml#_foo">
      <img src="../images/foo.jpg" alt="My Image" />
    </a>
  </figure>
</div>
```

#### Output (Figures Page)
```html
<div class="figure-lg">
  <figure id="_foo">
    <div class="img-wrap">
      <a href="001_chapter-one_figures.xhtml#ref_foo">
        <img class="landscape" alt="My Image" src="../images/foo.jpg" style="max-width: 100%;"/>
      </a>
      <div class="figcaption" style="max-width: 100%;">
        <p class="small"><em>foo bar</em></p>
      </div>
    </div>
  </figure>
</div>
```



::: exit:figure-directive

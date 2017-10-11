::: chapter:adding-figures

# Adding Figures

In addition to the CommonMark Markdown syntax for adding image elements, `b-ber` uses a directive to include a Figures section.

#### Input

```md
::: image:foo source:my-image.jpg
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

Since `b-ber` found a `figure` directive, it will create a Figures.xhtml, and a separate figure-0000.xhtml page for the full-size image as well. Read more about using the `figure` directive here **_TK: link_**

**_TK: some images/gif demonstrating the behaviour_**


::: exit:adding-figures

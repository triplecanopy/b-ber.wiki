# `pullquote` Directive

A `pullquote` directive can be used to easily insert excerpts with citations in the text. Note that the `pullquote`'s `citation` attribute accepts Markdown.

## Input
```md
::: pullquote:my-unique-id citation:"First Last, *Publication Source*"

Epigraph duis aute irure dolor in reprehenderit in voluptate.

::: exit:my-unique-id
```

## Output

```html
<section class="pullquote pullquote bodymatter chapter" epub:type="bodymatter chapter">

    <p>Epigraph duis aute irure dolor in reprehenderit in voluptate.</p>

    <cite>&#8212;&#160;First Last, <em>Publication Source</em></cite>

</section>
```

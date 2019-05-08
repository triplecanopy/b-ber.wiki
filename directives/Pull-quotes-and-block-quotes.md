# Pull quotes and block quotes

`pullquote` and `blockquote` directives can be used to easily insert excerpts with citations in the text. Please note that the `citation` attribute accepts Markdown.

## Block quotes

### Input
```md
::: blockquote:my-unique-id citation:"First Last, *Publication Source*"

Duis aute irure dolor in reprehenderit in voluptate.

::: exit:my-unique-id
```

### Output

```html
<section class=" blockquote">
    <p>Duis aute irure dolor in reprehenderit in voluptate.</p>
    <cite>&#8212;&#160;First Last, <em>Publication Source</em></cite>
</section>
```


## Pull quotes

### Input
```md
::: pullquote:my-unique-id citation:"First Last, *Publication Source*"

Duis aute irure dolor in reprehenderit in voluptate.

::: exit:my-unique-id
```

### Output

```html
<section class="pullquote  chapter" epub:type=" chapter">
    <p>Duis aute irure dolor in reprehenderit in voluptate.</p>
    <cite>&#8212;&#160;First Last, <em>Publication Source</em></cite>
</section>
```

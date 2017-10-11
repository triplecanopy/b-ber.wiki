::: chapter:pull-quote-directive

# `pull-quote` Directive

#### Input
```
::: pull-quote:foo citation:"Billy Corgan"

The world is a vampire.

::: exit:foo
```

#### Output
```html
<section class="pull-quote">
  <p>The world is a vampire.</p> <!-- This text is italicized using the `default` theme -->
  <cite>&#8212;&#160;Billy Corgan</cite>
</section>
```

::: exit:pull-quote-directive

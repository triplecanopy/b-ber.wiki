# `pull-quote` Directive

TK description of pull-quote directive.

## Input
```
::: pull-quote:ID citation:"Billy Corgan"

The world is a vampire.

::: exit:ID
```

## Output

TK shouldn't there be an ID?

```html
<section class="pull-quote">
  <p>The world is a vampire.</p> <!-- This text is italicized using the `default` theme -->
  <cite>&#8212;&#160;Billy Corgan</cite>
</section>
```

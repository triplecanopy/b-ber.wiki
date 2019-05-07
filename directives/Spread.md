# Spread

Content contained inside of a `spread` directive will stretch the width of the screen in the reader view, filling both columns and achieving a full-bleed effect.

**Note** A `spread` directive _must_ be enclosed in a section directive (e.g., `chapter`).

## Input

```md
::: chapter:spread-example

::: spread:spread-one

# Spread One

This text will span the both columns in the reader view.

::: exit:spread-one

::: exit:spread-example

```

## Output

```html
<section id="spread-example" epub:type="bodymatter chapter" class="bodymatter chapter">
    <div class="spread">
        <div class="spread__content">
            <h1>Spread One</h1>
            <p>This text will span the both columns in the reader view.</p>
        </div>
    </div>
</section>
```

# Authoring Content

## Markdown & Custom Directives

**b-ber** uses a combination of markdown and custom directives written in MarkdownIT. The custom directives are syntax extensions which output custom (X)HTML tags, as well as modify the contents of the elements within them.

The common syntax for these directives are:

```md
::: directive:unique-ID

Text goes here.

::: exit:unique-ID

```

These directives can be extended with titles, classes, and JS. The full list of directives can be found [here](http://link.com). The full explanation of their structure can be found here.

### Container Directives

The most common directive for authoring content is the container directives. A container directive wraps its content in an HTML `section` element.  This is useful for scoping CSS styles, and maintaining structural semantics throughout the document.  Container directives must always be closed with a corresponding `exit` directive.

Here is an example of the `chapter` directive:

#### Input
```md
::: chapter:chapter-one

# Chapter One

Some text goes here

::: exit:chapter-one
```

#### Output

```html
<section id="_chapter-one" epub:type="bodymatter chapter" class="bodymatter chapter">
  <h1>Chapter One</h1>
  <p>Some text goes here</p>
</section>
```

Container directives can also be nested. Here is an example of the `subchapter` directive:

#### Input
```md
::: chapter:chapter-one

# Chapter One

Outer element

::: subchapter:chapter-one-one

## Subchapter One

Inner element

::: exit:chapter-one-one

::: exit:chapter-one
```

#### Output

```html
<section id="_chapter-one" epub:type="bodymatter chapter" class="bodymatter chapter">
  <h1>Chapter One</h1>
  <p>Outer element</p>
  <section id="_chapter-one-one" epub:type="bodymatter chapter" class="bodymatter chapter">
    <h1>Subchapter One</h1>
    <p>Inner element</p>
  </section>
</section>
```

### Image Directives

#### Figures

TK

#### Figures (Inline)

TK

#### Default Markdown

#### Other Media

- Video
- Audio

### Miscellaneous Directives

- Pullquotes TK Link
- Dialogue TK Link
- Logo TK Link

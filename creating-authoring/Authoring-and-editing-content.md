# Authoring and editing content

b-ber projects are authored in [Markdown](https://en.wikipedia.org/wiki/Markdown), using a combination of the [CommonMark](https://commonmark.org/) syntax, along with a custom b-ber syntax extensions called "directives." b-ber *directives* are used to create more complex formatting and relationships in the HTML than is possible with Markdown alone.

The most common syntax for a b-ber directive is:

```md
::: directive:unique-ID

Text goes here.

::: exit:unique-ID
```

Directives can include attributes, which will commonly map to HTML attributes, such as titles or classes. The full list of directives can be found in the [All directives](/triplecanopy/b-ber/wiki/all-directives).

```md
::: directive:unique-ID title:"My Directive"

Text goes here.

::: exit:unique-ID
```

## Container directives

The most common directive for authoring content is the container directive. A container directive wraps its content in an HTML `section` element. This maintains structural semantics throughout the document and is useful for *scoping* CSS styles. Container directives must always be closed with a corresponding `exit` directive.

Here is an example of the `chapter` directive:

### Input (Markdown)
```md
::: chapter:chapter-one

# Chapter One Title

Text goes here.

::: exit:chapter-one
```

### Output (HTML)

```html
<section id="_chapter-one" epub:type="bodymatter chapter" class="bodymatter chapter">
  <h1>Chapter One Title</h1>
  <p>Text goes here.</p>
</section>
```

**Note**: b-ber automatically adds some HTML attributes the output such as classes and epub:types.

## Media directives

b-ber offers support for including images, videos, and audio. There are a number of options to chose from, but the default system uses a thumbnail that links to a figures section. The links and page order of the figures section are automatically generated. The reason we developed this system is to maintain design integrity throughout a project to avoid clipped images and strange formatting that can be introduced when a user modifies their viewing preferences.

### Figures

The `figure` directive will create new HTML pages for each of the figures encountered in the Markdown, and add these new pages to the `<type>.yml` files automatically during build. A `<type>.yml` file is the projects table of contents. b-ber will also detect the figure's dimensions and apply a corresponding class, such as `landscape`, `portrait`, `square`, `portrait-long`.

#### Without caption

##### Input (Markdown)
```
::: figure:figure-ID source:figure.jpg alt:"Figure Title"
```

#### With caption

##### Input (Markdown)
```
::: figure:figure-ID source:figure.jpg alt:"Figure Title"
:: Figure Caption.
::
```

#### Output (HTML: Inline thumbnail)
```html
<div class="landscape figure-sm">
  <figure id="figure-ID">
    <a href="loi-1001.xhtml#_figure-ID">
      <img src="../images/figure.jpg" alt="Figure Title" />
    </a>
  </figure>
</div>
```

##### Output (HTML: figures section)
```html
<div class="figure-lg">
  <figure id="figure-ID">
    <div class="img-wrap">
      <a href="001_chapter-one_figures.xhtml#ref_figure-ID">
        <img class="landscape" alt="Figure Title" src="../images/figure.jpg" style="max-width: 100%;"/>
      </a>
      <div class="figcaption" style="max-width: 100%;">
        <p class="small"><em>Figure Caption.</em></p>
      </div>
    </div>
  </figure>
</div>
```


### Inline Figures
Inline figures display an image in the flow of the project on its own page or column.

#### Input (Markdown)

```md
::: figure-inline:figure-ID source:figure.jpg
```

#### Output (HTML)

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
## Other directives

* [All Directives](/triplecanopy/b-ber/wiki/all-directives)
 * Text
   * [Pull Quotes and Blockquotes](/triplecanopy/b-ber/wiki/Pull-Quotes-and-Block-Quotes)
   * [Dialogue ](/triplecanopy/b-ber/wiki/Dialogue)
   * [Footnotes](/triplecanopy/b-ber/wiki/Footnotes)
 * Media
   * [Video](/triplecanopy/b-ber/wiki/Video)
   * [Audio](/triplecanopy/b-ber/wiki/Audio)
   * [Gallery](/triplecanopy/b-ber/wiki/Gallery)
* Misc
   * [Spread](/triplecanopy/b-ber/wiki/Spread)
   * [Publisher's Logo](/triplecanopy/b-ber/wiki/Publisher's-Logo-Directive)


::: chapter:adding-footnotes

# Footnotes

Footnotes should be placed at the end of the markdown file. During build, b-ber collects the notes and put them all in a `notes.xhtml` file and links them appropriately.

**Markdown (Input)**

```md
<!-- chapter-one.md -->
Here is some text[^1]. Here is some more text[^2].

[^1]: Here is the text for footnote one.
[^2]: Here is the text for footnote two.
```

**XHTML (Output)**
```html
<!-- chapter-one.xhtml -->
<p>Here is some text<sup><a epub:type="noteref" href="notes.xhtml#fn1" id="fnref1">1</a></sup>. Here is some more text<sup><a epub:type="noteref" href="notes.xhtml#fn2" id="fnref2">2</a></sup>

<!-- notes.xhtml -->
<ol class="footnotes">
<li>Here is the text for footnote one.<a href="chapter-one.xhtml#fnref1">↩</li>
<li>Here is the text for footnote two.<a href="chapter-one.xhtml#fnref2">↩</li>
</ol>
```

## Details

### Terms

Given the following markdown document,

```
This is a[^1] sentence

[^1]: ibid
```

- in `This is a[^1] sentence`, `[^1]` is the **reference**
- in `[^1]: ibid`, `[^1]:` is the **footnote**

### Rules

- **footnotes** must be in the same document as their **references**

### Behaviour

1. a "notes.xhtml" page is automatically generated when running `bber build`
2. all **footnotes** will appear in "notes.xhtml" under the chapter heading where their **references** appear
3. all **footnotes** in "notes.xhtml" will have a link back to their **references**. `bber build` does this automatically
4. "notes.xhtml" will be given the attribute `linear=no` in the `content.opf`, so that it is hidden from the regular flow of an epub
5. "notes.xhtml" will appear in the regular flow of a mobi, since mobi does not support `linear=no`)
6. clicking on a **reference** in a mobi file, or an epub file using iBooks, will open a small modal window with the **footnote**
7. "notes.xhtml" should **not** appear in the TOC

<!-- bug -->

::: exit:adding-footnotes

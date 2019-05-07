# Footnotes

Footnotes should be placed at the end of the markdown file where the footnote needs to be included. During build, **b-ber** collects the notes and put them in a `notes.xhtml` file and links them appropriately.

## Markdown (Input)

```md
<!-- chapter-one.md -->
Here is some text.[^1] Here is some more text.[^2]

[^1]: Here is the text for footnote one.
[^2]: Here is the text for footnote two.
```

## HTML (Output)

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

- **Footnotes** must be in the same document as their **references**.

### Behaviour

1. A `notes.xhtml` page is automatically generated when running `bber build`.
2. All **footnotes** will appear in "notes.xhtml" under the chapter heading where their **references** appear.
3. All **footnotes** in `notes.xhtml` will have a link back to their **references**. `bber build` does this automatically.
4. `notes.xhtml` will be given the attribute `linear=no` in the `content.opf`, so that it is hidden from the regular flow of an EPUB. Please note: `notes.xhtml` will appear in the regular flow of the Mobi, since Mobi does not support `linear=no`.
5. Clicking on a **reference** in a Mobi file, or an EPUB file if this behavior is supported in the reading software, will open a small modal window with the **footnote**.
7. `notes.xhtml` should **not** appear in the TOC.


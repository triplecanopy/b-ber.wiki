# All directives

b-ber extends Markdown with custom directives that are based off the [EPUB 3 Structural Semantics Vocabulary](https://idpf.github.io/epub-vocabs/structure/). We selected a sub-set of terms from that vocabulary that allow for a rich markup language that is still easily readable to writers and editors, but that contain the majority of structural elements required for a published work. In addition to the directives based off the EPUB 3 Semantic Vocabulary, and following the same principles of readability, we developed an additional set of directives for handling different media layouts and interactive paradigms.

***
* [`halftitlepage`](#halftitlepage)
* [`titlepage`](#titlepage)
* [`dedication`](#dedication)
* [`foreword`](#foreword)
* [`preface`](#preface)
* [`acknowledgments`](#acknowledgments)
* [`introduction`](#introduction)
* [`prologue`](#prologue)
* [`chapter`](#chapter)
* [`subchapter`](#subchapter)
* [`epilogue`](#epilogue)
* [`afterword`](#afterword)
* [`conclusion`](#conclusion)
* [`loi`](#loi)
* [`appendix`](#appendix)
* [`seriespage`](#seriespage)
* [`credits`](#credits)
* [`contributors`](#contributors)
* [`colophon`](#colophon)
* [`volume`](#volume)
* [`part`](#part)
* [`dialogue`](#dialogue)
* [`figure`](#figure)
* [`figure-inline`](#figure-inline)
* [`audio`](#audio)
* [`audio-inline`](#audio-inline)
* [`video`](#video)
* [`video-inline`](#video-inline)
* [`logo`](#logo)

***

## `halftitlepage`

### Required Attributes

* `id`


### Optional Attributes

* `title`
* `classes`
* `pagebreak`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>false</code></td>
</tr>
</table>

### Syntax

```md
::: halftitlepage:my-unique-id-210511469548734

Here is some *rendered* Markdown

::: exit:my-unique-id-210511469548734
```

### Output

```html
<section id="_my-unique-id-210511469548734" epub:type="frontmatter halftitlepage" class="frontmatter halftitlepage">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```








## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: halftitlepage:my-unique-id-3806910164518198 title:"foo"


Here is some *rendered* Markdown

::: exit:my-unique-id-3806910164518198
```

##### HTML

```html
<section id="_my-unique-id-3806910164518198" title="foo" epub:type="frontmatter halftitlepage" class="frontmatter halftitlepage">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `classes`

<details>

##### Markdown

```md
::: halftitlepage:my-unique-id-26168743950982765 classes:"foo bar baz"


Here is some *rendered* Markdown

::: exit:my-unique-id-26168743950982765
```

##### HTML

```html
<section id="_my-unique-id-26168743950982765" class="foo bar baz frontmatter halftitlepage" epub:type="frontmatter halftitlepage">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: halftitlepage:my-unique-id-210511469548734 pagebreak:after


Here is some *rendered* Markdown

::: exit:my-unique-id-210511469548734
```

##### HTML

```html
<section id="_my-unique-id-210511469548734" style="page-break-after:always;" epub:type="frontmatter halftitlepage" class="frontmatter halftitlepage">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>






## `titlepage`

### Required Attributes

* `id`


### Optional Attributes

* `title`
* `classes`
* `pagebreak`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>false</code></td>
</tr>
</table>

### Syntax

```md
::: titlepage:my-unique-id-17718491014489746

Here is some *rendered* Markdown

::: exit:my-unique-id-17718491014489746
```

### Output

```html
<section id="_my-unique-id-17718491014489746" epub:type="frontmatter titlepage" class="frontmatter titlepage">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```








## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: titlepage:my-unique-id-25358833410849546 title:"foo"


Here is some *rendered* Markdown

::: exit:my-unique-id-25358833410849546
```

##### HTML

```html
<section id="_my-unique-id-25358833410849546" title="foo" epub:type="frontmatter titlepage" class="frontmatter titlepage">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `classes`

<details>

##### Markdown

```md
::: titlepage:my-unique-id-061435340711297304 classes:"foo bar baz"


Here is some *rendered* Markdown

::: exit:my-unique-id-061435340711297304
```

##### HTML

```html
<section id="_my-unique-id-061435340711297304" class="foo bar baz frontmatter titlepage" epub:type="frontmatter titlepage">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: titlepage:my-unique-id-17718491014489746 pagebreak:after


Here is some *rendered* Markdown

::: exit:my-unique-id-17718491014489746
```

##### HTML

```html
<section id="_my-unique-id-17718491014489746" style="page-break-after:always;" epub:type="frontmatter titlepage" class="frontmatter titlepage">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>






## `dedication`

### Required Attributes

* `id`


### Optional Attributes

* `title`
* `classes`
* `pagebreak`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>false</code></td>
</tr>
</table>

### Syntax

```md
::: dedication:my-unique-id-3665593025588276

Here is some *rendered* Markdown

::: exit:my-unique-id-3665593025588276
```

### Output

```html
<section id="_my-unique-id-3665593025588276" epub:type="frontmatter dedication" class="frontmatter dedication">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```








## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: dedication:my-unique-id-27727650018541095 title:"foo"


Here is some *rendered* Markdown

::: exit:my-unique-id-27727650018541095
```

##### HTML

```html
<section id="_my-unique-id-27727650018541095" title="foo" epub:type="frontmatter dedication" class="frontmatter dedication">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `classes`

<details>

##### Markdown

```md
::: dedication:my-unique-id-7181967021089528 classes:"foo bar baz"


Here is some *rendered* Markdown

::: exit:my-unique-id-7181967021089528
```

##### HTML

```html
<section id="_my-unique-id-7181967021089528" class="foo bar baz frontmatter dedication" epub:type="frontmatter dedication">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: dedication:my-unique-id-3665593025588276 pagebreak:after


Here is some *rendered* Markdown

::: exit:my-unique-id-3665593025588276
```

##### HTML

```html
<section id="_my-unique-id-3665593025588276" style="page-break-after:always;" epub:type="frontmatter dedication" class="frontmatter dedication">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>






## `foreword`

### Required Attributes

* `id`


### Optional Attributes

* `title`
* `classes`
* `pagebreak`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>false</code></td>
</tr>
</table>

### Syntax

```md
::: foreword:my-unique-id-8981130242288851

Here is some *rendered* Markdown

::: exit:my-unique-id-8981130242288851
```

### Output

```html
<section id="_my-unique-id-8981130242288851" epub:type="frontmatter foreword" class="frontmatter foreword">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```








## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: foreword:my-unique-id-97088862079305 title:"foo"


Here is some *rendered* Markdown

::: exit:my-unique-id-97088862079305
```

##### HTML

```html
<section id="_my-unique-id-97088862079305" title="foo" epub:type="frontmatter foreword" class="frontmatter foreword">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `classes`

<details>

##### Markdown

```md
::: foreword:my-unique-id-9499898822279869 classes:"foo bar baz"


Here is some *rendered* Markdown

::: exit:my-unique-id-9499898822279869
```

##### HTML

```html
<section id="_my-unique-id-9499898822279869" class="foo bar baz frontmatter foreword" epub:type="frontmatter foreword">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: foreword:my-unique-id-8981130242288851 pagebreak:after


Here is some *rendered* Markdown

::: exit:my-unique-id-8981130242288851
```

##### HTML

```html
<section id="_my-unique-id-8981130242288851" style="page-break-after:always;" epub:type="frontmatter foreword" class="frontmatter foreword">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>






## `preface`

### Required Attributes

* `id`


### Optional Attributes

* `title`
* `classes`
* `pagebreak`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>false</code></td>
</tr>
</table>

### Syntax

```md
::: preface:my-unique-id-5304910543614934

Here is some *rendered* Markdown

::: exit:my-unique-id-5304910543614934
```

### Output

```html
<section id="_my-unique-id-5304910543614934" epub:type="frontmatter preface" class="frontmatter preface">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```








## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: preface:my-unique-id-695810359621237 title:"foo"


Here is some *rendered* Markdown

::: exit:my-unique-id-695810359621237
```

##### HTML

```html
<section id="_my-unique-id-695810359621237" title="foo" epub:type="frontmatter preface" class="frontmatter preface">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `classes`

<details>

##### Markdown

```md
::: preface:my-unique-id-6185284921013909 classes:"foo bar baz"


Here is some *rendered* Markdown

::: exit:my-unique-id-6185284921013909
```

##### HTML

```html
<section id="_my-unique-id-6185284921013909" class="foo bar baz frontmatter preface" epub:type="frontmatter preface">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: preface:my-unique-id-5304910543614934 pagebreak:after


Here is some *rendered* Markdown

::: exit:my-unique-id-5304910543614934
```

##### HTML

```html
<section id="_my-unique-id-5304910543614934" style="page-break-after:always;" epub:type="frontmatter preface" class="frontmatter preface">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>






## `acknowledgments`

### Required Attributes

* `id`


### Optional Attributes

* `title`
* `classes`
* `pagebreak`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>false</code></td>
</tr>
</table>

### Syntax

```md
::: acknowledgments:my-unique-id-6493110380571445

Here is some *rendered* Markdown

::: exit:my-unique-id-6493110380571445
```

### Output

```html
<section id="_my-unique-id-6493110380571445" epub:type="frontmatter acknowledgments" class="frontmatter acknowledgments">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```








## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: acknowledgments:my-unique-id-33310800023436093 title:"foo"


Here is some *rendered* Markdown

::: exit:my-unique-id-33310800023436093
```

##### HTML

```html
<section id="_my-unique-id-33310800023436093" title="foo" epub:type="frontmatter acknowledgments" class="frontmatter acknowledgments">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `classes`

<details>

##### Markdown

```md
::: acknowledgments:my-unique-id-6244256117881986 classes:"foo bar baz"


Here is some *rendered* Markdown

::: exit:my-unique-id-6244256117881986
```

##### HTML

```html
<section id="_my-unique-id-6244256117881986" class="foo bar baz frontmatter acknowledgments" epub:type="frontmatter acknowledgments">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: acknowledgments:my-unique-id-6493110380571445 pagebreak:after


Here is some *rendered* Markdown

::: exit:my-unique-id-6493110380571445
```

##### HTML

```html
<section id="_my-unique-id-6493110380571445" style="page-break-after:always;" epub:type="frontmatter acknowledgments" class="frontmatter acknowledgments">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>






## `introduction`

### Required Attributes

* `id`


### Optional Attributes

* `title`
* `classes`
* `pagebreak`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>false</code></td>
</tr>
</table>

### Syntax

```md
::: introduction:my-unique-id-5353523954444048

Here is some *rendered* Markdown

::: exit:my-unique-id-5353523954444048
```

### Output

```html
<section id="_my-unique-id-5353523954444048" epub:type="bodymatter introduction" class="bodymatter introduction">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```








## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: introduction:my-unique-id-91740658053999 title:"foo"


Here is some *rendered* Markdown

::: exit:my-unique-id-91740658053999
```

##### HTML

```html
<section id="_my-unique-id-91740658053999" title="foo" epub:type="bodymatter introduction" class="bodymatter introduction">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `classes`

<details>

##### Markdown

```md
::: introduction:my-unique-id-5486783629809975 classes:"foo bar baz"


Here is some *rendered* Markdown

::: exit:my-unique-id-5486783629809975
```

##### HTML

```html
<section id="_my-unique-id-5486783629809975" class="foo bar baz bodymatter introduction" epub:type="bodymatter introduction">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: introduction:my-unique-id-5353523954444048 pagebreak:after


Here is some *rendered* Markdown

::: exit:my-unique-id-5353523954444048
```

##### HTML

```html
<section id="_my-unique-id-5353523954444048" style="page-break-after:always;" epub:type="bodymatter introduction" class="bodymatter introduction">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>






## `prologue`

### Required Attributes

* `id`


### Optional Attributes

* `title`
* `classes`
* `pagebreak`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>false</code></td>
</tr>
</table>

### Syntax

```md
::: prologue:my-unique-id-03388289971453973

Here is some *rendered* Markdown

::: exit:my-unique-id-03388289971453973
```

### Output

```html
<section id="_my-unique-id-03388289971453973" epub:type="bodymatter prologue" class="bodymatter prologue">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```








## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: prologue:my-unique-id-8895145632767782 title:"foo"


Here is some *rendered* Markdown

::: exit:my-unique-id-8895145632767782
```

##### HTML

```html
<section id="_my-unique-id-8895145632767782" title="foo" epub:type="bodymatter prologue" class="bodymatter prologue">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `classes`

<details>

##### Markdown

```md
::: prologue:my-unique-id-5119351331085376 classes:"foo bar baz"


Here is some *rendered* Markdown

::: exit:my-unique-id-5119351331085376
```

##### HTML

```html
<section id="_my-unique-id-5119351331085376" class="foo bar baz bodymatter prologue" epub:type="bodymatter prologue">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: prologue:my-unique-id-03388289971453973 pagebreak:after


Here is some *rendered* Markdown

::: exit:my-unique-id-03388289971453973
```

##### HTML

```html
<section id="_my-unique-id-03388289971453973" style="page-break-after:always;" epub:type="bodymatter prologue" class="bodymatter prologue">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>






## `chapter`

### Required Attributes

* `id`


### Optional Attributes

* `title`
* `classes`
* `pagebreak`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>false</code></td>
</tr>
</table>

### Syntax

```md
::: chapter:my-unique-id-7597902274019435

Here is some *rendered* Markdown

::: exit:my-unique-id-7597902274019435
```

### Output

```html
<section id="_my-unique-id-7597902274019435" epub:type="bodymatter chapter" class="bodymatter chapter">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```








## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: chapter:my-unique-id-5158946932343278 title:"foo"


Here is some *rendered* Markdown

::: exit:my-unique-id-5158946932343278
```

##### HTML

```html
<section id="_my-unique-id-5158946932343278" title="foo" epub:type="bodymatter chapter" class="bodymatter chapter">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `classes`

<details>

##### Markdown

```md
::: chapter:my-unique-id-4700987424065972 classes:"foo bar baz"


Here is some *rendered* Markdown

::: exit:my-unique-id-4700987424065972
```

##### HTML

```html
<section id="_my-unique-id-4700987424065972" class="foo bar baz bodymatter chapter" epub:type="bodymatter chapter">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: chapter:my-unique-id-7597902274019435 pagebreak:after


Here is some *rendered* Markdown

::: exit:my-unique-id-7597902274019435
```

##### HTML

```html
<section id="_my-unique-id-7597902274019435" style="page-break-after:always;" epub:type="bodymatter chapter" class="bodymatter chapter">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>






## `subchapter`

### Required Attributes

* `id`


### Optional Attributes

* `title`
* `classes`
* `pagebreak`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>false</code></td>
</tr>
</table>

### Syntax

```md
::: subchapter:my-unique-id-7978601658755764

Here is some *rendered* Markdown

::: exit:my-unique-id-7978601658755764
```

### Output

```html
<section id="_my-unique-id-7978601658755764" epub:type="bodymatter chapter" class="bodymatter chapter">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```








## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: subchapter:my-unique-id-3624922587137762 title:"foo"


Here is some *rendered* Markdown

::: exit:my-unique-id-3624922587137762
```

##### HTML

```html
<section id="_my-unique-id-3624922587137762" title="foo" epub:type="bodymatter chapter" class="bodymatter chapter">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `classes`

<details>

##### Markdown

```md
::: subchapter:my-unique-id-9414580936220673 classes:"foo bar baz"


Here is some *rendered* Markdown

::: exit:my-unique-id-9414580936220673
```

##### HTML

```html
<section id="_my-unique-id-9414580936220673" class="foo bar baz bodymatter chapter" epub:type="bodymatter chapter">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: subchapter:my-unique-id-7978601658755764 pagebreak:after


Here is some *rendered* Markdown

::: exit:my-unique-id-7978601658755764
```

##### HTML

```html
<section id="_my-unique-id-7978601658755764" style="page-break-after:always;" epub:type="bodymatter chapter" class="bodymatter chapter">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>






## `epilogue`

### Required Attributes

* `id`


### Optional Attributes

* `title`
* `classes`
* `pagebreak`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>false</code></td>
</tr>
</table>

### Syntax

```md
::: epilogue:my-unique-id-7037345517962501

Here is some *rendered* Markdown

::: exit:my-unique-id-7037345517962501
```

### Output

```html
<section id="_my-unique-id-7037345517962501" epub:type="bodymatter epilogue" class="bodymatter epilogue">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```








## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: epilogue:my-unique-id-8733984362935288 title:"foo"


Here is some *rendered* Markdown

::: exit:my-unique-id-8733984362935288
```

##### HTML

```html
<section id="_my-unique-id-8733984362935288" title="foo" epub:type="bodymatter epilogue" class="bodymatter epilogue">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `classes`

<details>

##### Markdown

```md
::: epilogue:my-unique-id-6481817576347728 classes:"foo bar baz"


Here is some *rendered* Markdown

::: exit:my-unique-id-6481817576347728
```

##### HTML

```html
<section id="_my-unique-id-6481817576347728" class="foo bar baz bodymatter epilogue" epub:type="bodymatter epilogue">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: epilogue:my-unique-id-7037345517962501 pagebreak:after


Here is some *rendered* Markdown

::: exit:my-unique-id-7037345517962501
```

##### HTML

```html
<section id="_my-unique-id-7037345517962501" style="page-break-after:always;" epub:type="bodymatter epilogue" class="bodymatter epilogue">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>






## `afterword`

### Required Attributes

* `id`


### Optional Attributes

* `title`
* `classes`
* `pagebreak`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>false</code></td>
</tr>
</table>

### Syntax

```md
::: afterword:my-unique-id-1085957365951804

Here is some *rendered* Markdown

::: exit:my-unique-id-1085957365951804
```

### Output

```html
<section id="_my-unique-id-1085957365951804" epub:type="backmatter afterword" class="backmatter afterword">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```








## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: afterword:my-unique-id-46782341041373865 title:"foo"


Here is some *rendered* Markdown

::: exit:my-unique-id-46782341041373865
```

##### HTML

```html
<section id="_my-unique-id-46782341041373865" title="foo" epub:type="backmatter afterword" class="backmatter afterword">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `classes`

<details>

##### Markdown

```md
::: afterword:my-unique-id-37067764402304926 classes:"foo bar baz"


Here is some *rendered* Markdown

::: exit:my-unique-id-37067764402304926
```

##### HTML

```html
<section id="_my-unique-id-37067764402304926" class="foo bar baz backmatter afterword" epub:type="backmatter afterword">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: afterword:my-unique-id-1085957365951804 pagebreak:after


Here is some *rendered* Markdown

::: exit:my-unique-id-1085957365951804
```

##### HTML

```html
<section id="_my-unique-id-1085957365951804" style="page-break-after:always;" epub:type="backmatter afterword" class="backmatter afterword">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>






## `conclusion`

### Required Attributes

* `id`


### Optional Attributes

* `title`
* `classes`
* `pagebreak`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>false</code></td>
</tr>
</table>

### Syntax

```md
::: conclusion:my-unique-id-1332907373503438

Here is some *rendered* Markdown

::: exit:my-unique-id-1332907373503438
```

### Output

```html
<section id="_my-unique-id-1332907373503438" epub:type="bodymatter conclusion" class="bodymatter conclusion">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```








## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: conclusion:my-unique-id-286572564418466 title:"foo"


Here is some *rendered* Markdown

::: exit:my-unique-id-286572564418466
```

##### HTML

```html
<section id="_my-unique-id-286572564418466" title="foo" epub:type="bodymatter conclusion" class="bodymatter conclusion">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `classes`

<details>

##### Markdown

```md
::: conclusion:my-unique-id-8504949566430264 classes:"foo bar baz"


Here is some *rendered* Markdown

::: exit:my-unique-id-8504949566430264
```

##### HTML

```html
<section id="_my-unique-id-8504949566430264" class="foo bar baz bodymatter conclusion" epub:type="bodymatter conclusion">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: conclusion:my-unique-id-1332907373503438 pagebreak:after


Here is some *rendered* Markdown

::: exit:my-unique-id-1332907373503438
```

##### HTML

```html
<section id="_my-unique-id-1332907373503438" style="page-break-after:always;" epub:type="bodymatter conclusion" class="bodymatter conclusion">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>






## `loi`

### Required Attributes

* `id`


### Optional Attributes

* `title`
* `classes`
* `pagebreak`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>false</code></td>
</tr>
</table>

### Syntax

```md
::: loi:my-unique-id-4135224000770428

Here is some *rendered* Markdown

::: exit:my-unique-id-4135224000770428
```

### Output

```html
<section id="_my-unique-id-4135224000770428" epub:type="backmatter loi" class="backmatter loi">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```








## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: loi:my-unique-id-8705272898425169 title:"foo"


Here is some *rendered* Markdown

::: exit:my-unique-id-8705272898425169
```

##### HTML

```html
<section id="_my-unique-id-8705272898425169" title="foo" epub:type="backmatter loi" class="backmatter loi">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `classes`

<details>

##### Markdown

```md
::: loi:my-unique-id-7570029728766674 classes:"foo bar baz"


Here is some *rendered* Markdown

::: exit:my-unique-id-7570029728766674
```

##### HTML

```html
<section id="_my-unique-id-7570029728766674" class="foo bar baz backmatter loi" epub:type="backmatter loi">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: loi:my-unique-id-4135224000770428 pagebreak:after


Here is some *rendered* Markdown

::: exit:my-unique-id-4135224000770428
```

##### HTML

```html
<section id="_my-unique-id-4135224000770428" style="page-break-after:always;" epub:type="backmatter loi" class="backmatter loi">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>






## `appendix`

### Required Attributes

* `id`


### Optional Attributes

* `title`
* `classes`
* `pagebreak`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>false</code></td>
</tr>
</table>

### Syntax

```md
::: appendix:my-unique-id-764182577661745

Here is some *rendered* Markdown

::: exit:my-unique-id-764182577661745
```

### Output

```html
<section id="_my-unique-id-764182577661745" epub:type="backmatter appendix" class="backmatter appendix">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```








## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: appendix:my-unique-id-17950114346731527 title:"foo"


Here is some *rendered* Markdown

::: exit:my-unique-id-17950114346731527
```

##### HTML

```html
<section id="_my-unique-id-17950114346731527" title="foo" epub:type="backmatter appendix" class="backmatter appendix">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `classes`

<details>

##### Markdown

```md
::: appendix:my-unique-id-8216694871770696 classes:"foo bar baz"


Here is some *rendered* Markdown

::: exit:my-unique-id-8216694871770696
```

##### HTML

```html
<section id="_my-unique-id-8216694871770696" class="foo bar baz backmatter appendix" epub:type="backmatter appendix">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: appendix:my-unique-id-764182577661745 pagebreak:after


Here is some *rendered* Markdown

::: exit:my-unique-id-764182577661745
```

##### HTML

```html
<section id="_my-unique-id-764182577661745" style="page-break-after:always;" epub:type="backmatter appendix" class="backmatter appendix">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>






## `seriespage`

### Required Attributes

* `id`


### Optional Attributes

* `title`
* `classes`
* `pagebreak`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>false</code></td>
</tr>
</table>

### Syntax

```md
::: seriespage:my-unique-id-9342085306780736

Here is some *rendered* Markdown

::: exit:my-unique-id-9342085306780736
```

### Output

```html
<section id="_my-unique-id-9342085306780736" epub:type="bodymatter chapter" class="bodymatter chapter">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```








## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: seriespage:my-unique-id-7793361612498222 title:"foo"


Here is some *rendered* Markdown

::: exit:my-unique-id-7793361612498222
```

##### HTML

```html
<section id="_my-unique-id-7793361612498222" title="foo" epub:type="bodymatter chapter" class="bodymatter chapter">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `classes`

<details>

##### Markdown

```md
::: seriespage:my-unique-id-8081872216296881 classes:"foo bar baz"


Here is some *rendered* Markdown

::: exit:my-unique-id-8081872216296881
```

##### HTML

```html
<section id="_my-unique-id-8081872216296881" class="foo bar baz bodymatter chapter" epub:type="bodymatter chapter">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: seriespage:my-unique-id-9342085306780736 pagebreak:after


Here is some *rendered* Markdown

::: exit:my-unique-id-9342085306780736
```

##### HTML

```html
<section id="_my-unique-id-9342085306780736" style="page-break-after:always;" epub:type="bodymatter chapter" class="bodymatter chapter">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>






## `credits`

### Required Attributes

* `id`


### Optional Attributes

* `title`
* `classes`
* `pagebreak`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>false</code></td>
</tr>
</table>

### Syntax

```md
::: credits:my-unique-id-6853628386684889

Here is some *rendered* Markdown

::: exit:my-unique-id-6853628386684889
```

### Output

```html
<section id="_my-unique-id-6853628386684889" epub:type="bodymatter chapter" class="bodymatter chapter">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```








## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: credits:my-unique-id-37833973414455513 title:"foo"


Here is some *rendered* Markdown

::: exit:my-unique-id-37833973414455513
```

##### HTML

```html
<section id="_my-unique-id-37833973414455513" title="foo" epub:type="bodymatter chapter" class="bodymatter chapter">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `classes`

<details>

##### Markdown

```md
::: credits:my-unique-id-20066252519904282 classes:"foo bar baz"


Here is some *rendered* Markdown

::: exit:my-unique-id-20066252519904282
```

##### HTML

```html
<section id="_my-unique-id-20066252519904282" class="foo bar baz bodymatter chapter" epub:type="bodymatter chapter">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: credits:my-unique-id-6853628386684889 pagebreak:after


Here is some *rendered* Markdown

::: exit:my-unique-id-6853628386684889
```

##### HTML

```html
<section id="_my-unique-id-6853628386684889" style="page-break-after:always;" epub:type="bodymatter chapter" class="bodymatter chapter">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>






## `contributors`

### Required Attributes

* `id`


### Optional Attributes

* `title`
* `classes`
* `pagebreak`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>false</code></td>
</tr>
</table>

### Syntax

```md
::: contributors:my-unique-id-009212897739324433

Here is some *rendered* Markdown

::: exit:my-unique-id-009212897739324433
```

### Output

```html
<section id="_my-unique-id-009212897739324433" epub:type="backmatter contributors" class="backmatter contributors">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```








## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: contributors:my-unique-id-7804626939025299 title:"foo"


Here is some *rendered* Markdown

::: exit:my-unique-id-7804626939025299
```

##### HTML

```html
<section id="_my-unique-id-7804626939025299" title="foo" epub:type="backmatter contributors" class="backmatter contributors">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `classes`

<details>

##### Markdown

```md
::: contributors:my-unique-id-9494193647323794 classes:"foo bar baz"


Here is some *rendered* Markdown

::: exit:my-unique-id-9494193647323794
```

##### HTML

```html
<section id="_my-unique-id-9494193647323794" class="foo bar baz backmatter contributors" epub:type="backmatter contributors">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: contributors:my-unique-id-009212897739324433 pagebreak:after


Here is some *rendered* Markdown

::: exit:my-unique-id-009212897739324433
```

##### HTML

```html
<section id="_my-unique-id-009212897739324433" style="page-break-after:always;" epub:type="backmatter contributors" class="backmatter contributors">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>






## `colophon`

### Required Attributes

* `id`


### Optional Attributes

* `title`
* `classes`
* `pagebreak`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>false</code></td>
</tr>
</table>

### Syntax

```md
::: colophon:my-unique-id-38395922072073607

Here is some *rendered* Markdown

::: exit:my-unique-id-38395922072073607
```

### Output

```html
<section id="_my-unique-id-38395922072073607" epub:type="backmatter colophon" class="backmatter colophon">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```








## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: colophon:my-unique-id-6109488870477608 title:"foo"


Here is some *rendered* Markdown

::: exit:my-unique-id-6109488870477608
```

##### HTML

```html
<section id="_my-unique-id-6109488870477608" title="foo" epub:type="backmatter colophon" class="backmatter colophon">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `classes`

<details>

##### Markdown

```md
::: colophon:my-unique-id-919371537077442 classes:"foo bar baz"


Here is some *rendered* Markdown

::: exit:my-unique-id-919371537077442
```

##### HTML

```html
<section id="_my-unique-id-919371537077442" class="foo bar baz backmatter colophon" epub:type="backmatter colophon">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: colophon:my-unique-id-38395922072073607 pagebreak:after


Here is some *rendered* Markdown

::: exit:my-unique-id-38395922072073607
```

##### HTML

```html
<section id="_my-unique-id-38395922072073607" style="page-break-after:always;" epub:type="backmatter colophon" class="backmatter colophon">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>






## `volume`

### Required Attributes

* `id`


### Optional Attributes

* `title`
* `classes`
* `pagebreak`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>false</code></td>
</tr>
</table>

### Syntax

```md
::: volume:my-unique-id-7068599989239257

Here is some *rendered* Markdown

::: exit:my-unique-id-7068599989239257
```

### Output

```html
<section id="_my-unique-id-7068599989239257" epub:type="bodymatter volume" class="bodymatter volume">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```








## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: volume:my-unique-id-5356739582477967 title:"foo"


Here is some *rendered* Markdown

::: exit:my-unique-id-5356739582477967
```

##### HTML

```html
<section id="_my-unique-id-5356739582477967" title="foo" epub:type="bodymatter volume" class="bodymatter volume">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `classes`

<details>

##### Markdown

```md
::: volume:my-unique-id-34307535700025027 classes:"foo bar baz"


Here is some *rendered* Markdown

::: exit:my-unique-id-34307535700025027
```

##### HTML

```html
<section id="_my-unique-id-34307535700025027" class="foo bar baz bodymatter volume" epub:type="bodymatter volume">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: volume:my-unique-id-7068599989239257 pagebreak:after


Here is some *rendered* Markdown

::: exit:my-unique-id-7068599989239257
```

##### HTML

```html
<section id="_my-unique-id-7068599989239257" style="page-break-after:always;" epub:type="bodymatter volume" class="bodymatter volume">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>






## `part`

### Required Attributes

* `id`


### Optional Attributes

* `title`
* `classes`
* `pagebreak`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>false</code></td>
</tr>
</table>

### Syntax

```md
::: part:my-unique-id-40609989404716806

Here is some *rendered* Markdown

::: exit:my-unique-id-40609989404716806
```

### Output

```html
<section id="_my-unique-id-40609989404716806" epub:type="bodymatter part" class="bodymatter part">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```








## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: part:my-unique-id-42749830529458 title:"foo"


Here is some *rendered* Markdown

::: exit:my-unique-id-42749830529458
```

##### HTML

```html
<section id="_my-unique-id-42749830529458" title="foo" epub:type="bodymatter part" class="bodymatter part">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `classes`

<details>

##### Markdown

```md
::: part:my-unique-id-7906754065694805 classes:"foo bar baz"


Here is some *rendered* Markdown

::: exit:my-unique-id-7906754065694805
```

##### HTML

```html
<section id="_my-unique-id-7906754065694805" class="foo bar baz bodymatter part" epub:type="bodymatter part">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: part:my-unique-id-40609989404716806 pagebreak:after


Here is some *rendered* Markdown

::: exit:my-unique-id-40609989404716806
```

##### HTML

```html
<section id="_my-unique-id-40609989404716806" style="page-break-after:always;" epub:type="bodymatter part" class="bodymatter part">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```

</details>






## `dialogue`

### Required Attributes

* `id`


### Optional Attributes

* `title`
* `pagebreak`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>false</code></td>
</tr>
</table>

### Syntax

```md
::: dialogue:my-unique-id-3161640780395323

Here is some *rendered* Markdown

::: exit:my-unique-id-3161640780395323
```

### Output

```html
<section id="_my-unique-id-3161640780395323" class="dialogue">
  <p>Here is some <em>rendered</em> Markdown</p>
</section>
```





### Variant Syntax

This directive supports an extended syntax that tokenizes supplemental content.

In the case of figures, for example, a caption can be added by wrapping a line of text with two colons (`::`) immediately following the `figure` directive.  See example below for details.

```md
::: dialogue:my-unique-id-3161640780395323
:: First Person :: Hello...

:: Second Person :: World!

::: exit:my-unique-id-3161640780395323
```

### Variant Output

```html
<section id="_my-unique-id-3161640780395323" class="dialogue">
  <p class="interlocutor-parent"><span class="interlocutor">First Person</span> Hello...</p>
  <p class="interlocutor-parent"><span class="interlocutor">Second Person</span> World!</p>
</section>
```









## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: dialogue:my-unique-id-9878557445458205 title:"foo"


:: First Person :: Hello...

:: Second Person :: World!


::: exit:my-unique-id-9878557445458205
```

##### HTML

```html
<section id="_my-unique-id-9878557445458205" class="dialogue" title="foo">
  <p class="interlocutor-parent"><span class="interlocutor">First Person</span> Hello...</p>
  <p class="interlocutor-parent"><span class="interlocutor">Second Person</span> World!</p>
</section>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: dialogue:my-unique-id-3161640780395323 pagebreak:after


:: First Person :: Hello...

:: Second Person :: World!


::: exit:my-unique-id-3161640780395323
```

##### HTML

```html
<section id="_my-unique-id-3161640780395323" class="dialogue" style="page-break-after:always;">
  <p class="interlocutor-parent"><span class="interlocutor">First Person</span> Hello...</p>
  <p class="interlocutor-parent"><span class="interlocutor">Second Person</span> World!</p>
</section>
```

</details>






## `figure`

### Required Attributes

* `id`
* `source`


### Optional Attributes

* `title`
* `classes`
* `pagebreak`
* `alt`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>true</code></td>
</tr>
</table>

### Syntax

```md
::: figure:my-unique-id-9296555056445246 source:my-image.jpg
```

### Output

```html
<div class="figure__small figure__small--portrait">
  <figure id="ref_7124154710975474">
    <a href="figure_7124154710975474.xhtml#_7124154710975474">
      <img src="../images/my-image.jpg" alt="my-image.jpg" />
    </a>
  </figure>
</div>
```



### Generated Output

This directive creates XHTML files which are inserted into the `figures` section of the publication. The generated markup is below.

```html
<section epub:type="loi" title="Figures" class="chapter figures">
  <div class="figure__large">
    <figure id="_7124154710975474">
      <div class="img-wrap" style="width: 70%; margin: 0 auto;">
        <a href="undefined.xhtml#ref_7124154710975474">
          <img class="portrait" alt="my-image.jpg" src="../images/my-image.jpg" style="width: 100%; max-width: 100%; height: auto;" />
        </a>
        <div class="figcaption" style="width: 100%; max-width: 100%; height: auto;">
          <p class="small"></p>
        </div>
      </div>
    </figure>
  </div>
</section>
```





### Variant Syntax

This directive supports an extended syntax that tokenizes supplemental content.

In the case of figures, for example, a caption can be added by wrapping a line of text with two colons (`::`) immediately following the `figure` directive.  See example below for details.

```md
::: figure:my-unique-id-9296555056445246 source:my-image.jpg
:: Here is a caption using *Markdown*.<br/>HTML is supported here too.
::
```

### Variant Output

```html
<div class="figure__small figure__small--portrait">
  <figure id="ref_515520323315726">
    <a href="figure_515520323315726.xhtml#_515520323315726">
      <img src="../images/my-image.jpg" alt="my-image.jpg" />
    </a>
  </figure>
</div>
```




### Generated Variant Output

```html
<section epub:type="loi" title="Figures" class="chapter figures">
  <div class="figure__large">
    <figure id="_515520323315726">
      <div class="img-wrap" style="width: 70%; margin: 0 auto;">
        <a href="undefined.xhtml#ref_515520323315726">
          <img class="portrait" alt="my-image.jpg" src="../images/my-image.jpg" style="width: 100%; max-width: 100%; height: auto;" />
        </a>
        <div class="figcaption" style="width: 100%; max-width: 100%; height: auto;">
          <p class="small"> Here is a caption using <em>Markdown</em>.
            <br/>HTML is supported here too.
          </p>
        </div>
      </div>
    </figure>
  </div>
</section>
```








## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: figure:my-unique-id-7133028148058878 source:my-image.jpg title:"foo"

```

##### HTML

```html
<div class="figure__small figure__small--portrait">
  <figure id="ref_42618782032197444">
    <a href="figure_42618782032197444.xhtml#_42618782032197444">
      <img src="../images/my-image.jpg" alt="my-image.jpg" />
    </a>
  </figure>
</div>
```

</details>



#### `classes`

<details>

##### Markdown

```md
::: figure:my-unique-id-02484336545855159 source:my-image.jpg classes:"foo bar baz"

```

##### HTML

```html
<div class="foo bar baz figure__small figure__small--portrait">
  <figure id="ref_2828417751091068">
    <a href="figure_2828417751091068.xhtml#_2828417751091068">
      <img src="../images/my-image.jpg" alt="my-image.jpg" />
    </a>
  </figure>
</div>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: figure:my-unique-id-050442174040717935 source:my-image.jpg pagebreak:after

```

##### HTML

```html
<div class="figure__small figure__small--portrait">
  <figure id="ref_3528244999193071">
    <a href="figure_3528244999193071.xhtml#_3528244999193071">
      <img src="../images/my-image.jpg" alt="my-image.jpg" />
    </a>
  </figure>
</div>
```

</details>



#### `alt`

<details>

##### Markdown

```md
::: figure:my-unique-id-9296555056445246 source:my-image.jpg alt:"My Alt Text"

```

##### HTML

```html
<div class="figure__small figure__small--portrait">
  <figure id="ref_4802096300043115">
    <a href="figure_4802096300043115.xhtml#_4802096300043115">
      <img src="../images/my-image.jpg" alt="My Alt Text" />
    </a>
  </figure>
</div>
```

</details>






## `figure-inline`

### Required Attributes

* `id`
* `source`


### Optional Attributes

* `title`
* `classes`
* `pagebreak`
* `alt`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>false</code></td>
</tr>
</table>

### Syntax

```md
::: figure-inline:my-unique-id-5717597689460225 source:my-image.jpg
```

### Output

```html
<div class="figure__large figure__inline">
  <figure id="_14769611954188644">
    <div class="img-wrap" style="width: 70%; margin: 0 auto;">
      <img class="portrait" alt="my-image.jpg" src="../images/my-image.jpg" style="width: 100%; max-width: 100%; height: auto;" />
      <div class="figcaption" style="width: 100%; max-width: 100%; height: auto;">
        <p class="small"></p>
      </div>
    </div>
  </figure>
</div>
```








## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: figure-inline:my-unique-id-06924797371707792 source:my-image.jpg title:"foo"

```

##### HTML

```html
<div class="figure__large figure__inline">
  <figure id="_07743937047747274">
    <div class="img-wrap" style="width: 70%; margin: 0 auto;">
      <img class="portrait" alt="my-image.jpg" src="../images/my-image.jpg" style="width: 100%; max-width: 100%; height: auto;" />
      <div class="figcaption" style="width: 100%; max-width: 100%; height: auto;">
        <p class="small"></p>
      </div>
    </div>
  </figure>
</div>
```

</details>



#### `classes`

<details>

##### Markdown

```md
::: figure-inline:my-unique-id-8448080971325407 source:my-image.jpg classes:"foo bar baz"

```

##### HTML

```html
<div class="figure__large figure__inline">
  <figure id="_5749955776978299">
    <div class="img-wrap" style="width: 70%; margin: 0 auto;">
      <img class="portrait" alt="my-image.jpg" src="../images/my-image.jpg" style="width: 100%; max-width: 100%; height: auto;" />
      <div class="figcaption" style="width: 100%; max-width: 100%; height: auto;">
        <p class="small"></p>
      </div>
    </div>
  </figure>
</div>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: figure-inline:my-unique-id-4385981953470033 source:my-image.jpg pagebreak:after

```

##### HTML

```html
<div class="figure__large figure__inline" style="page-break-after:always;">
  <figure id="_20963712112845667">
    <div class="img-wrap" style="width: 70%; margin: 0 auto;">
      <img class="portrait" alt="my-image.jpg" src="../images/my-image.jpg" style="width: 100%; max-width: 100%; height: auto;" />
      <div class="figcaption" style="width: 100%; max-width: 100%; height: auto;">
        <p class="small"></p>
      </div>
    </div>
  </figure>
</div>
```

</details>



#### `alt`

<details>

##### Markdown

```md
::: figure-inline:my-unique-id-5717597689460225 source:my-image.jpg alt:"My Alt Text"

```

##### HTML

```html
<div class="figure__large figure__inline">
  <figure id="_26225421755501377">
    <div class="img-wrap" style="width: 70%; margin: 0 auto;">
      <img class="portrait" alt="My Alt Text" src="../images/my-image.jpg" style="width: 100%; max-width: 100%; height: auto;" />
      <div class="figcaption" style="width: 100%; max-width: 100%; height: auto;">
        <p class="small"></p>
      </div>
    </div>
  </figure>
</div>
```

</details>






## `audio`

### Required Attributes

* `id`
* `source`
* `poster`


### Optional Attributes

* `title`
* `classes`
* `pagebreak`
* `controls`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>true</code></td>
</tr>
</table>

### Syntax

```md
::: audio:my-unique-id-2889334959243157 source:sample-audio poster:my-image.jpg
```

### Output

```html
<div class="figure__small--landscape figure__small">
  <figure id="ref_my-unique-id-2889334959243157">
    <a href="figure__sample-audio.xhtml#_my-unique-id-2889334959243157">
      <img src="../images/my-image.jpg" alt="" />
    </a>
  </figure>
</div>
```



### Generated Output

This directive creates XHTML files which are inserted into the `figures` section of the publication. The generated markup is below.

```html
<div class="figure__large">
  <figure id="_my-unique-id-2889334959243157">
    <div class="img-wrap">
      <section class="audio">
        <audio controls="controls">
          <source src="../media/sample-audio.m4a" type="audio/mp4" />
          <source src="../media/sample-audio.mp3" type="audio/mpeg" />
          <source src="../media/sample-audio.ogg" type="audio/ogg" />
          <div class="media__fallback__audio media__fallback--image figure__small--landscape figure__small">
            <figure>
              <img src="../images/my-image.jpg" alt="Media fallback image" />
            </figure>
          </div>
          <p class="media__fallback__audio media__fallback--text">Your device does not support the HTML5 audio API.</p>
        </audio>
      </section>
      <div class="figcaption" style="max-width: 100%;">
        <p class="small">
          <a href="undefined.xhtml#ref_my-unique-id-2889334959243157">↵</a>
        </p>
      </div>
    </div>
  </figure>
</div>
```





### Variant Syntax

This directive supports an extended syntax that tokenizes supplemental content.

In the case of figures, for example, a caption can be added by wrapping a line of text with two colons (`::`) immediately following the `figure` directive.  See example below for details.

```md
::: audio:my-unique-id-2889334959243157 source:sample-audio poster:my-image.jpg
:: Here is a caption using *Markdown*.<br/>HTML is supported here too.
::
```

### Variant Output

```html
<div class="figure__small--landscape figure__small">
  <figure id="ref_my-unique-id-2889334959243157">
    <a href="figure__sample-audio.xhtml#_my-unique-id-2889334959243157">
      <img src="../images/my-image.jpg" alt="" />
    </a>
  </figure>
</div>
```




### Generated Variant Output

```html
<div class="figure__large">
  <figure id="_my-unique-id-2889334959243157">
    <div class="img-wrap">
      <section class="audio">
        <audio controls="controls">
          <source src="../media/sample-audio.m4a" type="audio/mp4" />
          <source src="../media/sample-audio.mp3" type="audio/mpeg" />
          <source src="../media/sample-audio.ogg" type="audio/ogg" />
          <div class="media__fallback__audio media__fallback--image figure__small--landscape figure__small">
            <figure>
              <img src="../images/my-image.jpg" alt="Media fallback image" />
            </figure>
          </div>
          <p class="media__fallback__audio media__fallback--text">Your device does not support the HTML5 audio API.</p>
        </audio>
      </section>
      <div class="figcaption" style="max-width: 100%;">
        <p class="small">
          Here is a caption using <em>Markdown</em>.
          <br/>HTML is supported here too.
          <br/>
          <a href="undefined.xhtml#ref_my-unique-id-2889334959243157">↵</a>
        </p>
      </div>
    </div>
  </figure>
</div>
```








## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: audio:my-unique-id-6918373015100339 source:sample-audio poster:my-image.jpg title:"foo"

```

##### HTML

```html
<div class="figure__small--landscape figure__small">
  <figure id="ref_my-unique-id-6918373015100339">
    <a href="figure__sample-audio.xhtml#_my-unique-id-6918373015100339">
      <img src="../images/my-image.jpg" alt="" />
    </a>
  </figure>
</div>
```

</details>



#### `classes`

<details>

##### Markdown

```md
::: audio:my-unique-id-06348441530625859 source:sample-audio poster:my-image.jpg classes:"foo bar baz"

```

##### HTML

```html
<div class="figure__small--landscape figure__small">
  <figure id="ref_my-unique-id-06348441530625859">
    <a href="figure__sample-audio.xhtml#_my-unique-id-06348441530625859">
      <img src="../images/my-image.jpg" alt="" />
    </a>
  </figure>
</div>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: audio:my-unique-id-9044950213446907 source:sample-audio poster:my-image.jpg pagebreak:after

```

##### HTML

```html
<div class="figure__small--landscape figure__small">
  <figure id="ref_my-unique-id-9044950213446907">
    <a href="figure__sample-audio.xhtml#_my-unique-id-9044950213446907">
      <img src="../images/my-image.jpg" alt="" />
    </a>
  </figure>
</div>
```

</details>



#### `controls`

<details>

##### Markdown

```md
::: audio:my-unique-id-2889334959243157 source:sample-audio poster:my-image.jpg controls:no

```

##### HTML

```html
<div class="figure__small--landscape figure__small">
  <figure id="ref_my-unique-id-2889334959243157">
    <a href="figure__sample-audio.xhtml#_my-unique-id-2889334959243157">
      <img src="../images/my-image.jpg" alt="" />
    </a>
  </figure>
</div>
```

</details>





## Notes

Additionaly, the `audio` attribute supports the following boolean attributes:
<table>
<thead><tr><th>Name</th><th>Values</th></tr></thead>
<tr><td><code>autoplay</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>loop</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>muted</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>preload</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>autobuffer</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>buffered</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>mozCurrentSampleOffset</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>played</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>volume</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>crossorigin</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>height</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>width</code></td><td><code>yes | no</code></td></tr>
</table>


## `audio-inline`

### Required Attributes

* `id`
* `source`


### Optional Attributes

* `title`
* `classes`
* `pagebreak`
* `poster`
* `controls`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>false</code></td>
</tr>
</table>

### Syntax

```md
::: audio-inline:my-unique-id-010736230120619084 source:sample-audio
```

### Output

```html
<section class="audio">
  <audio id="_my-unique-id-010736230120619084" controls="controls">
    <source src="../media/sample-audio.m4a" type="audio/mp4" />
    <source src="../media/sample-audio.mp3" type="audio/mpeg" />
    <source src="../media/sample-audio.ogg" type="audio/ogg" />
    <div class="media__fallback__audio media__fallback--image figure__small--landscape figure__small">
      <figure>
        <img src="" alt="Media fallback image" />
      </figure>
    </div>
    <p class="media__fallback__audio media__fallback--text">Your device does not support the HTML5 audio API.</p>
  </audio>
</section>
```








## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: audio-inline:my-unique-id-8624318410554794 source:sample-audio title:"foo"

```

##### HTML

```html
<section class="audio">
  <audio id="_my-unique-id-8624318410554794" title="foo" controls="controls">
    <source src="../media/sample-audio.m4a" type="audio/mp4" />
    <source src="../media/sample-audio.mp3" type="audio/mpeg" />
    <source src="../media/sample-audio.ogg" type="audio/ogg" />
    <div class="media__fallback__audio media__fallback--image figure__small--landscape figure__small">
      <figure>
        <img src="" alt="Media fallback image" />
      </figure>
    </div>
    <p class="media__fallback__audio media__fallback--text">Your device does not support the HTML5 audio API.</p>
  </audio>
</section>
```

</details>



#### `classes`

<details>

##### Markdown

```md
::: audio-inline:my-unique-id-48982562405848573 source:sample-audio classes:"foo bar baz"

```

##### HTML

```html
<section class="audio">
  <audio id="_my-unique-id-48982562405848573" class="foo bar baz" controls="controls">
    <source src="../media/sample-audio.m4a" type="audio/mp4" />
    <source src="../media/sample-audio.mp3" type="audio/mpeg" />
    <source src="../media/sample-audio.ogg" type="audio/ogg" />
    <div class="media__fallback__audio media__fallback--image figure__small--landscape figure__small">
      <figure>
        <img src="" alt="Media fallback image" />
      </figure>
    </div>
    <p class="media__fallback__audio media__fallback--text">Your device does not support the HTML5 audio API.</p>
  </audio>
</section>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: audio-inline:my-unique-id-8627365618158525 source:sample-audio pagebreak:after

```

##### HTML

```html
<section class="audio">
  <audio id="_my-unique-id-8627365618158525" style="page-break-after:always;" controls="controls">
    <source src="../media/sample-audio.m4a" type="audio/mp4" />
    <source src="../media/sample-audio.mp3" type="audio/mpeg" />
    <source src="../media/sample-audio.ogg" type="audio/ogg" />
    <div class="media__fallback__audio media__fallback--image figure__small--landscape figure__small">
      <figure>
        <img src="" alt="Media fallback image" />
      </figure>
    </div>
    <p class="media__fallback__audio media__fallback--text">Your device does not support the HTML5 audio API.</p>
  </audio>
</section>
```

</details>



#### `poster`

<details>

##### Markdown

```md
::: audio-inline:my-unique-id-1615612563817883 source:sample-audio poster:my-image.jpg

```

##### HTML

```html
<section class="audio">
  <audio id="_my-unique-id-1615612563817883" controls="controls">
    <source src="../media/sample-audio.m4a" type="audio/mp4" />
    <source src="../media/sample-audio.mp3" type="audio/mpeg" />
    <source src="../media/sample-audio.ogg" type="audio/ogg" />
    <div class="media__fallback__audio media__fallback--image figure__small--landscape figure__small">
      <figure>
        <img src="../images/my-image.jpg" alt="Media fallback image" />
      </figure>
    </div>
    <p class="media__fallback__audio media__fallback--text">Your device does not support the HTML5 audio API.</p>
  </audio>
</section>
```

</details>



#### `controls`

<details>

##### Markdown

```md
::: audio-inline:my-unique-id-010736230120619084 source:sample-audio controls:no

```

##### HTML

```html
<section class="audio">
  <audio id="_my-unique-id-010736230120619084">
    <source src="../media/sample-audio.m4a" type="audio/mp4" />
    <source src="../media/sample-audio.mp3" type="audio/mpeg" />
    <source src="../media/sample-audio.ogg" type="audio/ogg" />
    <div class="media__fallback__audio media__fallback--image figure__small--landscape figure__small">
      <figure>
        <img src="" alt="Media fallback image" />
      </figure>
    </div>
    <p class="media__fallback__audio media__fallback--text">Your device does not support the HTML5 audio API.</p>
  </audio>
</section>
```

</details>





## Notes

Additionaly, the `audio-inline` attribute supports the following boolean attributes:
<table>
<thead><tr><th>Name</th><th>Values</th></tr></thead>
<tr><td><code>autoplay</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>loop</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>muted</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>preload</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>autobuffer</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>buffered</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>mozCurrentSampleOffset</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>played</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>volume</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>crossorigin</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>height</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>width</code></td><td><code>yes | no</code></td></tr>
</table>


## `video`

### Required Attributes

* `id`
* `source`
* `poster`


### Optional Attributes

* `title`
* `classes`
* `pagebreak`
* `poster`
* `controls`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>true</code></td>
</tr>
</table>

### Syntax

```md
::: video:my-unique-id-5071246200334196 source:sample-video poster:my-image.jpg
```

### Output

```html
<div class="figure__small--landscape figure__small">
  <figure id="ref_my-unique-id-5071246200334196">
    <a href="figure__sample-video.xhtml#_my-unique-id-5071246200334196">
      <img src="../images/my-image.jpg" alt="" />
    </a>
  </figure>
</div>
```



### Generated Output

This directive creates XHTML files which are inserted into the `figures` section of the publication. The generated markup is below.

```html
<div class="figure__large">
  <figure id="_my-unique-id-5071246200334196">
    <div class="img-wrap">
      <section class="video">
        <video poster="../images/my-image.jpg" controls="controls">
          <source src="../media/sample-video.m4v" type="video/x-m4v" />
          <source src="../media/sample-video.mp4" type="video/mp4" />
          <source src="../media/sample-video.ogv" type="video/ogg" />
          <source src="../media/sample-video.webm" type="video/webm" />
          <div class="media__fallback__video media__fallback--image figure__small--landscape figure__small">
            <figure>
              <img src="../images/my-image.jpg" alt="Media fallback image" />
            </figure>
          </div>
          <p class="media__fallback__video media__fallback--text">Your device does not support the HTML5 video API.</p>
        </video>
      </section>
      <div class="figcaption" style="max-width: 100%;">
        <p class="small">
          <a href="undefined.xhtml#ref_my-unique-id-5071246200334196">↵</a>
        </p>
      </div>
    </div>
  </figure>
</div>
```





### Variant Syntax

This directive supports an extended syntax that tokenizes supplemental content.

In the case of figures, for example, a caption can be added by wrapping a line of text with two colons (`::`) immediately following the `figure` directive.  See example below for details.

```md
::: video:my-unique-id-5071246200334196 source:sample-video poster:my-image.jpg
:: Here is a caption using *Markdown*.<br/>HTML is supported here too.
::
```

### Variant Output

```html
<div class="figure__small--landscape figure__small">
  <figure id="ref_my-unique-id-5071246200334196">
    <a href="figure__sample-video.xhtml#_my-unique-id-5071246200334196">
      <img src="../images/my-image.jpg" alt="" />
    </a>
  </figure>
</div>
```




### Generated Variant Output

```html
<div class="figure__large">
  <figure id="_my-unique-id-5071246200334196">
    <div class="img-wrap">
      <section class="video">
        <video poster="../images/my-image.jpg" controls="controls">
          <source src="../media/sample-video.m4v" type="video/x-m4v" />
          <source src="../media/sample-video.mp4" type="video/mp4" />
          <source src="../media/sample-video.ogv" type="video/ogg" />
          <source src="../media/sample-video.webm" type="video/webm" />
          <div class="media__fallback__video media__fallback--image figure__small--landscape figure__small">
            <figure>
              <img src="../images/my-image.jpg" alt="Media fallback image" />
            </figure>
          </div>
          <p class="media__fallback__video media__fallback--text">Your device does not support the HTML5 video API.</p>
        </video>
      </section>
      <div class="figcaption" style="max-width: 100%;">
        <p class="small">
          Here is a caption using <em>Markdown</em>.
          <br/>HTML is supported here too.
          <br/>
          <a href="undefined.xhtml#ref_my-unique-id-5071246200334196">↵</a>
        </p>
      </div>
    </div>
  </figure>
</div>
```








## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: video:my-unique-id-7101777793043955 source:sample-video poster:my-image.jpg title:"foo"

```

##### HTML

```html
<div class="figure__small--landscape figure__small">
  <figure id="ref_my-unique-id-7101777793043955">
    <a href="figure__sample-video.xhtml#_my-unique-id-7101777793043955">
      <img src="../images/my-image.jpg" alt="" />
    </a>
  </figure>
</div>
```

</details>



#### `classes`

<details>

##### Markdown

```md
::: video:my-unique-id-5240149140521568 source:sample-video poster:my-image.jpg classes:"foo bar baz"

```

##### HTML

```html
<div class="figure__small--landscape figure__small">
  <figure id="ref_my-unique-id-5240149140521568">
    <a href="figure__sample-video.xhtml#_my-unique-id-5240149140521568">
      <img src="../images/my-image.jpg" alt="" />
    </a>
  </figure>
</div>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: video:my-unique-id-7900095948877495 source:sample-video poster:my-image.jpg pagebreak:after

```

##### HTML

```html
<div class="figure__small--landscape figure__small">
  <figure id="ref_my-unique-id-7900095948877495">
    <a href="figure__sample-video.xhtml#_my-unique-id-7900095948877495">
      <img src="../images/my-image.jpg" alt="" />
    </a>
  </figure>
</div>
```

</details>



#### `poster`

<details>

##### Markdown

```md
::: video:my-unique-id-07741469318215333 source:sample-video poster:my-image.jpg poster:my-image.jpg

```

##### HTML

```html
<div class="figure__small--landscape figure__small">
  <figure id="ref_my-unique-id-07741469318215333">
    <a href="figure__sample-video.xhtml#_my-unique-id-07741469318215333">
      <img src="../images/my-image.jpg" alt="" />
    </a>
  </figure>
</div>
```

</details>



#### `controls`

<details>

##### Markdown

```md
::: video:my-unique-id-5071246200334196 source:sample-video poster:my-image.jpg controls:no

```

##### HTML

```html
<div class="figure__small--landscape figure__small">
  <figure id="ref_my-unique-id-5071246200334196">
    <a href="figure__sample-video.xhtml#_my-unique-id-5071246200334196">
      <img src="../images/my-image.jpg" alt="" />
    </a>
  </figure>
</div>
```

</details>





## Notes

Additionaly, the `video` attribute supports the following boolean attributes:
<table>
<thead><tr><th>Name</th><th>Values</th></tr></thead>
<tr><td><code>autoplay</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>loop</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>muted</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>preload</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>autobuffer</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>buffered</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>mozCurrentSampleOffset</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>played</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>volume</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>crossorigin</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>height</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>width</code></td><td><code>yes | no</code></td></tr>
</table>


## `video-inline`

### Required Attributes

* `id`
* `source`


### Optional Attributes

* `title`
* `classes`
* `pagebreak`
* `poster`
* `controls`


### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>false</code></td>
</tr>
</table>

### Syntax

```md
::: video-inline:my-unique-id-5363544642719249 source:sample-video
```

### Output

```html
<section class="video">
  <video id="_my-unique-id-5363544642719249" controls="controls">
    <source src="../media/sample-video.m4v" type="video/x-m4v" />
    <source src="../media/sample-video.mp4" type="video/mp4" />
    <source src="../media/sample-video.ogv" type="video/ogg" />
    <source src="../media/sample-video.webm" type="video/webm" />
    <div class="media__fallback__video media__fallback--image figure__small--landscape figure__small">
      <figure>
        <img src="" alt="Media fallback image" />
      </figure>
    </div>
    <p class="media__fallback__video media__fallback--text">Your device does not support the HTML5 video API.</p>
  </video>
</section>
```








## Verbose Attribute Examples



#### `title`

<details>

##### Markdown

```md
::: video-inline:my-unique-id-262616526515133 source:sample-video title:"foo"

```

##### HTML

```html
<section class="video">
  <video id="_my-unique-id-262616526515133" title="foo" controls="controls">
    <source src="../media/sample-video.m4v" type="video/x-m4v" />
    <source src="../media/sample-video.mp4" type="video/mp4" />
    <source src="../media/sample-video.ogv" type="video/ogg" />
    <source src="../media/sample-video.webm" type="video/webm" />
    <div class="media__fallback__video media__fallback--image figure__small--landscape figure__small">
      <figure>
        <img src="" alt="Media fallback image" />
      </figure>
    </div>
    <p class="media__fallback__video media__fallback--text">Your device does not support the HTML5 video API.</p>
  </video>
</section>
```

</details>



#### `classes`

<details>

##### Markdown

```md
::: video-inline:my-unique-id-26364880933646306 source:sample-video classes:"foo bar baz"

```

##### HTML

```html
<section class="video">
  <video id="_my-unique-id-26364880933646306" class="foo bar baz" controls="controls">
    <source src="../media/sample-video.m4v" type="video/x-m4v" />
    <source src="../media/sample-video.mp4" type="video/mp4" />
    <source src="../media/sample-video.ogv" type="video/ogg" />
    <source src="../media/sample-video.webm" type="video/webm" />
    <div class="media__fallback__video media__fallback--image figure__small--landscape figure__small">
      <figure>
        <img src="" alt="Media fallback image" />
      </figure>
    </div>
    <p class="media__fallback__video media__fallback--text">Your device does not support the HTML5 video API.</p>
  </video>
</section>
```

</details>



#### `pagebreak`

<details>

##### Markdown

```md
::: video-inline:my-unique-id-5888253433065391 source:sample-video pagebreak:after

```

##### HTML

```html
<section class="video">
  <video id="_my-unique-id-5888253433065391" style="page-break-after:always;" controls="controls">
    <source src="../media/sample-video.m4v" type="video/x-m4v" />
    <source src="../media/sample-video.mp4" type="video/mp4" />
    <source src="../media/sample-video.ogv" type="video/ogg" />
    <source src="../media/sample-video.webm" type="video/webm" />
    <div class="media__fallback__video media__fallback--image figure__small--landscape figure__small">
      <figure>
        <img src="" alt="Media fallback image" />
      </figure>
    </div>
    <p class="media__fallback__video media__fallback--text">Your device does not support the HTML5 video API.</p>
  </video>
</section>
```

</details>



#### `poster`

<details>

##### Markdown

```md
::: video-inline:my-unique-id-7059407280649375 source:sample-video poster:my-image.jpg

```

##### HTML

```html
<section class="video">
  <video id="_my-unique-id-7059407280649375" poster="../images/my-image.jpg" controls="controls">
    <source src="../media/sample-video.m4v" type="video/x-m4v" />
    <source src="../media/sample-video.mp4" type="video/mp4" />
    <source src="../media/sample-video.ogv" type="video/ogg" />
    <source src="../media/sample-video.webm" type="video/webm" />
    <div class="media__fallback__video media__fallback--image figure__small--landscape figure__small">
      <figure>
        <img src="../images/my-image.jpg" alt="Media fallback image" />
      </figure>
    </div>
    <p class="media__fallback__video media__fallback--text">Your device does not support the HTML5 video API.</p>
  </video>
</section>
```

</details>



#### `controls`

<details>

##### Markdown

```md
::: video-inline:my-unique-id-5363544642719249 source:sample-video controls:no

```

##### HTML

```html
<section class="video">
  <video id="_my-unique-id-5363544642719249">
    <source src="../media/sample-video.m4v" type="video/x-m4v" />
    <source src="../media/sample-video.mp4" type="video/mp4" />
    <source src="../media/sample-video.ogv" type="video/ogg" />
    <source src="../media/sample-video.webm" type="video/webm" />
    <div class="media__fallback__video media__fallback--image figure__small--landscape figure__small">
      <figure>
        <img src="" alt="Media fallback image" />
      </figure>
    </div>
    <p class="media__fallback__video media__fallback--text">Your device does not support the HTML5 video API.</p>
  </video>
</section>
```

</details>





## Notes

Additionaly, the `video-inline` attribute supports the following boolean attributes:
<table>
<thead><tr><th>Name</th><th>Values</th></tr></thead>
<tr><td><code>autoplay</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>loop</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>muted</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>preload</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>autobuffer</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>buffered</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>mozCurrentSampleOffset</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>played</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>volume</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>crossorigin</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>height</code></td><td><code>yes | no</code></td></tr>
<tr><td><code>width</code></td><td><code>yes | no</code></td></tr>
</table>


## `logo`

### Required Attributes

* `id`
* `source`


### Optional Attributes

`nil`

### Directive Properties

<table>
<tr>
<td>Self-closing (does not require a matching <code>exit</code> directive)</td>
<td><code>true</code></td>
</tr>
<tr>
<td>Accepts nested content</td>
<td><code>false</code></td>
</tr>
<tr>
<td>Creates additional XHTML files (e.g., adds files to the <code>loi</code>)</td>
<td><code>false</code></td>
</tr>
</table>

### Syntax

```md
::: logo:my-unique-id-5218996034803234 source:my-image.jpg
```

### Output

```html
<figure id="_my-unique-id-5218996034803234" class="logo">
  <img style="width:120px;" src="../images/my-image.jpg" alt="my-image.jpg" />
</figure>
```

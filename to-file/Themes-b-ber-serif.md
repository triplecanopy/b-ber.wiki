::: chapter:themes-b-ber-serif

# `b-ber` Themes (Serif)

The user can modify any of the settings in `_project/b-ber-theme-serif/_settings.scss`, and additional styling should take place in the `_project/b-ber-theme-serif/_overrides.scss` file.

This page covers instructions on using the varaibles and mixins made available by the `b-ber-theme-serif` theme.

## Variables

The following is not exhaustive.  It covers the non-standard variables listed the `_settings.scss` file only.

<table>
    <thead>
        <tr>
            <th>Variable</th>
            <th>Default</th>
            <th>Explanation</th>
        </tr>
    </thead>
    <tr>
        <td><code>$debug</code></td>
        <td><code>false</code></td>
        <td>Add a debug grid to the XHTML files to verify vertical rhythm</td>
    </tr>
    <tr>
        <td><code>$text-indent</code></td>
        <td><code>true</code></td>
        <td>Should new paragraphs should be indented. Does *not* indent paragraphs following headers.</td>
    </tr>
    <tr>
        <td><code>$vertical-space</code></td>
        <td><code>false</code></td>
        <td>Should there be space vertical space between each paragraph</td>
    </tr>
    <tr>
        <td><code>$font-size-base</code></td>
        <td><code>1em</code></td>
        <td>Must be in `em`s. This is the base font size of the text, meaning that paragraphs will all be this font size</td>
    </tr>
    <tr>
        <td><code>$line-height-base</code></td>
        <td><code>1.3</code></td>
        <td>Must be a float value.</td>
    </tr>
    <tr>
        <td><code>$font-scale</code></td>
        <td><code>minor-second</code></td>
        <td>The meter of vertical rhythm, based on <a href="http://www.modularscale.com/"><code>modular-scale</code></a></td>
    </tr>
    <tr>
        <td><code>*-image-height</code></td>
        <td><code>4/5</code></td>
        <td>The number of lines that a small image in the flow of the text should take up</td>
    </tr>
</table>


## Mixins

The following list is not exhaustive.  It shows only the most commonly used mixins.

### `break`

Add media queries

#### Example

```scss
@include break('mobile') {
    p {
        color: blue;
    }
}
```

#### Output

```css
@media only screen and (min-width: 320px) and (max-width: 680px) {
    p {
        color: blue;
    }
}
```

#### Parameters

`mobile`, `tablet`, `desktop`


### `font-face`

Short-hand for CSS @font-face declaration

#### Example

```scss
@include font-face('MyFont', 'my-font', ('otf'));
```

#### Output

```css
@font-face {
    font-family: "MyFont";
    src: url("../fonts/my-font.otf");
    font-weight: 400;
    font-style: normal;
}

```

#### Parameters

```
<font-name>, <file-name>, <formats>, <font-weight>, <font-style>
```



### `one-line`, `two-lines`, `...`

Add some vertical space

#### Example

```scss
section {
    padding-top: one-line(0);
}
```

#### Output

```css
section {
    padding-top: 1.3em;
}
```

#### Parameters

A single integer, which represents the base size used to calculate the resulting measuerment.  Explanation below.

Let's say we have this in our `_settings.scss`:

```
$font-size-base: 1em;
$line-height-base: 1.3;      

$font-scale: 'minor-second'; // A ratio to calculate steps in font-size
```

Internally, this creates a list which looks like the following:

```scss
$font-sizes: (
    2: 1.138em      // The next step on our font scale 
    1: 1.067        // The next step on our font scale 
    0: 1em,         // Our base font size that we defined in $font-size-base
    -1: 0.937em     // The previous step using our selected ratio
);
```

When we pass `0` into `one-line`, it calculates the line-height for `$font-sizes(0)`, or 1em:

```
1em * 1.3 = 1.3em
```

Using `one-line(1)` makes the same calculation using the next step in the scale, which would be 1.067.

There is no upper or lower limit to the sizes that can be entered:

```scss
section {
    padding-top: one-line(1000);
}
```


For simplicity, the following convenience mixins are also available, which also all take a single argument for the base size:

* `two-lines()`
* `three-lines()`
* `four-lines()`
* `five-lines()`

### `one-em`, `two-ems`, `...`

Same as the `n-lines` mixin, but used for horizontal space. There are also the following convenience methods available:

* `two-ems()`
* `three-ems()`
* `four-ems()`
* `five-ems()`

#### Example

```scss
section {
    padding-left: two-ems(0);
}
```

#### Output

```scss
section {
    padding-left: 2em;
}
```

### `padding`

A short-hand for assigning an elements margin or padding.

#### Example

```scss
section {
    padding: @include padding(1, 1, 1, 1, 0) ;
}
```

#### Output

```scss
section {
    padding: 1em 1.3em 1em 1.3em;
}
```


#### Parameters

Same as CSS padding/margin declarations (`top`, `right`, `bottom`, `left`), with an extra number as the last parameter for the font-size base to do the calculations against.

::: exit:themes-b-ber-serif
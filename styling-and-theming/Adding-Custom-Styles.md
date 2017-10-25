# Adding Custom Styles

Custom styles can be added by overriding the current theme defaults.

When running `bber create`, a `_overrides.scss` and `_settings.scss` are added to `_book/_stylesheets`. The currently selected theme can be overriden in by changing variables in the `_settings.scss` file, and additional SCSS can be added to the `_overrides.scss` if creating complex layouts.

When **b-ber** builds the stylesheet, it guarantees that the CSS will be compiled in the following order:
 - `_settings.scss`
 - (theme styles)
 - `_overrides.scss`

### \_settings.scss

`_settings.scss` contains the theme's default variables which can be changed to customize some basic styles like font-family and text color. An example of an `_settings.scss` file might be

```scss
$white: #fff    !default;
$black: #222    !default;
$grey: #eee     !default;
$info: #5050c5  !default;
```

### \_overrides.scss

`_overrides.scss` is a blank file to which custom styles can be added to the publication. Add any new sytles here!


## Customizing the Default Themes

The themes that come bundled with **b-ber** — `b-ber-theme-serif` and `b-ber-theme-sans` — include a number of useful SCSS variables and mixins that can be used in the `_settings.scss` and `_overrides.scss` files.

Some of the available mixins include

* [`break`](/triplecanopy/b-ber-creator/wiki/Themes-b-ber-serif#break) for media queries
* [`font-face`](/triplecanopy/b-ber-creator/wiki/Themes-b-ber-serif#font-face) for including fonts
* [`n-lines`](/triplecanopy/b-ber-creator/wiki/Themes-b-ber-serif#one-line-two-lines-) and [`n-ems`](/triplecanopy/b-ber-creator/wiki/Themes-b-ber-serif#one-line-two-ems-) for vertical and horizontal spacing, respectively. The default **b-ber** themes use [`modular-scale`](http://www.modularscale.com/) for vertical rhythm.
* [`padding`](/triplecanopy/b-ber-creator/wiki/Themes-b-ber-serif#padding) for controlling element padding in relation to the vertical rhythm.

Detailed information about each of the mixins and variables can be found on the [`b-ber-theme-serif`](/triplecanopy/b-ber-creator/wiki/Themes-b-ber-serif) page, or in the [source code](https://github.com/triplecanopy/b-ber/blob/master/packages/b-ber-themes/b-ber-theme-serif/_mixins.scss).

## Customizing Styles for Specific Builds

It may be necessary to include/omit some styles depending on the output format (epub, mobi, or web). Platform-specific styles can be managed by wrapping SCSS in the global `$build` variable by checking it against one of the three output formats

__Input:__

```
$ bber build --web
```

__SCSS:__

```scss
// _overrides.scss
h1 {
  @if $build == web {
    color: blue;
  }
  @else {
    color: red;
  }
}
```

__Output:__

```scss
h1 { color: blue; }
```

SCSS partials can also be conditionally `@import`ed

```scss
// _overrides.scss
@if $build == epub {
  @import 'custom-epub-styles';
}
@else if $build == mobi {
  @import 'custom-mobi-styles';
}
@else {
  @import 'custom-web-styles';
}
```

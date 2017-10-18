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

`_overrides.scss` is a blank file to which custom styles can be added to the publication. Add any customizations here!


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
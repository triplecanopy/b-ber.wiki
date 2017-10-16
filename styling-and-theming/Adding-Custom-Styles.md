# Adding Custom Styles

Custom styles can be added by overriding the current theme defaults.

When running `bber create`, a `style-overrides.scss` and `variable-overrides.scss` are added to `_book/_stylesheets`. The currently selected theme can be overriden in by changing variables in the `variable-overrides.scss` file, and additional SCSS can be added to the `styles-overrides.scss` if creating complex layouts.

When **b-ber** builds the stylesheet, it guarantees that the CSS will be compiled in the following order:
 - `variable-overrides.scss`
 - (theme styles)
 - `styles-overrides.scss`

### variable-overrides.scss

TK description of this file.

### styles-overrides.scss

TK description of this file.

## Customizing Styles for Specific Builds

It may be necessary to include/omit some styles depending on the output format (epub, mobi, or web). Platform-specific styles can be managed by wrapping SCSS in the global `$build` variable by checking it against one of the three output formats

__Input:__

```
$ bber build --web
```

__SCSS:__

```scss
// styles-overrides.scss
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
// styles-overrides.scss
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
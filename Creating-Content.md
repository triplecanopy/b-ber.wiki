# Creating Content

If **b-ber** has been installed globally, you can initiate your new project anywhere in your file system. Launch Terminal and navigate to where you would like your project to be stored. Then type:

```sh
$ bber new "my-project"
```

## What's Generated on `new`

**b-ber** will create a "my-project" directory with some basic assets:

1. `.gitignore` and `README.md` files for version control.
2. `config.yml` contains the configuration that **b-ber** references during the `build` process.
3. The `_project/` directory contains all of the source files for the new project, each of which is described below.

### \_project/\_markdown

This folder will contain all of the text of your project. When starting a new **b-ber** project, you will automatically be provided with three files:

1. [An example title page](https://github.com/triplecanopy/b-ber/blob/master/Demos/my-project/_project/_markdown/project-name_title-page.md).
2. [An example chapter](https://github.com/triplecanopy/b-ber/blob/master/Demos/my-project/_project/_markdown/project-name-chapter-01.md).
3. [An example colophon](https://github.com/triplecanopy/b-ber/blob/master/Demos/my-project/_project/_markdown/project-name_colophon.md).

### \_project/\_fonts/

Custom fonts for the new project are stored here.

### \_project/\_images/

Images for the project. (**b-ber** does not currently support external image links, so all the projects images should be located here.)

### \_project/\_javascripts/

**b-ber** starts off new projects with a base `application.js` that normalizes some behavior for e-readers. Additional JavaScript files can be added here or `application.js` can be customized. **b-ber** does not guarantee in what order the JavaScripts will be injected into the XHTML files after build.

### \_project/\_stylesheets/

**b-ber** includes a set of default styles via a [theme](https://github.com/triplecanopy/b-ber/wiki/Themes).

When creating a new project, **b-ber** will copy over the active theme's `_settings.scss` file to the `_project/_stylesheets/<theme name>/` directory, and create a blank `_overrides.scss` in the same directory. This also occurs when a user switches themes on the command line using `$ bber set <theme name>`

The base styles (font-family, colors, etc.) can be overridden in `_project/_stylesheets/_settings.scss`, and additional custom styles can be added to `_project/_stylesheets/_overrides.scss`.

When **b-ber** compiles the SCSS during `bber build` files will be included in the following order:

 - `_project/_stylesheets/<theme name>/_settings.scss`
 - the selected theme's `application.scss`
 - `_project/_stylesheets/<theme name>/_overrides.scss`

See the default `b-ber-theme-serif` [`_settings.scss`](https://github.com/triplecanopy/b-ber/blob/master/packages/b-ber-themes/b-ber-theme-serif/_settings.scss) and [`application.scss`](https://github.com/triplecanopy/b-ber/blob/master/packages/b-ber-themes/b-ber-theme-serif/application.scss) for more detailed information.

For more information on custom styles, see [Adding Custom Styles](/triplecanopy/b-ber/wiki/Adding-Custom-Styles).

# Creating a Project

If **b-ber** has been installed globally, you can begin your new project anywhere in your file system. Launch Terminal and navigate to where you would like your project to be stored. Then type: 

```sh
$ bber create --name="my-project"
```

## What's Generated on `create`

**b-ber** will create a "my-project" directory with some basic assets:

1. `.gitignore` and `README.md` files for version control.
2. `config.yml` contains the configuration that **b-ber** references during the `build` process.
3. The `_book/` directory contains all of the source files for the new project, each of which is described below.

### _book/_markdown

This folder will contain all of the text of your project.When starting a new **b-ber** project, you will automatically be provided with three files:

1. [An example title page](https://github.com/triplecanopy/b-ber/blob/master/Demos/my-project/_project/_markdown/project-name_title-page.md).
2. [An example chapter](https://github.com/triplecanopy/b-ber/blob/master/Demos/my-project/_project/_markdown/project-name-chapter-01.md).
3. [An example colophon](https://github.com/triplecanopy/b-ber/blob/master/Demos/my-project/_project/_markdown/project-name_colophon.md).


### _book/_fonts/

Custom fonts for the new project are stored here.

###_book/_images/

Images for the project. (**b-ber** does not currently support external image links, so all the projects images should be located here.)

### _book/_javascripts/

**b-ber** starts off new projects with a base `application.js` that normalizes some behaviour for e-readers. Additional JavaScript files can be added here, or `application.js` can be customized. **b-ber** does not guarantee in what order the JavaScripts will be injected into the XHTML files after build.

### _book/_stylesheets/

**b-ber** includes a default set of styles internally (its `default` 'theme').  The base styles (font-family, colors, etc) can be overridden in `variable-overrides.scss`, and additional custom styles can be added to `style-overrides.scss`.  When **b-ber** builds the stylesheet, it guarantees the following order of building the `SCSS`:
**TK link to files, which currently aren't being generated.**
 - `variable-overrides.scss`
 - (theme styles)
 - `styles-overrides.scss`


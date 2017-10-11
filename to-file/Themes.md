::: chapter:themes

# `b-ber` Themes

`b-ber` comes packaged with two themes, `b-ber-theme-serif` and `b-ber-theme-sans`.  A user can activate a theme on the command line using the `bber theme` command.  

When a theme is activated, it does three things:

1. Updates the `config.yml` file with the new theme name
1. Copy over any assets in the theme directory (sprites, fonts, etc) to the appropritate top-level directory
1. Create a `_settings.scss` and `_overrides.scss` in the `_project/_stylesheets/<theme-name>` directory

If `_settings.scss` or `_overrides.scss` already exist in the `_project/_stylesheets/<theme-name>` directory, `b-ber` will not overwrite them.

## Setting the Theme

`b-ber` Comes with a `serif` and `sans-serif` theme.  Change them using the `theme` command on the CLI.

```sh
$ bber theme --list

The following themes are available:
  ✔ b-ber-theme-serif
  - b-ber-theme-sans
  - another-test-theme
  - my-test-theme
```

```sh
$ bber theme --set=b-ber-theme-sans
  Created [_project/_stylesheets/b-ber-theme-sans/_settings.scss]
  Successfully set theme theme to [b-ber-theme-sans]
```

This will add a new directory to the `_project/_stylesheets/` directory with an overrides file, and a theme settings file. It will also copy any 

## Using the `_settings.scss` File

The `_settings.scss` file contains a list of variables for adjusting the appearance of the theme.  

```scss
// _settings.scss
$white: #fff    !default;
$black: #222    !default;
$grey: #eee     !default;
$info: #5050c5  !default;
```

Update the variables to customize the theme.

## Using the `_overrides.scss` File

`b-ber` guarantees that the styles `_overrides.scss` will be the last entries to the bundled `application.css` that is injected into the XHTML.  Add any custom overrides here.

## Developing Custom Themes

Themes are written in SCSS.  Currently there is no support for alternative CSS pre-processers.

Adding custom themes is a five step process.  The code below can be used as a template (i.e., copy/pasted) for developing new themes 

1. Create the `_settings.scss` file
1. Add the core theme SCSS, as well as any fonts and images that the theme uses
1. Create an `index.js` with a list of the theme's assets
1. Add a themes directory to the project containing the new theme
1. Add a `themes_directory` entry to the `config.yml`

A completed theme's structure will look something like this:

```
my-theme
  ├── _settings.scss
  ├── application.scss
  ├── fonts
  │   └── MyFont.otf
  ├── images
  │   └── sprites.png
  ├── index.js
```

### 1. Create the `_settings.scss`

List all the variables and mixins that you want to be made available to the end-user

```scss
// _settings.scss

$black: #222;
$white: #fff;
```

### 2. Add the Core Theme Styles 

Create an entry-point SCSS file for the styles.  You can `import` other files or libraries as you like, and `b-ber` will pick these up during compilation.

```scss
// application.scss

@import 'settings';

body {
    font-size: 1em;
}
```

### 3. Create the `index.js` 

List all of the assets that you're theme is using here, and define an entry point for the theme.  The entry point is a relative path to the main SCSS file.

You can copy, paste, and modify the code below for your own `index.js` file:

```js
module.exports = {
    name: 'my-theme',               // Required, must be a unique name
    entry: './application.scss',    // A relative or absolute path to the main SCSS file
    fonts: [                        // An array of the fonts used in the theme, or just an empty array
        'MyFont.otf'
    ]                       
    images: [                       // An array of the images used in the theme, or just an empty array
        'sprites.png'
    ],
}
```

### 4. Add a Themes Directory 

The themes directory can live in a project, or anywhere on your computer.  In this case, we're including it in the project itself:

```
my-project
  ├── README.md
  ├── _project
  ...
  ├── config.yml
  ├── my-themes
  │   └── my-theme
  │       ├── _settings.scss
  │       ├── application.scss
  │       ├── fonts
  │       │   └── MyFont.otf
  │       ├── images
  │       │   └── sprites.png
  │       └── index.js
  ...
```

### 5. Tell `b-ber` Where you're storing your themes

Do this by adding a `themes_directory` entry to the main `config.yml` file:

```yaml
env: production
theme: b-ber-theme-sans
src: _project
dist: project
themes_directory: ./my-themes
```

If you're using a theme on multiple projects, you can store the theme in a higher-level directory on your machine and reference the path from the individual `config.yml` files:

```
├── my-projects
│       ├── my-first-project
│       │     ├── config.yml
│       │     ├── _project
│       │     ...
│       └── my-second-project
│             ├── config.yml
│             ├── _project
│             ...
├── my-themes
        └── my-theme
              ├── _settings.scss
              ├── application.scss
              ├── fonts
              │   └── MyFont.otf
              ├── images
              │   └── sprites.png
              └── index.js

```

```yaml
# my-first-project/config.yml

env: production
theme: my-theme
src: _project
dist: project
themes_directory: ../my-themes
```

```yaml
# my-second-project/config.yml

env: production
theme: my-theme
src: _project
dist: project
themes_directory: ../my-themes
```

::: exit:themes


  

# Configuring the Build

The build configuration is set in the `config.yml` file in the project's root directory. Additionally, build-specific configuration files can be added to the project root to override specific settings if needed.

Supported options are outlined in the table below.


<table>
    <thead>
        <tr>
            <th>Property</th>
            <th>Default Value</th>
            <th>Supported values</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>env</code></td>
            <td><code>development</code></td>
            <td><code>development | production</code></td>
            <td>Current build environemnt</td>
        </tr>
        <tr>
            <td><code>theme</code></td>
            <td><code>b-ber-theme-serif</code></td>
            <td><code>any</code></td>
            <td>Name of the current theme. Must map to a name of a directory in the <code>themes</code> directory.</td>
        </tr>
        <tr>
            <td><code>src</code></td>
            <td><code>_project</code></td>
            <td><code>any</code></td>
            <td>Name of the source directory</td>
        </tr>
        <tr>
            <td><code>dist</code></td>
            <td><code>project</code></td>
            <td><code>any</code></td>
            <td>Prefix for the name of the build directory. When building an Epub, the output directory name will be <code>project-epub</code></td>
        </tr>
        <tr>
            <td><code>ibooks_specified_fonts</code></td>
            <td><code>false</code></td>
            <td><code>true | false</code></td>
            <td>Sets the <code>ibooks:specified-fonts</code> option in the <code>content.opf</code>. Set this to <code>true</code> if you're including custom fonts.</td>
        </tr>
        <tr>
            <td><code>themes_directory</code></td>
            <td><code>null</code></td>
            <td><code>String</code></td>
            <td>Defines the themes directory for user-made themes.</td>
        </tr>
        <tr>
            <td><code>autoprefixer_options</code></td>
            <td><code>browsers: ['last 2 versions', '> 2%'], flexbox: 'no-2009'</code></td>
            <td><code>Object<any></code></td>
            <td>Define the autoprefixer options to be used when parsing SCSS. See [here](https://github.com/postcss/autoprefixer#options) for details.</td>
        </tr>
        <tr>
            <td><code>ignore</code></td>
            <td><code>null</code></td>
            <td><code>Array</code></td>
            <td>Ignores files or folders. Useful when used with build-specific configuration files for omitting unneeded assets</td>
        </tr>
        <tr>
            <td><code>base_url</code></td>
            <td><code>null</code></td>
            <td><code>String</code></td>
            <td>The base URL to map assets to during the <code>web</code> build</td>
        </tr>
        <tr>
            <td><code>remote_url</code></td>
            <td><code>null</code></td>
            <td><code>String</code></td>
            <td>The URL that the project will be served from when deploying the <code>reader</code> build</td>
        </tr>
        <tr>
            <td><code>private</code></td>
            <td><code>null</code></td>
            <td><code>true | false</code></td>
            <td>Injects a <code>robots</code> meta tag into the XHTML <code>head</code> elements during build with <code>follow</code>/<code>nofollow</code> and <code>index</code>/<code>noindex</code></td>
        </tr>
        <tr>
            <td><code>html_minify_options</code></td>
            <td><code>collapseWhitespace: true</code><br>
                <code>collapseInlineTagWhitespace: false</code><br>
                <code>html5: true</code><br>
                <code>keepClosingSlash: true</code><br>
                <code>removeAttributeQuotes: false</code><br>
                <code>removeComments: true</code><br>
                <code>removeEmptyAttributes: true</code><br>
                <code>removeScriptTypeAttributes: true</code>
                </td>
            <td><code>Object</code></td>
            <td>HTML minification options during production build. Supports options from the <a href="https://www.npmjs.com/package/html-minifier"><code>html-minifier</code></a> package</td>
        </tr>
    </tbody>
</table>

A sample configuration file is below for your copy/pasting needs :)

```yaml
env: development
src: _project
dist: project
ibooks_specified_fonts: false
theme: b-ber-theme-serif
themes_directory: ./themes
autoprefixer_options:
  browsers:
    - 'last 2 versions'
    - '> 2%'
  flexbox: no-2009
ignore:
  - _fonts/MaterialIcons-Regular.eot
  - _fonts/MaterialIcons-Regular.ttf
  - _fonts/MaterialIcons-Regular.woff
  - _fonts/MaterialIcons-Regular.woff2
base_url: /demos/my-book
remote_url: https://example.com/
private: true
```

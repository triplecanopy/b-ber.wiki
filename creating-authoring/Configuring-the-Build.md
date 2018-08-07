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
            <td><code>String&lt;development | production&gt;</code></td>
            <td>Current build environment</td>
        </tr>
        <tr>
            <td><code>theme</code></td>
            <td><code>b-ber-theme-serif</code></td>
            <td><code>String</code></td>
            <td>Name of the current theme. Must map to a name of a directory in the <code>themes</code> directory.</td>
        </tr>
        <tr>
            <td><code>src</code></td>
            <td><code>_project</code></td>
            <td><code>String</code></td>
            <td>Name of the source directory</td>
        </tr>
        <tr>
            <td><code>dist</code></td>
            <td><code>project</code></td>
            <td><code>String</code></td>
            <td>Prefix for the name of the build directory. When building an Epub, the output directory name will be <code>project-epub</code></td>
        </tr>
        <tr>
            <td><code>ibooks_specified_fonts</code></td>
            <td><code>false</code></td>
            <td><code>Bool</code></td>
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
            <td><code>[]</code></td>
            <td><code>Array&lt;String&gt;</code></td>
            <td>Ignores files or folders. Useful when used with build-specific configuration files for omitting unneeded assets</td>
        </tr>
        <tr>
            <td><code>base_url</code></td>
            <td><code>null</code></td>
            <td><code>String</code></td>
            <td>The base URL to map assets to during the <code>web</code> build</td>
        </tr>
        <tr>
            <td><code>base_path</code></td>
            <td><code>null</code></td>
            <td><code>String</code></td>
            <td>The path that will be appended to the URL for the <code>reader</code> build</td>
        </tr>
        <tr>
            <td><code>remote_url</code></td>
            <td><code>null</code></td>
            <td><code>String</code></td>
            <td>The URL where the project is hosted for the <code>reader</code> build</td>
        </tr>
        <tr>
            <td><code>reader_url</code></td>
            <td><code>null</code></td>
            <td><code>String</code></td>
            <td>The URL where the remote <code>reader</code> build is located</td>
        </tr>
        <tr>
            <td><code>bucket_url</code></td>
            <td><code>null</code></td>
            <td><code>String</code></td>
            <td>The S3 bucket URL where the remote project is located. Used during the <code>deploy</code> task</td>
        </tr>
        <tr>
            <td><code>private</code></td>
            <td><code>null</code></td>
            <td><code>Bool</code></td>
            <td>Injects a <code>robots</code> meta tag into the XHTML <code>head</code> elements during build with <code>follow</code>/<code>nofollow</code> and <code>index</code>/<code>noindex</code></td>
        </tr>
        <tr>
            <td><code>builds</code></td>
            <td><code>null</code></td>
            <td><code>Array&lt;Object&lt;label: String, url: String&gt;&gt;</code></td>
            <td>Label and URL for remotely hosted downloads</td>
        </tr>
        <tr>
            <td><code>epub | mobi | pdf | reader | sample | web</code></td>
            <td><code>null</code></td>
            <td><code>Object</code></td>
            <td>Custom build specific configuration settings. Accepts all properties of the main configuration file</td>
        </tr>
        <tr>
            <td><code>remote_javascripts</code></td>
            <td><code>null</code></td>
            <td><code>Array<String></code></td>
            <td>Remotely hosted JavaScripts. URLs added here will be injected into the HTML before the closing <code>body</code> tag</td>
        </tr>
        <tr>
            <td><code>remote_stylesheets</code></td>
            <td><code>null</code></td>
            <td><code>Array<String></code></td>
            <td>Remotely hosted stylesheets. URLs added here will be injected into the HTML's <code>head</code> element</td>
        </tr>
        <tr>
            <td><code>ui_options</code></td>
            <td><code>'navigation': { 'header_icons': {'info': true, 'home': true, 'downloads': true, 'toc': true}, 'footer_icons': {'chapter': false, 'page': true}}</code></td>
            <td><code>Object<any></code></td>
            <td>Defines UI display settings for <code>header</code> and <code>footer</code> navigation icons in the <code>reader</code> build. Object labels accept boolean values</td>
        </tr>
    </tbody>
</table>

A sample configuration file is below for your copy and pasting needs:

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
  - _project/_fonts/
  - _project/_images/my-image.jpg
base_url: /demos/my-book
base_path: /demos/my-book
reader_url: https://s3.amazonaws.com/my-bucket/my-object/project-reader
remote_url: https://s3.amazonaws.com/my-bucket/my-object
bucket_url: s3://my-bucket/my-object
remote_url: https://example.com/
private: false
remote_javascripts: 
  - https://my-analytics.js
remote_stylesheets: 
  - https://my-remote-styles-1.css
  - https://my-remote-styles-2.css
builds:
  -
    url: https://s3.amazonaws.com/my-bucket/my-object/my-book.epub
    label: My Book (Epub Version)
  -
    url: https://s3.amazonaws.com/my-bucket/my-object/my-book.pdf
    label: My Book (PDF Version)


# Build-specific settings
epub:
  theme: b-ber-theme-sans

reader:
  private: true
  ignore:
    - _project/_images/my-image.jpg
    - _project/_images/another-image.jpg

web: 
  remote_javascripts: 
    - https://my-analytics.js

ui_options:
  navigation:
    header_icons:
      home: true
      toc : true
      downloads : true
      info: true
    footer_icons: 
      page : true
      chapter : true
```

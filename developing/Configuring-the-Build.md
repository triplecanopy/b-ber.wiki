# Configuring the Build

The build configuration is set in the `config.yml` file in the project's root directory. Supported options are outlined in the table below.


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
            <td>Prefix for the name of the build directory. When building an Epub, the output directory name will be `project-epub`</td>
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
    </tbody>
</table>

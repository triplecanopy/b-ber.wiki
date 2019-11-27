# b-ber quick start

Below please find a simple set of instructions to make your first project after [Installing b-ber](https://github.com/triplecanopy/b-ber/wiki/Installing-b-ber).

1. Open up terminal and create the project anywhere on your file system:

```
$ bber new "my-project"
```

This will generate all the files to start your project. Find out more in the [Creating content](/triplecanopy/b-ber/wiki/creating-content) page of the wiki. 

2. Open up the directory where the new project was created:

```
$ cd my-project
```

3. Open up the folder in an editor like [Sublime Text](https://www.sublimetext.com/) or [Atom](https://atom.io/).

4. Add some information to your [metadata file](https://github.com/triplecanopy/b-ber/wiki/Adding-metadata). This is recommended as a first step since the metadata file is used to generate a [cover image](https://github.com/triplecanopy/b-ber/wiki/adding-a-cover-image) if none is present, and makes working with your projects easier to preview and organize.

5. Preview the [Reader](/triplecanopy/b-ber/wiki/Output-formats#reader) in a browser. The [Reader](/triplecanopy/b-ber/wiki/Output-formats#reader) build is a deployment-ready website that renders content in a horizontally scrolling reading application. When running b-ber locally, Browsersync automatically refreshes the browser after you [edit your markdown files](triplecanopy/b-ber/wiki/Authoring-and-editing-content) or adjust the project's [styles](/triplecanopy/b-ber/wiki/Adding-Custom-Styles).

```
$ bber serve reader
```

6. Edit one or all of the [files generated](https://github.com/triplecanopy/b-ber/wiki/creating-content#_project_markdown) when the project was created.

7. After you've added the content and previewed it in the Reader, stop the server:

<kbd>CTRL</kbd> + <kbd>C</kbd>

8. Build all formats of the project:

```
$ bber build
```

9. In your project folder all formats—EPUB 3, Mobi/KF8, static website folder, PDF, and an XML file--will have been created.
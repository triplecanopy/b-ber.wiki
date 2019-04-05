## Developer Quick-Start

The `b-ber` repository is a monorepo that is managed with [Lerna](https://lernajs.io/). This means that a number of `b-ber` packages are published to `npm` from the same codebase.

### Install Lerna

```
$ npm i -g lerna
```

### Clone the Repo and Install Dependencies

```
$ git clone https://github.com/triplecanopy/b-ber.git
$ cd b-ber 
$ npm i
$ lerna bootstrap
```

### Development (General)

Watch for changes in all packages from the repo's root by running 

```
$ npm run watch
```

The `npm run watch` command can also be used in any of the package directories. 

### Development (`b-ber-reader`)

The `b-ber-reader` is a React app built with Webpack. For development, an Express server can be started to preview books in a .gitignored `epub` directory in `packages/b-ber-reader`

```
./b-ber-reader
├── epub
│   ├── test-epub
│   │   ├── META-INF
│   │   │   └── container.xml
│   │   ├── OPS
│   │   │   ├── content.opf
│   │   │   ├── fonts
│   │   │   ├── images
│   │   │   ├── javascripts
│   │   │   ├── media
│   │   │   ├── stylesheets
│   │   │   ├── text
```

To test out projects with the `b-ber-reader`, add epubs to the `packages/b-ber-reader/epub` directory, start the server and launch the reader app:

```
$ cd packages/b-ber-reader
$ npm start
```

The Express server will serve the contents of the `epub` directory. Note that this is not guaranteed to work with books that have not been created by `b-ber`.


### Testing

From the project root or from any individual package directory run 

```
$ npm test
```

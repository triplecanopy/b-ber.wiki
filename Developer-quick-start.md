# Developer quick start

## Development (general)

Watch for changes in all packages from the repository's root by running: 

```
$ npm run watch
```

The `npm run watch` command can also be used in any of the package directories. 

## Development (Reader)

The *Reader* is a [React](https://reactjs.org/) app built with [webpack](https://webpack.js.org/). For development, an [Express](https://expressjs.com/) server can be started to preview books in a Git ignored `epub` directory in `packages/b-ber-reader`.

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

To test out projects with the Reader, add EPUBs to the `packages/b-ber-reader/epub` directory, start the server, and launch the Reader:

```
$ cd packages/b-ber-reader
$ npm start
```

The Express server will serve the contents of the `epub` directory. Note that this is not guaranteed to work with books that have not been created by b-ber.

## Testing

From the project root or from any individual package directory run: 

```
$ npm test
```

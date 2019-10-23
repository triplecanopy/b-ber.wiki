# Installing b-ber for development

The b-ber repository is a monorepo that is managed with [Lerna](https://lerna.js.org/). This means that a number of b-ber packages are published to npm from the same codebase.

## Clone the repository and install dependencies

```
$ git clone https://github.com/triplecanopy/b-ber.git
$ cd b-ber
$ npm i
$ npm run bootstrap
$ npm run build
```

## Link the b-ber command line tools

To use to the b-ber CLI, use either [`npm link`](#npm-link-method) or [create an alias](#bash-alias-method) to the `b-ber-cli` package.

### Linking with npm

```
$ cd path/to/b-ber/packages/b-ber-cli
$ npm unlink
$ cd path/to/b-ber
$ git pull origin master
$ npm i
$ npm run bootstrap
$ cd path/to/b-ber/packages/b-ber-cli
$ npm link
```

### Creating an Alias

This method allows you to run `bber` commands without having to re-link the package whenever a file changes.

1. Add an alias to `bber` as `_bber` in your `.bash_profile` / `.zshrc` / or whichever file is loaded at startup. `.bash_profile` is used an an example below.

**Note**: Take notice of the leading underscore in the alias `_bber`.

```
$ cd path/to/b-ber
$ git pull origin master
$ npm i
$ npm run bootstrap
$ echo "alias _bber=\"$(pwd)/packages/b-ber-cli/dist/index.js\"" >> ~/.bash_profile
```

2. Reload the shell.

```
$ source ~/.bash_profile
```

3. Test that everything is working.

```
$ _bber --version
```

## Updating b-ber

```
$ git pull origin master
$ npm run bootstrap
$ npm run build
```

## Installing `b-ber` for Development TEST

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
$ npm run build
```

### Link the `b-ber` Command Line Tools

To use to the `bber` CLI, use either [`npm link`](#npm-link-method), or [create an alias](#bash-alias-method) to the `b-ber-cli` package.

#### `npm link` Method

```
$ cd path/to/b-ber/packages/b-ber-cli
$ npm unlink
$ cd path/to/b-ber
$ git pull origin master
$ npm i
$ lerna bootstrap
$ cd path/to/b-ber/packages/b-ber-cli
$ npm link
```

If errors occur during re-linking, it may be necessary to remove all `node_modules` directories and reinstall each packages' dependencies. After removing the `node_modules` directories, run the following:

```
$ npm i
```

#### `bash` Alias Method

This method allows you to run `bber` commands without having to re-link the package whenever a file changes.

1. Add an alias to `bber` as `_bber` in your `.bash_profile` / `.zshrc` / or whichever file is loaded at startup. `.bash_profile` is used an an example below.

**Note**<br>Take notice of the leading underscore in the alias `_bber`

```
$ cd path/to/b-ber
$ git pull origin master
$ npm i
$ echo "alias _bber=\"$(pwd)/packages/b-ber-cli/dist/index.js\"" >> ~/.bash_profile
```

2. Reload the shell.

```
$ source ~/.bash_profile
```

3. Test that everything is working. 

```
$ _bber
```

After creating the symlink, you can `npm run watch` the `b-ber` repository directory for speedier development.


### Updating `b-ber`

```
$ git pull origin master
$ lerna bootstrap
$ npm run build
```

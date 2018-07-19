# Installing b-ber

# `b-ber` is now Available on `npm`!

1. Remove any existing `b-ber`s:

```
$ npm rm -g @canopycanopycanopy/b-ber-cli \
            @canopycanopycanopy/b-ber-grammar \
            @canopycanopycanopy/b-ber-lib \
            @canopycanopycanopy/b-ber-logger \
            @canopycanopycanopy/b-ber-reader \
            @canopycanopycanopy/b-ber-resources \
            @canopycanopycanopy/b-ber-shapes \
            @canopycanopycanopy/b-ber-tasks \
            @canopycanopycanopy/b-ber-templates \
            @canopycanopycanopy/b-ber-themes
```

2. Install the latest **canary** `b-ber`. Replace `[LATEST CANARY VERSION]` in each of the lines below with the version number of the latest canary release (which can be found by visiting a [package page](https://www.npmjs.com/package/@canopycanopycanopy/b-ber-lib) and looking under **Current Tags > Canary**); e.g., `@canopycanopycanopy/b-ber-lib@0.1.0-alpha.5448342b`.

```
$ npm i -g @canopycanopycanopy/b-ber-cli@[LATEST CANARY VERSION] \
           @canopycanopycanopy/b-ber-grammar@[LATEST CANARY VERSION] \
           @canopycanopycanopy/b-ber-lib@[LATEST CANARY VERSION] \
           @canopycanopycanopy/b-ber-logger@[LATEST CANARY VERSION] \
           @canopycanopycanopy/b-ber-reader@[LATEST CANARY VERSION] \
           @canopycanopycanopy/b-ber-resources@[LATEST CANARY VERSION] \
           @canopycanopycanopy/b-ber-shapes@[LATEST CANARY VERSION] \
           @canopycanopycanopy/b-ber-tasks@[LATEST CANARY VERSION] \
           @canopycanopycanopy/b-ber-templates@[LATEST CANARY VERSION] \
           @canopycanopycanopy/b-ber-themes@[LATEST CANARY VERSION]
```

More updates coming soon.

---

## Basic

### With `npm`

```console
$ npm i -g b-ber
```

### With `yarn`

```console
$ yarn global b-ber
```

## For Development

The `b-ber` repository is a monorepo that is managed with [Lerna](https://lernajs.io/). This means that a number of `b-ber` packages are published to `npm` from the same codebase.

### Install Lerna

```console
$ npm i -g lerna
```

### Clone the Repo and Install Dependencies

```sh
$ git clone https://github.com/triplecanopy/b-ber.git
$ cd b-ber 
$ yarn
$ lerna bootstrap
```

### Link the `bber` Command Line Tools

To use to the `bber` CLI commands, either `npm link` ❶, or create a bash alias ❷ to, the the `b-ber-cli` package.

#### ❶ `npm link` Method

```console
$ cd b-ber/packages/b-ber-cli
$ npm link
$ bber # If everything went well, the `bber` command is now available, and you should see the following output

    Usage: bber <command> [options]

    Where <command> is one of:

    ...
```


Make sure to un-link `bber` before pulling any new changes.

```console
$ npm rm -g b-ber-cli
$ git pull origin master
```

Once changes have been pulled, its necessary to re-install dependencies before re-linking.  

If errors occur during re-linking, it may be necessary to remove `b-ber/node_modules` and `b-ber/packages/b-ber-cli/node_modules`

#### ❷ `bash` Alias Method

This method allows you to run `bber` commands without having to re-link the package each time the JavaScript is edited. 

1. Add an alias to `bber` as `_bber` in your `.bash_profile` / `.zshrc` / or whichever file is loaded at startup. `.bash_profile` is used an an example below.

**Note**<br>Take notice of the leading underscore in the alias `_bber`

```
$ cd /path/to/bber/repo
$ echo "alias _bber=\"$(pwd)/packages/b-ber-cli/dist/index.js\"" >> ~/.bash_profile
```

2. Reload the shell

```
$ source ~/.bash_profile
```

3. Test that everything is working. 

```
$ _bber
```

```console

    Usage: bber <command> [options]

    Where <command> is one of:
    
    ...
```


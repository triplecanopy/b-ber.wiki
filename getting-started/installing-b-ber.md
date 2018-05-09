# Installing b-ber

# `b-ber` is now Available on `npm`!

Install (or update to) the latest **canary** version with either `npm` or `yarn`:

```
$ npm i -g @canopycanopycanopy/b-ber-cli@canary \
           @canopycanopycanopy/b-ber-grammar@canary \
           @canopycanopycanopy/b-ber-lib@canary \
           @canopycanopycanopy/b-ber-logger@canary \
           @canopycanopycanopy/b-ber-reader@canary \
           @canopycanopycanopy/b-ber-resources@canary \
           @canopycanopycanopy/b-ber-shapes@canary \
           @canopycanopycanopy/b-ber-tasks@canary \
           @canopycanopycanopy/b-ber-templates@canary \
           @canopycanopycanopy/b-ber-themes@canary
```

```
$ yarn add global @canopycanopycanopy/b-ber-cli@canary \
                  @canopycanopycanopy/b-ber-grammar@canary \
                  @canopycanopycanopy/b-ber-lib@canary \
                  @canopycanopycanopy/b-ber-logger@canary \
                  @canopycanopycanopy/b-ber-reader@canary \
                  @canopycanopycanopy/b-ber-resources@canary \
                  @canopycanopycanopy/b-ber-shapes@canary \
                  @canopycanopycanopy/b-ber-tasks@canary \
                  @canopycanopycanopy/b-ber-templates@canary \
                  @canopycanopycanopy/b-ber-themes@canary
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

To use to the `bber` CLI commands, either `npm link` ❶, or create a bash alias ❷ to, the the `b-ber-create` package.

#### ❶ `npm link` Method

```console
$ cd b-ber/packages/b-ber-create
$ npm link
$ bber # If everything went well, the `bber` command is now available, and you should see the following output

    Usage: bber <command> [options]

    Where <command> is one of:

    ...
```


Make sure to un-link `bber` before pulling any new changes.

```console
$ npm rm -g b-ber-create
$ git pull origin master
```

Once changes have been pulled, its necessary to re-install dependencies before re-linking.  

If errors occur during re-linking, it may be necessary to remove `b-ber/node_modules` and `b-ber/packages/b-ber-create/node_modules`

#### ❷ `bash` Alias Method

This method allows you to run `bber` commands without having to re-link the package each time the JavaScript is edited. 

Add the following to your `.bash_profile` / `.zshrc` / or whichever file is loaded at startup

```
BBER_DEV_PATH="/path/to/b-ber-create"
alias bber='${BBER_DEV_PATH}/node_modules/.bin/babel-node ${BBER_DEV_PATH}/src/bber-cli/index.es6'
```

Reload the shell, then test that everything is working.

```console
$ bber # If everything went well, the `bber` command is now available, and you should see the following output

    Usage: bber <command> [options]

    Where <command> is one of:

    ...
```


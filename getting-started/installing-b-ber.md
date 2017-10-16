# Installing b-ber

## Basic

TK NPM install

## For Development

Clone the repository and install dependencies:

```sh
$ git clone https://github.com/triplecanopy/b-ber-creator.git
$ cd b-ber-creator && yarn
```

Commands are now available in the CLI using by invoking `npm`'s `start` script:

```sh
$ yarn start --
```

### Running b-ber in Development Using `npm link`

Ensure that you're in the `b-ber-create` repository to link to the **b-ber** CLI commands

```sh
$ npm link
```

**b-ber** commands are now available globally using `bber`

```sh
$ pwd
  /path/to/b-ber-create-repo/
$ cd ../
$ bber create --name my-project
  info: Creating directory my-project
$ ls -1 my-project
  README.md
  _project
  config.yml
```

Before pulling changes to the b-ber-create repo un-link the global symlink

```sh
$ npm rm -g bber
$ git pull origin master
```

Once changes have been pulled, its necessary to re-install dependencies before re-linking

```sh
$ yarn
$ npm link
```

### Running b-ber in Development Using a `bash` Alias

Since **b-ber** requires all ES2015 to be transpiled before running, it's necessary to re-`npm link` every time an ES2015 file is changed. Therefore, creating simple `bash` alias to the `yarn start` command can speed up development.

The following aliases `_bber` to the **b-ber** repos `yarn start` command:

```sh
$ pwd
  /path/to/b-ber-create-repo/
$ echo alias=_bber=$(pwd)/node_modules/.bin/babel-node $(pwd)/src/bber-cli/index.es6 >> ~/.bash_profile
$ . ~/.bash_profile
$ cd ../
$ _bber

  Usage: bber <command> [options]
  ...
```

## Pragmatics

### `import` Rules

All local modules resolve to absolute paths using [babel-plugin-module-resolver](https://github.com/tleunen/babel-plugin-module-resolver):

```js
// no
import utils from '../../../bber-utils'

// yes
import utils from 'bber-utils'
```

See aliases in the [.babelrc](https://github.com/triplecanopy/b-ber-creator/blob/master/.babelrc) under `module-resolver`.
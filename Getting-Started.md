## Prerequisites and Dependencies

### Prerequisites for macOS
To begin using **b-ber** you must have Xcode command line tools installed.

1. Open up Termnail.app and verify that Xcode is not already installed

```console
$ xcode-select -p
```

If you see

```console
/Applications/Xcode.app/Contents/Developer
```

then Xcode is installed. Update Xcode by opening the AppStore, check the Updates tab, and update Xcode if it appears there.

Otherwise, download Xcode on the AppStore [here](https://itunes.apple.com/us/app/xcode/id497799835)

2. Install Xcode Command Line Tools

```console
$ xcode-select --install
```

Then click Install.

### Dependencies

### Install `Node.js` and `yarn`, and calibre

#### macOS, Linux, Windows
1. Download and install [Node.js](https://nodejs.org/en/download/)
1. Install yarn using your preferred method [here](https://yarnpkg.com/lang/en/docs/install/)
1. Install calibre from [here](https://calibre-ebook.com/download)

**b-ber** is dependent on a Calibre CLI command `ebook-convert`. 
Calibre must be added to your system path in order to enable its usage. 
example:

```bash
export PATH=$PATH:/Applications/calibre.app/Contents/MacOS
```

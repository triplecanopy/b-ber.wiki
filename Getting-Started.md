# Getting Started

## Prerequisites and Dependencies

### Prerequisites for macOS
To begin using **b-ber** you must have [Command Line Tools for Xcode](https://developer.apple.com/downloads/) installed.

1. Open up Terminal.app and verify that Xcode is not already installed.

```console
$ xcode-select -p
```

If you see:

```console
/Applications/Xcode.app/Contents/Developer
```

Xcode is installed. Update Xcode by opening the AppStore, check the Updates tab, and update Xcode if it appears there.

Otherwise, download Xcode on the AppStore [here](https://itunes.apple.com/us/app/xcode/id497799835)

2. Install Xcode Command Line Tools.

```console
$ xcode-select --install
```

Then click Install.

### Dependencies
**b-ber** is dependent on [Node.js](https://nodejs.org/) and the [Calibre CLI](https://calibre-ebook.com/).

#### Install on macOS, Linux, Windows
1. Download and install [Node.js](https://nodejs.org/en/download/)
1. Download and install [Calibre](https://calibre-ebook.com/download)

**b-ber** is dependent on a [Calibre CLI](https://manual.calibre-ebook.com/generated/en/cli-index.html) command, `ebook-convert`. 
Calibre must be added to your system path in order to enable its usage. 

For example:

```bash
export PATH=$PATH:/Applications/calibre.app/Contents/MacOS
```

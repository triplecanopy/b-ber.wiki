# Getting started

## Prerequisites and dependencies

### Prerequisites for macOS
To begin using b-ber you must have [Command Line Tools for Xcode](https://developer.apple.com/downloads/) installed.

1. **Open** Terminal.app and verify that Xcode is not already installed.

```
$ xcode-select -p
```

If you see:

```
/Applications/Xcode.app/Contents/Developer
```

Xcode is installed. Update Xcode by **opening** the [App Store](https://www.apple.com/ios/app-store/), **open** the Updates tab, and click **update** if Xcode is present. If Xcode is not installed, download Xcode on the [App Store](https://itunes.apple.com/us/app/xcode/id497799835) and follow the installation instructions.

2. Install Xcode Command Line Tools.

```
$ xcode-select --install
```

Click **Install**.

### Dependencies
b-ber is dependent on [Node.js](https://nodejs.org/) and the [Calibre CLI](https://calibre-ebook.com/).

#### Install on macOS, Linux, Windows
1. Download and install [Node.js](https://nodejs.org/en/download/).
1. Download and install [Calibre](https://calibre-ebook.com/download).

b-ber is dependent on a [Calibre CLI](https://manual.calibre-ebook.com/generated/en/cli-index.html) command, `ebook-convert`. 

Calibre must be added to your system path in order to enable its usage. 

For example:

```bash
export PATH=$PATH:/Applications/calibre.app/Contents/MacOS
```
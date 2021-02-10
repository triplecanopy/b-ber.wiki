# Getting started

## Prerequisites and dependencies

### Prerequisites for macOS

To begin using b-ber you must have [Command Line Tools for Xcode](https://developer.apple.com/downloads/) installed.

1. Open Terminal.app and verify that Xcode is not already installed.

```
$ xcode-select -p
```

If you see:

```
/Applications/Xcode.app/Contents/Developer
```

Xcode is installed. Update Xcode by opening the [App Store](https://www.apple.com/ios/app-store/), open the **Updates** tab, and click **update** if Xcode is present. If Xcode is not installed, download Xcode on the [App Store](https://itunes.apple.com/us/app/xcode/id497799835) and follow the installation instructions.

2. Install Xcode Command Line Tools.

```
$ xcode-select --install
```

Click **Install**.

### Dependencies

b-ber requires [Node.js](https://nodejs.org/) versions >= 10 and < 14, and [Calibre](https://calibre-ebook.com/) versions < 4.

#### Install on macOS, Linux, Windows

1. Download and install [Node.js](https://nodejs.org/en/download/).
1. Download and install [Calibre](https://download.calibre-ebook.com/3.html).

Add the [Calibre CLI](https://manual.calibre-ebook.com/generated/en/cli-index.html) tool called `ebook-convert`. 

Calibre must be added to your system path in order to enable its usage. 

For example:

```bash
export PATH="$PATH:/Applications/calibre.app/Contents/MacOS"
```

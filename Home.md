# b-ber

[![lerna](https://img.shields.io/badge/maintained%20with-lerna-cc00ff.svg)](https://lernajs.io/)
[![npm Version](https://badge.fury.io/js/b-ber.svg)](https://badge.fury.io/js/b-ber)
[![Build Status](https://travis-ci.com/triplecanopy/b-ber.svg?token=d5sXqMpXEby4v8y2wENP&branch=master)](https://travis-ci.com/triplecanopy/b-ber)
[![Coverage Status](https://coveralls.io/repos/triplecanopy/b-ber/badge.svg?branch=master)](https://coveralls.io/r/<account>/<repository>?branch=master)


**TK This should be the readme and we can have the sidebar TOC here/quick links.**

**b-ber** is an authoring environment application suite that generates an array of formats—ePubs, Mobis, PDFs, websites, and more—from canonical source documents written in markdown and custom syntax developed by Triple Canopy. 

**b-ber** uses MarkdownIt extensions (based on the [EPUB 3 Structural Semantics Vocabulary](https://idpf.github.io/epub-vocabs/structure/)) that describe intent that can be understood by a wide array of actors: writers, editors, designers, technologists, *and* machines. Working with a standards-compliant output reduces overhead in converting between formats and simplifies the process of tagging content with metadata, as well as improving a publication's searchability and its archivability.

**b-ber** can be run on a personal computer or on a server. This user manual was written for both beginners who would like to author projects, as well as developers who like to contribute to the project. In addition, the repository includes further documentation and the code is heavily commented.

To get started, click [here](/triplecanopy/b-ber/wiki/getting-started).

To see demo projects produced with b-ber that include all of the functionality described in this wiki, click any of the formats below:

- EPUB 3.0
- Mobi
- PDF TK
- Web
- IDML

## Summary of Features

- Builds static websites, pdfs, epubs, and mobi files;
- Generated output follows the EPUB 3.0 spec;
- Creates and embeds rich metadata in JSON-LD;
- Creates metadata that conforms to the `webpub` spec (_**TK: more about this, links etc**_);
- It is easy to override styles or build your own themes;
- Can be used as a utility library by accessing its component modules
- _**TK: mention how it's capable of being extended?**_

## Project Roadmap

- Readium integration
    - Including necessary changes (if any) for supporting Readium2 streamer
    - Update styles in b-ber themes to tie in more seamlessly with Readium's web reader
    - Generate WebPub manifests during build
    - Update generated metadata to take better advantage of the WebPub (or other) schemas
- Create a more 'pluggable' interface
    - Allowing users to create and integrate their own plugins
    - Allowing users to customize the build process
- Create integrations for third-party tools
    - Atom integration for authoring environment
- Ensure that b-ber runs smoothly on all supported operating systems and environments
- Improve logger for more granular control (and to look nicer)
- Continue to modularize b-ber
    - b-ber packages can continue to be extracted from the core b-ber package for maintainability and customizability

## Reporting Bugs

Issues should be reported at the b-ber project repository on GitHub, and be as descriptive as possible. Everyone is asked to use the issue template when creating a new issue. Issues should be tagged with the appropriately scoped label (b-ber/create, b-ber/theme, etc) if it's clear where the issue orginates. Other labels (bug, enhancement, etc) should also be applied when applicable.

## Contribution Guidelines

Pull requests are always welcome. It's best to send a quick heads up in case you would like to contribute so that streams don't cross. There's no styleguide, but a style of coding that's consistent with the existing codebase should be maintained.

## Code of Conduct

TK

## License

**TK**  
**b-ber** is released under license X that lets you do Y.
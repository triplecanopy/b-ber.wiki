# Audio

Audio files can be added to a project using either the `audio` or `audio-inline` directives. Audio files can be hosted either locally or remotely.

## Overview

The behaviour of the `audio` and `audio-inline` directives mimics that of the `video` and `video-inline` directives.

## Directive Syntax

### `audio`

The `audio` directive, when rendered into HTML, will add the poster image to the body of the book, which, when clicked, links to the corresponding full-size audio in the Figures section of the publication.

```
::: audio:my-id source:my-audio poster:poster-image.jpg
```

### `audio-inline`

The `audio-inline` directive, when rendered into HTML, will add the audio directly into the flow of the publication.

```
::: audio-inline:my-id source:my-audio poster:poster-image.jpg
```

## Supported Attributes

The **b-ber** audio element must be declared with an `id` and `source` attribute. The file name in the **b-ber** `source` attribute must not have an extension.

```
::: audio:my-id source:my-audio
```

The `audio` directive also supports all of the same attributes as the HTML5 Audio element. Boolean attributes must be assigned `yes`, or omitted.

* `autoplay`
* `autobuffer`
* `buffered`
* `controls`
* `loop`
* `mozCurrentSampleOffset`
* `muted`
* `played`
* `preload`
* `src`
* `volume`

**Note**: Using the `src` attribute will conflict with `b-ber`'s file management. Do not use that attribute.

## Markdown Extensions

The `audio` directive also supports an optional caption. Captions are added by enclosing a line of text within two colons directly underneath the audio.

## Samples

```
::: audio:my-unique-id source:my-audio poster:poster-image.jpg controls:yes
```

```
::: audio:my-unique-id source:my-audio poster:poster-image.jpg controls:yes
:: Here is the *caption* for my audio.<br/>Inline HTML is also supported here.
::
```

## Adding Local Audio

Add some audio files to the `_media` folder.  Audio files in different formats should all have the same base name.

### A Note on File Formats

**b-ber** suggests using a number of different formats to support various build types. For the `web` build, it's best practice to include the `mp3` and `oga` (OGG audio) formats. For Epub builds, iBooks requires an .m4a file to play audio. Note that, for video, the Apple-specific encoding is not required, although this is not the case with audio for iBooks.

```
_project/_media
            ├── my-audio.m4a
            ├── my-audio.mp3
            └── my-audio.oga
```

Add the `audio` directive to the Markdown.

```
# My Audio

::: audio:my-unique-id source:my-audio controls:yes
```

**Note**: iBooks requires that the `controls` attribute is specifed, or users will be unable to play the audio.

When building the the book, **b-ber** will add the sources that match the file name (without extension) that's defined in the `source` attribute.

```html
<audio id="_my-unique-id" controls="controls">
    <source src="../media/sample-audio.m4a" type="audio/mp4"/>
    <source src="../media/sample-audio.mp3" type="audio/mpeg"/>
    <source src="../media/sample-audio.ogg" type="audio/ogg"/>
    <p>Your device does not support the HTML5 Audio API.</p>
</audio>
```

Note that **b-ber** always includes fallback text in case none of the media sources are supported on the end-user's browser or device.

## Adding Remote Audio

Add the `audio` directive to the Markdown with the audio file's URL as the `source` attribute. Don't forget to quote the `source` attribute if the URL contains spaces. For remote audio, the `source` attribute must contain the file extension (.mp3, .ogg, etc).

```
# My Audio

::: audio:my-unique-id source:'http://techslides.com/demos/samples/sample.mp3' controls:yes
```

**Note**: iBooks does *not* require .m4a files when the audio is hosted remotely.


## Notes on Formatting Files

- For best results, poster images should be sized for a 16:9 aspect ratio (approx. 888 &times; 500 pixels)
- For web-only projects, it's necessary to include, at minimum, both the `ogg` and `mp3` file formats

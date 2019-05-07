# Known Issues

## Kindle (Mobi/KF8 build type)

| Device | Issue |
|---|---|
| Paperwhite | Image linking (back/forward between body and figures) does not work on a single 'tap', but only for links to audio and video pages. The image in the body text must be held until the user is prompted to enlarge the image or navigate to the `figures` section. This behaviour does *not* affect normal image figure linking, however |
| Paperwhite | Pagebreaks before and after are not respected for inline-figures that are embedded within a dialogue directive. This probably has to do with how calibre inserts pagebreaks into the document |
| Paperwhite | Footnotes appear two-at-a-time in the pop-up. |
| Paperwhite | Footnotes have a back-link (the little arrow) in the pop-up.  This can be removed during build, but we'll need to decide if we're OK with removing the capability to navigate back and forth entirely as a fallback, in case versions of kindle do not support the pop-up footnote behaviour |
| Paperwhite | Paragraphs in footnotes are indented.  This *might* be possible to resolve by removing the `p` tags in the list elements, but would require hacking into the MD parser |

## Google Play (EPUB build type)
| Device | Issue |
|---|---|
| iOS, Desktop | Audio and video do not render, nor are fallbacks displayed to the user. In addition, opening web inspector shows that the A/V elements are stripped entirely from the book.  Google Play support has confirmed that this will not be fixed |

## iBooks (EPUB build type)
| Device | Issue |
|---|---|
| iOS, Desktop | Outbound links do not function in footnote pop-up windows. Links are highlighted, but do not respond to click events   |
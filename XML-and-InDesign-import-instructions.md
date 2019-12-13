# XML and InDesign import instructions

These instructions are for installing several extend scripts and importing the [XML/IDML](https://github.com/triplecanopy/b-ber/wiki/Output-formats#xmlidml) file into InDesign. The template file provided is for demonstration purposes only and currently may not have full support for all design and layout styles.

## Installation

1. Download the InDesign scripts and template in the [b-ber-demos](https://github.com/triplecanopy/b-ber-demos/tree/master/xml-indesign) repository.

2. Install the b-ber [extendscripts](https://github.com/triplecanopy/b-ber-demos/tree/master/xml-indesign/extendscripts) in InDesign.

Ensure the Scripts Panel is visible:

![install-1](https://raw.githubusercontent.com/triplecanopy/b-ber-demos/master/xml-indesign/wiki-images/b-ber-xml-install-1.jpg?token=AAHO6UDEAQBZLRRHFYDT4YK57S6NM)

Open the Scripts Panel, right-click on the User directory, and select Reveal in Finder:

![install-2](https://raw.githubusercontent.com/triplecanopy/b-ber-demos/master/xml-indesign/wiki-images/b-ber-xml-install-2.jpg?token=AAHO6UFOALHPVPLJOF4UGCC57S6PG)

Copy the scripts from the b-ber-IDML repository into the Scripts/User directory. The newly installed scripts should now appear in InDesign's Scripts Panel.

![install-3](https://raw.githubusercontent.com/triplecanopy/b-ber-demos/master/xml-indesign/wiki-images/b-ber-xml-install-3.jpg?token=AAHO6UBDUUQDLQYDEARF7ES57S6QI)

## Importing XML Documents to InDesign

1. Generate an XML file with b-ber from a project directory:

```
$ bber build xml
```

2. Open a [b-ber template](https://github.com/triplecanopy/b-ber-demos/tree/master/xml-indesign/templates) in InDesign:

![import-1](https://raw.githubusercontent.com/triplecanopy/b-ber-demos/master/xml-indesign/wiki-images/b-ber-xml-import-1.jpg?token=AAHO6UAAEZ3UNRK3E2V6CDC57S6RM)

3. Import the XML file into InDesign by selecting **File > Import XML...**:

![import-2](https://github.com/triplecanopy/b-ber-demos/blob/master/xml-indesign/wiki-images/b-ber-xml-import-2.jpg?raw=true)

Ensure the import settings match the following:

![import-3](https://github.com/triplecanopy/b-ber-demos/blob/master/xml-indesign/wiki-images/b-ber-xml-import-3.jpg?raw=true)

The content of the XML file is now visible in the document:

![import-4](https://github.com/triplecanopy/b-ber-demos/blob/master/xml-indesign/wiki-images/b-ber-xml-import-4.jpg?raw=true)

4. Ensure the styles have been properly mapped by selecting **Map Tags to Styles** from the **Structure Panel**:

![import-4](https://github.com/triplecanopy/b-ber-demos/blob/master/xml-indesign/wiki-images/b-ber-xml-import-5.jpg?raw=true)

5. Open the **Scripts Panel**:

![import-5](https://github.com/triplecanopy/b-ber-demos/blob/master/xml-indesign/wiki-images/b-ber-xml-import-6.jpg?raw=true)

6. Run the **serif-master** script:

![import-6](https://github.com/triplecanopy/b-ber-demos/blob/master/xml-indesign/wiki-images/b-ber-xml-import-7.jpg?raw=true)

## Scripts functionality

Detailed documentation for all scripts can be found inline in the files. Below is a brief overview of each file:

- The **serif-master.js** script runs each script required for the b-ber-theme-serif theme.
- The **pagebreak.js** script replaces HTML `<pagebreak>` and `<br>` characters with InDesign specific `framebreak` and `line break` characters.
- The **img-resize.js** script programmatically resizes all images. A dialog window will prompt the user to enter how many columns wide the inline figures should formatted. The default is set to 8.5 columns. 
- The **serif-adjustments.js** script programmatically applies text indentation to `<p>` elements and formats special-case `<h1>` tags.
- The **nested-style-override.js** script programmatically applies style specifications to nested child elements which are not natively supported by InDesign character and paragraph styles.


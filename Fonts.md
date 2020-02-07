# Adding custom fonts
To add custom fonts to your game, you will have to:
 1. [Generate binary font and texture files][1]
 2. [Add the custom font to the resources][2]

## Generate binary font and texture files
In order for your custom font to be recognized inside osu!framework, you will have to convert it into a binary font with texture files alongside it.
To start off, you'll need to download and install [BMFont by AngelCode][3] for converting the font.
After installation, run the app and load [this configuration](https://github.com/ppy/osu-framework/blob/master/osu.Framework/Resources/Fonts/bmfont.bmfc) by downloading it in order to generate the correct character range for use.
| 1 | 2 |
|---|---|
| ![Load the required configuration #1](https://i.imgur.com/qtndF0T.png) | ![Load the required configurations #2](https://i.imgur.com/dhUJnK7.png)
| | |
Next, you can 

## Add the custom font to the resources

[1]: #genearte-binary-font-and-texture-files
[2]: #add-the-custom-font-to-the-resources
[3]: https://www.angelcode.com/products/bmfont
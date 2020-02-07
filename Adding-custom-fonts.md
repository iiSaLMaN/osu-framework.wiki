To add custom fonts to your game, you will have to:
 1. [Generate binary font and texture files][1]
 2. [Add the custom font to the resources][2]

## Generate binary font and texture files
In order for your custom font to be recognized inside osu!framework, you will have to convert it into a binary font with texture files alongside it.

To start off, you'll need to download and install [BMFont by AngelCode][3] for converting the font, then run it and load [this configuration](https://github.com/ppy/osu-framework/blob/master/osu.Framework/Resources/Fonts/bmfont.bmfc) in order to generate the correct character range for use, steps showcased below.

| ![Load the required configurations #1](https://i.imgur.com/qtndF0T.png) | ![Load the required configurations #2](https://i.imgur.com/dhUJnK7.png)
|---|---|

---

Next, you can set up the tool into using your custom font properly by going into the font settings and selecting "Font", modifying "Bold" and "Italics":
| ![Set up tool settings](https://i.imgur.com/XfD7Duq.png) |
|---|

## Add the custom font to the resources

[1]: #genearte-binary-font-and-texture-files
[2]: #add-the-custom-font-to-the-resources
[3]: https://www.angelcode.com/products/bmfont
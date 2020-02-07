In this tutorial, you will learn how to add custom fonts into your game and use it. For doing that, you will have to accomplish these steps in order:
 1. [Generate binary font and texture files][1]
 2. [Add the custom font to the resources][2]

## Generate binary font and texture files
In order for your custom font to be recognized inside osu!framework, you will have to convert it into a binary font with texture files alongside it.

To start off, you'll need to download and install [BMFont by AngelCode][3] for converting the font, then run it and load [this configuration](https://github.com/ppy/osu-framework/blob/master/osu.Framework/Resources/Fonts/bmfont.bmfc) in order to convert the font properly with correct character range:

| ![Load the required configurations #1](https://i.imgur.com/qtndF0T.png) | ![Load the required configurations #2](https://i.imgur.com/dhUJnK7.png)
|---|---|

**Note: Do not click on any character cell shown in the application, doing that will modify the selected character range which may cause unwanted behaviour with the converted font.**

---

Next, you have to set up the tool into using your custom font properly by going into the font settings and selecting your custom font and check/uncheck `Bold` and `Italics`:
| ![Set up tool settings](https://i.imgur.com/XfD7Duq.png) |
|---|

---

And lastly, converting the font can be accomplished by saving it wherever you want inside your `Resources` folder, which then will be pointed out to later:
| ![Save binary font #1](https://i.imgur.com/l1rqexx.png) | ![Save binary font #2](https://i.imgur.com/FtsomGj.png) |
|---|---|

## Add the custom font to the resources

[1]: #genearte-binary-font-and-texture-files
[2]: #add-the-custom-font-to-the-resources
[3]: https://www.angelcode.com/products/bmfont
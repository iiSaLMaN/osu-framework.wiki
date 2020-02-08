In this tutorial, you will learn how to add custom fonts into your game and use it. For doing that, you will have to accomplish these steps in order:
 1. [Generate binary font and texture files][1]
 2. [Add the custom font to the resources][2]

## Generate binary font and texture files
For the custom font to be recognized inside osu!framework, you will have to convert it into a binary font with texture files alongside it.

To start, you'll need to download and install [BMFont by AngelCode][3] for converting the font, then run it and load [this configuration](https://github.com/ppy/osu-framework/blob/master/osu.Framework/Resources/Fonts/bmfont.bmfc) to convert the font properly with correct character range:

| ![Load the required configurations #1](https://i.imgur.com/qtndF0T.png) | ![Load the required configurations #2](https://i.imgur.com/dhUJnK7.png)
|---|---|

---

Next, you have to set up the tool into using and converting your custom font properly by going into the font settings and selecting your custom font and check/uncheck `Bold` and `Italics`, and going into the export settings and selecting `Binary` as the font descriptor:
| ![Set up tool settings #1](https://i.imgur.com/larGPqa.png) | ![Set up tool settings #2](https://i.imgur.com/XfD7Duq.png) |
|---|---|
| ![Set up tool settings #3](https://i.imgur.com/WBf7UfJ.png) | ![Set up tool settings #4](https://i.imgur.com/Oz33p4Y.png) |

---

And lastly, converting the font can be accomplished by saving it wherever you want inside your `Resources` folder, which then will be pointed out to later on:
| ![Save binary font #1](https://i.imgur.com/l1rqexx.png) | ![Save binary font #2](https://i.imgur.com/FtsomGj.png) |
|---|---|

Note: The font file name should be saved in the following pattern: `FontName(-FontWeight)(Italics)`, where parentheses mean optional example:
| Font name | `FontUsage.Weight` | `FontUsage.Italics` | Font file name |
|-----------|:------------------:|:-------------------:|:--------------:|
| ImAwesome | "Light" | `false` | `ImAwesome-Light` |
| ImAwesome | "Bold" | `true` | `ImAwesome-BoldItalics` |
| ImAwesome | `null` | `false` | `ImAwesome` |
| ImAwesome | `null` | `true` | `ImAwesome-Italics` |

## Add the custom font to the resources
To use the custom font inside your game, you'll need to add it to the `FontStore` by specifying the resource store of your binary fonts folder, here's an example of a resources folder added with-in the game project:
```csharp
// DLL resource store of this game project assembly, using "MyAwesomeGame" as it is with-in the game project.
var dllResource = new DllResourceStore(typeof(MyAwesomeGame).Assembly);

// Resource store pointing to the "Resources" namespace inside the game project DLL, locating "MyAwesomeGameProject/Resources"
var namespacedResourecStore = new NamespacedResourceStore<byte[]>(dllResource, @"Resources");
```

[1]: #genearte-binary-font-and-texture-files
[2]: #add-the-custom-font-to-the-resources
[3]: https://www.angelcode.com/products/bmfont
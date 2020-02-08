In this tutorial, you will learn how to add custom fonts into your game and use it. For doing that, you will have to accomplish these steps in order:
 1. [Generate binary font and texture files][1]
 2. [Add the custom font to the resources][2]

## Generate binary font and texture files
For the custom font to be recognized inside osu!framework, you will have to convert it into a binary font with texture files alongside it.

To start, you'll need to download and install [BMFont by AngelCode][3] for converting the font, then run it and load [this configuration](https://github.com/ppy/osu-framework/blob/master/osu.Framework/Resources/Fonts/bmfont.bmfc) for selecting required character range:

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
To use the custom font inside your game, you'll need to add it to the `FontStore` by specifying:
 - The resource store of your resources folder that contains the binary fonts, read [Setting Up Compiled Resource Stores](https://github.com/ppy/osu-framework/wiki/Setting-Up-Compiled-Resource-Stores) for more information.
 - The asset name of the binary font, You should specify the path of the binary font you've saved it in. (`Fonts/MyAwesomeFont` for this tutorial)

Here's an example of adding a custom font inside resources store included within the game project (`MyAwesomeProject.Game/Resources/Fonts/MyAwesomeFont`)
```csharp
namespace MyAwesomeProject.Game
{
    public class MyAwesomeGame : osu.Framework.Game
    {
        [BackgroundDependencyLoader]
        private void load()
        {
            // Add the DLL resource store of this game project into the global resources store.
            Resources.AddStore(new DllResourceStore(@"MyAwesomeProject.dll"));

            // Add the custom font to the font store.
            AddFont(Resources, @"Resources/Fonts/MyAwesomeFont");
        }
    }
}
```
Read 

[1]: #genearte-binary-font-and-texture-files
[2]: #add-the-custom-font-to-the-resources
[3]: https://www.angelcode.com/products/bmfont
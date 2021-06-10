This guide will cover both the inclusion of custom .png files to your mod and custom / modified 3D Models

# Custom Textures

## Including the PNGs

To make sure that your non-code files actually end up being included inside your .dll mod file, you need to change the way your C# project treats them.

![Screenshot of changing build action to embedded resource](https://i.stack.imgur.com/T6bva.png)

Right click on the file you want to include (probably a .png unlike the image) and go to Properties.

Find the "Build Action" property and set its value to be "Embedded Resource".

Now, when you build your project, the .png will be included in the .dll as a resource that the Mod Helper can work with.

## Using the Textures

The best way to access your textures once you've included them as resources is using methods found in the `ModContent` class. (read more about that [here](https://github.com/gurrenm3/BTD-Mod-Helper/wiki/ModContent)).

If you're working in a class that extends `ModContent`, then you can use some of the non-static methods like `GetTextureGUID(string name)`, `GetSpriteReference(string name)`, `GetTexture(string name)`, and `GetSprite(string name)` that return your texture in various forms that you might need it in.

For all of those methods, the `name` parameter is the file name of your image without the .png file extension. 

If you're working somewhere outside of a class extending `ModContent`, then you'll use the equivalent static `ModContent` methods like `GetTexture<T>(string name)` where T is your `BloonsTD6Mod` extending class. You have to specify the Mod class for these static methods in order for it get to the correct internal ID for it.

# ModDisplay

The `ModDisplay` class provides for an easy way to use modified versions of existing 3d Display Models, or fully custom 2D Display Models.




For information on using `ModTowerDisplay`s, visit
## Overview
The `ModContent` class was added by the Mod Helper to manage the different custom elements of people's mods that the helper loads, like `ModTower`, `ModUpgrade`, `ModDisplay`, etc.

All the different `ModContent` classes that you put in your mod will be automatically handled by the Mod Helper, which included being given a unique internal ID so that you don't have to worry about overlap with other mods.

Because of this, the `ModContent` class comes with many static methods that you can use to access the different loaded elements.

## Helpeful Methods

`ModContent.GetInstance<T>()` gets the primary instance of the type `T`, which is either a `ModContent` or a `BloonsMod`. For those new to C# this might seem a little odd, but the gist of why we do this is because we want to let people use Method and Property overrides while still having the classes behave pretty much statically. 

`ModContent.GetSpriteReference<>()`

Also note that since all the classes like `ModTower` are subclasses of `ModContent`, you can use all the above methods without putting `ModContent.` at the start with those classes.

## Loading Multiple Versions of a Single ModContent
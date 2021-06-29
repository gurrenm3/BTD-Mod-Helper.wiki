If you want to just use the Template Mod Project that we're trying out, then you can download that [here](https://github.com/gurrenm3/BTD-Mod-Helper/blob/master/TemplateMod.zip) and skip to the [Compiling](https://github.com/gurrenm3/BTD-Mod-Helper/wiki/Getting-Started#compiling) section.

Warning: The Template is dependent on your BloonsTD6 installation being "C:\Program Files (x86)\Steam\steamapps\common\BloonsTD6".

# Creating a new Mod Project

You'll want to make a new project of the type "Class Library (.NET Framework)"

![Screenshot of Visual Studio Project Creation](https://media.discordapp.net/attachments/800115046134186026/859511093650128916/unknown.png)

I'd recommend checking the "Place Solution and project in the same directory" box on the next page, but that's up to you.

# Dependencies

![Screenshot of Visual Studio Reference Adding](https://media.discordapp.net/attachments/800115046134186026/859515434663411712/unknown.png)

You will want to add the following files as dependencies for your mod: 

Required
* "...\BloonsTD6\MelonLoader\MelonLoader.dll"
* "...\BloonsTD6\MelonLoader\Managed\Assembly-CSharp.dll"
* "...\Mods\BloonsTD6 Mod Helper.dll"

Reccomended
* "...\BloonsTD6\MelonLoader\Managed\Il2CppSystem.dll"
* "...\BloonsTD6\MelonLoader\Managed\mscorlib.dll"
* "...\BloonsTD6\MelonLoader\Managed\Il2Cppmscorlib.dll"
* "...\BloonsTD6\MelonLoader\Managed\UnhollowerBaseLib.dll"

The most common location for your BloonsTD6 folder is "C:\Program Files (x86)\Steam\steamapps\common\BloonsTD6" but you can also find it by going to steam and do Manage -> Browse Local Files 

![Screenshot of Steam browse local files](https://media.discordapp.net/attachments/800115046134186026/859515064989384734/unknown.png)

# Main Mod File

In order to access all of the Mod Helper's features, your Main mod file should extend from `BloonsTD6Mod` instead of `MelonMod`.

This will be important for many Mod Helper features, like In Game Mod Settings, Auto Updating, and Hooks.

You'll also need to add the MelonLoader AssemblyInfo here

![Screenshot of Visual Studio Main.cs](https://media.discordapp.net/attachments/800115046134186026/859519784022310932/unknown.png)

`[assembly: MelonInfo(typeof(TemplateMod.TemplateMain), "Your Mod Name", "1.0.0", "Your Name")]`

`[assembly: MelonGame("Ninja Kiwi", "BloonsTD6")]`

You could also add this to "...\YourModName\Properties\AssemblyInfo.cs" if you wanted.

# Compiling

To actually compile your mod, you're going to want to enable the "Build Toolbar" in Visual Studio.

![Screenshot of visual studio build toolbar](https://media.discordapp.net/attachments/800115046134186026/859517262377648168/unknown.png)

Then, when you hit the Build Button, it will compile your mod and create your .dll file in the "...\YourModName\bin\Debug\" folder by default.

If you don't want to have to move the .dll file from there to your mods folder every time, then you can add a Post-Build Event to copy it.

![Screenshot of Visual Studio post build event](https://media.discordapp.net/attachments/800115046134186026/859518003287556146/unknown.png?width=1167&height=702)

The text is `copy "$(TargetDir)$(TargetFileName)" "C:\Program Files (x86)\Steam\steamapps\common\BloonsTD6\Mods" /y`

You might need to change that path if your Bloons TD 6 is installed in a different location.


# That's It! That's all you need to create and build Bloons Mods

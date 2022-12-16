# Custom Fonts

This tutorial will go over how to add new fonts to 7 days to die. In it, you will learn how to package a font that Quartz can use to import into the game and how to get a label or textlist to use any custom fonts in game.

It is important to note that since fonts can have difference spacing between characters, replacing the vanilla font in an existing label or textlist can have some side effects like shrinking or enlarging of text or part of the text being cut off. It depends on how the label that is using the new font has its overflow set up. So make sure that you check the size of the label after changing the font it uses to give the best experience to your users.

## Creating the font

Quartz has 3 ways to load fonts. Each method requires the font to be bundled in a certain format. These bundle formats are as a NGUIFont, a Unity Font Asset or installed on the OS. The required tools to bundle the font are as followed:

* Unity(2020.3 or later)
* A TrueType Font(.ttf) or a OpenType Font(.otf files)

Optional

* NGUI

### Importing the Font into Unity

#### Unity Font Asset

To import a font to Unity you need to place the font file in your Assets folder. Unity will then automatically import the font as a Unity Font Asset. You can find more information about it [here](https://docs.unity3d.com/Manual/class-Font.html).

#### NGUIFont

If you have a license to use NGUI on Unity, it is possible to bundle a custom font as an NGUIFont.

[This video goes over the detail on how to create a NGUIFont from a TrueType or OpenType Font](https://youtu.be/FsKrZAMrkXU?t=518)

### Creating a Unity Bundle

Once you have a Unity Font Asset or a NGUIFont, you need to bundle your custom font into an Asset Bundle. You can download the [Unity Asset Bundle Browser tool](https://docs.unity3d.com/Manual/AssetBundles-Browser.html) to build the asset bundle. The documentation on how to use it can be found [here](https://docs.unity3d.com/Packages/com.unity.assetbundlebrowser@1.7/manual/index.html).

## Loading the Custom Font

To be able to use the font in game, you are required to specify the name of the font that will be used to be reference in the UI xmls and specify the location of the asset bundle and font.

If you do not have an existing styles.xml file for you mod, create on and put it in your mod's config folder under one of the ui folders. It is recommended to put it in the XUi_Common folder.

If you packaged the font as a Unity Font Asset, add the following line
```xml
<append xpath="/styles/Fonts[@name=UnityFonts]">
  <font_entry name="Name of Font" value="#@modfolder(Your mod's name)://Path in your Mods folder to the Asset Bundle?Path to the Font in the Asset Bundle"/>
</append>

For Example
<append xpath="/styles/Fonts[@name=UnityFonts]">
  <font_entry name="Blocky Best" value="#@modfolder(Quartz)://Fonts/font?Assets/Fonts/Blocky Best.ttf"/>
</append>
```
If you packaged the font as a NGUIFont, add the following line instead
```xml
<append xpath="/styles/Fonts[@name=NGUIFonts]">
  <font_entry name="Name of Font" value="#@modfolder(Your mod's name)://Path in your Mods folder to the Asset Bundle?Path to the Font in the Asset Bundle"/>
</append>
```

#### Installed on computer fonts

It is possible to load a TrueType Font that is installed on a user's computer instead. To do so, like the other two methods, add the following line to your styles.xml
```xml
<append xpath="/styles/Fonts[@name=OSFonts]">
  <font_entry name="Name of Font" value="Name of Font"/>
</append>

For Example, this is what it will look like if you want to load the Arial and Stencil font if they are installed on the user's computer.

<append xpath="/styles/Fonts[@name=OSFonts]">
  <font_entry name="Arial" value="Arial"/>
  <font_entry name="Stencil" value="Stencil"/>
</append>
```

## Using a loaded font

To use a loaded font, you reference the name of the font in the `font entry` in the styles.xml. You can reference it on the attribute `font_face` on both the `label` and `textList` elements.

For example
```xml
<label
  ...
  font_face="name of font"
  ...
>
```
Using the example of Blocky Best, it would look something like this
```xml
<label
  ...
  font_face="Blocky Best"
  ...
>
```
Load up the game and you should see the font being used in the `label` or `textList` instead of the vanilla font. If the font can not be found or loaded, a warning will appear in the console.
<img alt="Banner" src="https://i.imgur.com/xByluuP.png" width="100%">

**Ninty Launcher • Manual**

1. [User Guide](#user-guide)  
1.1 [Basics](#basics)  
1.2 [Troubleshooting](#troubleshooting)  
2. [Customization Guide](#customization-guide)  
2.1 [First Steps](#first-steps)  
2.2 [Reference](#reference)  
3. [Developer Guide](#developer-guide)  
3.1 [Compiling](#compiling)  
3.2 [Overrides](#overrides)  

# User Guide

*This section is made to be consulted by any user.*

## Basics

### Navigation

|Action									|Keyboard Key		|Gamepad Button
|-|-|-
|**Browse through the library**			|◁, ▷ *or* A, D	|◁, ▷ *or* L, R
|**Jump to the start / end of the library**|△, ▽ *or* W, S	|△, ▽
|**Move application / game**			|Shift 				|X, Y *or* Select
|**Confirm**							|Enter				|A *or* Start
|**Cancel**								|Backspace 			|B
|**Open search bar**					|Spacebar 			|*n/a*

### 🌐 Importing icons/thumbnails from the internet

When installing an application/game, if an thumbnail is not found automatically the second window will ask for one, you can import it directly from the internet:

1. Search for the icon you want (must be in ``.png``, ``.jpg`` or ``.gif``)
2. Copy its URL.
3. Paste it in the **name** bar, then select **open**.

### Changing the display title of a game

Select the application or game you want to change its title, then click on the text above its icon.

> **Note:** Titles can only be 32 characters long.

### Removing wallpaper

Select the option to add a new wallpaper, then in the window that appears select **cancel**, the previous wallpaper will be removed from the launcher.

### Switching between 12h ~ 24h clock

You can switch between 12 hour clock (AM/PM) and 24 hour clock **by clicking on the text displaying your current time** in the upper-left corner of the interface.

### Locking the interface

If you hover the cursor over the **clock** 🕓 icon in the upper-left corner of the interface, a **lock** 🔓 icon will appear, by **clicking on it 3 times** the icon will turn pink and the interface will be locked. 
With the interface locked, the following options will be restricted to any modifications:
- Applications / games on the library.
- Current wallpaper.
- Launcher settings.
- Clock type.

> **Note:** You can unlock the interface at any time by following the same initial procedure.

### Backuping your data

Each user on your computer has its own profile on Ninty, if you plan to change accounts you can easily back up all your data to be restored later:

1. Open the launcher **settings** ⚙.
2. Select **profile folder** 📁.
3. A directory will be opened in your file explorer, here you can copy all your files to a safe place or pack them into a ``.zip`` file.

> **Note:** This will not back up the executables of your applications/games, only the library preferences, time records and personal settings.

### Eletronic Guide

**Ninny** <img alt="coursebot" src="https://i.imgur.com/jLoh5vj.png" width="24"> is the official assistant of Ninty Launcher and your electronic guide:

- When starting the launcher for the first time, she will give you an overview of the main interface and explain what each option in the launcher settings menu does.

- If allowed, she will notify you of new updates for the launcher.

> **Tip:** You can access the guide at any time in the launcher **settings** ⚙.

##  Troubleshooting

### General solutions

The following steps can avoid/solve common problems regarding the overall functionality of the launcher:

+ Go to the ``.zip`` file you downloaded containing the launcher, right-click on it and go to ``Properties``, check the ``Unblock`` box and click on the **apply** button, extract the launcher again and then, if possible, run it as **administrator**. This can solve problems regarding permissions.

+ Avoid storing the launcher and its files in directories with special characters in their names (E.g.: ``â,Ñ,ç,&.``). If you are still having trouble when starting the application, try moving it to the main drive, usually ``C\``. You can also try this for your applications and games installed in your library.

+ If the launcher seems to be stuck loading for too long or is unable to connnect to the internet, it is likely that your system may be preventing the launcher from using certain features over the network, check your antivirus and firewall settings.

### Specific solutions

• **The interface is visually glitchy for me.**
> Go into the **settings** ⚙ menu, then switch the **interface rendering** mode.

• **My cursor isn't working properly, it can't reach certains parts of the interface.**
> If the problem is happening while in windowed mode, press **ALT + Enter** to switch to fullscreen mode, after that go to **settings** ⚙ menu and switch the **interface rendering** mode to a different one, switch back to windowed mode and see if the cursor works correctly.

• **I can't launch anything, but no error message appears.**
> First, make sure to be using the latest version. If Ninty is downloading something (see if there is a connection icon in the upper-left corner of the interface), you need to wait for this task to finish before starting anything, but if it is taking longer than usual, the launcher may be having trouble to download certain files. this may be due to some imposed by your antivirus or firewall. See the [General solutions](#general-solutions) section.

• **When I try to start a game, it softlocks the launcher.**
> Try to reinstall the game in the library as a shortcut.

• **When I start a game, the time is not recorded and the launcher is not minimized.**
> This feature works only with games that have only a single window instance running, for instance, if you are trying to run a game that has its own launcher, sometimes it will not work. Reinstall it in your library as a shortcut instead.

• **Forwarder embeds are not working.**
> If the application you are using as a forwarder needs a special parameter to execute embeded files, it will not work with Ninty. But if the application does not need a special parameter, the problem may be related to permissions, See the [General solutions](#general-solutions) section.

• **Rich presence is not working with some games.**
> If the game you launched has its own rich presence, it will always override the default one. For shortcuts, Ninty will not change the status.

• **I updated Ninty, but the launcher is crashing when I try to start it.**
> Close the launcher, open your file explorer, in the address bar type: ``%localappdata%\Ninty_Launcher``, go to this directory and delete all existing files except the ``collection`` folder, then open Ninty again.

## Customization Guide

## First Steps

There are plenty of sample themes included with Ninty that you can use to create your custom wallpapers.

Here are some recommendations that you should take into account:

1. Although there is no specific size, it is recommended to use a **16:9 aspect ratio** (such as ``1280x720px``) for your wallpapers.
2. **The song file should be in** ``.ogg`` (*Vorbis*)
	- I recommend using [Audacity](https://www.audacityteam.org/) to export in this format.
	- The file name must be the same as the image file for your wallpaper in order to work, so if your wallpaper is named ``mytheme.png``, the song file should be named ``mytheme.ogg``.
3. Ninty uses **strip-based animations**, so for all animations, each frame is next to each other in a single file.
4. **Don't make animations too long**, keep in mind that all frames are loaded into memory at once, so very long animations can have a high impact in the performance.

## Reference

Here is a list of the content of the configuration file and how to use its parameters. The file name must be the same as the image file for your wallpaper in order to work, so if your wallpaper is named ``mytheme.png``, the configuration file should be named ``mytheme.ini``.

• **Configuration file** (With default values)
```ini
[NINTY_WALLPAPER]
theme = "1"
opaquebuttons = "1"
tiled = "0"
stretched = "0"
smooth = "1"

horizontal_offset = "0"
vertical_offset = "0"

horizontal_scrolling = "0"
vertical_scrolling = "0"

animframes = "1"
animspeed = "0"

huecolor = "0"
cursor_hue = "0"

cursor_luminosityA = "255"
cursor_saturationA = "255"

cursor_luminosityB = "64"
cursor_saturationB = "255"
```

• **Parameters description**

**theme** = ...
|State|Result
|-|-|
|``0``|Sets the interface to **light** theme.
|``1``|Sets the interface to **dark** theme.

**opaquebuttons** = ...
|State|Result
|-|-|
|``0``|Makes all icons **translucent**.
|``1``|Makes all icons **opaque**.

**tiled** = ...
|State|Result
|-|-|
|``0``|The wallpaper is displayed in a single spot.
|``1``|The wallpaper is displayed in tiles (horizontally and vertically).

**stretched** = ...
|State|Result
|-|-|
|``0``|The wallpaper is kept in the original proportion.
|``1``|Stretches the wallpaper to the size of the window.
> If used, it override the **tiled** parameter.

**smooth** = ...
|State|Result
|-|-|
|``0``|No anti-aliasing.
|``1``|Automatic anti-aliasing, the wallpaper will appear smoother when resized.
> Ninty will automatically determine the level of anti-aliasing based on your screen resolution.

**horizontal_offset** = ...  
**vertical_offset** = ...
|State|Result
|-|-|
|``Any value``|Initial position of the wallpaper relative to the window (in pixels).
> You can use negative values as well.


**horizontal_scroll** = ...  
**vertical_scroll** = ...
|State|Result
|-|-|
|``Any value``|Scrolling speed of the wallpaper (in pixels).
> Negative values will make it scroll to the opposite direction. You can also use decimals.

**animframes** = ...  
|State|Result
|-|-
|``Any value``|The amount of frames to animate.

**animspeed** = ...  
|State|Result
|-|-
|``Any value``|How long take for the animation to advance one frame (in frames).

**huecolor** = ...  
**cursor_hue** = ...  
|State|Result
|-|-
|``1`` ~ ``255``|Sets the base hue of the interface (huecolor) and/or cursor (cursor_hue). See the image below:

![HUE Example](https://i.imgur.com/jJDaC6l.png)

> If set to ``0``, it will use Ninty's default color.

 **cursor_luminosity_A/B** = ...  
 **cursor_saturation_A/B** =...
 |State|Result
|-|-
|``0`` ~ ``255``|The **luminosity** and **saturation** components of the cursor's **hue** (*HSL*).

You can use this [HSL picker](https://hslpicker.com/) to get the components you want, you can perform the following calculations to accurately convert the HSL values to be compatible with your theme:

``H × (256 ÷ 360)`` | *Converts 360º hue to 256 units.*  
``S × (256 ÷ 100)`` | *Converts saturation percentage to 256 units.*  
``L × (256 ÷ 100)`` | *Converts luminosity percentage to 256 units.*  

> **A** and **B** are used to animate the color, if you set both to the same value the color will be static.

# Developer Guide

*This section is made specifically for developers and people who are interested in modifying the application.*

## Compiling

In order to compile you will need:

- *GameMaker Studio 2 - Runtime v23.1.1.212*.
	1. Download the repository.
	2. Open ``/Project/Ninty_Launcher.yyp`` as a project.
	3. Go into **Build** > **Create Executable**.

>  The source code is currently commented only in Portuguese.

## Overrides

### Database redirection

You can redirect where Ninty searches for predefined thumbnails by creating a new file named ``NETWORK.cfg`` in the same directory as the launcher with the following content:
```ini
[REDIRECT]
appdb = "X"
```
> **X** is where the URL of your database file goes. You can find the default one [here](https://github.com/ninstar/NL-TitleDB/blob/main/database.ini).
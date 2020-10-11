<img src="https://i.imgur.com/c5FPXjP.png" width="100%">

**Ninty Launcher • Manual**

1. [User Guide](#user-guide)  
1.1 [Basics](#basics)  
1.2 [Troubleshooting](#troubleshooting)  
~~2. [Themes Guide](#themes-guide)~~  
~~2.1 [First Steps](#first-steps)~~  
~~2.2 [Reference](#reference)~~  
~~2.3 [Using Themes](#using-themes)~~  
~~3. [Developer Guide](#developer-guide)~~  
~~3.1 [Compiling](#compiling)~~  
~~3.2 [Overrides](#overrides)~~  

# User Guide

*This session is made to be consulted by any user.*

## Basics

### Navigation

|Action									|Keyboard Key		|Gamepad Button
|-|-|-
|**Browse through the library**			|◁, ▷ *or* A, D	|◁, ▷ *or* L, R
|**Jump to start or end of the library**|△, ▽ *or* W, S	|△, ▽
|**Move application / game**			|Shift 				|X, Y *or* Select
|**Confirm**							|Enter				|A *or* Start
|**Cancel**								|Backspace 			|B
|**Open search bar**					|Spacebar 			|*n/a*

### Importing icons/thumbnails from the internet

When installing an application/game, if an thumbnail is not found automatically the second window will ask for one, you can import it directly from the internet:

1. Search for the icon you want (must be in ``.png``, ``.jpg`` or ``.gif``)
2. Copy its URL.
3. Paste it in the **name** bar, then select **open**.

### Changing a title

Put the selector over the application or game you want to modify, then click on the title above its thumbnail.

> **Note:** Titles can only be 32 characters long.

### Removing wallpaper

Select the option to add a new wallpaper, then in the window that appears select **cancel**, the previous wallpaper will be removed from the launcher.

### Switching between 12h ~ 24h clock

You can switch between 12 hour clock (AM/PM) and 24 hour clock **by clicking on the text displaying your current time** in the upper-left corner of the interface.

### Locking the Interface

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

> **Note:** This will not back up the executables of your applications/games, only the library preferences, records and personal settings.

### Eletronic Guide

**Ninny** <img alt="coursebot" src="https://i.imgur.com/jLoh5vj.png" width="24"> is the official assistant of Ninty Launcher, and your electronic guide:

- When starting the launcher for the first time, she will give you a overview of the main interface and explain what each option in the launcher settings menu does.

- If allowed, she will notify you of new updates for the launcher.

> **Tip:** You can access the guide at any time in the launcher **settings** ⚙.

##  Troubleshooting

### General solutions

The following steps can avoid/solve common problems regarding to the overall functionality of the launcher:

+ Go to the ``.zip`` file you downloaded containing the launcher, right-click on it and go to ``Properties``, check the ``Unblock`` box and click on the **apply** button, extract the launcher again and then, if possible, run it as **administrator**. This can solve problems regarding permissions.

+ Avoid storing the launcher and its files in directories with special characters in their names (E.g.: ``â,Ñ,ç,&.``). If you are still having trouble when starting the application, try moving it to the main drive, usually ``C\``. You can also try this for your applications and games installed in your library.

+ If the launcher seems to go into infinite loads or is unable to connnect to the internet, it is likely that your system may be preventing the launcher from using certain features over the network, check your antivirus and firewall settings.

### Specific solutions

• **The interface is visually glitchy for me.**
> Go into the **settings** ⚙ menu, then switch the **interface rendering** mode.

• **I can't launch anything, but no error message appears.**
> First, make sure to be using the latest version. If Ninty is downloading something (see if there is a connection icon in the upper-left corner of the interface), you need to wait for this task to finish before starting anything, but if it is taking longer than usual, the launcher may be having trouble to download certain files. this may be due to some imposed by your antivirus or firewall. See the [General solutions](#general-solutions) section.

• **When I try to start a game, it softlocks the launcher.**
> Try to reinstall the game in the library as a shortcut.

• **When I start a game, the time is not recorded and the launcher is not minimized.**
> This feature works only with games that have only a single window instance running, for instance, if you are trying to run a game that has its own launcher, sometimes it will not work. Reinstall it in your library as a shortcut instead.

• **Forwarder embeds are not working.**
> If the application you are using as a forwarder needs a special parameter to execute embeded files, it will not work with Ninty. But if the application does not need a special parameter, the problem may be related to permissions, See the [General solutions](#general-solutions) section.

• **Rich presence is not working for certain games.**
> If the game you launched has its own rich presence, it will always override the default one.
<img src="https://github.com/Lost-Outpost/Telsera/blob/4ca343c4d01b8db7959029a5a267e667c10a945e/images/TELSERA%20NEW.webp" target="_blank">

---

<p align="center">
  <a href="https://www.nexusmods.com/skyrimspecialedition/mods/192134">Nexus Page</a> ·
  <a href="README.md">Installation</a> ·
  <a href="PAGEFILE.md">Pagefile Setup</a> ·
  <a href="GAMEPLAY.md">Gameplay Guide</a> ·
  <a href="CONFIGURATION.md">Configuration</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="HELP.md">Help</a>
</p>

---

# Configuration

- [Hotkeys](#Hotkeys)
- [OStim SA Hotkeys](#OStim-SA-Hotkeys)
- [Ostim SA First Person POV Hotkeys](#OStim-SA-First-Person-POV-Hotkeys)
- [Bottled Shaders Settings](#Bottled-Shaders-Settings)
- [Smaller OStim Navigation Menu](#Smaller-OStim-Navigation-Menu)
- [High Poly Head Setup](#High-Poly-Head-Setup)
- [Character Presets](#Character-Presets)

## Hotkeys

- <kbd>`</kbd> - Opens up Skyrim's console.

- <kbd>CTRL</kbd> - Toggles sneaking.

- <kbd>SHIFT</kbd> - Toggles sprinting.

- <kbd>E</kbd> - Use selected item in inventory, create item while crafting, or take item while browsing container.

  - **NOTE** - pressing <kbd>E</kbd> while selecting an instrument (drum, flute, lute) from your inventory will cause the player to play said instrument via [Skyrim's Got Talent - Improve As a Bard](https://www.nexusmods.com/skyrimspecialedition/mods/50357). Repetitious playing will level up your musical skillset!

- <kbd>F</kbd> - In inventory, favorite selected item.

- <kbd>R</kbd> - Drop selected item in inventory, or take all items from a container.

- <kbd>Q</kbd> - Opens up [SkyUI](https://www.nexusmods.com/skyrimspecialedition/mods/12604) favorites menu.

- <kbd>Middle Mouse Button</kbd> - Locks on to enemies in [True Directional Movement](https://www.nexusmods.com/skyrimspecialedition/mods/51614).

- <kbd>Middle Mouse Wheel</kbd> - Switches targets in [True Directional Movement](https://www.nexusmods.com/skyrimspecialedition/mods/51614).

- <kbd>F1</kbd> - Opens up additional mod customization menus.

- <kbd>\\</kbd> - Toggles entire HUD visibility.

- <kbd>K</kbd> - Opens up The New Gentlemen's genital selector. Please see [here later in the Gameplay Guide]() for more information.

- <kbd>]</kbd> - Allows the user to change the weather on command from a menu selection.

- <kbd>B</kbd> - Pushes whichever NPC is within your crosshair out of the way.

## OStim SA Hotkeys

Here are the primary notes:

<kbd>directional up arrow</kbd> - Long hold press. Starts a scene. A pop-up menu will appear asking if you'd like to add any additional NPCs. Select None if you'd like to initiate a solo scene.

<kbd>Numpad8</kbd> - While in the navigation menu when a scene has started, this will move your selector upward.

<kbd>Numpad4</kbd> - While in the navigation menu when a scene has started, this will move your selector to the left.

<kbd>Numpad6</kbd> - While in the navigation menu when a scene has started, this will move your selector to the right.

<kbd>Numpad5</kbd> - While in the navigation menu when a scene has started, this will move your selector downward.

<kbd>Numpad7</kbd> - Accepts a selection choice, or "Yes" to a navigation pane (ie. Yes to move to the next animation set).

<kbd>NumpadPeriod</kbd> - Ends a scene. If you're outdoors, the grass may take a moment to reload.

Want to change the default keybind setup for OStim? Images on how to do so are provided under the spoiler.

<details>
  <summary>Spoiler warning - click here to expand.</summary>

To navigation to the control setup of OStim SA, head to the Mod Configuration tab on the pause menu.

![telsera-ostim-menu-navi](https://i.imgur.com/CyERQE1.png)

Once you find the entry titled OStim Standalone, click the Controls tab on the left. Here you'll find all the keybinds for Telsera's setup.

![telsera-ostim-menu-mcm](https://i.imgur.com/tL9fvkR.png)

The keybinds in the images above are different than OStim SA's default setup, just a heads up. I changed mine, and I realize everyone has their preference when it comes to keybinds, so feel free to change them to whatever is easiest for you. 

</details>

## OStim SA First Person POV Hotkeys

Here are the primary notes:

<kbd>V</kbd> - Swaps from third to first person point of view during an OStim scene.

<kbd>Shift + V</kbd> - Allows you to select who within an OStim scene's eyes you'd like to look out from in first person point of view.

Want to change the default keybinds? Press F1 while in-game, and find the OStim POV section in the dropdown menus.

## Bottled Shaders Settings

If you'd like to make adjustments to the shader system Telsera uses, the keybinds are the following:

<kbd>End</kbd> - Opens up the menu for Bottled Shaders (press again to close). 

<kbd>Shift + Enter</kbd> - Opens up the menu for Bottled Shaders' Effects 11. 

## Smaller OStim Navigation Menu

If you find that while in-game the menu screen for OStim's navigation pane is too big for your liking, don't worry, you're in luck! The information under the spoiler below will help.

<details>
  <summary>Spoiler warning - click here to expand.</summary>

Navigate to the mod titled Smaller Scene Menu For OStim Standalone (SEE README) under the Optional Mods section of the list. 

![telsera-smaller-ostim-menu](https://i.imgur.com/XTUqhGZ.png)

You can select that mod entry, right-click it, and then select "Open in Explorer" to see the directory. Find the file titled ui_settings.json, right-click it, and select COPY.

![telsera-smaller-ostim-menu-copy](https://i.imgur.com/ehhznIP.png)

Now we're going to navigate to the paste location. Head to the following: C:\Users\YourName\Documents\My Games\Skyrim Special Edition\OStim\X. You will find a similar file titled the same thing: ui_settings.json. We're going to PASTE the new .json and REPLACE the one in the OStim folder. 

![telsera-smaller-ostim-menu-paste](https://i.imgur.com/b4T2ln4.png)

... and you're done! Next time you go in-game, the menu will be slightly smaller to accomendate viewing better.

</details>

## High Poly Head Setup

Telsera contains the mod, High Poly Head. It will **not be automatically applied** to your character, as there's **a slider you need to move during character creation, first!** The steps to do so can be found in the spoiler below.

<details>
  <summary>Spoiler warning - click here to expand.</summary>

Once you go into Racemenu during character creation, you'll notice a search bar up at the top left-ish side. Type, "**facepart**" without quotations, and a single slider should appear. 

![telsera-hph-apply](https://i.imgur.com/UUpVfn4.png)

Using your cursor, drag the slider to the right so the number is on **3**, and boom, your character will now have a High Poly Head! To exit the search functionality, clear the searchbar via backspace once you've selected the box with the facepart text.

![telsera-hph-applyy](https://i.imgur.com/7oUFGjF.png)

</details>

## Character Presets

Telsera includes a mod containing a premade folder structure for character presets that you either create yourself or download from others. You can copy presets you download into the designated folder. 

<details>
  <summary>Spoiler warning - click here to expand.</summary>

The presets mod is here:

![telsera-character-presets](https://i.imgur.com/p6M8AOG.png)

You can select this mod, right-click it, and then select "Open in Explorer" to see the presets directory, which will be at this location:

Example: Telsera\mods\[NoDelete] Place Custom Character Presets Here (SEE README)\SKSE\Plugins\CharGen\Presets\X

![telsera-character-presets-folder](https://i.imgur.com/x1n5llZ.png)

When you make your presets in Racemenu they will be located in the Overwrite folder after you exit the game. 

![telsera-character-overwrite-folder](https://i.imgur.com/wSJ4MIQ.png)

You can select Overwrite, right-click it, and then select "Open in Explorer" to see the presets directory (same location as above in the SKSE folder). Find the file(s) titled insertpresetnamehere.jslot, copy or cut the file, and paste into the [NoDelete] Place Custom Character Presets Here (SEE README)\SKSE\Plugins\CharGen\Presets\X folder. You have now saved your preset, and it will be safe from auto-deletion next time you update the list. The [NoDelete] portion tells Wabbajack to ignore said folder.

</details>

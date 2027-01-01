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

# Help

If you need assistance, please hop on the Discord support forum channel, as support is primarily offered in [The Lost Outpost](https://discord.gg/WF66mMu). Please be sure to give this page a look-over to see if an issue you're having is already covered. I tried to break everything into sections, but I'm always looking for ways to improve/expand upon this page. Please let me know your feedback!

# Frequently Asked Questions - FAQ

## Wabbajack Installation Issues

**I'm unable to download files titled, "Curios" when running Wabbajack. What should I do?**

<details>
  <summary>Spoiler warning - click here to expand.</summary>

This error means you have the incorrect version of the Skyrim Creation, Rare Curios. There are two versions whose only different is the usage of capital vs lower case letters. Tiny change with a big impact! 

1. Close out of Wabbajack
2. Navigate to your Steam Skyrim Data folder
3. Within the data folder, delete the 2 curios files "ccbgssse037-curios.bsa" and "ccbgssse037-curios.esl"
4. Launch Skyrim SE through Steam, then click the Creations button on the main menu
5. Find and download the Rare Curios CC files (will have an icon saying "Owned" on it)
6. Exit the game
7. Open up Wabbajack, then rerun the program over the same destination paths you used prior to closing out

</details>

**I'm unable to download a file titled, "Skyrim_Default.ini" when running Wabbajack. What should I do?**

<details>
  <summary>Spoiler warning - click here to expand.</summary>

This error refers to an incorrect language setup your installation of Skyrim SE has vs which language setup Telsera (or another modpack) uses. 

1. Close out of Wabbajack
2. Please refer to [this portion of the README](https://github.com/Lost-Outpost/Telsera#set-the-game-language-to-english) that was covered earlier.
3. Open up Wabbajack, then rerun the program over the same destination paths you used prior to closing out

</details>

**I have Nexus Premium, but Wabbajack is still asking me to manually download the mods one by one. Why is this happening?**

<details>
  <summary>Spoiler warning - click here to expand.</summary>

This is an indicator that the connection between your Nexus account and Wabbajack has not been made.

1. On the default screen Wabbajack opens up to, and take a look on the bottom left-hand portion of the UI. You will see a gear-shaped icon called Settings.
2. Click the Settings icon, and you will notice a Nexus Mods Login button on the top left.
3. Click the Nexus Mods Login button, and you will be redirected to a new tab in your browser.
4. Sign in with your account that has Nexus Premium
5. Select Authorize, then you should be set!
6. If it's still not registering your Premium status, you may need to close out of Wabbajack, then reopen it again.

</details>

**I am unable to download a mod titled "xyz" because it under moderation review. Can I bypass this error? What can I do?**

<details>
  <summary>Spoiler warning - click here to expand.</summary>

Sometimes, permission issues will arise between Nexus Staff and Nexus Mod Makers which will result in a mod being placed under review. You will not be able to download the mod while it is in this state. There is no bypass. Unfortunately issues as such are out of my control, so you will need to wait until I get a chance to release an update to Telsera without that mod included. I will provide an announcement on Lost Outpost's Discord server once I have made an update. Please be patient with me!

</details>

## Crashes to Desktop (CTDs)

**I finished installing Telsera, but when I went to launch the game, it immediately crashed! What gives?**

<details>
  <summary>Spoiler warning - click here to expand.</summary>

Due to the nature of the Skyrim SE update of game version 1.7.104.0, a new .txt document has slithered in that causes this CTD. You will need to DELETE the file named ContentCatalog.txt located at **C:\Users\USERNAME\AppData\Local\Skyrim Special Edition\ContentCatalog.txt**. Once you've deleted this file, you should be good to go.

**IMPORTANT** - This is a hidden folder location, so you may need to unhide the AppData folder in order to access it. For windows, click the 3 lil dots in Windows Explorer, and press Options.

![telsera-thanks-todd](https://i.imgur.com/3c6xaXu.png)

Tick the Show Hidden files, folders, etc. button, and then hit apply.

![telsera-thanks-toddd](https://i.imgur.com/VpQFBal.png)

</details>

**While I was playing, my game crashed! Help?**

<details>
  <summary>Spoiler warning - click here to expand.</summary>

If you are able to REPLICATE the crash MULTIPLE TIMES, then please make a post in the Support forum via Lost Outpost! Please provide the various crash logs if possible. You can find them located at **Documents\My Games\Skyrim Special Edition\SKSE\crash_xyz_.log** Once you've found the location, please upload the logs directly to the Support forum. If the crash happened ONCE, but you're able to continue without crashing again once relaunching, then it may have been a one-off.

</details>

## User Interface (UI) Issues

**Where can I find the screenshots I've taken?**

<details>
  <summary>Spoiler warning - click here to expand.</summary>

For regular screenshots taken via PRINT SCREEN, the path is **TELSERA\Stock Game\Screenshots\xyz.png**. 
For screenshots taken via PhotoMode, the path is **TELSERA\overwrite\textures...xyz.png**.

In order to take screenshots WITH user interface elements, such as dialogue or the console showing, you will need to press F12. To edit the path of where your screenshots are taken via F12, go into Steam > Steam Settings > In-Game > scroll down to the Screenshots section > Save an external copy of my screenshots > then set your custom directory.

![telsera-eggs-todd](https://i.imgur.com/0y1FFyK.png)

</details>

**My entire UI has disappeared! I can't see my crosshair, my status bars, etc. please help!**

<details>
  <summary>Spoiler warning - click here to expand.</summary>

The [Configuration](https://github.com/Lost-Outpost/Telsera/blob/main/CONFIGURATION.md#Hotkeys) section of the README mentions this, but worry not! You may have pressed the <kbd>\\</kbd> key. Press the button again to make the UI visible.

</details>

**What are the navigation controls for OStim Standalone?**

<details>
  <summary>Spoiler warning - click here to expand.</summary>

You can find them here in the <a href="https://github.com/Lost-Outpost/Telsera/blob/main/CONFIGURATION.md#OStim-SA-Hotkeys">Configuration Section</a> of the README.

</details>

**Can I experience OStim Standalone scenes in 1st Person Point-of-View?**

<details>
  <summary>Spoiler warning - click here to expand.</summary>

Yes! Please see the <a href="https://github.com/Lost-Outpost/Telsera/blob/main/CONFIGURATION.md#OStim-SA-First-Person-POV-Hotkeys">Configuration Section</a> of the README.

</details>

**My Field of View (FOV) is super zoomed in after ending an OStim scene. How do I fix it?**

<details>
  <summary>Spoiler warning - click here to expand.</summary>

Open the console via <kbd>'</kbd>. Type the following: <kbd>fov 90</kbd> and you will be set! Press <kbd>'</kbd> again to close the console.

</details>

**How can I change my FOV?**

<details>
  <summary>Spoiler warning - click here to expand.</summary>

Open the console via <kbd>'</kbd>. Type the following: <kbd>fov ##</kbd>. It will not carry over, meaning everytime you exit and reopen Skyrim, it'll reset back to 90. If there's a mod out there that permanently changes it while carrying over each game launch, please let me know. I've struggled to find something that doesn't conflict with Alternative Improved Conversation Camera and SmoothCam. Changing your FOV can really make or break the experience!

</details>

**I would like to change the keybind to open the menu for Bottled Shaders. How can I do this?**

<details>
  <summary>Spoiler warning - click here to expand.</summary>

The [Configuration](https://github.com/Lost-Outpost/Telsera/blob/main/CONFIGURATION.md#Bottled-Shaders-Settings) section of the README mentions this in the Bottled Shaders section! I included images there for reference. They cover both instances of if you DO or DO NOT have the <kbd>End</kbd> key on your keyboard.

</details>

**Is there support for ultrawide setups?**

<details>
  <summary>Spoiler warning - click here to expand.</summary>

No, I'm sorry. :( 

</details>

**Is there an extra step I need to do for using a controller?**

<details>
  <summary>Spoiler warning - click here to expand.</summary>

If you the pause the game after you've made your character, go under the System tab and click Settings. Be sure to tick the box for controller use. I personally don't have a controller, so I've never played Skyrim with one/have done any testing, so it'll be up to you to navigate the controller binds.

</details>

## Gameplay Mechanics

**Can I play the vanilla opening intro scene in this pack?**

<details>
  <summary>Spoiler warning - click here to expand.</summary>
  
Yes! Telsera uses <a href="https://www.nexusmods.com/skyrimspecialedition/mods/63953">Optional Quick Start</a> as it's alternative start mod. You have the choice between going through the vanilla intro, or skipping it entirely by starting off near the cave's exit area. JUST BEWARE the vanilla intro may be buggy! If you have repeated issues with the vanilla intro (ie. cart ride not progressing properly), then I ask if you start another new game, but SKIP the intro. Sometimes it's for the best.

</details>

**What difficulty is recommended to play Telsera at?**

<details>
  <summary>Spoiler warning - click here to expand.</summary>
  
That's completely up to you! The default is set to Adept, however, it boils down to your own preference in the end. Steps on how to adjust the difficulty can be found in the <a href="https://github.com/Lost-Outpost/Telsera/blob/main/GAMEPLAY.md#difficulty-and-survival-mode">Gameplay Guide</a> section of the README!

</details>

**Why is my stamina depleting as I'm sneaking? Is this a bug?**

<details>
  <summary>Spoiler warning - click here to expand.</summary>
  
Nope! That's an intended feature of <a href="https://www.nexusmods.com/skyrimspecialedition/mods/34549">Blade and Blunt - A Combat Overhaul</a>. I recommend checking out the modpage for further information on what changes it includes. I will not provide support for disabling this feature. Sorry in advance!

</details>

**How to I mark my follower as Essential so they don't accidentally die during combat?**

<details>
  <summary>Spoiler warning - click here to expand.</summary>

In-game, pause, and head to the MCM for Simple Follower Extension AE. If you have your follower currently following you (before death lol) then you should be able to click on their name in the configuration menu, and set their status from Protected to Essential.

</details>

**What does the arrow symbol mean that appears when I get near railings, walls, cliffs, etc.?**

<details>
  <summary>Spoiler warning - click here to expand.</summary>

![telsera-jump-up](https://i.imgur.com/Cf6IMSl.png)

This is the climb up indicator symbol! Double press <kbd>Spacebar</kbd> (jump keybind) to either climb up or vault over the object in question.

</details>

## Graphical Errors

**Why are NPCs missing their bodies? Missing textures? Bald? Chaos??**

<details>
  <summary>Spoiler warning - click here to expand.</summary>

Did you press the Unlock button via MO2's interface after you launched Telsera? If so, simply exit out of the game, then relaunch. Next time you relaunch, **DO NOT PRESS THE UNLOCK BUTTON**! That completely borks the game! If you did NOT press the button, you may need to re-run the Wabbajack installer once again. Sometimes the installation process can go haywire. 

If you're STILL having issues, please reach out on Lost Outpost, Nexus, or the Issues tab here, and we'll see what we can do.

</details>

**I found an objects that REALLY doesn't look quite right! How can I help?**

<details>
  <summary>Spoiler warning - click here to expand.</summary>

On one hand, Skyrim is over 15 years old now... but on the other, some things are added by mods that CAN be fixed! If you notice something completely funky spunky, such as a giant tree blocking a doorway, a floating torch in the middle of the wilderness, etc. please be sure to open the console via <kbd>`</kbd> move your cursor over the object in question, left-click, then hit the PrintScreen button TWICE on your keyboard. 

If you don't want to use the console because immersion... if you could open your map of your character's location, then that would be great. Make a thread in the #Support forum in Lost Outpost, and I'll try to take a look-see when I have the time. 

</details>

**My character's dick has texture mismatching! What can I do?**

<details>
  <summary>Spoiler warning - click here to expand.</summary>
  
This can happen if you used the <kbd>K</kbd> keybind to customize your character's genitals, and you picked one of the "TRX Futanari" options while playing as either an Argonian or Khajiit character. At this time, there is no texture blending support for Beast Races. 

</details>

## Rule 11 aka List Modification Wonderings

**Can I add, remove, or update xyz mods after I finish installing the list? Wait, what IS Rule 11, and why is it so important?**

<details>
  <summary>Spoiler warning - click here to expand.</summary>

Rule 11 is a term referring to when modlist users decide to alter the list they downloaded in one way or another. This can involve but is not limited to; disabling mods outside of the "Optional Mods" category, adding mods downloaded off of Nexus that are not included in the list by default, and/or updating outdated mods in said modlist to the most recent version. You will void any troubleshooting help if you decide to modify the list.

"But that's so rigid! Where's the flexibility?"

That's the thing with premade modlists, there isn't really any flexibility unless there's an "Optional Mods" section already provided. If I did troubleshooting support to everyone who modified the list in some shape or form, it'd be a never ending rabbit hole. Now is it absolutely forbidden? No, of course not! That's why in Lost Outpost, there's a dedicated forum for Rule 11 discussions, questions, advice, etc. called #Modifications. Community members may offer assistance to your inquiries, but please remember, there is no guarantee or official support from me. 

</details>

**Can I install a different BodySlide preset to use?**

<details>
  <summary>Spoiler warning - click here to expand.</summary>
  
I included both Racemenu Morph plugins for CBBE 3BA and HIMBO, so instead of downloading another preset, I recommend using the respective morph categories available in Racemenu during character creation. They will only apply to your player character, rather than NPCs. Otherwise, I mean... you can... but be sure to read the question directly above this one for more information.

</details>

**Welcome to the Lailloken UI Legacy wiki!**

This wiki is meant to serve as a collection of all the in-depth documentation on Lailloken UI and its features. It includes feature explanations, usage guides, troubleshooting steps, and much more. Please use these resources before submitting questions in the [discussions section](https://github.com/Lailloken/Lailloken-UI/discussions) and/or bug reports via the [issues section](https://github.com/Lailloken/Lailloken-UI/issues).

**If (an aspect of) a feature is missing in the wiki, check the latest release notes for information. Documentation will not be added to the wiki until new features have been more or less finalized.**
<br>

# How to use Lailloken UI
- by default, this panel ![image](https://user-images.githubusercontent.com/61888437/180425782-3e7354df-68b0-431a-a044-9d59084065c6.png) will be displayed in the top-left corner of the client-window   

  - drag it across the screen to reposition it, click it (or type .llk into chat) to open the settings menu

  - right-click it (or type r.llk into chat) to restart the script

  - if desired, this panel can also be hidden
<br>

![image](https://user-images.githubusercontent.com/61888437/171625318-951a9bab-29ba-450a-a8ed-13c9df3274c8.png)  
- use this menu to enable and configure individual features, and long-click this icon ![image](https://user-images.githubusercontent.com/61888437/205483506-a790ba87-67fa-4f93-add1-8142cc3e6667.png)
 to access help tooltips

<br>

# Setting up Lailloken UI
- features are accessed in different ways depending on the type of feature: refer to the corresponding wiki-entry to see how to access and use a certain feature

- most features are accessed via the 'omni-key' (default: middle mouse-button), a context-sensitive hotkey

  - **if you have rebound item-highlighting (showing hidden loot on the ground, default: Alt) or bound something other than the character screen to the C-key in game, you'll have to go through additional setup in the hotkeys section of the settings menu**

  - **the entire concept of the context-sensitive hotkey is built around having the mini-map in the center of the screen, i.e. the hotkey may not function correctly if the mini-map is in the top-right corner**

- the omni-key adapts to what is happening on screen, which requires a short setup in the screen-checks section for most features  
![image](https://user-images.githubusercontent.com/61888437/171606326-1b35c0b3-b537-46c3-b764-ee36d0c95d9c.png)  
  - the screen-checks label will be highlighted in red if setup by the user is required

  - note: calibrating the 'gamescreen' pixel-check is mandatory
  - screen-checks have their own [wiki-entry](https://github.com/Lailloken/Lailloken-UI/wiki/Screen-checks) with detailed instructions and explanations  
<br>

# How to provide feedback/ideas and report bugs
- if you have feedback/ideas for features, you can open a new discussion in the [ideas & feedback category](https://github.com/Lailloken/Lailloken-UI/discussions/categories/ideas-feedback)

- if you have issues/bugs that are not described in [known issues](https://github.com/Lailloken/Lailloken-UI/wiki/Known-Issues-&-Limitations), you can post them in the [issues section](https://github.com/Lailloken/Lailloken-UI/issues)
<br>

# FAQ
- I'm running a custom resolution, and the tool says it's not supported. How can I fix this?

  - this tool can also apply custom resolutions to the game-client, only that these are limited to specific **supported** vertical resolutions

  - officially supported vertical resolutions: 2160p, 1800p, 1600p, 1440p, 1200p, 1080p, 900p, 720p

  - you can choose any supported vertical resolution below your screen's native one: for example, 1080p users can run the client at 1920x900 or 1920x720
<br>

- why are there resolution restrictions at all? Other tools don't have that.

  - **short version**: it's a preemptive measure to ensure that users of uncommon/custom resolutions can use every feature that may be implemented in the future without issues

  - **long version**: the game-client behaves unpredictably at uncommon/custom resolutions, i.e. certain UI elements or icons render incorrectly under specific conditions, which bricks any feature that uses image recognition  
![PoE rendering](https://user-images.githubusercontent.com/61888437/155014538-2efe2be7-d766-4f49-8f08-247fa8883ab5.png)  
  (archnemesis inventory: same icon in two different inventory slots, clear differences around eyes and nose)
    - these render inconsistencies caused the archnemesis feature to have a really bad user-experience at these resolutions, i.e. they frequently caused erroneous scan results, and the user had to invest much more time to get the feature to work somewhat consistently
    - so to prevent this from happening in an image-recognition feature in the future, I have decided to 'gatekeep' supported resolutions in order to keep user-experience consistent across all resolutions
    - users with uncommon/custom resolutions have to overcome a (minor) hurdle to use this tool but then can do so without being locked out of future features or having a much worse user-experience
<br>

- does it support windowed-mode?

  - yes, but with certain limitations. You can read more here: [windowed mode](https://github.com/Lailloken/Lailloken-UI/wiki/Windowed-mode)
<br>

- does it support GeForce Now?

  - generally yes, but I'm not actively developing with it in mind, so I'm heavily reliant on feedback

  - you can try it and report any inconsistent behavior, which will help improve GeForce Now support
<br>

- can I be banned for using this / is this tool safe to use?

  - for what it's worth, I will always try to adhere to GGG's guidelines when I design/implement a feature because guideline-violation also applies to tool-creation, not only usage:

  > - Reading the game's log files is okay as long as the user is aware of what you are doing with that data.
  > - Automation of key-strokes (or other inputs) that affect the game in any way must follow our macro rules:
  >   - Macros must be invoked manually by the user (automated invocations such as but not limited to: timers, reacting to file changes, or from reading the screen are not allowed).
  >   - Each macro invocation must have one set function (it cannot cycle between actions).
  >   - The resulting function must only perform one action that interacts with the game (sending a single chat message or command counts as one action).

  - this tool will always be released in source-code form, and I will never try to do shady things with it or hide nefarious practices within its code
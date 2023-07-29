## User Interface
![Archnemesis UI](https://user-images.githubusercontent.com/61888437/165942652-07ff9ee1-3108-44ce-8291-5a1afff5720f.jpg)<br>
The tool's UI consists of a letter bar and a recipe panel that shows lists of chase and burn recipes, as well as burn mods.
<br>
<br>

## Features
Using image recognition, this tool scans the contents of your archnemesis inventory, which enables a multitude of features not found in the game:
- creating a user-configurable list of favorite/chase recipes
- monitoring the progress of chase recipes by breaking them down in a tree-view schematic
- highlighting recipes connected to your list that are ready to be assembled
- highlighting irrelevant mods and recipes that can be safely 'burned' without interfering with your list
- calculating which and how many base mods you need in order to complete your recipe list
- calculating your surplus in archnemesis mods for easy inventory management
- showing where the required base mods commonly drop, and suggesting optimal drop locations where multiple mods drop ([data source](https://www.reddit.com/r/pathofexile/comments/srtuug/i_made_a_sheet_for_archnemesis_drop_locations/), creator: [u/Rymse](https://www.reddit.com/user/Rymse/))
- automatic recipe selection for a 1-click-0-attention interaction with the league mechanic
- blacklisting certain recipes that you want to avoid running
<br>

## Initial scanner setup
![training_new](https://user-images.githubusercontent.com/61888437/154835584-2d432a0e-82ac-4181-9d4c-73ac31a1ea7b.jpg)<br>
Rather than using universal image recognition, the tool has to be 'trained' manually. This means it has a longer set-up time (around 5 to 8 minutes cumulatively for the whole league-period, or 7 to 10 seconds per icon), but this should provide higher scanning speeds and accuracy in the long run – think of it as 'tailored' to your system and settings.

The tool scans your archnemesis inventory slot by slot, starting from the top left and working its way down the columns. Whenever it finds a new icon, it asks you to specify which archnemesis mod this icon belongs to. This has to be done only once per icon for the vast majority of users (see 'known issues' at the end of this page).
<br>
<br>

## Navigating the UI
![Archnemesis Letter Bar](https://user-images.githubusercontent.com/61888437/165943024-c0aa4419-f342-4831-913c-4a8d80b3f53a.jpg)<br>
The letter bar is used to navigate a sort of glossary of the available archnemesis mods. Clicking an entry will highlight it in yellow and add it to the priority list, right-clicking it will highlight it in red and add it to the blacklist. The PREV button restores the in-game search to a previously selected recipe, B-LIST shows your blacklisted recipes, and the SCAN button initiates a scan of your inventory.
<br>
<br>

## The priority list
![Untitled 6](https://user-images.githubusercontent.com/61888437/156738702-80a38462-5f9e-446f-bda7-771b31eca683.png)
The priority list is the center-piece of the tool and contains the set of archnemesis mods that you want to run as the endgame of the league-mechanic, i.e. the money-maker, the big wombo-combo. As such, this is where you set your goal for the archnemesis mechanic, and the tool accompanies you there and supplies recipe suggestions based on your inventory state and overall progression. Long-clicking the (?) icon will show UI navigation tips.

Green highlighting indicates that your inventory contains at least one assembled version of the recipe, and the quantity is shown in brackets. Indented entries show available recipes that are connected to your chase archnemesis mods. The panel also shows how close you are to completing the current set of the prio-list (X bases missing).

Long-right-click an entry on the list to remove it, long-right-click the 'prio-list' label to clear the whole list. You can right-click an entry to pause its tracking. This will highlight it in purple and stop suggestions for this specific recipe, freeing up the components so that these may be used elsewhere. This is different from removing a recipe in that its components stay prioritized and don't go into the burn pool. Pausing a recipe is useful if it's pulling ahead of others, or if you feel you have assembled enough of it for now.

**_What to put in_**: You only need to add the end-point of a recipe chain to the list (e.g. Innocence-touched), the tool will calculate everything leading up to that. So there is no need to put the whole chain into the list (I specify this here because there had been some confusion in the past).

**_How it calculates_**: By default, the system cross-checks every entry of your prio-list with your inventory state and calculates the required **remaining** pieces. That means it will only suggest assembling each sub-component once to complete the entry. As an example: Innocence-touched requires Lunaris-, Solaris-touched, Mirror Image, and Mana Siphoner. You can blindly follow the suggestions without the fear of assembling multiples of these **until Innocence-touched is assembled**. Then the next round of suggestions will start and, again, one set of its sub-components will be worked on. Starting with v1.22.4, this behavior can be changed by the user to make the tool suggest recipes regardless of whether demand for this recipe is met. To do so, click the 'prio-list' panel and the checkbox 'produce oversupply'.
<br>
<br>

![tree_new](https://user-images.githubusercontent.com/61888437/154804804-330a8914-f626-459e-bbf7-cbf326440bb0.png)<br>
Long-clicking a prio-list entry will show a tree-view schematic and breaks the recipe down. Use this to have a more detailed view on your progress.
<br>
<br>

![Untitled 8](https://user-images.githubusercontent.com/61888437/156736481-01f5cd9c-63ff-4ef0-be52-5f55b2d798f0.png)<br>
Clicking the 'prio-list' label gives you an overview of your surplus in archnemesis mods that are connected to the priority set. Additionally, you can set a threshold above which your surplus will be suggested as a burnable recipe or mod (these entries will be highlighted in yellow). Use this panel as a last resort to make room in your inventory in case nothing else can be burned.
<br>
<br>

## Optimal drop locations
([data source](https://www.reddit.com/r/pathofexile/comments/srtuug/i_made_a_sheet_for_archnemesis_drop_locations/), creator: [u/Rymse](https://www.reddit.com/user/Rymse/))
<br>

![optimal_maps](https://user-images.githubusercontent.com/61888437/155491602-946470ef-403e-4da4-b574-cb50e43f7959.png)<br>
You can click the 'missing' label to open a movable window with a list of locations that commonly drop the missing mod bases. With it open, you can acces your map tab and search for these maps by clicking them in the list.
<br>
<br>

## Cheat sheet: Archnemesis bases
![Untitled 9](https://user-images.githubusercontent.com/61888437/156737068-8bd7a1c3-0712-4b91-b95c-0d85924ab413.jpg)<br>
Right-clicking the 'missing'-label opens a movable popout window with the list of missing bases that can be placed anywhere on the screen. You can use this as a cheat sheet if you only want to loot missing bases.
<br>
<br>

## On-the-fly recipe suggestions
![Untitled 1](https://user-images.githubusercontent.com/61888437/158548256-4d2607b3-a094-44ed-b344-ea4b22e0388d.jpg)<br>
The lower part of the prio-list panel shows 'burn' recipes and mods, i.e. irrelevant ones that are available and do not use components from priority recipes. Clicking on an item on the list will perform an in-game search in the inventory. Clicking the 'available burn mods' label will highlight as many burn mods as possible at once (the in-game search field has a character limit) and choose the ones you have the most of.

You can also change the sorting settings for the available burn mods by clicking the sorting label ("- / Q" by default): clicking it will toggle between descending (-) and ascending (+), right-clicking will toggle between quantity (Q) and tiering (T).
<br>
<br>

## Automation of the league mechanic
Starting with v1.22.1, you can right-click the scan button to have the script automatically fill the slots in the current encounter. The tool will automatically check how many free slots are available and also avoid duplicates. This is primarily for convenience and a one-click solution that doesn't require any attention: you can use it to automate the whole archnemesis mechanic or to automatically fill the remaining slots in an encounter. This feature uses the current contents of the in-game search field as an orientation as to which and how many mods have already been used in the current encounter.
<br>

My initial plan was for this feature to work without any user input, like an auto pilot, but there are too many variables that prevent this from working reliably.
<br>
<br>

![Untitled 7](https://user-images.githubusercontent.com/61888437/158019686-9d6574aa-6e1f-4f7a-9b0d-39df8bd27c98.png)<br>
example 1 (3+1 slots): the first right-click highlights the invulnerable recipe, the second adds soul conduit as a burner
<br>
<br>

![Untitled 1](https://user-images.githubusercontent.com/61888437/158019706-1d86be54-3313-4408-b214-0f6e050c679c.png)<br>
example 2 (2+2 slots): the first right-click highlights the ice prison recipe, the second adds the storm strider recipe
<br>
<br>

![Untitled 2](https://user-images.githubusercontent.com/61888437/157716056-2d1fbcfe-e399-4406-a55f-61296bfcb84e.png)<br>
example 3 (2+1+1 slots): the first right-click highlights the drought bringer recipe, the second skips malediction (because it's already in use) and instead adds soul conduit as a burner, the third skips deadeye (again, it's already in use) and instead adds berserker as a burner
<br>
<br>

Auto-highlighting will stop as soon as four mods are reached, and the script will merely refresh these four when right-clicking scan again. When re-entering a map, make sure you don't accidentally right-click 'scan' when the search field is blank, otherwise a new auto-highlight set of four mods will be started. Instead, click the 'prev' button to go back to the previous highlighting state. Inversely, you have to make sure the search field is blank when you want to start a new set of four (it is blank at the start of the map, but it still doesn't hurt to check).
<br>

**CAUTION**: This feature has to be used while actively doing archnemesis encounters, i.e. you must not queue up recipes at the start of the map. So, as with normal scanning, only right-click the scan button after finishing a recipe. This is what can happen if you use this feature incorrectly: Queueing recipes AB and burners C and D at the start of the map may result in assembling AC and BD if you don't pay attention and the recipe constellation allows it.
<br>
<br>

## Blacklisting recipes
![blacklist](https://user-images.githubusercontent.com/61888437/158016417-ac80cb77-4e31-47a6-9ecd-5b022d166e6a.png)![burn mods](https://user-images.githubusercontent.com/61888437/158015460-b462ae84-d57d-405b-ba80-31dd62d93649.jpg)<br>
Starting with v1.22.2, you can right-click mods in the letter-bar glossary to add them to the blacklist. These blacklisted recipes will then not be suggested for assembly when ready, and they will be highlighted in red on the burn-mod list in case you already have assembled versions in your inventory. Use this feature to avoid archnemesis mods that you hate or can't run with your build, which becomes even more useful if you use the automation feature described above.
<br>
<br>

![blacklist button](https://user-images.githubusercontent.com/61888437/158017145-f60b10f0-c23f-4119-afed-00394706603b.jpg)<br>
Clicking the 'BL' button on the letter bar will show the current blacklist, and entries can be removed by clicking them.
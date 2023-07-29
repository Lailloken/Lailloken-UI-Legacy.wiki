## Feature Overview
- single-hotkey solution to access multiple search-strings for various search-fields in the game

- create context-menus for every single search-field in the game
- simple search-strings: simply paste a saved string into the search-field
- advanced search-strings: switch between multiple sub-strings via scrolling
<br>

## User Interface & Settings
- this feature does not have any UI-elements other than context-menus

- general inputs:
  - omni-key: triggers the context-menu (or search) when a specific in-game UI is open

  - scroll-wheel: switches between sub-strings, or modifies a number (if a search has been set up this way)

- this feature has its own section in the settings menu where all searches are listed and new ones can be added
<br>

## Setup: Simple Searches
- in-game searches have to be set up in the settings menu before the script can access their corresponding strings
  - in this example, search-strings for Gwennen's gamble window will be set up

- open the settings menu and go to the 'search-strings' section
  - there is an edit-field next to 'add search:' into which the name of a search has to be entered  
  ![image](https://user-images.githubusercontent.com/61888437/227710553-b16c1bf7-60b4-4858-a809-0e140a55605d.png)

  - after entering a name and pressing enter, the new search will be added to the list at the top of the settings menu  
  ![image](https://user-images.githubusercontent.com/61888437/227713372-52fe87b2-21c0-45e6-94ec-8de3aedbf050.png)

- each search has a built-in screen-check that reads the screen whenever the omni-key is pressed in order to find a specific UI-element
  - this screen-check has to be calibrated, otherwise the search will not be active (represented by red highlighting)

  - click the 'calibrate' button to initiate screen-capping
  - the Windows snipping tool will open with which to screen-cap an area of the in-game UI that is unique to the search in question  
  ![image](https://user-images.githubusercontent.com/61888437/227711299-71759c48-4bfc-4de1-9ed1-0374f7948a64.png)

  - after that, the screen-check has to be tested manually by clicking the 'test' button (red highlighting will persist until a test has returned a positive result)  
  ![image](https://user-images.githubusercontent.com/61888437/227711380-60489731-06f6-46c8-a173-07faae789463.png)


- click a search on the list to add one or more strings to it
  - a configuration window for that specific search will open
  ![image](https://user-images.githubusercontent.com/61888437/227710779-c573f03d-9fb3-42e2-89f2-833c51034e61.png)

  - this is where you add entries to the context-menu of that search, i.e. the menu that will pop up when pressing the omni-key
  - enter a name into the edit-field and press enter to add a new entry to the list (which will appear above)  
  ![image](https://user-images.githubusercontent.com/61888437/227711048-065054df-b6c7-4df5-9d1a-12cb86dbe137.png)
  - click an entry to make the big edit-field on the right accessible, then paste the string you want to use into it  
  ![image](https://user-images.githubusercontent.com/61888437/227711218-b26f6ff8-f444-4fc9-b528-a5ed601974cf.png)

- pressing the omni-key while Gwennen's gamble window is on screen should now activate the search-strings feature
  - if only one entry has been set up (as in this example), the string will be immediately pasted into the in-game search field

  - if multiple entries have been set up, a context menu will appear from which an entry can be selected  
  ![image](https://user-images.githubusercontent.com/61888437/227711638-99f8b5df-fb4b-4464-8732-0ebf19cfb9c3.png)
<br>

## Setup: Advanced Searches
- individual entries can be set up in a different way in order to access advanced string-pasting

- example 1: search-string with a number-value that can be modified on the fly
  - to make a number within a string modifiable, enclose it within semi-colons in the configuration window  
  ![image](https://user-images.githubusercontent.com/61888437/227712137-9cfd078c-3ea0-4e18-a422-790b6efa5068.png)

  - activating this entry in game will paste the string into the search-field and enter 'scroll-mode' during which scrolling the mouse-wheel will modify the number by 1  
  ![image](https://user-images.githubusercontent.com/61888437/227712283-e7a5e163-53fd-482c-8ce4-baad4706971a.png) 
![image](https://user-images.githubusercontent.com/61888437/227712327-159e3a29-bd07-49b8-8d8d-69e617ca1b80.png)

  - a reminder-tooltip will follow the cursor as long as this scroll-mode is active
<br>

- example 2: search-string with multiple sub-strings
  - to make an entry use multiple sub-strings that can be scrolled between, paste multiple lines of strings into the big edit-field in the configuration window  
  ![image](https://user-images.githubusercontent.com/61888437/227712481-29ef211d-5346-48c6-9426-d60f285c6bee.png)

  - activating this entry in game will paste the first string into the search-field and enter 'scroll-mode' during which scrolling the mouse-wheel will switch between the various sub-strings  
  ![image](https://user-images.githubusercontent.com/61888437/227712546-454063f0-0801-4a2c-8be0-fc11a95b8ab3.png) 
![image](https://user-images.githubusercontent.com/61888437/227712561-0691ef08-0dc0-474f-b915-a9b6cd77fc92.png)
  - a reminder-tooltip will follow the cursor and display the current and maximum sub-string index as long as this scroll-mode is active
<br>

## General Usage
- context-menus are activated by pressing the omni-key (default: middle mouse-button) while a supported window is open

  - if only one search-string is set up for a specific window, the context-menu will not show and the search-string is immediately pasted instead
<br>

## Managing searches
- clicking a search in the list will open a configuration window with the corresponding entries
  - this window lists the entries of a given search

  - these entries can be edited by left-clicking, renamed by right-clicking, and deleted by clicking the 'del' button

- long-right-click a search to delete it (long-clicks prevent accidental deletion by misclicking)
<br>

## Limitations: searches in UIs that aren't fullscreen and don't involve the inventory
- pressing the omni-key will not activate any features as long as this UI-element is in the top-right corner of the screen:  
![image](https://user-images.githubusercontent.com/61888437/227712954-6f1b5512-5e3b-4b3a-bf27-d6ebefe37e8c.png)

- many in-game UIs with searches automatically open the inventory or cover this element, which solves this limitation
- if you want to activate the search-strings feature for a search that doesn't, you have to manually open the inventory or toggle the minimap and then press the omni-key
<br>

## Remarks
- this is an extension of the Gwennen regex-feature and the beastcrafting search

- I find this useful for quickly doing frequent searches
- I created the 'scrolling' feature to be able to do 'top-down' searches for things like oils or item level
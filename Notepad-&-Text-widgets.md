## Feature Overview
- a notepad that can be accessed while playing without having to alt-tab

- free-floating text panels that can be used like sticky-notes
- the text is saved automatically and carries over between sessions
<br>

## User Interface & Settings
- main UI-elements:
  - notepad button ![notepad](https://user-images.githubusercontent.com/61888437/180990704-19861b27-6b77-414f-8825-ce133d4a457f.jpg) that can be place anywhere within the client-window by dragging

  - notepad window & text widgets

- general inputs:
  - click the notepad button to show/hide the notepad window

  - right-click the button while the window is open to access text-widget features
  - press ESC to close the notepad window

- this feature has its own section in the settings menu, with UI options
<br>

## Setup
- open the settings menu, go to the notepad section, and enable the feature

- a sample window will open which shows what the current text and widget settings look like

  - adjust widget-opacity, text size and color to your liking

- the notepad button can be resized in this menu as well
<br>

## Usage
- the text is saved automatically whenever the window is toggled or closed

- right-clicking the notepad button will turn the regular notepad window into a movable text-widget

![image](https://user-images.githubusercontent.com/61888437/181007011-738ab47c-52f1-475a-8b96-7275b5f1aeb3.png)

  - the widget is automatically resized to the size of the text and positioned on the left of the client-window

  - it has a small square in one corner which can be dragged to reposition the widget

  - text-widgets themselves don't block clicks, it's just the small square that's clickable

- hash-signs (#) can be used as bullet points to divide the text into blocks

- when the text contains hash-signs, right-clicking the notepad button will show a context-menu with widget options

  - simple: same as a regular widget, but the text-block before the hash-sign will not be included in the widget

    ![image](https://user-images.githubusercontent.com/61888437/181013383-6521ecec-35e8-47bf-9855-fe801f9a8bcd.png)

  - multi: create an individual widget for each hash-sign bullet point

    ![image](https://user-images.githubusercontent.com/61888437/181014490-6857268d-488b-4aa0-8602-9625bd5deea5.png)

  - grouped: create a single widget with pages for each hash-sign bullet point

    ![image](https://user-images.githubusercontent.com/61888437/181016124-7c7a46b3-99c1-467d-931c-11e87f5cc1a7.png)

  - simple & multi: right-clicking the small square will close the widget

  - grouped: right-click the small square to switch to the next page, left click to go back one page

    - grouped widgets can only be closed/hidden by clicking the notepad button
<br>

## Remarks
- I created this as a quick alternative to writing down notes, plans, or reminders on paper or in a text file

- this was overhauled in v1.27.0 to be much more versatile
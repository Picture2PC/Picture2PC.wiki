 # UI/UX Documentation

This is the place where you can find information on what each Page/Screen does and why this is the case.

**Contents**  
* [Shared Components](#shared-components)  
    * [Component States](#component-states)
    * [Buttons](#buttons)
    * [Switches](#switches)
    * [Dropdwon Menus](#dropdown-menus)
    * [Item Lists](#item-lists)
    * [Inputs](#inputs)
    * [Message Popups](#message-popups)

* [Mobile](#mobile)
    * [Group Selection Screen (main)](#group-selection)


## Shared Components

Here sits all the information to describe all features a shared component has.  

### Component States

1. Default: The ready-to-be-clicked state
2. Hovered (Moving mouse over the button): Indicates interactivity
3. Selected: Highlights the button's current importance or active status
4. Disabled: Greys out the button, indicating the action cannot be taken yet

**💡 Note:** Some components have additional states  

### Buttons

Buttons can be used to trigger an action
This action can be switching to another screen, taking an image or displaying further information  

**Variants**

`Primary Buttons` are used to make the button visible on first glance  
`Secondary Buttons` should be used to draw focus on second glance  
**💡 Note:** The role of the Button might be inverted when the background color creates the need to do so  

### Switches

IMAGE FOLLOWS

**Toggle** a value or the visibility of a component

### Dropdown Menus

IMAGE FOLLOWS

Displays an list of options to choose from when clicking on the button

### Item Lists

IMAGE FOLLOWS

### Inputs

IMAGE FOLLOWS

Used to gather text based information from the user  
Every `Input` should have restrictions to what text can be added  

### Message Popups

IMAGE FOLLOWS

Used to display more detailed information / feedback like errors or hints to the user.  
The messages can either be:
* discarded by clicking them
* discarded after a set amount of time



## Mobile

### Group Selection

**Description**  
This screen is visible when _launching the app_ or when leaving a group  

**Features:**

* Big logo and application name
* Input for new Group + Button to add Group
* List of all Groups that the user has joined before
    * Button to join group
    * Icon Button to remove group from memory

* Reconnect Button to rejoin the last Group + Room
* Info popup to display information why a group might not be visible 
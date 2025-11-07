This is the place where you can find information on what each Page/Screen does and why this is the case.

# 🔁 Shared Components

Here sits all the information to describe all features a shared component has  
A shared component is a UI element that is used both on the desktop and the mobile app  

The shared components are located at `org.picture2pc.picture2pc.ui.components`  

## Component States

1. `Default` The ready-to-be-clicked state
2. `Hovered` (Moving mouse over the button): Indicates interactivity
3. `Selected` Highlights the button's current importance or active status
4. `Disabled` Greys out the button, indicating the action cannot be taken yet

**💡 Note:** Some components have additional states  

## Component Variants

1. `Primary Buttons` are used to make the button visible on first glance  
2. `Secondary Buttons` should be used to draw focus on second glance  

**💡 Note:** The role of the variant might be inverted when the background color creates the need to do so  

## Buttons

<img height="50" alt="image" src="https://github.com/user-attachments/assets/e9d43df8-5ec8-4a24-9d18-d67c48f51957" />
<img height="50" alt="image" src="https://github.com/user-attachments/assets/15f2374c-a332-43bf-8722-2fac1b86c573" />

<img height="50" alt="image" src="https://github.com/user-attachments/assets/c5084b83-7aad-49d4-b218-21ca88cd2b6b" />
<img height="50" alt="image" src="https://github.com/user-attachments/assets/7e238f23-262d-4993-a544-99c787554fc7" />

Buttons can be used to trigger an action  
This action can be switching to another screen, taking an image or displaying further information  

## Switches

<img height="50" alt="image" src="https://github.com/user-attachments/assets/1ab7cc87-dc20-4351-a2d2-69392d0da078" />
<img height="50" alt="image" src="https://github.com/user-attachments/assets/5fac1987-7ecb-4348-a7c5-6bcc09926224" />

**Toggle** a value or the visibility of a component

## Dropdown Menus

<img width="150" alt="image" src="https://github.com/user-attachments/assets/00c76127-04da-48cf-b637-23765041f885" />
<br>
<img width="150" alt="image" src="https://github.com/user-attachments/assets/701685a7-8445-4e98-a316-1809bcb831dd" />


Displays an list of options to choose from when clicking on the button

## Item Lists

<img width="300" alt="image" src="https://github.com/user-attachments/assets/0ce1852e-af6f-4396-9dfc-b363de4ae632" />

## Inputs

<img width="300" alt="image" src="https://github.com/user-attachments/assets/7a848984-e757-4a6b-a2b8-0ca85baeea0a" />

Used to gather text based information from the user  
Every `Input` should have restrictions to what text can be added  

## Message Popups

<img width="250" alt="image" src="https://github.com/user-attachments/assets/14780f21-7e2a-42af-af52-9ab3996b0cb4" />

Used to display more detailed information / feedback like errors or hints to the user.  
The messages can either be:
* discarded by clicking them
* discarded after a set amount of time



# 📱 Mobile

## Group Selection

**Description**  
This screen is visible when _launching the app_ or when leaving a group  

<img width="300" alt="image" src="https://github.com/user-attachments/assets/1858ff82-4a71-4df7-bb20-63a74b558c5c" />

**Features**

* Big logo and application name
* Input for new Group + Button to add Group
* List of all Groups that the user has joined before
    * Button to join group
    * Icon Button to remove group from memory

* Reconnect Button to rejoin the last Group + Room
* Info popup to display information why a group might not be visible 

**Actions**
Add Group -> Group Screen
Join -> Group Screen
Rejoin -> Camera Screen

## Room Selection

**Description**  
Used to join a room in which pictures can be shared to all other room peers  
All rooms in a group are visible to every group peers  

The creator of the room has the ability to kick other peers  
If the creator leaves the peers that joined after the creator is treated as the creator  

<img width="300" alt="image" src="https://github.com/user-attachments/assets/05a6bf7b-2536-49f3-94e5-b3799dd3d84f" />
<img width="300" alt="image" src="https://github.com/user-attachments/assets/01ab0b26-7cf7-4799-b79d-826be27a9237" />

**Features**  
* Group name and button to leave group
* List of all peers in a room (can be collapsed) _creator can kick peer_
* Input to create a new room
* List of all rooms in the group and option to join the room

# 🖥️ Desktop
⚠️ Coming soon ⚠️
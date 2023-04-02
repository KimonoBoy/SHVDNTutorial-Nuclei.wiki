Currently, our menu is configured to trigger a modification, relay the data to the service, and prompt the script to respond accordingly. However, we aim to enhance the menu's functionality to also react to modifications made by the script within the game, as well as changes that occur organically during gameplay. Similar to how the script can listen for events raised by the service, the menu can also respond to events triggered by the service.  

## Updating our Current Implementation
Before we **create** more **scripts** and **menus**, let's define a **common structure** in our **services** that will **raise events** that both the **menu** and the **scripts** can **react** to  

 
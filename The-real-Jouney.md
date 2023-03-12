# Introducing Nuclei
We've gone through all the basics, the tideous setup process, we've even created two scripts... boring ones, but scripts none the less.  

Now the jouney to developing an actual usable **GTA V Mod Menu** will begin.

## What you can expect
We'll develop a complete Mod Menu together using **ScriptHookVDotNet** and **LemonUI**. I will share with you my ideas as we go through the development process, I will also add comments and documentation to my code. You can see the changes we make by looking at the [Code History](https://github.com/KimonoBoy/SHVDN-Tutorial/commits/main). (Later it will be split into smaller digestable parts) Each new feature added will be a resource in the **Wiki** - feel free to ask questions, correct me or suggest improvements (to both the **Code** and the **Wiki**).  

## Useful Resources
Learn **C#** and get the documentation from here [C# Documentation](https://learn.microsoft.com/en-us/dotnet/csharp/)  

See the full **ScriptHookVDotNet** documentation here [ScriptHookVDotNet Documentation](https://nitanmarcel.github.io/scripthookvdotnet/scripting_v2/GTA.html)  

See the **LemonUI** **Code** here [LemonUI](https://github.com/LemonUIbyLemon/LemonUI)  

**Note**: _**LemonUI** is not very well documented yet. You are probably better off looking through the **LemonUI** library in code. Have a look at [Using Visual Studio](https://github.com/KimonoBoy/SHVDN-Tutorial/wiki/Using-Visual-Studio) to see how to inspect code and documentation._  

# LemonUI
**LemonUI** is a library for **ScriptHookVDotNet** developed by **Lemon** based on the **NativeUI** by **Guad**. **LemonUI** is free, open-source and in my opinion one of the best and easiest ways to create a modern **Menu** in **Grand Theft Auto V**

You can see more at [LemonUI](https://github.com/LemonUIbyLemon/LemonUI)  
Also have a look at the [LemonUI Wiki](https://github.com/LemonUIbyLemon/LemonUI/wiki/Quick-Start)  

## Implementing LemonUI Library in Visual Studio
We've already implemented **ScriptHookVDotNet** using **NuGet Package Manager**, we can implement **LemonUI** doing the exact same.

1. **Tools** -> **NuGet Package Manager** -> **Manage NuGet Packages for Solution...**  
![image](https://user-images.githubusercontent.com/126190439/222960251-793a31c3-406a-4c0f-952e-2d1611a09f3c.png)  

2. In the **Browse** tab, **search** for **LemonUI** (See image below)  
3. **Select** the **LemonUI.SHVDN3** (See image below)  
4. In the **Window** to the right, **Check** the **Project** (Nuclei in my case) and hit **Install** (See image below)  

![image](https://user-images.githubusercontent.com/126190439/222960366-d1b45e6c-00d2-4eec-a9bd-85f3d2ef46e9.png)

Once **installed** ensure that the **LemonUI** is properly implemented by **clicking** the **Reference Arrow** in the **Solution Explorer**
![image](https://user-images.githubusercontent.com/126190439/222960468-15c29ff2-0105-4d2c-ba5f-5c9a267299d4.png)

Congratulations, **LemonUI** is now implemented.  

# First Mod Menu
In this section we'll set up our very first menu.

## Main Class
First let's create a class called **Main.cs** this can be considered our entry point for our mod.  

1. In your **Solution Explorer**, **right-click** on **Class1.cs** and select **Delete** (or select it and hit **Del**)  
2. **Select** your **Project** (in my case **Nuclei**), **right-click**, select **Add** -> **New Item**  
![image](https://user-images.githubusercontent.com/126190439/222961206-dd51d6c2-a340-4132-b1ad-b3893d6af6d4.png)
3. A new window appears. **Select** **Class** and give it a **Name** in our case **Main.cs** and click **Add**  
![image](https://user-images.githubusercontent.com/126190439/222961256-08bd3c09-55dc-4099-87c2-8a0dbd836162.png)
4. You should now have the class **Main.cs** with the following content  
```C#
namespace Nuclei;

public class Main
{
    public Main()
    {

    }
}
```

**Note**: You might not have changed your **C#** version to the latest. You might see the following code instead
```C#
namespace Nuclei;
{
    public class Main
    {
        public Main()
        {

        }
    }
}
```  

Where your class is surrounded by curly braces ```{}``` - if you want to update to the latest **C#** version, go to [Update C# to latest version](https://github.com/KimonoBoy/SHVDN-Tutorial/wiki/Setting-up-your-Development-Environment#applying-latest-c-language-support), but you don't have to, just make sure you add the ```{}``` in your code, if you don't.

See more about classes at [Classes in C#](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/classes)  

## The Code
Below is my code shown. Write the same in your **Main.cs** file.

```C#
using System;
using System.Windows.Forms;
using GTA;
using LemonUI;
using LemonUI.Menus;

namespace Nuclei;

public class Main : Script
{
    ObjectPool _pool = new ObjectPool();
    NativeMenu _menu = new NativeMenu("Nuclei", "Main Menu");
    public Main()
    {
        _pool.Add(_menu);
        KeyDown += OnKeyDown;
        Tick += OnTick;
    }

    private void OnTick(object sender, EventArgs e)
    {
        _pool.Process();
    }

    private void OnKeyDown(object sender, KeyEventArgs e)
    {
        if (e.KeyCode == Keys.F5)
        {
            _menu.Visible = !_menu.Visible;
        }
    }
}
```
1. **Build** the script (**CTRL + SHIFT + B**)
2. **Reload** the script in **GTA V** by pressing **Insert** or whatever key you've set.
3. Hit **F5** and you should now see the following menu appear  
**Note**: _From now on I won't explain the build and reload process anymore, just remember that we have to do this, EVERY time we make changes to our code._
![image](https://user-images.githubusercontent.com/126190439/222964862-7bad66f9-2ff8-47eb-8b3d-f442a81bebdb.png)  

### Code Breakdown
Let's have a look at what's going on here.

***

```C#
public class Main : Script
```  
In **C#** we can extend other classes/objects by the **:** operator. We're basically telling our **Main** class that whatever this **Script** class can do, we want to do as well.

***

```C#
private readonly NativeMenu _menu = new("Nuclei", "Main Menu");
```  
The **NativeMenu** is a class from the **LemonUI** framework - the **NativeMenu** is the menu we're displaying on screen.  

***  

```C#
private readonly ObjectPool _pool = new();
```  
The **ObjectPool** is also part of the **LemonUI** library. You can define a bunch of different **Object Pools**, each **Pool** can hold different **LemonUI** items, such as **Menus** or other elements. Consider the **ObjectPool** to be a collection of elements.  

***  

```C#
_pool.Add(_menu);
```
Our menu needs to be stored somewhere, we store it inside a pool, the ObjectPool **_pool** we've mentioned ealier.

***

```C#
    private void OnTick(object sender, EventArgs e)
    {
        _pool.Process();
    }
```
We tell our pool to **Process** our items inside it. We call it inside a **Tick** (which will be covered in the section about **Events** later) and Process it every frame - this means that if we make changes to our menu, for instance we select a different item, the next time the Process is called our new item selection is highlighted. 
 
**QuickNote**: _The Tick is a continious loop which runs, at average, around 60 times a second - making menu interaction fluid._  

***

```C#
    private void OnKeyDown(object sender, KeyEventArgs e)
    {
        if (e.KeyCode == Keys.F5) _menu.Visible = !_menu.Visible;
    }
```  
This is a KeyEvent, we'll cover more about **Events** later, for now, just know that we're checking if a KeyPress is happening and if that KeyPress is equal to **F5** - if it is, and the _menu is not currently **Visible** set it to **Visible**, if it is **Visible** set it to not **Visible** - the ```_menu.Visible = !_menu.Visible``` is basically setting the **Visible** state of the menu to what it is currently not. The below code would have the same result as the above  

```C#
    private void OnKeyDown(object sender, KeyEventArgs e)
    {
        if (e.KeyCode == Keys.F5) 
        {
            if (!_menu.Visible)
            {
                 _menu.Visible = true;
            } else
            {
                 _menu.Visible = false;
            }
        }
    }
```

***  

## Adding an Item to our menu
We can Toggle our menu on and off, but it doesn't really do anything. Let's start adding items to the menu. There are a bunch of different items, we'll go through the most common ones.

### NativeItem
The NativeItem is an item that contains a Title, OPTIONAL: AltTitle, OPTIONAL: Description, and which can only be activated. It's not a toggle and cannot be turned on or off. 

```C#
using System;
using System.Windows.Forms;
using GTA;
using LemonUI;
using LemonUI.Menus;

namespace Nuclei;

public class Main : Script
{
    private readonly NativeItem _itemFixPlayer = new("Fix Player", "Restores Player's Health and Armor.");
    private readonly NativeMenu _menu = new("Nuclei", "Main Menu");
    private readonly ObjectPool _pool = new();

    public Main()
    {
        _pool.Add(_menu);

        _itemFixPlayer.Activated += OnFixPlayerActivated;
        _menu.Add(_itemFixPlayer);
        KeyDown += OnKeyDown;
        Tick += OnTick;
    }

    private void OnFixPlayerActivated(object sender, EventArgs e)
    {
        Game.Player.Character.Health = Game.Player.Character.MaxHealth;
        Game.Player.Character.Armor = Game.Player.MaxArmor;
    }

    private void OnTick(object sender, EventArgs e)
    {
        _pool.Process();
    }

    private void OnKeyDown(object sender, KeyEventArgs e)
    {
        if (e.KeyCode == Keys.F5) _menu.Visible = !_menu.Visible;
    }
}
```
![image](https://user-images.githubusercontent.com/126190439/222967886-21bdb7d7-fecd-4ba3-8b9d-813ab5285d23.png)

#### Code Breakdown
```C#
private readonly NativeItem _itemFixPlayer = new("Fix Player", "Restores Player's Health and Armor.");
```  
We're creating a new **NativeItem** with a variable name called **_itemFixPlayer** (PS: in C#, this is called instantiation), we define a  
**Title**: _Fix Player_  
**Description**: _Restores Player's Health and Amor._

***  

```C#
_itemFixPlayer.Activated += OnFixPlayerActivated;
```  
This is another **Event**, this **Event** is called whenever the selected item in the menu is **activated** (Typically by hitting **Enter/Return**). So when this event happends, we want to call the **EventHandler** **OnFixPlayerActivated** which is defined below  
```C#
    private void OnFixPlayerActivated(object sender, EventArgs e)
    {
        Game.Player.Character.Health = Game.Player.Character.MaxHealth;
        Game.Player.Character.Armor = Game.Player.MaxArmor;
    }
```
So when the Item is activated, call the above. The above code does the following:
* **Game**: Is refering to the Game.
* **Player**: Is refering to the Player (You)
* **Character**: Is refering to the character the Player (You) is currently playing on. (Also known as the **Ped**)
* **Health**: The current Health of your character.
* **MaxHealth**: The maximum Health capacity this character has.
* **Armor**: The current Armor of your character.
* **MaxArmor**: The Max Armor of the Player (Max Armor is related to your Player stats, not your current character)

***

```C#
_menu.Add(_itemFixPlayer);
```
Now we have defined our item, we have also defined it's functionality, so all there is left to do is to add the newly created item (**_itemFixPlayer** in our case) to our menu.  

#### Conclusion
We've added an item to our menu that can be activated. When the item is activated we restore the player's health and armor back to full.  

***

### Checkbox Item
The Checkbox Item is used to Toggle a function on or off. It can be either Checked or Unchecked and our code should respond accordingly.  

```C#
using System;
using System.Windows.Forms;
using GTA;
using LemonUI;
using LemonUI.Menus;

namespace Nuclei;

public class Main : Script
{
    private readonly NativeCheckboxItem _checkBoxInvincible = new("Invincible", "Makes the Player invincible.");
    private readonly NativeItem _itemFixPlayer = new("Fix Player", "Restores Player's Health and Armor.");
    private readonly NativeMenu _menu = new("Nuclei", "Main Menu");
    private readonly ObjectPool _pool = new();

    public Main()
    {
        _pool.Add(_menu);

        _itemFixPlayer.Activated += OnFixPlayerActivated;
        _menu.Add(_itemFixPlayer);

        _checkBoxInvincible.CheckboxChanged += OnInvincibleCheckboxChanged;
        _menu.Add(_checkBoxInvincible);
        KeyDown += OnKeyDown;
        Tick += OnTick;
    }

    private void OnInvincibleCheckboxChanged(object sender, EventArgs e)
    {
        Game.Player.Character.IsInvincible = _checkBoxInvincible.Checked;
    }

    private void OnFixPlayerActivated(object sender, EventArgs e)
    {
        Game.Player.Character.Health = Game.Player.Character.MaxHealth;
        Game.Player.Character.Armor = Game.Player.MaxArmor;
    }

    private void OnTick(object sender, EventArgs e)
    {
        _pool.Process();
    }

    private void OnKeyDown(object sender, KeyEventArgs e)
    {
        if (e.KeyCode == Keys.F5) _menu.Visible = !_menu.Visible;
    }
}
```
![image](https://user-images.githubusercontent.com/126190439/222973020-7353ad98-394c-47cc-8d1d-b167a84ab6af.png)  

#### Code Breakdown
```C#
private readonly NativeCheckboxItem _checkBoxInvincible = new("Invincible", "Makes the Player invincible.");
```  
Just like we did with the **NativeItem**, we're instantiating a new **NativeCheckboxItem** with  
**Title**: _Invincible_  
**Description**: _Makes the Player invincible._  
**Note**: _See how we in the variable **_checkBoxInvincible** give it a suitable name - this makes it much easier for you to see what the variable is and what it does. Naming is important, and you should name with consistency!_  

***  

```C#
_checkBoxInvincible.CheckboxChanged += OnInvincibleCheckboxChanged;
``` 
This is another **Event** this event is triggered when the Checkbox Item that calls the event changes it's state (checked or unchecked) - so when either the item is being checked or being unchecked it calls the **OnInvincibleCheckboxChanged**  

```C#
    private void OnInvincibleCheckboxChanged(object sender, EventArgs e)
    {
        Game.Player.Character.IsInvincible = _checkBoxInvincible.Checked;
    }
```  
So when the checkbox is being changed, we call this method, which will set the character's **Invincible** state to be equal to that of the **_checkBoxInvincible.Checked** state. So if it's checked, the character will be invincible, if it's unchecked the character will not be invincible.  
**Note**: _Later we will cover how to keep the state on reloading the **script** - at the moment if you check it, reload the script, the character will still be invincible, but the checkBoxInvincible will be unchecked. The same is true if you switch between characters - e.g. from Franklin to Michael._

***

```C#
_menu.Add(_checkBoxInvincible);
```  
Once again we add the new item to the menu.

#### Conclusion  
We've created a checkbox item that toggles the player character invincible.  

***  

### List Item
The purpose of the **NativeListItem** is to select between a bunch of different values. The List Item can hold any value, from **strings** to **ints** to **floats** to **enums**, you can even specify the items to be **dynamic** and have the List Item determine it's value type at runtime.  

We'll make use of different list items throughout this course, but for now we'll work with the Player's Wanted Level - which in our case is represented by an **int**.

```C#
using System;
using System.Windows.Forms;
using GTA;
using LemonUI;
using LemonUI.Menus;

namespace Nuclei;

public class Main : Script
{
    private readonly NativeCheckboxItem _checkBoxInvincible = new("Invincible", "Makes the Player invincible.");
    private readonly NativeItem _itemFixPlayer = new("Fix Player", "Restores Player's Health and Armor.");

    private readonly NativeListItem<int> _listItemWantedLevel =
        new("Wanted Level", "Adjust the Player's Wanted Level.", 0, 1, 2, 3, 4, 5);

    private readonly NativeMenu _menu = new("Nuclei", "Main Menu");
    private readonly ObjectPool _pool = new();

    public Main()
    {
        _pool.Add(_menu);

        _itemFixPlayer.Activated += OnFixPlayerActivated;
        _menu.Add(_itemFixPlayer);

        _checkBoxInvincible.CheckboxChanged += OnInvincibleCheckboxChanged;
        _menu.Add(_checkBoxInvincible);

        _listItemWantedLevel.ItemChanged += OnWantedLevelItemChanged;
        _menu.Add(_listItemWantedLevel);
        KeyDown += OnKeyDown;
        Tick += OnTick;
    }

    private void OnWantedLevelItemChanged(object sender, ItemChangedEventArgs<int> wantedLevel)
    {
        Game.Player.WantedLevel = wantedLevel.Object;
    }

    private void OnInvincibleCheckboxChanged(object sender, EventArgs e)
    {
        Game.Player.Character.IsInvincible = _checkBoxInvincible.Checked;
    }

    private void OnFixPlayerActivated(object sender, EventArgs e)
    {
        Game.Player.Character.Health = Game.Player.Character.MaxHealth;
        Game.Player.Character.Armor = Game.Player.MaxArmor;
    }

    private void OnTick(object sender, EventArgs e)
    {
        _pool.Process();
    }

    private void OnKeyDown(object sender, KeyEventArgs e)
    {
        if (e.KeyCode == Keys.F5) _menu.Visible = !_menu.Visible;
    }
}
```
![image](https://user-images.githubusercontent.com/126190439/222976211-bab67337-c8d1-4b33-a7ba-7f832782c18d.png)

### Code Breakdown
```C#
private readonly NativeListItem<int> _listItemWantedLevel = new("Wanted Level", "Adjust the Player's Wanted Level.", 0, 1, 2, 3, 4, 5);
```  
We instantiate a new **NativeListItem** of type **int** indicated by the **```<int>```**, if we wanted the list to be of e.g. type **string** we would do ```NativeListItem<string>``` instead.  
We also give the ListItem a  
**Title**: "Wanted Level"  
**Description**: "Adjust the Player's Wanted Level."  
**Set of items**: 0 - 5, representing the Wanted Level values.  
**Note**: _If we specified it as an **string**, the array of items must also be of type **string**, e.g. "Mice", "Cats", "Dogs"  
If we defined an Array, we can also pass in the entire Array rather than each individual value._  

*** 

```C#
_listItemWantedLevel.ItemChanged += OnWantedLevelItemChanged;
```  
This **Event** is triggered whenever the value of the list item changes, e.g. from value 0 to value 1.  

```C#
    private void OnWantedLevelItemChanged(object sender, ItemChangedEventArgs<int> wantedLevel)
    {
        Game.Player.WantedLevel = wantedLevel.Object;
    }
```  
We then handle the event and set the **Game.Player.WantedLevel** to be equal to that of the value of the item - the **.Object** represents the value, but you could also call **.Index** to get the position of the item in the list and use that to perform some logic.  

***

```C#
_menu.Add(_listItemWantedLevel);
```  
As usual we add the new item to the **_menu**

#### Conclusion
We've added a List Item to our Menu, the List Item changes the Player's Wanted Level whenever the user changes the value of the List Item (Right or Left).

***

### SubMenus
We can create **SubMenus** that can be opened from within another **Menu**.

```C#
using System;
using System.Windows.Forms;
using GTA;
using LemonUI;
using LemonUI.Menus;

namespace Nuclei;

public class Main : Script
{
    private readonly NativeCheckboxItem _checkBoxInvincible = new("Invincible", "Makes the Player invincible.");
    private readonly NativeItem _itemFixPlayer = new("Fix Player", "Restores Player's Health and Armor.");

    private readonly NativeListItem<int> _listItemWantedLevel =
        new("Wanted Level", "Adjust the Player's Wanted Level.", 0, 1, 2, 3, 4, 5);

    private readonly NativeMenu _menu = new("Nuclei", "Main Menu");

    private readonly NativeMenu _playerMenu = new("Nuclei", "Player Menu");
    private readonly ObjectPool _pool = new();

    public Main()
    {
        _pool.Add(_menu);

        _itemFixPlayer.Activated += OnFixPlayerActivated;
        _menu.Add(_itemFixPlayer);

        _checkBoxInvincible.CheckboxChanged += OnInvincibleCheckboxChanged;
        _menu.Add(_checkBoxInvincible);

        _listItemWantedLevel.ItemChanged += OnWantedLevelItemChanged;
        _menu.Add(_listItemWantedLevel);

        var subMenuItemPlayer = new NativeSubmenuItem(_playerMenu, _menu);
        _menu.Add(subMenuItemPlayer);
        _pool.Add(_playerMenu);

        KeyDown += OnKeyDown;
        Tick += OnTick;
    }

    private void OnWantedLevelItemChanged(object sender, ItemChangedEventArgs<int> wantedLevel)
    {
        Game.Player.WantedLevel = wantedLevel.Object;
    }

    private void OnInvincibleCheckboxChanged(object sender, EventArgs e)
    {
        Game.Player.Character.IsInvincible = _checkBoxInvincible.Checked;
    }

    private void OnFixPlayerActivated(object sender, EventArgs e)
    {
        Game.Player.Character.Health = Game.Player.Character.MaxHealth;
        Game.Player.Character.Armor = Game.Player.MaxArmor;
    }

    private void OnTick(object sender, EventArgs e)
    {
        _pool.Process();
    }

    private void OnKeyDown(object sender, KeyEventArgs e)
    {
        if (e.KeyCode == Keys.F5) _menu.Visible = !_menu.Visible;
    }
}
```
![image](https://user-images.githubusercontent.com/126190439/222978055-2797cda4-c182-410d-98a5-0208e09632fd.png)   

![image](https://user-images.githubusercontent.com/126190439/222978033-ad89b161-35ee-4174-a8f9-ad68588a5129.png)

### Code Breakdown
```C#
private readonly NativeMenu _playerMenu = new("Nuclei", "Player Menu");
```
Just like we did with the **Main Menu (_menu)** we're instantiating a new **NativeMenu** called **_playerMenu**  
**Title**: _Nuclei (We want the "Header" of all our menus to be the same, and only the sub-category to change)_  
**SubTitle**: _The title to be displayed beneath the "Header"._  

***

```C#
var subMenuItemPlayer = new NativeSubmenuItem(_playerMenu, _menu);
```
The **NativeSubmenuItem** to be added to the **Main Menu**, where **_playerMenu** is the **SubMenu** the **subMenuItemPlayer** should access.

***

```C#
_menu.Add(subMenuItemPlayer);
```  
We add the **NativeSubmenuItem** to the **_menu**, just like we do any other item.

***

```C#
_pool.Add(_playerMenu);
```
The **playerMenu** though a **SubMenu** is still a **Menu** and should therefore be added to the **_pool** as well.

#### Conclusion
We've created a **Sub Menu** and an associated **SubmenuItem** - we can now navigate to our Sub Menu by "activating" the SubmenuItem. We can add items to the Sub Menu just like we did to the **_menu**  

```C#
_playerMenu.Add(_itemFixPlayer);
```
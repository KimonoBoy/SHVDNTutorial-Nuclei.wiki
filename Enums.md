In C#, an enum (short for enumeration) is a value type that is used to represent a collection of named constants. An enum is declared using the "enum" keyword, followed by the name of the enum and a set of named constants enclosed in braces. The named constants are called "enum members". You'll see as we improve our Mod that **Enums** is an essential part for us to organize our mod.  

You can read more about Enums at [Enums](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/enum)  

## Organizing Code with Enums
Let's start by making a very simple **Enum** collection called **MenuTitles** - this collection holds all the **Titles** of our **Menus** e.g. **MainMenu**, **PlayerMenu** or any other menu. Just tag along, you'll see very soon why this is a powerful way to organize and improve code readability  

1.  **Create** a new file and replace it with the following content  
**MenuTitles.cs**
```C#
namespace Nuclei.Enums;

public enum MenuTitles
{
    MainMenu,
    PlayerMenu,
    VehicleMenu,
    WeaponMenu,
}
```  

2. **Update** the **SubTitles** of each **Menu** to use the **Enum** values instead  
**Main.cs**
```C#
using System;
using System.Windows.Forms;
using GTA;
using Nuclei.Enums;
using Nuclei.UI.Menus.Abstracts;
using MainMenu = Nuclei.UI.Menus.MainMenu;

namespace Nuclei;

public class Main : Script
{
    private readonly MainMenu _mainMenu = new(MenuTitles.Main.ToString(), "The main menu of Nuclei.");

    public Main()
    {
        KeyDown += OnKeyDown;
        Tick += OnTick;
    }

    private void OnTick(object sender, EventArgs e)
    {
        MenuBase.Pool.Process();
    }

    private void OnKeyDown(object sender, KeyEventArgs e)
    {
        if (e.KeyCode == Keys.F5) _mainMenu.Visible = !_mainMenu.Visible;
    }
}
```
```C#
private readonly MainMenu _mainMenu = new(MenuTitles.Main.ToString(), "The main menu of Nuclei.");
```
We call the **MenuTitles.MainMenu** and then **.ToString()** to convert the value to a string.  

**MainMenu.cs**
```C#
using Nuclei.UI.Menus.Abstracts;
using Nuclei.UI.Menus.Player;

namespace Nuclei.UI.Menus;

public class MainMenu : MenuBase
{
    public MainMenu(string subtitle, string description) : base(subtitle, description)
    {
        AddPlayerMenu();
    }

    private void AddPlayerMenu()
    {
        var playerMenu = new PlayerMenu(MenuTitles.Player.ToString(), "Everything associated with the Player and its Character.");
        AddMenu(playerMenu);
    }
}
```  
We did the same as we did in the **Main.cs** file.  

3. **Build** and **Test** your update and you should see the same result as  

![image](https://user-images.githubusercontent.com/126190439/223576306-bf02ac1a-6f69-40a8-8cb8-fc3f2b8b530a.png)  

### Adding Description to Enums
We can give **Enums** descriptions - e.g. for the **Player** "Everything associated with the Player and its Character.", let's have a look  
1. **Update** your **MenuTitles.cs** to the following  
```C#
using System.ComponentModel;

namespace Nuclei.Enums;

public enum MenuTitles
{
    [Description("One Menu to Rule them all.")]
    Main,

    [Description("Everything associated with the Player and its Character.")]
    Player,

    [Description("Spawn Vehicles, Make Them Indestructible, Add Modifications and Much More")]
    Vehicle,

    [Description("Everything associated with Weapons.")]
    Weapon
}
```  

2. **Create** a new file inside **Helpers/ExtensionMethods** named **EnumExtensions.cs**  

![image](https://user-images.githubusercontent.com/126190439/223578254-2a9cc7bb-85bf-4c90-8802-682e07225b81.png)  

3. **Update** it with the following code  
```C#
using System;
using System.ComponentModel;
using System.Linq;

namespace Nuclei.Helpers.ExtensionMethods;

public static class EnumExtensions
{
    /// <summary>
    ///     Gets the description Attribute value associated with the enum.
    ///     If no description attribute is found, the enum.ToString() value is returned.
    /// </summary>
    /// <param name="enum">The enum to get the description attribute from.</param>
    /// <returns>The description of the enum.</returns>
    public static string GetDescription(this Enum @enum)
    {
        var genericEnumType = @enum.GetType();
        var memberInfo = genericEnumType.GetMember(@enum.ToString());
        if (memberInfo.Length > 0)
        {
            var attributes = memberInfo[0].GetCustomAttributes(typeof(DescriptionAttribute), false);
            if (attributes.Any()) return ((DescriptionAttribute)attributes.ElementAt(0)).Description;
        }

        return string.Empty;
    }
}
```  
**Note**: _The **Wiki** for this code will be updated at a later time, just add it._  

4. Now update the description of **MainMenu** inside **Main.cs** and **PlayerMenu** inside **MainMenu.cs** to **MenuTitles.Name.GetDescription()** like so  

**Main.cs**
```C#
using System;
using System.Windows.Forms;
using GTA;
using Nuclei.Enums;
using Nuclei.UI.Menus.Abstracts;
using MainMenu = Nuclei.UI.Menus.MainMenu;

namespace Nuclei;

public class Main : Script
{
    private readonly MainMenu _mainMenu = new(MenuTitles.Main.ToString(), MenuTitles.Main.GetDescription());

    public Main()
    {
        KeyDown += OnKeyDown;
        Tick += OnTick;
    }

    private void OnTick(object sender, EventArgs e)
    {
        MenuBase.Pool.Process();
    }

    private void OnKeyDown(object sender, KeyEventArgs e)
    {
        if (e.KeyCode == Keys.F5) _mainMenu.Visible = !_mainMenu.Visible;
    }
}
```  

**MainMenu.cs**
```C#
using Nuclei.Enums;
using Nuclei.Helpers.ExtensionMethods;
using Nuclei.UI.Menus.Abstracts;
using Nuclei.UI.Menus.Player;

namespace Nuclei.UI.Menus;

public class MainMenu : MenuBase
{
    public MainMenu(string subtitle, string description) : base(subtitle, description)
    {
        AddPlayerMenu();
    }

    private void AddPlayerMenu()
    {
        var playerMenu = new PlayerMenu(MenuTitles.Player.ToString(),
            MenuTitles.Player.GetDescription());
        AddMenu(playerMenu);
    }
}
```  

![image](https://user-images.githubusercontent.com/126190439/223864303-8609a993-296f-4e6a-804a-7e4ddbacc728.png)  

This doesn't seem like much yet, it's pretty much the same, yeah? You'll see why this is smart, once we updated a bit more of our code. Keep going, you're doing good!!  

### Beautify our Enum Titles
Imagine having an Enum named **FixPlayer** or **SpawnVehicle**, or the **PedHash.AmandaTownley** (Which is also a Enum) we ofcourse would like to represent this in a meaningful way in our menu - so that we'll get the following **Titles** displayed instead  

**FixPlayer**: _Fix Player_  

**SpawnVehicle**: _Spawn Vehicle_  

**AmandaTownley**: _Amanda Townley_  

You get the point. 

#### Regular Expressions (Regex)
A regular expression (Regex) is a sequence of characters that define a search pattern. It's mainly used for pattern matching with strings, or string matching, "search and replace" functions, and data validation. 

In addition to simple string matching, regular expressions can also be used to match more complex patterns. For example, you could use the following pattern to match all email addresses in a given text:  

```C#
/\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b/g
```  

You can learn about Regular Expressions here [Regular Expressions](https://learn.microsoft.com/en-us/dotnet/standard/base-types/regular-expression-language-quick-reference)  

**Note**: _Regular Expressions is a very powerful tool, but also (in my opinion) a very complex subject, I do not expect you to understand any of it. So while I will cover the code used next, you don't have to learn anything about Regular Expressions, there are a lot of tools out there to help you generate Regular Expressions._

#### Using Regular Expressions to Beautify our Enums
Let's create another **Extension Method** in our **EnumExtensionMethods** like so  
```C#
using System;
using System.ComponentModel;
using System.Linq;
using System.Text.RegularExpressions;

namespace Nuclei.Helpers.ExtensionMethods;

public static class EnumExtensions
{
    /// <summary>
    ///     Takes an enum and convert it to a more suitable text string.
    ///     e.g. "MyEnumValue01Cool" becomes "My Enum Value 01 Cool"
    /// </summary>
    /// <param name="enum">The enum to convert to a pretty string.</param>
    /// <returns>A pretty string.</returns>
    public static string ToPrettyString(this Enum @enum)
    {
        var title = @enum.ToString();

        // Split the title string into readable words.
        var titleToRegex = Regex.Replace(title,
            "(?<=[a-zA-Z])(?=[0-9])|(?<=[0-9])(?=[A-Z])|(?<=[a-z])(?=[A-Z])|(?<=[A-Z])(?=[A-Z][a-z])", " ");

        return titleToRegex;
    }

    /// <summary>
    ///     Gets the description Attribute value associated with the enum.
    ///     If no description attribute is found, the enum.ToString() value is returned.
    /// </summary>
    /// <param name="enum">The enum to get the description attribute from.</param>
    /// <returns>The description of the enum.</returns>
    public static string GetDescription(this Enum @enum)
    {
        var genericEnumType = @enum.GetType();
        var memberInfo = genericEnumType.GetMember(@enum.ToString());
        if (memberInfo.Length > 0)
        {
            var attributes = memberInfo[0].GetCustomAttributes(typeof(DescriptionAttribute), false);
            if (attributes.Any()) return ((DescriptionAttribute)attributes.ElementAt(0)).Description;
        }

        return string.Empty;
    }
}
```  
##### Code Breakdown
```C#
public static string ToPrettyString(this Enum @enum)
```
Just like we did with **GetDescription()** we're extending the **Enum** with the **this** keyword and marking the **Method** as **static**  

```C#
        var title = @enum.ToString();

        // Split the title string into readable words.
        var titleToRegex = Regex.Replace(title,
            "(?<=[a-zA-Z])(?=[0-9])|(?<=[0-9])(?=[A-Z])|(?<=[a-z])(?=[A-Z])|(?<=[A-Z])(?=[A-Z][a-z])", " ");
```
The method takes an enum and turns it into a string. It then uses a complex regular expression pattern to split the string into separate words where it sees a transition from a capital letter to a lowercase letter (e.g. "Milk And Honey") or when numbers are present (e.g. "Milk 01 And Honey 20"). This results in a more readable form of the original string.  

#### Updating our MenuBase
We'll define a new **Constructor** that takes an **Enum** as parameter, rather than **SubTitle** and **Description** - we can keep the old **Constructor** as well  

1. **Copy** and **Paste** the following code in **MenuBase.cs**  

```C#
using System;
using GTA.UI;
using LemonUI;
using LemonUI.Menus;
using Nuclei.Helpers.ExtensionMethods;

namespace Nuclei.UI.Menus.Abstracts;

public abstract class MenuBase : NativeMenu
{
    /// <summary>
    ///     The pool of menus.
    /// </summary>
    public static ObjectPool Pool = new();

    /// <summary>
    ///     Creates a new menu.
    /// </summary>
    /// <param name="subtitle">The subtitle to display below the header.</param>
    /// <param name="description">The description of the menu.</param>
    protected MenuBase(string subtitle, string description) : base("Nuclei", subtitle, description)
    {
        Pool.Add(this);
    }

    /// <summary>
    ///     Creates a new menu.
    /// </summary>
    /// <param name="enum">The Enum to get the Sub Title and Description from.</param>
    protected MenuBase(Enum @enum) : base("Nuclei", @enum.ToPrettyString(), @enum.GetDescription())
    {
        Pool.Add(this);
    }

    /// <summary>
    ///     Adds a new item to the menu.
    /// </summary>
    /// <param name="title">The 'title' of the item.</param>
    /// <param name="description">The description when the item is selected.</param>
    /// <param name="action">The action to perform when activated.</param>
    /// <returns>The item.</returns>
    protected NativeItem AddItem(string title, string description = "", Action action = null)
    {
        var item = new NativeItem(title, description);

        // anonymous method to handle the event
        item.Activated += (sender, args) => { action?.Invoke(); };

        Add(item);
        return item;
    }

    /// <summary>
    ///     Adds a new checkbox item to the menu.
    /// </summary>
    /// <param name="title">The 'title' of the item.</param>
    /// <param name="description">The description when the item is selected.</param>
    /// <param name="defaultValue">The default value of the checkbox Checked state.</param>
    /// <param name="action">The action to perform when the checkbox Checked state changes.</param>
    /// <returns>The checkbox item.</returns>
    protected NativeCheckboxItem AddCheckbox(string title, string description = "", bool defaultValue = false,
        Action<bool> action = null)
    {
        var item = new NativeCheckboxItem(title, description, defaultValue);

        // anonymous method to handle the event
        item.CheckboxChanged += (sender, args) => { action?.Invoke(item.Checked); };

        Add(item);
        return item;
    }

    /// <summary>
    ///     Adds a new list item to the menu.
    /// </summary>
    /// <typeparam name="T">The object type of the values.</typeparam>
    /// <param name="title">The 'title' of the item.</param>
    /// <param name="description">The description when the item is selected.</param>
    /// <param name="action">The action to perform when the selected item of the list changes.</param>
    /// <param name="items">The items array.</param>
    /// <returns>The list item.</returns>
    protected NativeListItem<T> AddListItem<T>(string title, string description = "", Action<T, int> action = null,
        params T[] items)
    {
        var item = new NativeListItem<T>(title, description, items);
        item.ItemChanged += (sender, args) => { action?.Invoke(item.SelectedItem, item.SelectedIndex); };
        Add(item);
        return item;
    }

    /// <summary>
    ///     Adds a new submenu and associated item to the menu.
    /// </summary>
    /// <param name="subMenu">The Sub Menu to add.</param>
    /// <returns>The item associated with the sub menu.</returns>
    protected NativeSubmenuItem AddMenu(MenuBase subMenu)
    {
        var subMenuItem = AddSubMenu(subMenu);
        subMenuItem.AltTitle = "Menu";
        subMenuItem.AltTitleFont = Font.ChaletComprimeCologne;
        return subMenuItem;
    }
}
```  

2. **Update** your **MainMenu.cs**  
```C#
using System;
using Nuclei.Enums;
using Nuclei.Helpers.ExtensionMethods;
using Nuclei.UI.Menus.Abstracts;
using Nuclei.UI.Menus.Player;

namespace Nuclei.UI.Menus;

public class MainMenu : MenuBase
{
    public MainMenu(Enum @enum) : base(@enum)
    {
        AddPlayerMenu();
    }

    private void AddPlayerMenu()
    {
        var playerMenu = new PlayerMenu(MenuTitles.Player);
        AddMenu(playerMenu);
    }
}
```  

3. **Update** your **PlayerMenu.cs**  

```C#
using System;
using Nuclei.Services.Player;
using Nuclei.UI.Menus.Abstracts;

namespace Nuclei.UI.Menus.Player;

public class PlayerMenu : MenuBase
{
    private readonly PlayerService _playerService = PlayerService.Instance;

    public PlayerMenu(Enum @enum) : base(@enum)
    {
        AddItem("Fix Player", "Restores Player's Health and Armor back to full.",
            () => { _playerService.FixPlayer(); });

        AddCheckbox("Invincible", "Set the Player Invincible.", false,
            @checked => { _playerService.SetInvincible(@checked); });

        AddListItem("Wanted Level", "Adjust Player's Wanted Level.",
            (item, index) => { _playerService.SetWantedLevel(item); }, 0, 1, 2, 3, 4, 5);
    }
}
```  

4. **Update** your **Main.cs**  

```C#
using System;
using System.Windows.Forms;
using GTA;
using Nuclei.Enums;
using Nuclei.Helpers.ExtensionMethods;
using Nuclei.UI.Menus.Abstracts;
using MainMenu = Nuclei.UI.Menus.MainMenu;

namespace Nuclei;

public class Main : Script
{
    private readonly MainMenu _mainMenu = new(MenuTitles.Main);

    public Main()
    {
        KeyDown += OnKeyDown;
        Tick += OnTick;
    }

    private void OnTick(object sender, EventArgs e)
    {
        MenuBase.Pool.Process();
    }

    private void OnKeyDown(object sender, KeyEventArgs e)
    {
        if (e.KeyCode == Keys.F5) _mainMenu.Visible = !_mainMenu.Visible;
    }
}
```  

![image](https://user-images.githubusercontent.com/126190439/223872676-5a17bba9-293c-4db7-b88f-47caf54adcb2.png)  

##### Code Breakdown

**MenuBase.cs**
```C#
protected MenuBase(Enum @enum) : base("Nuclei", @enum.ToPrettyString(), @enum.GetDescription())
```
We've defined a new **Constructor** which takes an **enum** as a parameter, we then use the **@enum.ToPrettyString()** to define the **SubTitle** and **@enum.GetDescription()** to define the description. This means that all our **Menus** can now be defined by an associated **Enum**.

**MainMenu.cs and PlayerMenu.cs**
```C#
 public MainMenu(Enum @enum) : base(@enum)
    {
        AddPlayerMenu();
    }
```  
We've also updated our two **Menus** to reflect this change, now these menus can be generated simply by adding the **Enum** as the parameter. The current example is very basic, but think about how we can organize and make item & menu creation so much easier (Yes, we will apply the same to the different items in our MenuBase) - so for e.g. the **PlayerMenu** we could have a **Enum** collection named **PlayerItemTitles.cs** and define all functions associated with the **Player (and character)** and a description, and then when we add an item we only have to specify an **Enum** rather than typing out the **Title** and **Description** making our code much more manageable. 

**Update** your **MenuBase.cs** to the following  

```C#
using System;
using GTA.UI;
using LemonUI;
using LemonUI.Menus;
using Nuclei.Helpers.ExtensionMethods;

namespace Nuclei.UI.Menus.Abstracts;

public abstract class MenuBase : NativeMenu
{
    /// <summary>
    ///     The pool of menus.
    /// </summary>
    public static ObjectPool Pool = new();

    /// <summary>
    ///     Creates a new menu.
    /// </summary>
    /// <param name="subtitle">The subtitle to display below the header.</param>
    /// <param name="description">The description of the menu.</param>
    protected MenuBase(string subtitle, string description) : base("Nuclei", subtitle, description)
    {
        Pool.Add(this);
    }

    /// <summary>
    ///     Creates a new menu.
    /// </summary>
    /// <param name="enum">The Enum to get the Sub Title and Description from.</param>
    protected MenuBase(Enum @enum) : base("Nuclei", @enum.ToPrettyString(), @enum.GetDescription())
    {
        Pool.Add(this);
    }

    /// <summary>
    ///     Adds a new item to the menu.
    /// </summary>
    /// <param name="title">The 'title' of the item.</param>
    /// <param name="description">The description when the item is selected.</param>
    /// <param name="action">The action to perform when activated.</param>
    /// <returns>The item.</returns>
    protected NativeItem AddItem(string title, string description = "", Action action = null)
    {
        var item = new NativeItem(title, description);

        // anonymous method to handle the event
        item.Activated += (sender, args) => { action?.Invoke(); };

        Add(item);
        return item;
    }

    /// <summary>
    ///   Adds a new item to the menu.
    /// </summary>
    /// <param name="enum">The Enum to get the Title and the Description from.</param>
    /// <param name="action">The action to perform when activated.</param>
    /// <returns>The item.</returns>
    protected NativeItem AddItem(Enum @enum, Action action = null)
    {
        return AddItem(@enum.ToPrettyString(), @enum.GetDescription(), action);
    }

    /// <summary>
    ///     Adds a new checkbox item to the menu.
    /// </summary>
    /// <param name="title">The 'title' of the item.</param>
    /// <param name="description">The description when the item is selected.</param>
    /// <param name="defaultValue">The default value of the checkbox Checked state.</param>
    /// <param name="action">The action to perform when the checkbox Checked state changes.</param>
    /// <returns>The checkbox item.</returns>
    protected NativeCheckboxItem AddCheckbox(string title, string description = "", bool defaultValue = false,
        Action<bool> action = null)
    {
        var item = new NativeCheckboxItem(title, description, defaultValue);

        // anonymous method to handle the event
        item.CheckboxChanged += (sender, args) => { action?.Invoke(item.Checked); };

        Add(item);
        return item;
    }

    /// <summary>
    ///   Adds a new checkbox item to the menu.
    /// </summary>
    /// <param name="enum">The enum to get the Title and the Description from.</param>
    /// <param name="defaultValue">The default checked state of the checkbox.</param>
    /// <param name="action">The action to perform when the checkbox Checked state changes.</param>
    /// <returns>The checkbox item.</returns>
    protected NativeCheckboxItem AddCheckbox(Enum @enum, bool defaultValue = false, Action<bool> action = null)
    {
        return AddCheckbox(@enum.ToPrettyString(), @enum.GetDescription(), defaultValue, action);
    }

    /// <summary>
    ///     Adds a new list item to the menu.
    /// </summary>
    /// <typeparam name="T">The object type of the values.</typeparam>
    /// <param name="title">The 'title' of the item.</param>
    /// <param name="description">The description when the item is selected.</param>
    /// <param name="action">The action to perform when the selected item of the list changes.</param>
    /// <param name="items">The items array.</param>
    /// <returns>The list item.</returns>
    protected NativeListItem<T> AddListItem<T>(string title, string description = "", Action<T, int> action = null,
        params T[] items)
    {
        var item = new NativeListItem<T>(title, description, items);
        item.ItemChanged += (sender, args) => { action?.Invoke(item.SelectedItem, item.SelectedIndex); };
        Add(item);
        return item;
    }

    /// <summary>
    ///  Adds a new list item to the menu.
    /// </summary>
    /// <typeparam name="T">The object type of the values.</typeparam>
    /// <param name="enum">The enum to get the Title and the Description from.</param>
    /// <param name="action">The action to perform when the selected item of the list changes.</param>
    /// <param name="items">The items array.</param>
    /// <returns>The list item.</returns>
    protected NativeListItem<T> AddListItem<T>(Enum @enum, Action<T, int> action = null, params T[] items)
    {
        return AddListItem(@enum.ToPrettyString(), @enum.GetDescription(), action, items);
    }

    /// <summary>
    ///     Adds a new submenu and associated item to the menu.
    /// </summary>
    /// <param name="subMenu">The Sub Menu to add.</param>
    /// <returns>The item associated with the sub menu.</returns>
    protected NativeSubmenuItem AddMenu(MenuBase subMenu)
    {
        var subMenuItem = AddSubMenu(subMenu);
        subMenuItem.AltTitle = "Menu";
        subMenuItem.AltTitleFont = Font.ChaletComprimeCologne;
        return subMenuItem;
    }
}
``` 

##### Implementing the items

1. In your Enums folder create a new class named **PlayerItemTitles.cs**  

![image](https://user-images.githubusercontent.com/126190439/223874626-564afb7b-6dd1-4309-a00b-3747fddf03f1.png)

2. Add the following Enums to **PlayerItemTitles**  
```C#
using System.ComponentModel;

namespace Nuclei.Enums;

public enum PlayerItemTitles
{
    [Description("Restores Player's Health and Armor.")]
    FixPlayer,
    [Description("Set the Player Invincible.")]
    Invincible,
    [Description("Adjust Player's Wanted Level.")]
    WantedLevel
}
```

Update your **PlayerMenu.cs** to the following  
```C#
using System;
using Nuclei.Enums;
using Nuclei.Services.Player;
using Nuclei.UI.Menus.Abstracts;

namespace Nuclei.UI.Menus.Player;

public class PlayerMenu : MenuBase
{
    private readonly PlayerService _playerService = PlayerService.Instance;

    public PlayerMenu(Enum @enum) : base(@enum)
    {
        AddItem(PlayerItemTitles.FixPlayer,
            () => { _playerService.FixPlayer(); });

        AddCheckbox(PlayerItemTitles.Invincible, false,
            @checked => { _playerService.SetInvincible(@checked); });

        AddListItem(PlayerItemTitles.WantedLevel,
            (item, index) => { _playerService.SetWantedLevel(item); }, 0, 1, 2, 3, 4, 5);
    }
}
``` 
See how we can now keep our **Menus** really clean?  

### Reducing Duplicates
The code in the MenuBase.cs file includes two constructors with similar functionality but different parameters. In order to optimize the code and reduce duplicates, the second constructor can be based on the first constructor. The first constructor is defined with two parameters, subtitle and description, and the second constructor is defined with one parameter, enum. The second constructor will call the first constructor and pass in the result of @enum.ToPrettyString() as the subtitle parameter and @enum.GetDescription() as the description parameter. This eliminates the need to repeat the same logic in both constructors and makes the code more efficient.

Let me show you an example  

**Old MenuBase.cs**
```C#
    /// <summary>
    ///     Creates a new menu.
    /// </summary>
    /// <param name="subtitle">The subtitle to display below the header.</param>
    /// <param name="description">The description of the menu.</param>
    protected MenuBase(string subtitle, string description) : base("Nuclei", subtitle, description)
    {
        Pool.Add(this);
    }

    /// <summary>
    ///     Creates a new menu.
    /// </summary>
    /// <param name="enum">The Enum to get the Sub Title and Description from.</param>
    protected MenuBase(Enum @enum) : base("Nuclei", @enum.ToPrettyString(), @enum.GetDescription())
    {
        Pool.Add(this);
    }
```

**New MenuBase.cs**
```C#
    /// <summary>
    ///     Creates a new menu.
    /// </summary>
    /// <param name="subtitle">The subtitle to display below the header.</param>
    /// <param name="description">The description of the menu.</param>
    protected MenuBase(string subtitle, string description) : base("Nuclei", subtitle, description)
    {
        Pool.Add(this);
    }

    /// <summary>
    ///     Creates a new menu.
    /// </summary>
    /// <param name="enum">The Enum to get the Sub Title and Description from.</param>
    protected MenuBase(Enum @enum) : this(@enum.ToPrettyString(), @enum.GetDescription())
    {
    }
```  

**New MenuBase.cs**  
```C#
protected MenuBase(Enum @enum) : this(@enum.ToPrettyString(), @enum.GetDescription())
```
Notice the **this** keyword replacing the **base** keyword. Since we know both **Constructors** should contain the same behavior, we're basically just saying that our 2nd **Constructor** with the **enum** should be based on the first **Constructor**  

To better illustrate it, below is an example of a **MenuBase Constructor** that does more than just adding items to the pool:  
```C#
    /// <summary>
    ///     Creates a new menu.
    /// </summary>
    /// <param name="subtitle">The subtitle to display below the header.</param>
    /// <param name="description">The description of the menu.</param>
    protected MenuBase(string subtitle, string description) : base("Nuclei", subtitle, description)
    {
        SubtitleFont = Font.Pricedown;

        Shown += OnShown;
        SelectedIndexChanged += OnSelectedIndexChanged;

        Pool.Add(this);
    }

    /// <summary>
    ///     Creates a new menu.
    /// </summary>
    /// <param name="enum">The Enum to get the Sub Title and Description from.</param>
    protected MenuBase(Enum @enum) : this(@enum.ToPrettyString(), @enum.GetDescription())
    {
    }
```

## Conclusion
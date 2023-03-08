# Enums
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
First we take the Enum and convert it to a string.  

The Regex.Replace() method is used to replace substrings in a string that match a specified pattern with another string. In this example, the first argument to Regex.Replace() is the string to be transformed (the string representation of the input enum), and the second argument is the pattern to match. The pattern being used in this example is a complex regular expression. It uses four separate regex patterns joined together by the | symbol, which acts as an OR operator. The (?<=) and (?=) syntax is called a "lookbehind" and "lookahead" respectively, and they define positive lookbehind and lookahead assertions.  

The four patterns are:

(?<=[a-zA-Z])(?=[0-9]): matches the boundary between a letter and a number.
(?<=[0-9])(?=[A-Z]): matches the boundary between a number and a capital letter.
(?<=[a-z])(?=[A-Z]): matches the boundary between a lowercase letter and a capital letter.
(?<=[A-Z])(?=[A-Z][a-z]): matches the boundary between a capital letter and a sequence of two characters where the first is a capital letter and the second is a lowercase letter.  

Each of these patterns matches the boundary between two types of characters, and when the Regex.Replace() method is called, it inserts a space character at each matched boundary. This transforms the input string into a more readable form.  

To put it simply: The method splits the string into separate words when it encounters a transition from a capital letter to a lowercase letter, for example "Milk And Honey". It also splits the string into separate words when numbers are present, such as in "Milk 01 And Honey 20".  
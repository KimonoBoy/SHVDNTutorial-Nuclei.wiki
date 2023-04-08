We've set up a very basic mod menu called **NucleiLite** at [NucleiLite - Creating a Mod Menu](https://github.com/KimonoBoy/SHVDNTutorial-NucleiLite/wiki/NucleiLite---Mod-Menu).  

But as you can probably imagine, **adding more** and more **sub menus**, **with lots** of **items** in each, will make our code **hard to read**, **maintain** and **update**. We need to start **thinking** more **abstract**, and be **more Objected Oriented**, after all **C#** is a **Object-Oriented-Programming language**, meaning that **responsibility** should be **split** into **smaller objects/classes**.   

So **before adding a bunch** of features **to our Mod Menu**, we will **define** how a **menu** should **behave** and then **create new menus** using this **blueprint**.   

## Creating a new **Nuclei Project**
The first thing we need to do is to **create** a **new Project** called **Nuclei**. Follow the instructions from the **NucleiLite** in the link provided below, but instead of naming your project **NucleiLite**, name it **Nuclei**    

(**Hold down CTRL** - Remember this before clicking links)  
[Create new Project](https://github.com/KimonoBoy/SHVDNTutorial-NucleiLite/wiki/NucleiLite---Mod-Menu#creating-a-new-project)  

## Abstract Classes
An abstract class in C# is a class that cannot be instantiated on its own and must be derived from by another class. Abstract classes are used as a base class from which other classes can be derived. They are often used to provide a common interface or implementation for a group of related classes.   

An abstract class can contain abstract methods, which are methods without an implementation, as well as concrete methods, which have a full implementation. When a class derives from an abstract class, it must provide an implementation for all of the abstract methods. If a class does not provide an implementation for an abstract method, it must also be declared as abstract.  

You can read more about Abstract Classes here [Abstract Classes](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/abstract-and-sealed-classes-and-class-members)   

## Actions
We'll also begin using Actions when defining our items. An action in C# is a delegate that represents a void method. In other words, it's a block of code that can be executed when it's called, but it doesn't return any value. You can think of it as a task or a behavior that you want to perform.  

An action is defined using the Action delegate and can be assigned to a variable or passed as a parameter to another method. This allows you to reuse the same code in multiple places or to write more flexible and modular code.  

**Delegate**: _We'll cover more about delegates later, for now just think of a delegate as a type in C# that represents a reference to a method. Another word that is often used interchangeably with "delegate" is "function pointer"_  

Read more about Actions here [Actions](https://learn.microsoft.com/en-us/dotnet/api/system.action-2?view=net-7.0)  

## Creating an Abstract MenuBase Class
With the above in mind, we'll create a **base** **Menu** which will be our **blueprint** for all our **Menus**  

1. **Add** a new Class named **MenuBase** to your **Project**  
See [NucleiLite - Adding a new File](https://github.com/KimonoBoy/SHVDNTutorial-NucleiLite/wiki/NucleiLite---Mod-Menu#adding-a-new-file-to-your-project)  

2. **Copy** and **Paste** the **code** below into your new **class**  

**MenuBase.cs**
```C#
using System;
using LemonUI;
using LemonUI.Menus;

namespace Nuclei;

public abstract class MenuBase : NativeMenu
{
    /// <summary>
    /// The pool of menus.
    /// </summary>
    public static ObjectPool Pool = new();

    /// <summary>
    ///    Creates a new menu.
    /// </summary>
    /// <param name="subtitle">The subtitle to display below the header.</param>
    /// <param name="description">The description of the menu.</param>
    protected MenuBase(string subtitle, string description) : base("Nuclei", subtitle, description)
    {
        Pool.Add(this);
    }
}
```  

### Code Breakdown
**MenuBase.cs**
```C#
protected MenuBase(string subtitle, string description) : base("Nuclei", subtitle, description)
```  

**protected**: _This keyword marks the class as protected, meaning that only classes that directly extends this class can access it_  

**Note**: _Learn more about access modifiers at [Access Modifiers](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/access-modifiers)_ 

**: base("Nuclei", subtitle, description)**: _We are extending the **base** class which is of type **NativeMenu** - we want the **title** to be **Nuclei** for all menus (the "Header") and only define the **subtitle** and the **description** of each menu_  

**Note**: _You can learn more about **base** classes and **derived** classes at [base](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/base)_  

**MenuBase.cs**
```C#
Pool.Add(this);
``` 

The **this** keyword refers to the class we're currently working with. So what we're saying here is whenever a **class**, extending **this** (**MenuBase**) is instantiated, take that **Menu** and add it to the static **Pool** we defined.  

**Note**: _You can read more about **static** properties, methods and classes at [Static Members](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/static-classes-and-static-class-members#static-members)_  

## Creating a Menu using the MenuBase class  
Using what we've created above to create our deriving **Menu**  

1. **Create** a new **Class** called **MainMenu.cs**  

2. **Copy** and **Paste** the below code  

**MainMenu.cs**
```C#
namespace Nuclei;

public class MainMenu : MenuBase
{
    public MainMenu(string subtitle, string description) : base(subtitle, description)
    {
    }
}
```  

3. **Change** the **Main.cs** class to look like the following  

**Main.cs**
```C#
using System;
using System.Windows.Forms;
using GTA;

namespace Nuclei;

public class Main : Script
{
    private readonly MainMenu _mainMenu = new("Main Menu", "The main menu of Nuclei.");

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

4. **Build** your code and **reload** it.  

5. Hit **F5** and the **_mainMenu** should now appear  

![image](https://user-images.githubusercontent.com/126190439/222990590-39efe742-63d5-4551-a203-409f78e17f09.png)  

### Code Breakdown

Not much is different from our previous example in our **Main.cs** but one thing to note is the following  

**Main.cs**
```C#
MenuBase.Pool.Process();
```  

Unlike before, we are calling the **.Pool** directly from our **MenuBase** class, this **Static members** in C# are class-level variables and methods that belong to the class itself, rather than instances of the class. They can be accessed without creating an instance of the class and are shared among all instances of the class. Once again you can learn more about Static members here [Static Members](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/static-classes-and-static-class-members#static-members)  

## Adding a Method to our MenuBase to generate NativeItems
Let's start by implementing the simplest Method in our MenuBase. This Method generates a new NativeItem for us  

**MenuBase.cs**
```C#
using System;
using LemonUI;
using LemonUI.Menus;

namespace Nuclei;

public abstract class MenuBase : NativeMenu
{
    /// <summary>
    /// The pool of menus.
    /// </summary>
    public static ObjectPool Pool = new();

    /// <summary>
    ///    Creates a new menu.
    /// </summary>
    /// <param name="subtitle">The subtitle to display below the header.</param>
    /// <param name="description">The description of the menu.</param>
    protected MenuBase(string subtitle, string description) : base("Nuclei", subtitle, description)
    {
        Pool.Add(this);
    }

    /// <summary>
    ///     Adds a new item to the menu.
    /// </summary>
    /// <param name="text">The 'title' of the item.</param>
    /// <param name="description">The description when the item is selected.</param>
    /// <param name="action">The action to perform when activated.</param>
    /// <returns>The item.</returns>
    protected NativeItem AddItem(string text, string description = "", Action action = null)
    {
        var item = new NativeItem(text, description);
        
        // anonymous method to handle the event
        item.Activated += (sender, args) =>
        {
            action?.Invoke();
        };

        Add(item);
        return item;
    }
}
```  

### Code Breakdown  
In this section we've introduced a few new concepts.  

#### var keyword
The **var keyword** is short for **variable**, the **main purpose** of the **var keyword** is to make the **code** less cluttered and increase readability. The **var keyword** should only replace **explicit data types** if the **return type** of the **right-hand side** of the **equal sign** is self-explanatory. 

Consider the below:  

```C#
var myVariable = "Hello World";
```  

We know the **myVariable** is of type **string** indicated by the **string literal** to the **right**  

```C#
var myVariable = 500;
```  

We also know this is an **int**  

The **var keyword** can only be used if the **value** is initialized immediately. For instance  

```C#
var myVariable;
myVariable = 10;
``` 

Would raise a **compiler error** because the **var** cannot be infered, in this case you would have to explicitly define the return type of the variable like so  

```C#
int myVariable;
myVariable = 10;
```

#### Naming Conventions, Comments and Documentation
"It's one thing to **write code**, it's a whole nother to **write code other people understand**." This is my **absolute best advice** I ever had through my years as a **developer** and has been my **main** focus-point ever since - the reasoning is not **others** but **myself years later**. 

Let me elaborate.  

#### Naming Conventions
In **C#**, the **naming conventions** for **classes**, **interfaces**, and **enums** are **PascalCase**, which means that the **first letter** of **each word** is **capitalized**.  

**Example**  
```C#
public class MyClass
{
    // Class implementation
}

public interface IMyInterface
{
    // Interface implementation
}

public enum MyEnum
{
    // Enum values
}
```  

For **methods**, **properties**, and **events**, the **naming convention** is also **PascalCase**. **Additionally**, for **private fields** or **local variables**, the **convention** is to use **camelCase**, which means that the **first letter** of the **first word** is in **lowercase** and the **first letter** of **subsequent words** is **capitalized**.

The **_ prefix** in a **private field** is not a universal standard, some prefer it, some don't, but I'm the ladder and I use **_ prefix** on **private fields** to differentiate between **local variables** and **private fields**, this way I know which **variables** are **accessible** from where    

**Example**  
```C#
public class MyClass
{
    private int _myPrivateField;
    
    public void MyMethod()
    {
        var myLocalVariable = "A local variable holding this string.";
        _myPrivateField = 10;
    }

    public void AnotherMethod()
    {
        var myLocalVariable = _myPrivateField;
    }
    
    public int MyProperty { get; set; }
    
    public event EventHandler MyEvent;
}
```  

Another important part of **naming conventions** is to **name** your **members** and **objects** with **meaningful names** - consider the below **class**

```C#
using GTA;
using GTA.Native;

public class PlayerController
{
    private Ped _character = Game.Player.Character;

    public void Kill()
    {
        _character.Kill();
    }

    public void GiveWeapon(WeaponHash weaponHash)
    {
        _character.Weapons.Give(WeaponHash.AssaultRifle, 10, true, true);
    }

    public void SetHealth(int health)
    {
        _character.Health = health;
    }
}
```

See how the **naming convention** of the **class**, the **variable** and the **methods** in this **code** is self-explanatory? 

You can learn more about **naming conventions** to follow best practices and help others and the future-you to better understand your code at [Naming Conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions)  

#### Comments
In programming, you can use comments to explain your code. They start with // and are ignored by the computer. Comments help others (and you in the future) understand your code better. But, you should not use comments too much. Instead, use good names for your methods, classes, and variables, so they explain themselves. Also, keep the names consistent throughout your program.

We can also use multiline-comments, these comments can spand over multiple lines and are defined like so  

```C#
        /*
         * This comment spands over
         *
         * Multiple lines.
         * Pretty, don't you think?
         */
``` 

#### Documentation
Documentation is a crucial aspect of software development as it aids in understanding the code written by developers. In object-oriented programming, classes are the building blocks of software, and they have members such as methods and properties that define their behavior.

Documentation is used to describe a class or a member of that class, such as a method or property. By documenting classes and members, developers provide detailed information about how they work, what they do, and how they should be used. This information is invaluable to other developers who may use the class or its members in their own projects.

One of the advantages of documenting classes and members is that Integrated Development Environments (IDEs) can use this information to provide useful suggestions and hints to developers while they are coding. When a developer types a class or member name in their IDE, the IDE will show information about that class or member based on its documentation. This can save developers time and effort, as they don't need to remember every detail about a class or its members.

In summary, documenting classes and members is an essential practice in software development. It helps developers understand how the code works, and it enables IDEs to provide helpful suggestions while coding.

Consider the below **method**    

```C#
    /// <summary>
    ///    A simple method that shows a notification saying "Hello: name" and returns the message.
    /// </summary>
    /// <param name="name">The name to say hello to.</param>
    /// <returns>The entire "Hello: name" message. (string)</returns>
    private string SayHello(string name)
    {
        string message = $"Hello {name}";
        Notification.Show(message);

        return message;
    }
```  

When we now call this **SayHello method** from somewhere else, **Visual Studio** will help you  

![image](https://user-images.githubusercontent.com/126190439/230746033-42671edb-640d-4a82-a54d-766146aa50ce.png)  

![image](https://user-images.githubusercontent.com/126190439/230746050-9bdee771-8f99-49c8-8c26-f3b081c4ad94.png)  

**MenuBase.cs**
```C#
protected NativeItem AddItem(string text, string description = "", Action action = null)
```  

Something new is going on here - **parameters** with assigned values, these assigned values are the default values of e.g. description, if no value is specified when calling the method the parameter defaults to an empty string, the action defaults to null.  

You can read more about optional parameters at [Named & Optional Parameters](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/named-and-optional-arguments)  

**MenuBase.cs**
```C#
    protected NativeItem AddItem(string text, string description = "", Action action = null)
    {
        var item = new NativeItem(text, description);

        // anonymous method to handle the event
        item.Activated += (sender, args) =>
        {
            action?.Invoke();
        };

        Add(item);
        return item;
    }
```  

Above is the new **Method** we defined. This **Method** creates a new **NativeItem**, assigns an **Action** to the **Activated** **Event**, then adds the **NativeItem** to **this** (the **Menu**) and returns the **NativeItem**.  

**Note**: _Anonymous Methods acts as normal Methods, except they aren't named and can't be accessed from anywhere else. You can learn more about **Anonymous Methods** at [Delegates and Anonymous Methods](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/delegate-operator)_   

**MenuBase.cs**
```C#
action?.Invoke();
```  

Would yield the same result as  

**MenuBase.cs**
```C#
if (action != null)
   action();
```

## Using our AddItem Method in our Menu
We've defined a **Method** inside our **MenuBase** called **AddItem**, this **Method** allows us to quickly generate **NativeItems** in our menu, let's use it for the **FixPlayer** item.  

1. **Open** your **MainMenu.cs** file and replace it with the following  

**MainMenu.cs**
```C#
using GTA;

namespace Nuclei;

public class MainMenu : MenuBase
{
    public MainMenu(string subtitle, string description) : base(subtitle, description)
    {
        AddItem("Fix Player", "Restores Player's Health and Armor back to full.", () =>
        {
            Game.Player.Character.Health = Game.Player.Character.MaxHealth;
            Game.Player.Character.Armor = Game.Player.MaxArmor;
        });
    }
}
```  

2. **Build** and **Reload** your script and hit **F5**  

![image](https://user-images.githubusercontent.com/126190439/222991057-591f813d-9a43-43f5-9228-d16cbfba69a1.png)  

### Code Breakdown  
**MainMenu.cs**
```C#
AddItem("Fix Player", "Restores Player's Health and Armor back to full.", () =>
        {
            Game.Player.Character.Health = Game.Player.Character.MaxHealth;
            Game.Player.Character.Armor = Game.Player.MaxArmor;
        });
````  

The **AddItem** **Method** defined in our MenuBase takes 3 arguments  

**Title**: _Fix Player_  

**Description**: _Restores Player's Health and Armor back to full._  

**Action**: _() => { someCode }_  

**Note**: _Actions can perform any code blocks, it can call a method directly ```() => FixPlayer()``` or it can call many methods and do any other task at one call_  

**MainMenu.cs**
```C#
() => { 
    FixPlayer(); 
    Notification.Show("Player Fixed!"); 
}
```

## Adding a Method to our MenuBase to generate NativeCheckboxItems
We've made our **MenuBase** able to **Add** new **NativeItems** to our menu by simply calling **AddItem**. Now let's make a Method for **NativeCheckboxItem**, **Copy** and **Paste** the below code to your **MenuBase.cs**  

**MenuBase.cs**
```C#
using System;
using LemonUI;
using LemonUI.Menus;

namespace Nuclei;

public abstract class MenuBase : NativeMenu
{
    /// <summary>
    /// The pool of menus.
    /// </summary>
    public static ObjectPool Pool = new();

    /// <summary>
    ///    Creates a new menu.
    /// </summary>
    /// <param name="subtitle">The subtitle to display below the header.</param>
    /// <param name="description">The description of the menu.</param>
    protected MenuBase(string subtitle, string description) : base("Nuclei", subtitle, description)
    {
        Pool.Add(this);
    }

    /// <summary>
    ///     Adds a new item to the menu.
    /// </summary>
    /// <param name="text">The 'title' of the item.</param>
    /// <param name="description">The description when the item is selected.</param>
    /// <param name="action">The action to perform when activated.</param>
    /// <returns>The item.</returns>
    protected NativeItem AddItem(string text, string description = "", Action action = null)
    {
        var item = new NativeItem(text, description);
        
        // anonymous method to handle the event
        item.Activated += (sender, args) =>
        {
            action?.Invoke();
        };

        Add(item);
        return item;
    }

    /// <summary>
    ///     Adds a new checkbox item to the menu.
    /// </summary>
    /// <param name="text">The 'title' of the item.</param>
    /// <param name="description">The description when the item is selected.</param>
    /// <param name="defaultValue">The default value of the checkbox Checked state.</param>
    /// <param name="action">The action to perform when the checkbox Checked state changes.</param>
    /// <returns>The checkbox item.</returns>
    protected NativeCheckboxItem AddCheckbox(string text, string description = "", bool defaultValue = false,
        Action<bool> action = null)
    {
        var item = new NativeCheckboxItem(text, description, defaultValue);

        // anonymous method to handle the event
        item.CheckboxChanged += (sender, args) => { action?.Invoke(item.Checked); };

        Add(item);
        return item;
    }
}
```  

### Code Breakdown

**MenuBase.cs**
```C#
    /// <summary>
    ///     Adds a new checkbox item to the menu.
    /// </summary>
    /// <param name="text">The 'title' of the item.</param>
    /// <param name="description">The description when the item is selected.</param>
    /// <param name="defaultValue">The default value of the checkbox Checked state.</param>
    /// <param name="action">The action to perform when the checkbox Checked state changes.</param>
    /// <returns>The checkbox item.</returns>
    protected NativeCheckboxItem AddCheckbox(string text, string description = "", bool defaultValue = false,
        Action<bool> action = null)
    {
        var item = new NativeCheckboxItem(text, description, defaultValue);

        // anonymous method to handle the event
        item.CheckboxChanged += (sender, args) => { action?.Invoke(item.Checked); };

        Add(item);
        return item;
    }
```  

The only difference between this code and the **NativeItem** code is that we now pass an argument to the ```Action<bool>``` and we call the CheckboxChanged event rather than Activated, we then pass in the checked state to the Action Method Invocation.  

## Using our AddCheckbox Method in our Menu
1. Go to **MainMenu.cs** and add the following  

**MainMenu.cs**
```C#
using GTA;

namespace Nuclei;

public class MainMenu : MenuBase
{
    public MainMenu(string subtitle, string description) : base(subtitle, description)
    {
        AddItem("Fix Player", "Restores Player's Health and Armor back to full.", () =>
        {
            Game.Player.Character.Health = Game.Player.Character.MaxHealth;
            Game.Player.Character.Armor = Game.Player.MaxArmor;
        });

        AddCheckbox("Invincible", "Set the Player Invincible.", false, (@checked) =>
        {
            Game.Player.Character.IsInvincible = @checked;
        });
    }
}
```  

![image](https://user-images.githubusercontent.com/126190439/222992444-c7921ce7-5824-4619-b0d8-3bdbebac4311.png)  

### Code Breakdown

In the previous example our **Action** ```() => { doSomething }``` was empty, this time however we pass in a variable that represents a boolean, the boolean in this case is the state of the checkbox item (checked or unchecked), checked is a reserved keywords so we add a **@** to the variable. Now the player becomes invincible or not, depending on the @checked state.  

## Adding a Method to our MenuBase to generate NativeListItems of type
The approach for the **NativeListItem** is a bit different, the reason is that e.g. a **NativeListItem** of type **string** is different to a **NativeListItem** of type **int**, luckily **C#** has some build in features to help us with this - something called **Generics**. You can read more about generics at [Generics](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/generics)  

**MenuBase.cs**  
```C#
using System;
using LemonUI;
using LemonUI.Menus;

namespace Nuclei;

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
    ///     Adds a new item to the menu.
    /// </summary>
    /// <param name="text">The 'title' of the item.</param>
    /// <param name="description">The description when the item is selected.</param>
    /// <param name="action">The action to perform when activated.</param>
    /// <returns>The item.</returns>
    protected NativeItem AddItem(string text, string description = "", Action action = null)
    {
        var item = new NativeItem(text, description);

        // anonymous method to handle the event
        item.Activated += (sender, args) => { action?.Invoke(); };

        Add(item);
        return item;
    }

    /// <summary>
    ///     Adds a new checkbox item to the menu.
    /// </summary>
    /// <param name="text">The 'title' of the item.</param>
    /// <param name="description">The description when the item is selected.</param>
    /// <param name="defaultValue">The default value of the checkbox Checked state.</param>
    /// <param name="action">The action to perform when the checkbox Checked state changes.</param>
    /// <returns>The checkbox item.</returns>
    protected NativeCheckboxItem AddCheckbox(string text, string description = "", bool defaultValue = false,
        Action<bool> action = null)
    {
        var item = new NativeCheckboxItem(text, description, defaultValue);

        // anonymous method to handle the event
        item.CheckboxChanged += (sender, args) => { action?.Invoke(item.Checked); };

        Add(item);
        return item;
    }

    /// <summary>
    ///     Adds a new list item to the menu.
    /// </summary>
    /// <typeparam name="T">The object type of the values.</typeparam>
    /// <param name="text">The 'title' of the item.</param>
    /// <param name="description">The description when the item is selected.</param>
    /// <param name="action">The action to perform when the selected item of the list changes.</param>
    /// <param name="items">The items array.</param>
    /// <returns>The list item.</returns>
    protected NativeListItem<T> AddListItem<T>(string text, string description = "", Action<T, int> action = null,
        params T[] items)
    {
        var item = new NativeListItem<T>(text, description, items);
        item.ItemChanged += (sender, args) => { action?.Invoke(item.SelectedItem, item.SelectedIndex); };
        Add(item);
        return item;
    }
}
```  

### Code Breakdown

**T** is a generic type, **T** can be specified as anything. To better understand how the generic type works, let's just jump straight ahead to the 

## Using our AddListItem<T> Method in our Menu
**MainMenu.cs**
```C#
using GTA;

namespace Nuclei;

public class MainMenu : MenuBase
{
    public MainMenu(string subtitle, string description) : base(subtitle, description)
    {
        AddItem("Fix Player", "Restores Player's Health and Armor back to full.", () =>
        {
            Game.Player.Character.Health = Game.Player.Character.MaxHealth;
            Game.Player.Character.Armor = Game.Player.MaxArmor;
        });

        AddCheckbox("Invincible", "Set the Player Invincible.", false,
            @checked => { Game.Player.Character.IsInvincible = @checked; });

        AddListItem<int>("Wanted Level", "Adjust Player's Wanted Level.", (item, index) =>
        {
            Game.Player.WantedLevel = item;
        }, 0, 1, 2, 3, 4, 5);
    }
}
```  

![image](https://user-images.githubusercontent.com/126190439/222993089-b6190d35-b496-49a6-b2bf-d343a0b5ffe2.png)

### Code Breakdown

**MainMenu.cs**
```C#
        AddListItem<int>("Wanted Level", "Adjust Player's Wanted Level.", (item, index) =>
        {
            Game.Player.WantedLevel = item;
        }, 0, 1, 2, 3, 4, 5);
```  

```<int>``` specifies the type, in this case an **int** - the type of **T** from the **MenuBase.cs** is now defined as an **int** for this specific List Item.
**Note**: _You might not have to explicitly define the type inside ```<int>```, the compiler can infere what **Type** the values of the list item are once they are specified ```0, 1, 2, 3, 4, 5```._  

Meaning that this would yield the same result  
```C#
        AddListItem("Wanted Level", "Adjust Player's Wanted Level.", (item, index) =>
        {
            Game.Player.WantedLevel = item;
        }, 0, 1, 2, 3, 4, 5);
```  

Making the ```<int>``` redundant. However, if you create the **NativeListItem** with no items added on instantiation and you want to **Add** the items later, maybe when clicking a button, you have to explicitly define the type of values the array can hold. For instance  
```C#
        // The type <int> must be explicitly defined.
        AddListItem<int>("Wanted Level", "Adjust Player's Wanted Level.", (item, index) =>
        {
            Game.Player.WantedLevel = item;
        });
```

```C#
(item, index) =>
        {
            Game.Player.WantedLevel = item;
        }
```  

This is another action call, this time the action takes two arguments - the item and the index of the item. The **Item** can be any type we define, the index will always represent the position of the item in the list.  

## Adding a Method to generate Sub Menus
Just like we did previously, we want to add Sub Menus to our Menu - we'll take a bit of a different aproach this time around, using our **MenuBase.cs** as the Sub Menu - this ensures that the style we apply for fonts and colors and what not will be the same for all menus created using this base class.  

**MenuBase.cs**
```C#
using System;
using GTA.UI;
using LemonUI;
using LemonUI.Menus;

namespace Nuclei;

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

**MenuBase.cs**
```C#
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
```  

### Code Breakdown

We've made a Method that generates a new Sub Menu, using our **MenuBase** class as the blueprint for that Sub Menu, we also create an associated item (the item that is selected in our current menu to open up the sub menu), we've set the **AltTitle** (the title to the right) of this item to be **Menu** to indicate to our users that this item opens up a new menu, we've also set the **Font** to one of the build in **GTA V** **FONTS**, finally we return the item (so that we can reference it later, if needed)  

## Using our AddMenu Method in our Menu
1. Create a new class **PlayerMenu.cs**  

2. Move the three items from the **MainMenu.cs** into the **PlayerMenu.cs** like so they look like the following  

**MainMenu.cs**
```C#
namespace Nuclei;

public class MainMenu : MenuBase
{
    public MainMenu(string subtitle, string description) : base(subtitle, description)
    {
        AddPlayerMenu();
    }

    private void AddPlayerMenu()
    {
        var playerMenu = new PlayerMenu("Player", "Everything associated with the Player and its Character.");
        AddMenu(playerMenu);
    }
}
```

**PlayerMenu.cs**
```C#
using GTA;
using GTA.UI;
using LemonUI.Menus;

namespace Nuclei;

public class PlayerMenu : MenuBase
{
    public PlayerMenu(string subtitle, string description) : base(subtitle, description)
    {
        AddItem("Fix Player", "Restores Player's Health and Armor back to full.", () =>
        {
            Game.Player.Character.Health = Game.Player.Character.MaxHealth;
            Game.Player.Character.Armor = Game.Player.MaxArmor;
        });

        AddCheckbox("Invincible", "Set the Player Invincible.", false,
            @checked => { Game.Player.Character.IsInvincible = @checked; });

        AddListItem("Wanted Level", "Adjust Player's Wanted Level.",
            (item, index) => { Game.Player.WantedLevel = item; }, 0, 1, 2, 3, 4, 5);
    }
}
```  

3. **Build** and **Reload** and your Menu should now look like the following  

![image](https://user-images.githubusercontent.com/126190439/223232796-8d75db90-e0c1-46fc-b6c5-1430e059de47.png)  

![image](https://user-images.githubusercontent.com/126190439/223232920-24c811ef-9683-4f0a-b235-a843d941e02c.png)  

See how powerful our MenuBase is actually becoming?  

### Code Breakdown  
For the **PlayerMenu** we basically just moved everything from the **MainMenu** to it. Nothing really changed here. So let's just have a look at our **MainMenu**  

**MainMenu.cs**
```C#
var playerMenu = new PlayerMenu("Player", "Everything associated with the Player and its Character.");
```  

We instantiate a new **PlayerMenu**, which derives from our **MenuBase**, just like the **MainMenu** also does  

**MainMenu.cs**
```C#
AddMenu(playerMenu);
```  

We call the **AddMenu** (defined in our **MenuBase**) which takes one parameter/argument of type **MenuBase** and since **PlayerMenu** is derived from **MenuBase** it's considered a valid argument and can therefore be passed in.

## Conclusion
We've set up a basic Abstract Menu Class that other Menus can derive from, this allows us to split responsibility between **Menus** while keep their overall structure equal. This is just the beginning, we'll further improve our Menu and it's behavior as we go.

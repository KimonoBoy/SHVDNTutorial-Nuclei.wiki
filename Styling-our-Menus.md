This **section** will **focus** on the **design** and **presentation** of our **menus**. We aim to **achieve** a **consistent style** that can be applied to **all menus**, **including sub-menus**. Additionally, we will explore how to **enhance** the **functionality** of the **existing NativeItems** in the **LemonUI Library** to **create** our own **customized versions**. This will allow us to accomplish other tasks. For instance, we will be using the **NativeItem** to **develop** a **NativeHeaderItem** that can **group** and **categorize** the **items** in our **menus**. By doing so, we can **improve** the **organization** and **navigation** of our **menus** for a **better user experience**.  

## Styling our Menus
We've created a **MenuBase.cs class** which represents all our **menus** including their **looks** and **behavior**, this same **class** is where we'll **update** the **design** to ensure **consistency** across all **menus**  

We'll also **create** a **HeaderItem** that does nothing except displaying a **Category Title** the **HeaderItem** can not be selected and the **next** item is instead **selected** when the **HeaderItem** is being **selected**. Below you'll see an example of what the purpose of the **HeaderItem** is  

![image](https://user-images.githubusercontent.com/126190439/229116353-aceb3f94-e418-4de2-b262-961839fd859e.png)  

### Changing Fonts
**MenuBase.cs**  
1. Inside your **MenuBase Constructor** add the following code  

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

        Pool.Add(this);
    }
```  

2. **Build** and **Reload** your **scripts** and bring up the **Menu**  

![image](https://user-images.githubusercontent.com/126190439/229097152-358af2db-06e8-48d1-b2f3-eada9a6a58b3.png)  

Notice how the **Font** of the **SubTitle** - **Main** changed. Entering a new **menu** the **font-style** remains the same:  

![image](https://user-images.githubusercontent.com/126190439/229097355-1048891c-1c43-42e8-85a3-8f50c900c35f.png)  

**SubTitleFont** is a part of the **NativeMenu class** - it can be set to any of the **fonts** defined in the **Font Enum Collection** 

```C#
namespace GTA.UI
{
    //
    // Summary:
    //     An enumeration of fonts the game supports.
    public enum Font
    {
        ChaletLondon,
        HouseScript,
        Monospace,
        Leaderboard,
        ChaletComprimeCologne,
        FixedWidthNumbersStyle,
        ChaletComprimeCologneNotGamerName,
        Pricedown,
        Taxi
    }
}
```  

### Changing Colors
We can also change the **color** of our **Titles**, **SubTitles** and **Backgrounds** for each **Menu** and their associated **items**, we'll change **Font-Colors** in the **NativeHeaderItem Section**, for now we'll just change the **Background Color** of our **Menus Header**    

#### Adding a Reference to **System.Drawing**
First we need to **Add Reference** to **System.Drawing**  

1. **Right-Click** on **References** and select **Add Reference...**  

![image](https://user-images.githubusercontent.com/126190439/229099620-178f22c2-f6c6-4752-8fed-ae2089ce4bee.png)  

2. **Search** for **System.Drawing** and **Check** the **System.Drawing**  

![image](https://user-images.githubusercontent.com/126190439/229099817-3775c8d1-b9c3-4aae-99d1-6096d5f481ff.png)  

3. **Hit** the **OK Button** if successful you should see the following under your references  

![image](https://user-images.githubusercontent.com/126190439/229100072-e59e202e-a4b3-4755-b46d-dba32346f5ab.png)  

#### Changing the **Color**  
The **"Header"** of the **Menu** is called a **Banner** and this **Banner** has a **Color Method**  

1. In your **MenuBase Constructor** add the following  

```C#
    /// <summary>
    ///     Creates a new menu.
    /// </summary>
    /// <param name="subtitle">The subtitle to display below the header.</param>
    /// <param name="description">The description of the menu.</param>
    protected MenuBase(string subtitle, string description) : base("Nuclei", subtitle, description)
    {
        SubtitleFont = Font.Pricedown;
        Banner.Color = Color.Black;

        Shown += OnShown;

        Pool.Add(this);
    }
```  

This will change the **Banner Color** to **Black**, we'll learn more about **System.Drawing** and the **Color enum** later  

You will notice that your **Visual Studio** now complains about something at this line:  

```C#
SubtitleFont = Font.Pricedown;
```

![image](https://user-images.githubusercontent.com/126190439/229111396-782b814e-047e-4b42-87b0-27f5d8b2c92e.png)  

Basically **Visual Studio** is telling us that it doesn't know which **Font** we're refering to, as both **System.Drawing** and **GTA.UI** has a **Font enum Collection** - to fix this **issue** we can take a few actions  

**Define the namespace when calling Font**: _We can change this line ```SubtitleFont = Font.Pricedown;``` to this ```SubtitleFont = GTA.UI.Font.Pricedown;```. This however requires us to add the **namespace** everywhere we're changing the **Font**._  

**Define what Font we're refering to in our using directive**: _In our **using directive section** we can define the **Font** we're refering to with the following statement ```using Font = GTA.UI.Font;```, meaning that whenever we call **Font** we refer to the **GTA.UI Fonts**. See the full example below._  

```C#
using System;
using System.Drawing;
using LemonUI;
using LemonUI.Menus;
using Nuclei.Helpers.ExtensionMethods;
using Control = GTA.Control;
using Font = GTA.UI.Font;

namespace Nuclei.UI.Menus.Abstracts;

public abstract class MenuBase : NativeMenu
{
    /// <summary>
    ///     The pool of menus.
    /// </summary>
    public static ObjectPool Pool = new();

    /// <summary>
    ///     The latest active menu. This is used to determine which menu to return to when closing a menu.
    /// </summary>
    public static MenuBase LatestMenu { get; set; }

    /// <summary>
    ///     Creates a new menu.
    /// </summary>
    /// <param name="subtitle">The subtitle to display below the header.</param>
    /// <param name="description">The description of the menu.</param>
    protected MenuBase(string subtitle, string description) : base("Nuclei", subtitle, description)
    {
        SubtitleFont = Font.Pricedown;
        Banner.Color = Color.Black;

        Shown += OnShown;

        Pool.Add(this);
    }

    /// <summary>
    ///     Creates a new menu.
    /// </summary>
    /// <param name="enum">The Enum to get the Sub Title and Description from.</param>
    protected MenuBase(Enum @enum) : this(@enum.ToPrettyString(), @enum.GetDescription())
    {
    }

    /// <summary>
    ///     Toggles the visibility of the menu.
    /// </summary>
    public void Toggle()
    {
        Visible = !Visible;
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
    ///     Adds a new item to the menu.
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
    ///     Adds a new checkbox item to the menu.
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
    ///     Adds a new list item to the menu.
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

    private void OnShown(object sender, EventArgs e)
    {
        LatestMenu = this;
    }
}
```  

2. **Build** and **Reload** and your **menu** should now look like the following  

![image](https://user-images.githubusercontent.com/126190439/229113214-7145dc42-b3f4-4017-bad6-4fe770f37544.png)  

I totally dig the **Black**, but you can use whatever **color** you like.  

## Creating a NativeHeaderItem
Let's first **create** a **place** for our **custom** items. A **new folder** under our **UI** folder named **Items** and then **add** a new **class file** to that **folder** called **NativeHeaderItem.cs**   

1. **Create** a new **Folder** named **Items** inside your **UI Folder**  

2. **Create** a new **class** inside the newly created folder called **NativeHeaderItem.cs**  

![image](https://user-images.githubusercontent.com/126190439/229204102-e9a7e73b-1209-4f1d-ba47-46d1a5c64bb3.png)  

3. **Copy** and **Paste** the following code to your **NativeHeaderItem.cs**  

**NativeHeaderItem.cs**  
```C#
using System;
using System.Drawing;
using GTA;
using GTA.UI;
using LemonUI.Menus;
using Font = GTA.UI.Font;

namespace Nuclei.UI.Items;

public class NativeHeaderItem : NativeItem
{
    /// <summary>
    /// Creates a new NativeHeaderItem.
    /// 
    /// The purpose of the HeaderItem is to group items together.
    /// </summary>
    /// <param name="title">The DisplayTitle of the HeaderItem</param>
    public NativeHeaderItem(string title) : base(title)
    {
        Colors.BackgroundNormal = Color.FromArgb(230, 0, 0, 0);
        Colors.TitleNormal = Color.FromArgb(230, 255, 255, 255);
        UseCustomBackground = true;
        UpdateColors();

        TitleFont = Font.Pricedown;
    }


    public override void Draw()
    {
        title.Draw();
    }
}
```  

### Code Breakdown
Let's have a look at what's going on here

```C#
public class NativeHeaderItem : NativeItem
```

We extend the **NativeItem Class** to **create** our own **implementation** of the **NativeItem**  

```C#
Colors.BackgroundNormal = Color.FromArgb(230, 0, 0, 0);
```  

The **BackgroundNormal** reads the following **"The normal color of the custom background if LemonUI.Menus.NativeItem.UseCustomBackground is set to true."** - meaning the **Background Color Displayed** when the **Item** is **not disabled** and **not selected**  

The ```.FromArgb(230, 0, 0, 0);``` reads the following  

**"Creates a System.Drawing.Color structure from the four ARGB component (alpha, red, green, and blue) values. Although this method allows a 32-bit value to be passed for each component, the value of each component is limited to 8 bits."**  

The **Alpha value** indicates **opacity/transparency** where **0** means **absolute transparent** and **255** means **absolute opaque**, the last **three arguments** represents the **R**, **G**, **B** spectrum, ranging from **0-255** where **0** is the **darkest** and **255** the **brightest** - it basically defines the **absence** of the **color** where **255** represents the **maximum value** of each **color**  

Our code above **creates** a **black background** that is slightly **transparent** 

```C#
Colors.TitleNormal = Color.FromArgb(255, 255, 255, 255);
```  

**TitleNormal** represents the **normal state** of the **Title** - that is **not selected** and **not disabled**  

The **.FromArgb(255, 255, 255, 255);** represents the **most opaque** and the **brightest color (white)**  

```C#
UseCustomBackground = true;
```  

This is used to **allow** the **background color** to change.

```C#
UpdateColors();
```  

Once the **colors** have been **applied** we tell our **NativeHeaderItem** to **update** them respectively.  

```C#
TitleFont = Font.Pricedown;
```

Sets the **Font** of the **Title** for our **NativeHeaderItem**  

```C#
    public override void Draw()
    {
        title.Draw();
    }
```  

The **override keyword** overrides the **functionality** of an **existing method**, the **override** can be **applied** to **methods** that are **defined** as **virtual**, see the example of the **Draw() method** from the **LemonUI Library**  

```C#
        //
        // Summary:
        //     Draws the item.
        public virtual void Draw()
        {
            if (UseCustomBackground)
            {
                background.Draw();
            }

            title.Draw();
            altTitle.Draw();
            badgeLeft?.Draw();
            badgeRight?.Draw();
        }
```  

Our own **implementation** could **apply** the same **logic** and then our own **extension** by using the **base keyword** like so  

```C#
    public override void Draw()
    {
        base.Draw();

        // our own logic goes here
    }
``` 

We however don't want that, we're only interrested in **drawing** the **Title** on our **Items** so we'll remove the **base.Draw()** and call the **title.Draw()** as the only thing this **method** does  

You can learn more about these two concepts at [Override](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override) and more about [Virtual](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/virtual)  

## Adding a Method to Generate NativeHeaderItems
We can now **update** our **MenuBase** with the following code

1. **Update** your **MenuBase.cs class** to the following  

**MenuBase.cs**  
```C#
using System;
using System.Drawing;
using LemonUI;
using LemonUI.Menus;
using Nuclei.Helpers.ExtensionMethods;
using Nuclei.UI.Items;
using Font = GTA.UI.Font;

namespace Nuclei.UI.Menus.Abstracts;

public abstract class MenuBase : NativeMenu
{
    /// <summary>
    ///     The pool of menus.
    /// </summary>
    public static ObjectPool Pool = new();

    /// <summary>
    ///     The latest active menu. This is used to determine which menu to return to when closing a menu.
    /// </summary>
    public static MenuBase LatestMenu { get; set; }

    /// <summary>
    ///     Creates a new menu.
    /// </summary>
    /// <param name="subtitle">The subtitle to display below the header.</param>
    /// <param name="description">The description of the menu.</param>
    protected MenuBase(string subtitle, string description) : base("Nuclei", subtitle, description)
    {
        SubtitleFont = Font.Pricedown;
        Banner.Color = Color.Black;

        Shown += OnShown;

        Pool.Add(this);
    }

    /// <summary>
    ///     Creates a new menu.
    /// </summary>
    /// <param name="enum">The Enum to get the Sub Title and Description from.</param>
    protected MenuBase(Enum @enum) : this(@enum.ToPrettyString(), @enum.GetDescription())
    {
    }

    /// <summary>
    ///     Toggles the visibility of the menu.
    /// </summary>
    public void Toggle()
    {
        Visible = !Visible;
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
    ///     Adds a new item to the menu.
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
    ///     Adds a new checkbox item to the menu.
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
    ///     Adds a new list item to the menu.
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

    /// <summary>
    ///     Adds a new NativeHeaderItem it to the menu.
    /// </summary>
    /// <param name="title">The title of the header item.</param>
    /// <returns>The header item.</returns>
    protected NativeHeaderItem AddHeader(string title)
    {
        var headerItem = new NativeHeaderItem(title);
        Add(headerItem);
        return headerItem;
    }

    private void OnShown(object sender, EventArgs e)
    {
        LatestMenu = this;
    }
}
``` 

**MenuBase.cs**
```C#
    /// <summary>
    ///     Adds a new NativeHeaderItem it to the menu.
    /// </summary>
    /// <param name="title">The title of the header item.</param>
    /// <returns>The header item.</returns>
    protected NativeHeaderItem AddHeader(string title)
    {
        var headerItem = new NativeHeaderItem(title);
        Add(headerItem);
        return headerItem;
    }
```  

### Code Breakdown
As you can probably tell already, we can now **create** a new **NativeHeaderItem** simply by instantiating it like so  

```C#
var headerItem = new NativeHeaderItem(title);
```

We can add the **NativeHeaderItem** to our **Menu** like any other **NativeItem** simply by calling  

```C#
Add(headerItem);  
```  

## Skip the **HeaderItem** when **selected**  
So we want our **HeaderItem** to simply just **group items**, we don't want to be able to **select** it, but simply **skip** it and **select** the **next item** instead, automatically (see GIF below)  


![Video uden titel (2)](https://user-images.githubusercontent.com/126190439/229218351-ea899514-83b0-4480-a2b1-741d75b6966d.gif)  

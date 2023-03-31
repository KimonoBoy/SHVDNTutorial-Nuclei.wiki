This **section** will **focus** on the **design** and **presentation** of our **menus**. We aim to **achieve** a **consistent style** that can be applied to **all menus**, **including sub-menus**. Additionally, we will explore how to **enhance** the **functionality** of the **existing NativeItems** in the **LemonUI Library** to **create** our own **customized versions**. This will allow us to accomplish other tasks. For instance, we will be using the **NativeItem** to **develop** a **NativeHeaderItem** that can **group** and **categorize** the **items** in our **menus**. By doing so, we can **improve** the **organization** and **navigation** of our **menus** for a **better user experience**.  

## Styling our Menus
We've created a **MenuBase.cs class** which represents all our **menus** including their **looks** and **behavior**, this same **class** is where we'll **update** the **design** to ensure **consistency** across all **menus**  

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
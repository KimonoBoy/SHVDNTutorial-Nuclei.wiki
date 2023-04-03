We've established the fundamental workings of our Menus. Our next step is to incorporate all the various items and sub-menus that we intend to include in our Player Menu. As we progress on our Journey, we'll introduce additional elements, but it would be beneficial to begin enhancing our menu to display the topics we'll be addressing.  

Let's have a look at how the **Menu** looks after we've finished this topic  

![image](https://user-images.githubusercontent.com/126190439/229531220-1f0c3ba5-2f5b-406a-bd95-53d22f9a27d8.png)  

![image](https://user-images.githubusercontent.com/126190439/229531366-d03ccc5c-ead8-46d0-9035-42a51797dbb6.png)  

## Plumbing
Let's start by **adding** all the **functions** we'll know our **Player Menu** will have. The first thing to do is to **update** our **PlayerItemTitles.cs Enum Collection**  

### The Code
Below is the **code** divided into their sections, respectively.

#### Update the Enum Collections

1. **Copy** and **Paste** the below **code** to your **PlayerItemTitles.cs** file  

**PlayerItemTitles.cs**  
```C#
using System.ComponentModel;

namespace Nuclei.Enums;

public enum PlayerItemTitles
{
    [Description("Rejuvenate yourself with this powerful elixir that replenishes your health and armor in a flash!")]
    FixPlayer,

    [Description(
        "Unleash your inner superhero with this incredible power that renders you completely immune to damage!")]
    Invincible,

    [Description("Take control of the law with this nifty tool that allows you to adjust your wanted level at will!")]
    WantedLevel,

    [Description("Put the cops on lockdown with this awesome feature that locks your wanted level in place!")]
    LockWantedLevel,

    [Description("Want to live the high life? Use SetCash to input your desired amount of cash and live like a king!")]
    SetCash,

    [Description(
        "Get rich quick with this amazing feature that lets you add wads of cash to your wallet with a single click!")]
    AddCash,

    [Description(
        "Never tire out again with this incredible ability that lets you run, sprint, and swim without limits!")]
    InfiniteStamina,

    [Description(
        "Take a deep breath and dive into the depths of GTA V with this awesome power that lets you explore underwater without ever running out of air!")]
    InfiniteBreath,

    [Description("Unleash your special powers and keep them going indefinitely with this amazing feature!")]
    InfiniteSpecialAbility,

    [Description("Say goodbye to ragdoll physics and enjoy a smooth ride across town with this awesome feature!")]
    RideOnCars,

    [Description(
        "Become the ultimate stealth assassin with this incredible ability that makes you completely silent and undetectable!")]
    Noiseless,

    [Description(
        "Leap tall buildings in a single bound with this amazing power that lets you jump to incredible heights!")]
    SuperJump,

    [Description(
        "Channel your inner superhero and send pedestrians and vehicles flying with a single punch using this incredible ability!")]
    OnePunchMan,

    [Description(
        "Travel at supersonic speeds and unlock new superpowers with this incredible feature that lets you switch between Normal, Fast, Faster, Sonic, and The Flash modes!")]
    SuperSpeed,

    [Description(
        "Become a master of stealth and disappear from sight with this incredible ability that makes you completely invisible!")]
    Invisible
}
```  

2. **Copy** and **Paste** the below **code** to your **MenuTitles.cs**  

**MenuTitles.cs**  
```C#
using System.ComponentModel;

namespace Nuclei.Enums;

public enum MenuTitles
{
    [Description("One menu to rule them all! Access all the features and options in one convenient location.")]
    Main,

    [Description("Customize everything associated with your player and its character!")]
    Player,

    [Description("Change your player's appearance and transform into any character, creature or even bird and take to the skies!")]
    SkinChanger,

    [Description("Get complete control over your player's stats and customize them to be the best version of yourself!")]
    ChangeStats,

    [Description("Get full control over vehicles, from repairing them to making them indestructible, adding parachutes, or even vehicle rockets. You can even spawn and modify your own vehicles!")]
    Vehicle,

    [Description("Summon any vehicle from the game and make your grand entrance in style!")]
    SpawnVehicle,

    [Description("Customize everything about your weapons and arm yourself to the teeth!")]
    Weapon
}
```  

3. **Build** and **Reload** and **Open** your **Menu** - the items you've already added should now have new, cooler, descriptions.  

#### Create Two new Sub Menu Classes
We want to **add two** new **menus** to our **Player Menu**, one for **changing skins** and one for **changing stats**  

1. **Create two new class files** inside your **UI/Menus/Player Folder**  
  * **SkinChangerMenu.cs**  
  * **PlayerStatsMenu.cs** 

![image](https://user-images.githubusercontent.com/126190439/229559310-8d701f0f-3b95-495f-8cb3-769ab4407338.png)  

2. Make both **classes** extend **MenuBase** like so  

**SkinChangerMenu.cs**  
```C#
using System;
using Nuclei.UI.Menus.Abstracts;

namespace Nuclei.UI.Menus.Player;

public class SkinChangerMenu : MenuBase
{
    public SkinChangerMenu(Enum @enum) : base(@enum)
    {
    }
}
```

**PlayerStatsMenu.cs**  
```C#
using System;
using Nuclei.UI.Menus.Abstracts;

namespace Nuclei.UI.Menus.Player;

public class PlayerStatsMenu : MenuBase
{
    public PlayerStatsMenu(Enum @enum) : base(@enum)
    {
    }
}
```  

We can now **create** new **instances** of these **two menus**.

#### Updating our Player Menu
Now let's update the **Player Menu** with the new **Sub Menus** and the **new Items**  

1. **Copy** and **Paste** the below **code** to your **PlayerMenu.cs** 

**PlayerMenu.cs**  
```C#
using System;
using GTA;
using Nuclei.Enums;
using Nuclei.Services.Player;
using Nuclei.UI.Menus.Abstracts;

namespace Nuclei.UI.Menus.Player;

public class PlayerMenu : MenuBase
{
    private readonly PlayerService _playerService = PlayerService.Instance;

    public PlayerMenu(Enum @enum) : base(@enum)
    {
        SkinChangerMenu();
        PlayerStatsMenu();

        AddHeader("Basics");
        FixPlayer();
        SetInvincible();
        AdjustWantedLevel();
        LockWantedLevel();
        AddCash();
        SetCash();

        AddHeader("Utilities");
        SetInfiniteStamina();
        SetInfiniteBreath();
        SetInfiniteSpecialAbility();
        SetNoiseless();
        SetRideOnCars();

        AddHeader("Super Powers");
        SuperJump();
        OnePunchMan();
        SuperSpeed();
        Invisible();
    }

    #region Sub Menus

    private void SkinChangerMenu()
    {
        var skinChangerMenu = new SkinChangerMenu(MenuTitles.SkinChanger);
        var skinChangerMenuItem = AddMenu(skinChangerMenu);
    }

    private void PlayerStatsMenu()
    {
        var playerStatsMenu = new PlayerStatsMenu(MenuTitles.ChangeStats);
        var playerStatsMenuItem = AddMenu(playerStatsMenu);
    }

    #endregion

    #region Basics

    private void FixPlayer()
    {
        AddItem(PlayerItemTitles.FixPlayer,
            () => { _playerService.FixPlayer(); });
    }

    private void SetInvincible()
    {
        var checkBoxInvincible = AddCheckbox(PlayerItemTitles.Invincible, Game.Player.Character.IsInvincible,
            @checked => { _playerService.IsInvincible.Value = @checked; });

        _playerService.IsInvincible.ValueChanged += (sender, e) => { checkBoxInvincible.Checked = e.Value; };
    }

    private void AdjustWantedLevel()
    {
        var listItemWantedLevel = AddListItem(PlayerItemTitles.WantedLevel,
            (item, index) => { _playerService.WantedLevel.Value = item; }, 0, 1, 2, 3, 4, 5);

        _playerService.WantedLevel.ValueChanged += (sender, e) => { listItemWantedLevel.SelectedItem = e.Value; };
    }

    private void LockWantedLevel()
    {
        var checkBoxLockWantedLevel = AddCheckbox(PlayerItemTitles.LockWantedLevel, false, @checked => { });
    }

    private void AddCash()
    {
        // We'll update this later, with better values than strings.
        var listItemAddCash = AddListItem(PlayerItemTitles.AddCash, (selected, index) => { }, "$10.000", "$100.000",
            "$1.000.000", "$100.000.000");
    }

    private void SetCash()
    {
        var itemAddCash = AddItem(PlayerItemTitles.SetCash, () => { _playerService.SetCashInput(); });
    }

    #endregion

    #region Utilities

    private void SetInfiniteStamina()
    {
        var checkBoxInfiniteStamina = AddCheckbox(PlayerItemTitles.InfiniteStamina, false,
            @checked => { _playerService.HasInfiniteStamina.Value = @checked; });
    }

    private void SetInfiniteBreath()
    {
        var checkBoxInfiniteBreath = AddCheckbox(PlayerItemTitles.InfiniteBreath, false, @checked => { });
    }

    private void SetInfiniteSpecialAbility()
    {
        var checkBoxInfiniteSpecialAbility = AddCheckbox(PlayerItemTitles.InfiniteSpecialAbility, false,
            @checked => { });
    }

    private void SetNoiseless()
    {
        var checkBoxNoiseless = AddCheckbox(PlayerItemTitles.Noiseless, false, @checked => { });
    }

    private void SetRideOnCars()
    {
        var checkBoxRideOnCars = AddCheckbox(PlayerItemTitles.RideOnCars, false, @checked => { });
    }

    #endregion

    #region Super Powers

    private void SuperJump()
    {
        var checkBoxSuperJump = AddCheckbox(PlayerItemTitles.SuperJump, false, @checked => { });
    }

    private void OnePunchMan()
    {
        var checkBoxOnePunchMan = AddCheckbox(PlayerItemTitles.OnePunchMan, false, @checked => { });
    }

    private void SuperSpeed()
    {
        // Will be updated later to use enums instead.
        var listItemSuperSpeed = AddListItem(PlayerItemTitles.SuperSpeed, (selected, index) => { }, "Normal", "Fast",
            "Faster", "Sonic", "The Flash");

        // Depending on the selected item, if "Sonic" or "The Flash" a new Sub Menu will be available
        // Needs implementation.
    }

    private void Invisible()
    {
        var checkBoxInvisible = AddCheckbox(PlayerItemTitles.Invisible, false, @checked => { });
    }

    #endregion
}
```  

I made some minor **tweaks** and **changes**  
* Rather than **creating items** directly in the **constructor** we've **moved** each **item** to their own **method**  
* Added **three** **NativeHeaderItems** to **Categorize** our **Items**   
* Added **Regions** per **Request** of a **user**  
  **Note**: _Regions are **tags** that surrounds a piece of code to group related **methods** and **properties** together. Regions are **collapsable** meaning they (continue here - food)_

2. **Build** and **Reload** and you should see the **Player Menu** as shown by the **images** in the beginning of this section.  

## Conclusion
We've set-up our **Player Menu** to include the **Items** and **Sub Menus** we **KNOW** at this point in time we want.
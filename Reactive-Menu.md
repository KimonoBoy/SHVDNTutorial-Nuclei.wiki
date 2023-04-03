Currently, our menu is configured to trigger a modification, relay the data to the service, and prompt the script to respond accordingly. However, we aim to enhance the menu's functionality to also react to modifications made by the script within the game, as well as changes that occur organically during gameplay. Similar to how the script can listen for events raised by the service, the menu can also respond to events triggered by the service.  

## Updating our Current Implementation
Before we **create** more **scripts** and **menus**, let's define a **common structure** in our **services** that will **raise events** that both the **menu** and the **scripts** can **react** to - we'll **create** something called a **bindable bidirectional property**, the **changes** to this **property** can be **listened** to and **applied** in both our **menus** and our **script** or anywhere else in our **code** where we need it by accessing it through the **services**.  

### Creating a Bidirectional Bindable Property class
1. **Inside** your **Helpers Folder** - **Create** a new **Folder** called **Utilities**  

![image](https://user-images.githubusercontent.com/126190439/229364797-0c5aabed-bd64-4ee2-a0cf-b7b24c09b5b3.png)  

2. **Inside** your **Utilities Folder** - **Create** a new **class** called **BindableProperty.cs**  

![image](https://user-images.githubusercontent.com/126190439/229364825-e4970d0d-2ae3-469e-958a-d77fe4b19f76.png)  

3. **Copy** and **Paste** the below **code** to your newly created **BindableProperty.cs** file  

**BindableProperty.cs**
```C#
using System;
using System.Collections.Generic;

namespace Nuclei.Helpers.Utilities;

public class BindableProperty<T>
{
    private T _value;

    public T Value
    {
        get => _value;
        set
        {
            if (EqualityComparer<T>.Default.Equals(_value, value)) return;

            _value = value;
            ValueChanged?.Invoke(this, new ValueEventArgs<T>(value));
        }
    }

    public event EventHandler<ValueEventArgs<T>> ValueChanged;
}

public class ValueEventArgs<T> : EventArgs
{
    public ValueEventArgs(T value)
    {
        Value = value;
    }

    public T Value { get; }
}
```  

Before we **implement** the changes to our **system**, let's break it down  

#### Code Breakdown
```C#
public class BindableProperty<T>
```  

Defines a **BindableProperty class** of type **T** where **T** is a **Generic Type** that is specified when **called**  

```C#
private T _value;
```

This field holds the current value of the property. It's a private field of type T.  

```C#
public T Value
    {
        get => _value;
        set
        {
            if (EqualityComparer<T>.Default.Equals(_value, value)) return;

            _value = value;
            ValueChanged?.Invoke(this, new ValueEventArgs<T>(value));
        }
    }
```  

This is the main property that provides access to the encapsulated value. It's a public property of type T with a getter and a setter.  

```C#
get => _value;
```

The getter simply returns the value of the _value field.  

```C#
        set
        {
            if (EqualityComparer<T>.Default.Equals(_value, value)) return;

            _value = value;
            ValueChanged?.Invoke(this, new ValueEventArgs<T>(value));
        }
```  

The setter is responsible for updating the _value field and triggering the change notification event (ValueChanged). It first checks if the new value is equal to the current value using the EqualityComparer<T>.Default.Equals method. If the values are equal, it returns without doing anything. Otherwise, it updates the _value field and invokes the ValueChanged event, passing a new ValueEventArgs<T> instance containing the new value.  

```C#
public event EventHandler<ValueEventArgs<T>> ValueChanged;
```  

This event is triggered when the value of the property changes. It's an event of type EventHandler<ValueEventArgs<T>>, where ValueEventArgs<T> is a custom event argument class that holds the new value of the property.  

```C#
public class ValueEventArgs<T> : EventArgs
{
    public ValueEventArgs(T value)
    {
        Value = value;
    }

    public T Value { get; }
}
```
   
This class is derived from EventArgs and holds the new value of the property. It has a constructor that takes a value of type T and a read-only property Value that returns the value.  

### Updating the Service with the BindableProperty<T>
The **BindableProperty<T>** can be used to **define** any **property**, we'll mainly use it to **define** the **state** of our **services**. Let's start with the **PlayerService**  

#### The Code

1. **Copy** and **Paste** the below **code** to your **IPlayerService.cs**  

**IPlayerService.cs**  
```C#
using System;
using Nuclei.Helpers.Utilities;

namespace Nuclei.Services.Player;

public interface IPlayerService
{
    BindableProperty<bool> IsInvincible { get; }
    BindableProperty<int> WantedLevel { get; }

    event EventHandler PlayerFixed;
    void FixPlayer();
}
```  

2. **Copy** and **Paste** the below **code** to your **PlayerService.cs**  

**PlayerService.cs**
```C#
using System;
using Nuclei.Helpers.Utilities;

namespace Nuclei.Services.Player;

/// <summary>
///     This class represents the PlayerService and serves as a layer between the PlayerMenu and the PlayerScript.
///     The primary responsibility of this class is state management.
/// </summary>
public class PlayerService : IPlayerService
{
    /// <summary>
    ///     A singleton instance of the PlayerService class.
    /// </summary>
    public static readonly PlayerService Instance = new();

    /// <summary>
    ///     A property that determines whether the player is invincible or not.
    /// </summary>
    public BindableProperty<bool> IsInvincible { get; } = new();

    /// <summary>
    ///     A property that represents the wanted level of the player.
    /// </summary>
    public BindableProperty<int> WantedLevel { get; } = new();

    /// <summary>
    ///     An event that is invoked when the player is fixed.
    /// </summary>
    public event EventHandler PlayerFixed;

    /// <summary>
    ///     A method that invokes the `PlayerFixed` event.
    /// </summary>
    public void FixPlayer()
    {
        PlayerFixed?.Invoke(this, EventArgs.Empty);
    }
}
```  

#### Code Breakdown
We've defined two BindableProperties in the **PlayerService** a **BindableProperty<bool> IsInvincible** and a **BindableProperty<int> WantedLevel** like so  

```C#
    /// <summary>
    ///     A property that determines whether the player is invincible or not.
    /// </summary>
    public BindableProperty<bool> IsInvincible { get; } = new();

    /// <summary>
    ///     A property that represents the wanted level of the player.
    /// </summary>
    public BindableProperty<int> WantedLevel { get; } = new();
```

We've also removed the previous two **methods** - **SetInvincible** and **SetWantedLevel** - we need to reflect these changes in both our **Menu** and our **Script**  

### Updating the Menu with the BindableProperties
Here we will **set** the **properties** and also **subscribe** to their **associated events** to reflect the **changes** in the **menu** if e.g. the **Player's Wanted Level changes**  

#### The Code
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
        AddFixPlayer();

        AddInvincible();

        AddWantedLevel();
    }

    private void AddFixPlayer()
    {
        AddItem(PlayerTitles.FixPlayer,
            () => { _playerService.FixPlayer(); });
    }

    private void AddInvincible()
    {
        var checkBoxInvincible = AddCheckbox(PlayerTitles.Invincible, Game.Player.Character.IsInvincible,
            @checked => { _playerService.IsInvincible.Value = @checked; });

        _playerService.IsInvincible.ValueChanged += (sender, e) => { checkBoxInvincible.Checked = e.Value; };
    }

    private void AddWantedLevel()
    {
        var listItemWantedLevel = AddListItem(PlayerTitles.WantedLevel,
            (item, index) => { _playerService.WantedLevel.Value = item; }, 0, 1, 2, 3, 4, 5);

        _playerService.WantedLevel.ValueChanged += (sender, e) => { listItemWantedLevel.SelectedItem = e.Value; };
    }
}
```  

**Note**: You can't build the project yet. We need to update the **script** first.  

#### Code Breakdown
To be updated

### Updating the Script with the BindableProperties
At last, we need to also reflect the changes in our **scripts**  

#### The Code
1. **Copy** and **Paste** the below **code** to your **PlayerScript.cs**  

**PlayerScript.cs**  
```C#
using System;
using System.Windows.Forms;
using GTA;
using Nuclei.Helpers.ExtensionMethods;
using Nuclei.Helpers.Utilities;
using Nuclei.Services.Player;

namespace Nuclei.Scripts.Player;

public class PlayerScript : Script
{
    private readonly PlayerService _playerService = PlayerService.Instance;

    public PlayerScript()
    {
        Tick += OnTick;
        KeyDown += OnKeyDown;
        _playerService.PlayerFixed += OnPlayerFixed;
        _playerService.IsInvincible.ValueChanged += OnInvincibleChanged;
        _playerService.WantedLevel.ValueChanged += OnWantedLevelChanged;
    }

    private void OnTick(object sender, EventArgs e)
    {
        /*
         * Updates the different states in the PlayerService, when
         * changes in the game happens.
         */
        UpdateInvincible();
        UpdateWantedLevel();
    }

    private void OnKeyDown(object sender, KeyEventArgs e)
    {
        if (e.KeyCode == Keys.T && e.Control)
            Game.Player.Character.TeleportToBlip(BlipSprite.Waypoint);
    }

    private void OnPlayerFixed(object sender, EventArgs e)
    {
        Game.Player.Character.Health = Game.Player.Character.MaxHealth;
        Game.Player.Character.Armor = Game.Player.MaxArmor;
    }

    private void OnInvincibleChanged(object sender, ValueEventArgs<bool> e)
    {
        Game.Player.Character.IsInvincible = e.Value;
    }

    private void OnWantedLevelChanged(object sender, ValueEventArgs<int> e)
    {
        Game.Player.WantedLevel = e.Value;
    }

    private void UpdateWantedLevel()
    {
        if (_playerService.WantedLevel.Value != Game.Player.WantedLevel)
            _playerService.WantedLevel.Value = Game.Player.WantedLevel;
    }

    private void UpdateInvincible()
    {
        if (_playerService.IsInvincible.Value != Game.Player.IsInvincible)
            _playerService.IsInvincible.Value = Game.Player.Character.IsInvincible;
    }
}
```  

**Note**: We'll change the **Invincible** part at a later time, to always keep the **Player Invincible** even when switching **Character** or entering a new **scene**  

#### Code Breakdown
To be updated

## Conclusion
We've created a **BindableProperty** that can be **listened** to from both the **Script** and the **Menu** through the **Service** - this **BindableProperty** defines the **state** of the **service** which both the **script** and the **menu** will **react** to. So if the **state changes**, the **menu** and the **script** **changes** respectively. 

 
# Events
In C#, events are a communication mechanism between objects, where one object (the publisher) notifies other objects (the subscribers) of something important. Events allow objects to communicate without being tightly coupled to each other.  

To create an event, you first declare a delegate, which is like a blueprint for a function. The delegate defines the signature of the methods that will handle the event. Next, you declare an event based on that delegate. When the publisher raises the event, all of the subscribers are notified and their event handlers are executed.  

You can learn more about events at [Events & Delegates](https://learn.microsoft.com/en-us/dotnet/csharp/events-overview)  

## Our First Custom Event
We'll create a very basic **Custom Event** that notifies the **PlayerScript** class when the **Fix Player** item has been activated, and then the **PlayerScript** class will react on this and **Restore Player Health and Armor**  

1. **Add** the following code to your **IPlayerService.cs** class  
**IPlayerService.cs**  
```C#
using System;

namespace Nuclei.Services.Player;

public interface IPlayerService
{
    event EventHandler PlayerFixed;
    void FixPlayer();
    void SetInvincible(bool isInvincible);
    void SetWantedLevel(int wantedLevel);
}
```  
**PlayerService.cs**  
Your **PlayerService** now complains about not implementing all **Interface Members** so implement them by putting your cursor at the red suickly line, wait for the **icon** to the left to appear, click it and select **Implement Missing Members**  

![image](https://user-images.githubusercontent.com/126190439/223398985-fb0bd79b-a4b2-417a-b829-07391e220b81.png)  

2. Update your **PlayerService.cs** code to the following  
```C#
using System;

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
    public bool IsInvincible { get; private set; }

    /// <summary>
    ///     A property that represents the wanted level of the player.
    /// </summary>
    public int WantedLevel { get; private set; }

    /// <summary>
    ///   An event that is invoked when the player is fixed.
    /// </summary>
    public event EventHandler PlayerFixed;

    /// <summary>
    ///     A method that invokes the `PlayerFixed` event.
    /// </summary>
    public void FixPlayer()
    {
        PlayerFixed?.Invoke(this, EventArgs.Empty);
    }

    /// <summary>
    ///     A method that sets the value of the `IsInvincible` property.
    /// </summary>
    /// <param name="isInvincible">A boolean value that determines whether the player is invincible or not.</param>
    public void SetInvincible(bool isInvincible)
    {
        IsInvincible = isInvincible;
    }

    /// <summary>
    ///     A method that sets the value of the `WantedLevel` property.
    /// </summary>
    /// <param name="wantedLevel">An integer value that represents the wanted level of the player.</param>
    public void SetWantedLevel(int wantedLevel)
    {
        WantedLevel = wantedLevel;
    }
}
```  
3. Update your **PlayerMenu** to reflect these changes  
```C#
using Nuclei.Services.Player;
using Nuclei.UI.Menus.Abstracts;

namespace Nuclei.UI.Menus.Player;

public class PlayerMenu : MenuBase
{
    private readonly PlayerService _playerService = PlayerService.Instance;

    public PlayerMenu(string subtitle, string description) : base(subtitle, description)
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
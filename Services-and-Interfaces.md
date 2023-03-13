This section will cover the purpose of a **Service** and its associated **Interface** 

## Services
A service is a class that provides a centralized way of managing various properties and actions related to a specific task. We use **Services** in our mod to act as a layer between our **User Interface (UI)** and the underlying **GTA V Game Engine**, this provides us with a convenient and consistent interface for other parts of our application to interact with a feature e.g. the Player or the currently **Character** being played.  

## Interfaces
Interfaces in C# are like blueprints for classes. When you create an interface, you define a set of properties, methods, and events that a class must implement. The class that implements an interface is required to have all of the properties, methods, and events defined in the interface.

Think of an interface like a contract between a class and the outside world. The class promises to provide all of the functionality specified in the interface. This allows other parts of the code to interact with the class through the interface, without having to know the specific details of how the class is implemented.

For example, you might create an interface called "IVehicle" that defines the properties "Speed" and "Direction," and the method "Accelerate." Any class that implements the "IVehicle" interface must have these properties and methods. This allows you to write code that can work with any class that implements the "IVehicle" interface, regardless of the specific details of the class.  

You can learn more about interfaces at [Interfaces](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/interfaces)  

It's easier to grasp with an example 

## Creating our First Service & Interface
We'll create a **Service** for each **Feature** in our **Mod Menu**, when I say **Feature** I refer to e.g. **Player**, **Vehicle**, **VehicleSpawner**, **Weapon**, etc.  

In your **Services/Player** folder create a new class **PlayerService.cs**  

![image](https://user-images.githubusercontent.com/126190439/223262604-8dceb820-670e-4f12-a0b6-a616a5096f32.png)  

#### Example
**IPlayerService.cs**
```C#
using System;

namespace Nuclei.Services.Player;

public interface IPlayerService
{
    bool IsInvincible { get; }
    int WantedLevel { get; }
    event EventHandler PlayerFixed;
    void FixPlayer();
    void SetInvincible(bool isInvincible);
    void SetWantedLevel(int wantedLevel);
}
```  

**PlayerService.cs**
```C#
using System;

namespace Nuclei.Services.Player;

/// <summary>
///     This class represents the PlayerService and serves as a layer between the PlayerMenu and the PlayerScript.
///     The primary responsibility of this class is state management.
/// </summary>
public class PlayerService : IPlayerService
{

}
```  

![image](https://user-images.githubusercontent.com/126190439/224557268-44a2773a-2912-4eb1-9107-20e6d43236e7.png)

1. Try placing your cursor at the red squickly line, then clicking the small **Icon** to the left  

![image](https://user-images.githubusercontent.com/126190439/224557286-f3df85af-846a-434f-976a-f4404cd3166f.png)  

2. Then select **Implement Interface**  

![image](https://user-images.githubusercontent.com/126190439/224693289-59a648a1-5b12-40ca-921b-67a46c7c9409.png)

#### Conclusion
So the **Interface** defines the structure of each class derived from it, and the class defines the logic associated with it.

### Implementation
The **Service** main purpose in our case is to just handle and update states - it will only serve as a layer between the **Scripts** and their associated **Menus** but will perform no logic.

1. Add the following to your **PlayerService.cs**  

**PlayerService.cs**
```C#
namespace Nuclei.Services.Player
{
    /// <summary>
    /// This class represents the PlayerService and serves as a layer between the PlayerMenu and the PlayerScript.
    /// The primary responsibility of this class is state management.
    /// </summary>
    public class PlayerService : IPlayerService
    {
        /// <summary>
        /// A singleton instance of the PlayerService class.
        /// </summary>
        public static readonly PlayerService Instance = new();

        /// <summary>
        /// A property that determines whether the player is invincible or not.
        /// </summary>
        public bool IsInvincible { get; private set; }

        /// <summary>
        /// A property that represents the wanted level of the player.
        /// </summary>
        public int WantedLevel { get; private set; }

        /// <summary>
        /// A method that fixes the player. The implementation of this method will be added later.
        /// </summary>
        public void FixPlayer()
        {
            // We'll implement this a bit later.
        }

        /// <summary>
        /// A method that sets the value of the `IsInvincible` property.
        /// </summary>
        /// <param name="isInvincible">A boolean value that determines whether the player is invincible or not.</param>
        public void SetInvincible(bool isInvincible)
        {
            IsInvincible = isInvincible;
        }

        /// <summary>
        /// A method that sets the value of the `WantedLevel` property.
        /// </summary>
        /// <param name="wantedLevel">An integer value that represents the wanted level of the player.</param>
        public void SetWantedLevel(int wantedLevel)
        {
            WantedLevel = wantedLevel;
        }
    }
}
```  

### Code Breakdown
Before updating our **Scripts** to reflect the changes, let's breakdown the code in our **Interface** and **Service**  

**IPlayerService.cs**
```C#
    bool IsInvincible { get; }
    int WantedLevel { get; }
    event EventHandler PlayerFixed;
    void FixPlayer();
    void SetInvincible(bool isInvincible);
    void SetWantedLevel(int wantedLevel);
```  

We define a **Property** to hold the **IsInvincible**-state, a **Property** to hold the **WantedLevel**-state, then a **PlayerFixed**-event that can be subscribed to, the **PlayerFixed** is triggered through the **void FixPlayer();**-method. Our **Properties** only defines a **Getter** we then use two Methods to change the state of **IsInvincible** and **WantedLevel** respectively. 

**PlayerService.cs**
```C#
        /// <summary>
        /// A property that determines whether the player is invincible or not.
        /// </summary>
        public bool IsInvincible { get; private set; }

        /// <summary>
        /// A property that represents the wanted level of the player.
        /// </summary>
        public int WantedLevel { get; private set; }
```  

In the implementation of our **IPlayerService.cs** we also add a **Setter** to our properties, we define these **Setters** as private - we only want the properties to be updated through our Set-**Methods** - we could also make the **Setter** **public** and directly set the properties value by assigning them like so:  
```C#
WantedLevel = wantedLevel;
```

You can learn more about properties at [Properties](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/properties)  

Feel free to continue to the **Script** part of this guide  

2. In your **Scripts/Player** folder create a new file called **PlayerScript.cs**  

![image](https://user-images.githubusercontent.com/126190439/223366811-d5c20811-1342-4f92-a185-0478c72cabab.png)  

This **Script** is responsible for handling everything related to the actual **Player** and its **Character** in game    

3. Add the following code to the **PlayerScript.cs**  

**PlayerScript.cs**
```C#
using System;
using GTA;
using Nuclei.Services.Player;

namespace Nuclei.Scripts.Player;

public class PlayerScript : Script
{
    private readonly PlayerService _playerService = PlayerService.Instance;

    public PlayerScript()
    {
        Tick += OnTick;
    }

    private void OnTick(object sender, EventArgs e)
    {
        Invincible();
        AdjustWantedLevel();
    }

    private void AdjustWantedLevel()
    {
        Game.Player.WantedLevel = _playerService.WantedLevel;
    }

    private void Invincible()
    {
        Game.Player.Character.IsInvincible = _playerService.IsInvincible;
    }
}
```  

**Note**: _We'll cover **Ticks** later - we'll also cover **Custom Events** that can help us remove the workload on our **Ticks** and improve our **Mods** performance. For this small purpose at the moment you won't know the difference, but once we start to add 100+ features to our mod it becomes noticeable. In short: Ticks is an event that is updated each frame, meaning roughly 60 times per second._  

4. Update your **PlayerMenu.cs** class to reflect the changes, by passing the state of the item to the **PlayerService**  

**PlayerMenu.cs**
```C#
using GTA;
using Nuclei.Services.Player;
using Nuclei.UI.Menus.Abstracts;

namespace Nuclei.UI.Menus.Player;

public class PlayerMenu : MenuBase
{
    private readonly PlayerService _playerService = PlayerService.Instance;

    public PlayerMenu(string subtitle, string description) : base(subtitle, description)
    {
        AddItem("Fix Player", "Restores Player's Health and Armor back to full.", () =>
        {
            // Implemented later
        });

        AddCheckbox("Invincible", "Set the Player Invincible.", false,
            @checked => { _playerService.SetInvincible(@checked); });

        AddListItem("Wanted Level", "Adjust Player's Wanted Level.",
            (item, index) => { _playerService.SetWantedLevel(item); }, 0, 1, 2, 3, 4, 5);
    }
}
```  

With this code, our Menu Class references the **PlayerService.Instance**, we then set the **State** of the **PlayerService** through the **PlayerMenu** and our **PlayerScript** performs the logic depending on the state of the **PlayerService** - we can also send updates back from the **PlayerScript** to the **PlayerService** and then reflect the changes in the **PlayerMenu**, we'll cover that later.

## Conclusion
We've set up a **Service**, a **Script** and a **Menu** - now the **UI** communicates with the **Service** and the **Service** with the **Script** and vice versa. We'll further improve this layer communication as we continue our developing process.
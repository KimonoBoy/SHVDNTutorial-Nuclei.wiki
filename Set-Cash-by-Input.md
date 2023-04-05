In this section we'll **create** the **script** and the **service event** associated with the **Set Cash Item** in our **Player Menu**  

![image](https://user-images.githubusercontent.com/126190439/229618287-678c409a-5e68-4d09-a005-dc5975f9082f.png)  

![image](https://user-images.githubusercontent.com/126190439/229618334-fd81d81c-8b71-4208-add6-5203b2f1cbf9.png)  

### The Service
Just like any other **script** we'll ever create, we'll first have to define it in our **IPlayerService Interface** and our **PlayerService class**  

### The Code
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

    event EventHandler CashInputRequested;
    void RequestCashInput();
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
    ///     A property that defines whether or not the player has infinite stamina.
    /// </summary>
    public BindableProperty<bool> HasInfiniteStamina { get; } = new();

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

    /// <summary>
    ///     An event that is invoked when the RequestCashInput is called.
    /// </summary>
    public event EventHandler CashInputRequested;

    /// <summary>
    ///     A method that invokes the `CashInputRequested` event.
    /// </summary>
    public void RequestCashInput()
    {
        CashInputRequested?.Invoke(this, EventArgs.Empty);
    }
}
```

### Code Breakdown
We've added an **EventHandler** and a **Method** in our **IPlayerService**, this forces us to **Update** the **PlayerService** with an **implementation** of the new **CashInputRequested event** and the **RequestCashInput() method**, the **RequestCashInput() method** basically just **raises/triggers** the **event** which our **script** will **listen** for and **prompt** the **user** with a **input-field** (You'll see eventually)    

### The Menu
1. **Copy** and **Paste** the below **code** to your **PlayerMenu**  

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
        var itemSetCash = AddItem(PlayerItemTitles.SetCash, () => { _playerService.RequestCashInput(); });
    }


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
}
```  

### Code Breakdown
The **SetCash() method** we defined has now been **updated** to call the **RequestCashInput()** from our **service** when the **itemSetCash item** is **activated**  

```C#
    private void SetCash()
    {
        var itemSetCash = AddItem(PlayerItemTitles.SetCash, () => { _playerService.RequestCashInput(); });
    }
``` 

### The Script
Our **menu** calls our **service** and **triggers** the **CashInputRequested event**. Our **script** can now **listen** to this **event** and **create** a **input-field** for the **user** to **input** a desired **cash amount**

Let's see how that works

### The Code
1. **Copy** and **Paste** the below **code** to your **PlayerScript.cs class**  

**PlayerScript.cs**  
```C#
using System;
using System.Windows.Forms;
using GTA;
using GTA.Native;
using Nuclei.Helpers.ExtensionMethods;
using Nuclei.Helpers.Utilities;
using Nuclei.Services.Exception;
using Nuclei.Services.Exception.CustomExceptions;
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
        _playerService.CashInputRequested += OnCashInputRequested;
    }

    private void OnCashInputRequested(object sender, EventArgs e)
    {
        RequestCashInput();
    }

    /// <summary>
    ///    Requests a UserInput Window for setting Player Money.
    /// </summary>
    private static void RequestCashInput()
    {
        var maxLength = int.MaxValue.ToString().Length;
        var cashInput = Game.GetUserInput(WindowTitle.EnterMessage20, "", 20);
        if (cashInput.Length > maxLength)
            cashInput = cashInput.Substring(0, maxLength);

        var cashInputAsULong = ulong.TryParse(cashInput, out var result);

        if (cashInputAsULong)
            Game.Player.Money = result > int.MaxValue ? int.MaxValue : (int)result;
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

![image](https://user-images.githubusercontent.com/126190439/229618287-678c409a-5e68-4d09-a005-dc5975f9082f.png)  

![image](https://user-images.githubusercontent.com/126190439/229618334-fd81d81c-8b71-4208-add6-5203b2f1cbf9.png)  

### Code Breakdown


### Updating our Exception Class

### ExceptionType Enum
1. In your **Enums Folder** create a new **Folder** called **Exception** and one called **UI** (See image below)   

2. Move your **MenuTitles Enum** and **PlayerItemTitles Enum** to the **UI Folder** (See image below)  

![image](https://user-images.githubusercontent.com/126190439/229949884-5ecda8c1-1481-4a2c-aeb6-ec302e18d1a1.png)  

3. Remember to change the **namespace** of **MenuTitles** and **PlayerItemTitles** to ```namespace Nuclei.Enums.UI;```  

![image](https://user-images.githubusercontent.com/126190439/229950427-baa9504c-cba9-4162-bd10-d599d0015e16.png)  

4. In your **Enums/Exception Folder** create a new file named **ExceptionType.cs** 

![image](https://user-images.githubusercontent.com/126190439/229950591-b00166c7-27b3-4819-b66a-0cc129fee125.png)  

5. **Copy** and **Paste** the below **code** to **ExceptionType.cs**  

**ExceptionType.cs**  
```C#
namespace Nuclei.Enums.Exception;

public enum ExceptionType
{
    SpawnVehicle,
    CashInput
}
```  

### The CustomExceptionBase Class
1. **Create** a new file **inside** your **Services/Exception/CustomExceptions Folder** called **CustomExceptionBase**  

![image](https://user-images.githubusercontent.com/126190439/229949665-dd259641-7c58-4712-abb0-32169343abe4.png)  

2. **Copy** and **Paste** the below **code** to your **CustomExceptionBase.cs**  

**CustomExceptionBase.cs**
```C#
using System.Collections.Generic;
using Nuclei.Enums.Exception;

namespace Nuclei.Services.Exception.CustomExceptions;

public class CustomExceptionBase : System.Exception
{
    private static readonly Dictionary<ExceptionType, string> ExceptionTypePrefixes = new()
    {
        { ExceptionType.SpawnVehicle, "Failed to Spawn Vehicle" },
        { ExceptionType.CashInput, "Set Cash Input Failed" }
    };

    private readonly string _prefix;

    public CustomExceptionBase(ExceptionType exceptionType)
    {
        _prefix = ExceptionTypePrefixes[exceptionType];
    }

    public CustomExceptionBase(ExceptionType exceptionType, string message) : base(message)
    {
        _prefix = ExceptionTypePrefixes[exceptionType];
    }

    public CustomExceptionBase(ExceptionType exceptionType, string message, System.Exception innerException) : base(
        message, innerException)
    {
        _prefix = ExceptionTypePrefixes[exceptionType];
    }

    public override string ToString()
    {
        return $"~h~{_prefix}~h~:\n\n{Message}";
    }
}
```

### Updating our Exception Classes

### VehicleException class
1. **Copy** and **Paste** the below **code** to your **VehicleException.cs**  

**VehicleException.cs** 
```C#
using Nuclei.Enums.Exception;

namespace Nuclei.Services.Exception.CustomExceptions;

public class VehicleModelRequestTimedOutException : CustomExceptionBase
{
    public VehicleModelRequestTimedOutException() : base(ExceptionType.SpawnVehicle,
        "Loading of vehicle model timed out.") { }

    public VehicleModelRequestTimedOutException(string message) : base(ExceptionType.SpawnVehicle, message) { }
}

public class VehicleModelNotFoundException : CustomExceptionBase
{
    public VehicleModelNotFoundException() : base(ExceptionType.SpawnVehicle, "Vehicle model not found.") { }

    public VehicleModelNotFoundException(string message) : base(ExceptionType.SpawnVehicle, message) { }
}

public class VehicleSpawnFailedException : CustomExceptionBase
{
    public VehicleSpawnFailedException() : base(ExceptionType.SpawnVehicle, "Failed to spawn the vehicle object.") { }

    public VehicleSpawnFailedException(string message) : base(ExceptionType.SpawnVehicle, message) { }
}
```  

2. In your **VehicleSpawnerScript.cs** update your **SpawnVehicle(VehicleHash vehicleHash) method** with the following content  

```C#
    private void SpawnVehicle(VehicleHash vehicleHash)
    {
        const int maxAttempts = 3;
        var currentAttempt = 1;

        while (currentAttempt <= maxAttempts)
            try
            {
                var vehicleModel = CreateVehicleModel(vehicleHash);
                var vehicle = CreateAndPositionVehicle(vehicleModel, vehicleHash);

                break; // We successfully spawned the vehicle, therefore stopping the loop.
            }
            catch (CustomExceptionBase vehicleSpawnerException)
            {
                currentAttempt++;

                if (currentAttempt == maxAttempts)
                {
                    ExceptionService.Instance.RaiseError($"{vehicleSpawnerException}");
                    // Logging will be implemented later.
                    break; // We've tried to spawn the vehicle 3 times, break the loop.
                }
            }
            catch (Exception ex)
            {
                ExceptionService.Instance.RaiseError(
                    $"Something went wrong:\n\n{ex.Message}\n\nSee log for more info!");
                // Logging will be implemented later.
                break; // If we reach this exception, something else happened, therefore break.
            }
    }
```  

### PlayerException class
1. **Create** a new **class** in your **Services/Exception/CustomExceptions folder** called **PlayerException.cs**  

![image](https://user-images.githubusercontent.com/126190439/229729682-244f97ba-83fe-4523-8560-7ed32097e5d3.png)  

2. **Copy** and **Paste** the below **code** to your **PlayerException.cs**  

```C#
using Nuclei.Enums.Exception;

namespace Nuclei.Services.Exception.CustomExceptions;

public class InvalidCashInputException : CustomExceptionBase
{
    public InvalidCashInputException() : base(ExceptionType.CashInput,
        "Please enter a whole number.")
    {
    }

    public InvalidCashInputException(string message) : base(ExceptionType.CashInput, message)
    {
    }
}
```  

### Updating the Script with Exception Handling
1. In your **PlayerScript.cs** update your **RequestCashInput() method** with the following  

```C#
    private void RequestCashInput()
    {
        try
        {
            var maxLength = int.MaxValue.ToString().Length;
            var cashInput = Game.GetUserInput(WindowTitle.EnterMessage20, "", 20);
            if (cashInput.Length > maxLength)
                cashInput = cashInput.Substring(0, maxLength);

            if (string.IsNullOrEmpty(cashInput)) return;

            var cashInputAsULong = ulong.TryParse(cashInput, out var result);

            if (cashInputAsULong)
                Game.Player.Money = result > int.MaxValue ? int.MaxValue : (int)result;
            else
                throw new InvalidCashInputException();
        }
        catch (CustomExceptionBase cashInputException)
        {
            ExceptionService.Instance.RaiseError(cashInputException.ToString());
        }
        catch (Exception ex)
        {
            ExceptionService.Instance.RaiseError(ex.Message);
        }
    }
```  

**Set Cash Success**
![image](https://user-images.githubusercontent.com/126190439/229952414-4f6fd189-4599-4a08-aeb9-7b1e9115e912.png)  
![image](https://user-images.githubusercontent.com/126190439/229952436-bccd1162-4f11-4a0b-952f-b38115b3b9d2.png)

**Invalid Input - When a whole positive number is not applied**  
![image](https://user-images.githubusercontent.com/126190439/229953584-56dd04ee-bd38-47b2-9ae5-70b6e106a77d.png)  
![image](https://user-images.githubusercontent.com/126190439/229953643-7582df38-4e87-43e0-85da-43779a4b4279.png)  
![image](https://user-images.githubusercontent.com/126190439/229953378-7b1a1a36-db68-4459-ad61-abd2ce5d730b.png)  











In this section, we will demonstrate how to iterate through collections and create new sub-menus with relevant names using the techniques we have learned thus far. Specifically, we will create a **Spawn Vehicle Menu**, which will be a sub-menu of our **Vehicle Menu**, and we will utilize the string manipulation techniques discussed in the section on [Enums](https://github.com/KimonoBoy/SHVDN-Tutorial/wiki/Enums)  

## Implementing a Vehicle Spawner Menu
We'll use our knowledge to implement a **Vehicle Spawner Menu**

### The Menu

1. In your **UI/Menus** folder create a new folder **Vehicle** and inside that folder create the following two files: **VehicleMenu.cs** and **VehicleSpawnerMenu.cs**  

![image](https://user-images.githubusercontent.com/126190439/224077038-088ffdd9-8eab-447e-b45a-7f09d8454be6.png)  

2. Make both classes extend our **MenuBase** and implement the missing members like so  

**VehicleMenu.cs**
```C#
using System;
using Nuclei.UI.Menus.Abstracts;

namespace Nuclei.UI.Vehicle;

public class VehicleMenu : MenuBase
{
    public VehicleMenu(Enum @enum) : base(@enum)
    {
    }
}
```  

**VehicleSpawnerMenu.cs**
```C#
using System;
using Nuclei.UI.Menus.Abstracts;

namespace Nuclei.UI.Vehicle;

public class VehicleSpawnerMenu : MenuBase
{
    public VehicleSpawnerMenu(Enum @enum) : base(@enum)
    {
    }
}
```

3. In our **MainMenu.cs** we'll create a new **Sub Menu** that is the **VehicleMenu** like so  

```C#
using System;
using Nuclei.Enums;
using Nuclei.UI.Menus.Abstracts;
using Nuclei.UI.Menus.Player;
using Nuclei.UI.Vehicle;

namespace Nuclei.UI.Menus;

public class MainMenu : MenuBase
{
    public MainMenu(Enum @enum) : base(@enum)
    {
        AddPlayerMenu();
        AddVehicleMenu();
    }

    private void AddVehicleMenu()
    {
        var vehicleMenu = new VehicleMenu(MenuTitles.Vehicle);
        AddMenu(vehicleMenu);
    }

    private void AddPlayerMenu()
    {
        var playerMenu = new PlayerMenu(MenuTitles.Player);
        AddMenu(playerMenu);
    }
}
```  

3. In our **MenuTitles.cs** we add a new **MenuTitle** named **SpawnVehicle** and the **Description**: _Spawn any vehicle in the game._  

**MenuTitles.cs**  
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

    [Description("Spawn any Vehicle in the game.")]
    SpawnVehicle,

    [Description("Everything associated with Weapons.")]
    Weapon
}
```

5. In our **VehicleMenu.cs** we create a new **VehicleSpawnerMenu** like so  

**VehicleMenu.cs**  
```C#
using System;
using Nuclei.Enums;
using Nuclei.UI.Menus.Abstracts;

namespace Nuclei.UI.Vehicle;

public class VehicleMenu : MenuBase
{
    public VehicleMenu(Enum @enum) : base(@enum)
    {
        AddVehicleSpawnerMenu();
    }

    private void AddVehicleSpawnerMenu()
    {
        var vehicleSpawnerMenu = new VehicleSpawnerMenu(MenuTitles.SpawnVehicle);
        AddMenu(vehicleSpawnerMenu);
    }
}
```

If successful your menu should look like the following  

![image](https://user-images.githubusercontent.com/126190439/224047594-86d3c5a3-f6cd-468a-8ab3-197646fff8ed.png)  

![image](https://user-images.githubusercontent.com/126190439/224047459-426b5615-5a6f-4b4c-bb9f-48c570b16067.png)  

6. **Create** another folder called **VehicleSpawner** and move your **VehicleSpawnerMenu.cs** to the newly created folder  

![image](https://user-images.githubusercontent.com/126190439/224051108-ae75128f-c88b-4ab4-9782-29db327aaca8.png)  

**Note**: _Remember to change the namespace of the **VehicleSpawnerMenu** after moving it_ ```namespace Nuclei.UI.Vehicle.VehicleSpawner;```

7. **Create** another **Menu** inside your **VehicleSpawner** folder, this time we want to create one that represents a **Vehicle Class** e.g. **Super**, **Sports**, **SUV**, etc - this **Menu** should be considered a **Shared** menu that can be **Shared** between each **Vehicle Class** - let's name it **VehicleClassMenu.cs**  
![image](https://user-images.githubusercontent.com/126190439/224051524-5d7efe40-e4b9-4ec3-83c0-621400bff774.png)

8. In your **VehicleSpawnerMenu.cs** **Copy** and **Paste** the following (we'll break down the code later)  

**VehicleSpawnerMenu.cs**  
```C#
using System;
using GTA;
using Nuclei.UI.Menus.Abstracts;

namespace Nuclei.UI.Vehicle.VehicleSpawner;

public class VehicleSpawnerMenu : MenuBase
{
    public VehicleSpawnerMenu(Enum @enum) : base(@enum)
    {
        GenerateVehicleClassMenus();
    }

    private void GenerateVehicleClassMenus()
    {
        foreach (VehicleClass vehicleClass in Enum.GetValues(typeof(VehicleClass)))
        {
            var vehicleClassMenu = new VehicleClassMenu(vehicleClass);
            var vehicleClassItem = AddMenu(vehicleClassMenu);
        }
    }
}
```

9. In your **VehicleClassMenu.cs** **Copy** and **Paste** the following  

**VehicleClassMenu.cs**  
```C#
using System;
using System.Linq;
using GTA;
using Nuclei.Helpers.ExtensionMethods;
using Nuclei.UI.Menus.Abstracts;

namespace Nuclei.UI.Vehicle.VehicleSpawner;

public class VehicleClassMenu : MenuBase
{
    private readonly VehicleClass _vehicleClass;

    public VehicleClassMenu(Enum @enum) : base(@enum)
    {
        _vehicleClass = (VehicleClass) @enum;
        AddVehicles();
    }

    private void AddVehicles()
    {
        foreach (var vehicleHash in GTA.Vehicle.GetAllModelsOfClass(_vehicleClass).OrderBy(v => v.ToPrettyString()))
        {
            var itemSpawnVehicle = AddItem(vehicleHash, () =>
            {
                // Call the service here and spawn vehicle.
            });
            itemSpawnVehicle.Description = $"Spawn {vehicleHash.ToPrettyString()}";
        }
    }
}
```

Your **VehicleSpawnerMenu.cs** should now look like the following  

![image](https://user-images.githubusercontent.com/126190439/224053042-ecb1312a-63a5-44d6-abd7-4476004dc173.png)  

and each **VehicleClassMenu.cs** should now be filled with **Vehicles** of that **VehicleClass** like this  

![image](https://user-images.githubusercontent.com/126190439/224058840-55054fbb-b0d0-4a26-9fc5-801745947f3d.png)

Do you see the power of this?  

#### Code Breakdown
This section will be covered soon enough!

### The Service  
Let's create a service associated with the VehicleSpawner  

1. **Create** a **Service/Vehicle** folder and a **Service/Vehicle/VehicleSpawner** folder and **Create** an **IVehicleSpawnerService.cs** (interface) and **VehicleSpawnerService.cs**   

![image](https://user-images.githubusercontent.com/126190439/224061211-45be3de0-728f-485a-bfb7-3d765c71eab6.png)  

2. **Update** the **IVehicleSpawnerService.cs** with the following  

**IVehicleSpawnerService.cs**  
```C#
using GTA;
using System;

namespace Nuclei.Services.Vehicle.VehicleSpawner;

public interface IVehicleSpawnerService
{
    event EventHandler<VehicleHash> VehicleSpawned;
    void SpawnVehicle(VehicleHash vehicleHash);
}
``` 

3. **Update** the **VehicleSpawnerService.cs** with the following  

**VehicleSpawnerService.cs**
```C#
using System;
using GTA;

namespace Nuclei.Services.Vehicle.VehicleSpawner;

public class VehicleSpawnerService : IVehicleSpawnerService
{
    public static VehicleSpawnerService Instance = new();
    public event EventHandler<VehicleHash> VehicleSpawned;

    public void SpawnVehicle(VehicleHash vehicleHash)
    {
        VehicleSpawned?.Invoke(this, vehicleHash);
    }
}
```

We've set up our **VehicleSpawnerService** with an event and a method to trigger that event. We need to update our **VehicleClassMenu.cs** to access the **Service** and trigger the event  

**VehicleClassMenu.cs**
```C#
using System;
using System.Linq;
using GTA;
using Nuclei.Helpers.ExtensionMethods;
using Nuclei.Services.Vehicle.VehicleSpawner;
using Nuclei.UI.Menus.Abstracts;

namespace Nuclei.UI.Vehicle.VehicleSpawner;

public class VehicleClassMenu : MenuBase
{
    private readonly VehicleClass _vehicleClass;
    private VehicleSpawnerService _vehicleSpawnerService = VehicleSpawnerService.Instance;

    public VehicleClassMenu(Enum @enum) : base(@enum)
    {
        _vehicleClass = (VehicleClass)@enum;
        AddVehicles();
    }

    private void AddVehicles()
    {
        foreach (var vehicleHash in GTA.Vehicle.GetAllModelsOfClass(_vehicleClass).OrderBy(v => v.ToPrettyString()))
        {
            var itemSpawnVehicle = AddItem(vehicleHash, () =>
            {
                _vehicleSpawnerService.SpawnVehicle(vehicleHash);
            });
            itemSpawnVehicle.Description = $"Spawn {vehicleHash.ToPrettyString()}";
        }
    }
}
```  

#### Code Breakdown
Will be updated soon enough.

Next we need to implement the **logic** in our **Script**, follow the next section  

### The Script
We've setup a VehicleSpawnerMenu that triggers an **VehicleSpawned** event through our **VehicleSpawnerService.cs**, we now want our **VehicleSpawnerScript** to react on this event and spawn the actual **Vehicle**  

1. **Create** a **Scripts/Vehicle** folder and a **Scripts/Vehicle/VehicleSpawner** folder and add a **VehicleSpawnerScript.cs** to that folder  

![image](https://user-images.githubusercontent.com/126190439/224063474-605a71a9-5e82-4506-a7e5-f114cce5bba6.png)  

2. **Update** your **VehicleSpawnerScript** with the following code  

**VehicleSpawnerScript.cs**
```C#
using GTA;
using Nuclei.Services.Vehicle.VehicleSpawner;

namespace Nuclei.Scripts.Vehicle.VehicleSpawner;

public class VehicleSpawnerScript : Script
{
    private readonly VehicleSpawnerService _vehicleSpawnerService = VehicleSpawnerService.Instance;

    public VehicleSpawnerScript()
    {
        _vehicleSpawnerService.VehicleSpawned += OnVehicleSpawned;
    }

    private void OnVehicleSpawned(object sender, VehicleHash vehicleHash)
    {
        SpawnVehicle(vehicleHash);
    }


    /// <summary>
    ///     Spawns a Vehicle from the given VehicleHash.
    /// </summary>
    /// <param name="vehicleHash">The vehicle to be spawned.</param>
    private void SpawnVehicle(VehicleHash vehicleHash)
    {
        // Create a model from the VehicleHash and then request the associated asset.
        var vehicleModel = new Model(vehicleHash);
        vehicleModel.Request();

        // Wait for the model to load.
        while (!vehicleModel.IsLoaded) Yield();

        // 1st parameter - Create the Vehicle from the model.
        // 2nd parameter - Position the Vehicle 5.0f in front of the player.
        // 3rd parameter - Set the Vehicle's heading to Character.Heading + 90 degrees. (Making the Driver seat be right infront of Player)
        var vehicle = World.CreateVehicle(vehicleModel,
            Game.Player.Character.Position + Game.Player.Character.ForwardVector * 5.0f,
            Game.Player.Character.Heading + 90);
        
        // Places the Vehicle on all wheels
        vehicle.PlaceOnGround();

        // Remove the model from resources.
        vehicleModel.MarkAsNoLongerNeeded();
    }
}
```

We're putting the functionality inside a **SpawnVehicle(VehicleHash vehicleHash)** method, because we want to use this method for other purposes as well, e.g. from a favorites list or when the player pushes a button  

![image](https://user-images.githubusercontent.com/126190439/224065315-00577f4c-ba2b-41ea-be11-9ad1afb7125e.png)  

#### Code Breakdown


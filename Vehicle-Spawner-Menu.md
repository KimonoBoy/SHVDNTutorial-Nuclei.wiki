# Using what we've learned to our advantage
In this section, we will demonstrate how to iterate through collections and create new sub-menus with relevant names using the techniques we have learned thus far. Specifically, we will create a **Spawn Vehicle Menu**, which will be a sub-menu of our **Vehicle Menu**, and we will utilize the string manipulation techniques discussed in the section on [Enums](https://github.com/KimonoBoy/SHVDN-Tutorial/wiki/Enums)  

## Implementing a Vehicle Spawner Menu
1. In your **UI/Menus** folder create a new folder **Vehicle** and inside that folder create the following two files: **VehicleMenu.cs** and **VehicleSpawnerMenu**  
![image](https://user-images.githubusercontent.com/126190439/224044972-a0fbb074-5225-4da4-bfa8-8c0c46d30224.png)  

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
        }
    }
}
```

Your **VehicleSpawnerMenu.cs** should now look like the following  

![image](https://user-images.githubusercontent.com/126190439/224053042-ecb1312a-63a5-44d6-abd7-4476004dc173.png)  

and each **VehicleClassMenu.cs** should now be filled with **Vehicles** of that **VehicleClass** like this  

![image](https://user-images.githubusercontent.com/126190439/224053279-71c00c40-1673-45c6-9ebf-c626a0f5a096.png)  

![image](https://user-images.githubusercontent.com/126190439/224053391-e7a9fd98-b755-47f0-b939-12889a42f561.png)  

Do you see the power of this?

### Code Breakdown


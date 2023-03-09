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



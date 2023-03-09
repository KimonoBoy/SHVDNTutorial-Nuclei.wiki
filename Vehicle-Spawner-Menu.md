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


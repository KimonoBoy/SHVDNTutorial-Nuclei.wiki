# Using what we've learned to our advantage
In this section we'll cover how we can loop through collections and generate new Sub Menus with appropriate names using what we've learned so far. We'll create a **Spawn Vehicle** **Menu** which is a **Sub Menu** of our **Vehicle** **Menu** and then using the **string manipulation** we covered in the [Enums Section]()  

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


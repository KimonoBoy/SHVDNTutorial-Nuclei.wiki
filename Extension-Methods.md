In **C#**, **Extension Methods** is the termonology of extending a **Class's** functionality without changing the **Class** itself. **Extension Methods** are helpful when we use different libraries such as **ScriptHookVDotNet** or **LemonUI** and we want to improve the functionality of these libraries without changing the source code. **Extension Methods** are static methods defined in a static class that extend the functionality of an existing class. They are defined by using the "this" keyword as the first parameter in the method definition, followed by the type of the class being extended. This allows extension methods to be called as if they were instance methods on the extended class.

You can read more about Extension Methods at [Extension Methods](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/extension-methods)  

To get a better understanding of **Extension Methods** let's go through an example  

## Example of a TeleportToBlip Entity Extension
1. **Create** a new file called **EntityExtensions.cs** in your **Helpers/Extensions** folder  

![image](https://user-images.githubusercontent.com/126190439/223432707-47656046-118d-4828-bf76-925d08e6209b.png)  

2. **Update** the **EntityExtensions.cs** with the following  
**EntityExtensions.cs**
```C#
using System.Linq;
using GTA;
using GTA.Math;

namespace Nuclei.Helpers.ExtensionMethods;

public static class EntityExtensions
{
    /// <summary>
    ///     Teleport to a map blip.
    /// </summary>
    /// <param name="entity">The entity to teleport.</param>
    /// <param name="blipSprite">The blip to teleport to. (e.g. BlipSprite.Waypoint)</param>
    /// <returns>Whether or not the teleport was successful.</returns>
    public static bool TeleportToBlip(this Entity entity, BlipSprite blipSprite)
    {
        var blip = World
            .GetAllBlips()
            .FirstOrDefault(b => b.Sprite == blipSprite);

        if (blip == null) return false;

        var blipPos = blip.Position;
        var zCoords = 0.0f;

        entity.Position = new Vector3(blipPos.X, blipPos.Y, zCoords);
        Script.Wait(200);

        if (entity.IsInWater) return true;

        var antiFreezeCounter = 0;

        while (entity.Position.Z < World.GetGroundHeight(entity.Position) ||
               World.GetGroundHeight(entity.Position) == 0)
        {
            antiFreezeCounter++;
            entity.Position = new Vector3(entity.Position.X, entity.Position.Y, zCoords += 3.0f);

            if (antiFreezeCounter <= 20) continue;
            Script.Yield();
            antiFreezeCounter = 0;
        }

        return true;
    }
}
```
We'll break down how this **Teleport Script** works at a later time and improve on it to better utilize the antiFreezeCounter, for now we'll only care about the extension part.

### Code Breakdown
```C#
public static class EntityExtensions
```
Defines a **Static** class named **EntityExtensions**  

```C#
 public static bool TeleportToBlip(this Entity entity, BlipSprite blipSprite)
```  
Here we use the **static** again, this is needed for creating an extension method as described in the [Extension Methods](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/extension-methods) mentioned earlier, we use the **this** keyword before the parameter to tell that the **class/object** we wish to extend is of type **Entity**  

### Result
In **ScriptHookVDotNet** **Entity** is a **Super-/Parent Class**, and **Sub-/Children classes** derive from this **Entity** for instance the **Vehicle**, **Ped** and **Prop** are all children of **Entity** meaning they share the same functionality +their own extensions, this means that the **TeleportToBlip** method can now be called from **Peds, Vehicles and Props** like so  
**Ped**: _e.g._ ```Game.Player.Character.TeleportToBlip(BlipSprite.Waypoint);```  
**Vehicle**: _e.g._ ```Game.Player.Character.CurrentVehicle.TeleportToBlip(BlipSprite.Waypoint);```  

Replace your **PlayerScript.cs** with the following  
```C#
using System;
using System.Windows.Forms;
using GTA;
using Nuclei.Helpers.ExtensionMethods;
using Nuclei.Services.Player;
using Keys = System.Windows.Forms.Keys;

namespace Nuclei.Scripts.Player;

public class PlayerScript : Script
{
    private readonly PlayerService _playerService = PlayerService.Instance;

    public PlayerScript()
    {
        Tick += OnTick;
        KeyDown += OnKeyDown;
        _playerService.PlayerFixed += OnPlayerFixed;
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

#### Testing
1. **Reload** your mod
2. **Place** a **Waypoint** on your map
3. **Press** **CTRL + T**

Your **Character** should now be moved to the new position.  
  
**Note**: _Later we'll be making a TeleportScript class that can determine whether the **Entity** to teleport is either a **Vehicle** or a **Character** - we will remove the **Teleport** from the **PlayerScript** as **Teleporting** really has nothing to do with the **Player Character** but rather an **Entity** as we want the **Teleport** method to be applicable to all **Entities**_  

## Conclusion
We've created a simple **Teleport Method** (which we'll cover later) using **Extension Methods** - we learned how the **Extension Methods** can improve the functionality of a class from outside the class. We'll cover more about **Extension Methods** later, but for now just know that they can help us improve the functionality of a class without changing the class itself.

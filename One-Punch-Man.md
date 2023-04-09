
## The Service

### The Code
1. In your **IPlayerService.cs** add a new **BindableProperty<bool> IsOnePunchMan**  

**IPlayerService.cs**  
```C#
BindableProperty<bool> IsOnePunchMan { get; }
```  

2. Implement the **BindableProperty** in your **PlayerService.cs**  

**PlayerService.cs**  
```C#
    /// <summary>
    ///     A property that defines whether or not the player is one punch man.
    /// </summary>
    public BindableProperty<bool> IsOnePunchMan { get; } = new();
```

## The Menu

### The Code
1. **Update** your **OnePunchMan() method** with the following  

**PlayerMenu.cs** 
```C#
    private void OnePunchMan()
    {
        var checkBoxOnePunchMan = AddCheckbox(PlayerItemTitles.OnePunchMan, false,
            @checked => { _playerService.IsOnePunchMan.Value = @checked; });
    }
```

## The Script

### The Code
1. Add a **_lastEntityCheck DateTime field**, just below your **PlayerService.Instance field** like so  

```C#
private readonly PlayerService _playerService = PlayerService.Instance;
private DateTime _lastEntityCheck = DateTime.UtcNow;
```  

2. In your **PlayerScript.cs** inside your **ProcessFunctioncs() method** - **Copy** and **Paste** the below  

**PlayerScript.cs**  
```C#
    /// <summary>
    ///     Game changes that need to be processed each frame.
    /// </summary>
    private void ProcessFunctions()
    {
        ProcessInfiniteStamina();
        ProcessInfiniteSpecialAbility();
        ProcessNoiseless();
        ProcessSuperJump();
        ProcessSuperSpeed();
        ProcessOnePunchMan();
    }
```  

3. **Create** the **ProcessOnePunchMan() method** like so  

**PlayerScript.cs**  
```C#
    /// <summary>
    ///     Processes the OnePunchMan feature. When active, hitting an entity with a melee weapon will apply immense force,
    ///     pushing it away.
    /// </summary>
    private void ProcessOnePunchMan()
    {
        if (!_playerService.IsOnePunchMan.Value || !Game.Player.Character.IsInMeleeCombat) return;

        // Check for damaged entities only once every 100 milliseconds
        if ((DateTime.UtcNow - _lastEntityCheck).TotalMilliseconds < 100) return;

        _lastEntityCheck = DateTime.UtcNow;

        var targetedEntity = GetClosestDamagedEntity();

        if (targetedEntity != null) ApplyOnePunchManForce(targetedEntity, 30.0f, 1000.0f);
    }

    /// <summary>
    ///     Gets the closest damaged entity to the player character that is in front of the player and within a certain
    ///     distance.
    /// </summary>
    /// <returns>The closest damaged Entity object, or null if no such entity is found.</returns>
    private Entity GetClosestDamagedEntity()
    {
        var maxDistance = 20.0f;
        return World.GetAllEntities()
            .Where(entity => entity.Position.DistanceTo(Game.Player.Character.Position) <= maxDistance &&
                             IsEntityInFrontOfPlayer(entity))
            .OrderBy(entity => entity.Position.DistanceTo(Game.Player.Character.Position))
            .FirstOrDefault(entity => entity.HasBeenDamagedBy(Game.Player.Character) ||
                                      entity.IsTouching(Game.Player.Character));
    }

    /// <summary>
    ///     Determines if the specified entity is in front of the player character.
    /// </summary>
    /// <param name="entity">The Entity object to check.</param>
    /// <returns>True if the entity is in front of the player character, false otherwise.</returns>
    private bool IsEntityInFrontOfPlayer(Entity entity)
    {
        var playerToEntityDirection = (entity.Position - Game.Player.Character.Position).Normalized;
        var dotProduct = playerToEntityDirection.X * Game.Player.Character.ForwardVector.X +
                         playerToEntityDirection.Y * Game.Player.Character.ForwardVector.Y +
                         playerToEntityDirection.Z * Game.Player.Character.ForwardVector.Z;

        // If dotProduct is greater than 0, the entity is in front of the player
        return dotProduct > 0;
    }

    /// <summary>
    ///     Applies OnePunchMan force to the target entity, pushing it away with immense force.
    /// </summary>
    /// <param name="target">The Entity object to apply the force to.</param>
    /// <param name="forceUpwards">The upward force to apply to the target.</param>
    /// <param name="forceForwards">The forward force to apply to the target.</param>
    private void ApplyOnePunchManForce(Entity target, float forceUpwards, float forceForwards)
    {
        target.ApplyForce(Game.Player.Character.UpVector * forceUpwards);
        target.ApplyForce(Game.Player.Character.ForwardVector * forceForwards);
        target.ClearLastWeaponDamage();
    }
```  

3. **Build**, **Reload**, **Activate One Punch Man** and try **Attacking** a **vehicle** or a **ped**  

### Code Breakdown  
```C#
    private void ProcessOnePunchMan()
    {
        if (!_playerService.IsOnePunchMan.Value || !Game.Player.Character.IsInMeleeCombat) return;

        // Check for damaged entities only once every 100 milliseconds
        if ((DateTime.UtcNow - _lastEntityCheck).TotalMilliseconds < 100) return;

        _lastEntityCheck = DateTime.UtcNow;

        var targetedEntity = GetClosestDamagedEntity();

        if (targetedEntity != null) ApplyOnePunchManForce(targetedEntity, 30.0f, 1000.0f);
    }
```

```C#
if (!_playerService.IsOnePunchMan.Value || !Game.Player.Character.IsInMeleeCombat) return;
```  

First, it checks if the OnePunchMan feature is enabled and if the player character is in melee combat. If either of these conditions is not met, the method returns immediatly. The second condition is important to reduce unecessary calculations when they are not needed.  

```C#
 if ((DateTime.UtcNow - _lastEntityCheck).TotalMilliseconds < 100) return;
```

Checks the time difference between the current time and the _lastEntityCheck timestamp. If the time difference is less than 100 milliseconds, the method returns immediately without proceeding with the rest of the logic.
This is done to avoid performance issues caused by checking for damaged entities too frequently.  

You can learn more about the DateTime here [DateTime](https://learn.microsoft.com/en-us/dotnet/api/system.datetime.-ctor?view=net-7.0)  

```C#
_lastEntityCheck = DateTime.UtcNow;
```

Sets the _lastEntityCheck variable to the current time. This step ensures that the next time the method is called, it checks whether enough time has passed since the last damaged entity check.  

```C#
var targetedEntity = GetClosestDamagedEntity();
```

GetClosestDamagedEntity() is called to find the closest damaged entity in front of the player character.

```C#
if (targetedEntity != null) ApplyOnePunchManForce(targetedEntity, 30.0f, 1000.0f);
```

if a targetedEntity is found, ApplyOnePunch force to that entity.  

```C#
    private Entity GetClosestDamagedEntity()
    {
        var maxDistance = 20.0f;
        return World.GetAllEntities()
            .Where(entity => entity.Position.DistanceTo(Game.Player.Character.Position) <= maxDistance &&
                             IsEntityInFrontOfPlayer(entity))
            .OrderBy(entity => entity.Position.DistanceTo(Game.Player.Character.Position))
            .FirstOrDefault(entity => entity.HasBeenDamagedBy(Game.Player.Character) ||
                                      entity.IsTouching(Game.Player.Character));
    }
```  

Is responsible for finding the closest damaged entity in front of the player character.  

```C#
World.GetAllEntities()
```  

Is a **method** that returns all entities currently rendered in the Game World.  

```C#
.Where(entity => entity.Position.DistanceTo(Game.Player.Character.Position) <= maxDistance && IsEntityInFrontOfPlayer(entity))
```  

The **Where method** is a part of the **LINQ library** it allows for easy filtering of Enumerables.  

You can learn more about **Where** here [Enumerable Where](https://learn.microsoft.com/en-us/dotnet/api/system.linq.enumerable.where?view=net-8.0)  

So the **.Where method** filters the list of entities within a unit distance of 20.0f and that is in front of the player. The **IsEntityInFrontOfPlayer(entity)** method checks if an entity is in front of the player character by calculating the dot product of the direction from the player to the entity and the forward vector of the player character. If the dot product is greater than 0, the entity is considered to be in front of the player character.  

```C#
.OrderBy(entity => entity.Position.DistanceTo(Game.Player.Character.Position))
```  

Sorts the filtered entities by their distance to the player character, placing the closest entity first in the list.  

```C#
.FirstOrDefault(entity => entity.HasBeenDamagedBy(Game.Player.Character) || entity.IsTouching(Game.Player.Character));
```  

Finds the first entity in the sorted list that fulfills the following conditions:
* The entity has been damaged by the player character and is either a vehicle or a prop.
OR
* The entity is touching the player character and is a ped (non-player character).
* The entity is within 10.0 units of distance from the player character.  

If no such entity is found, the method will return null.  

You can see a full list of all available Enumerable methods at [Enumerable](https://learn.microsoft.com/en-us/dotnet/api/system.linq.enumerable?view=net-8.0)  

```C#
    private bool IsEntityInFrontOfPlayer(Entity entity)
    {
        var playerToEntityDirection = (entity.Position - Game.Player.Character.Position).Normalized;
        var dotProduct = playerToEntityDirection.X * Game.Player.Character.ForwardVector.X +
                         playerToEntityDirection.Y * Game.Player.Character.ForwardVector.Y +
                         playerToEntityDirection.Z * Game.Player.Character.ForwardVector.Z;

        // If dotProduct is greater than 0, the entity is in front of the player
        return dotProduct > 0;
    }
```  

Checks if a given entity is in front of the player character. This is done by calculating the dot product between the normalized vector from the player character's position to the entity's position and the player character's forward vector. 

```C#
var playerToEntityDirection = (entity.Position - Game.Player.Character.Position).Normalized
```  

Computes the difference between the entity's position and the player character's position, resulting in a vector pointing from the player character to the entity. This vector is then normalized to have a magnitude of 1.  

```C#
        var dotProduct = playerToEntityDirection.X * Game.Player.Character.ForwardVector.X +
                         playerToEntityDirection.Y * Game.Player.Character.ForwardVector.Y +
                         playerToEntityDirection.Z * Game.Player.Character.ForwardVector.Z;
```

Calculates the dot product by multiplying the corresponding components (X, Y, Z) of the two vectors and summing the results.  

```C#
return dotProduct > 0;
```  

Determine if the entity is in front of the player character based on the dot product, by checking if the dot product is greater than 0. If it is, then the entity is in front of the player character, and the method returns true. If the dot product is less than or equal to 0, the entity is not in front of the player character, and the method returns false.  

The dot product is a mathematical operation that takes two vectors and returns a single number (a scalar). It is a measure of how much two vectors are aligned with each other. In simpler terms, it tells us how similar the directions of the two vectors are.

To better understand the dot product consider the below:

Imagine the player character and the entity as two points on a flat surface.  
Draw a line (a vector) connecting the player character to the entity. This is the direction from the player character to the entity.  
The player character is also facing a certain direction, represented by another vector (the forward vector).  
The dot product between these two vectors measures how much the player character's forward vector aligns with the direction vector to the entity.  
When the dot product is positive, it means that the two vectors point in roughly the same direction, so the entity is in front of the player character.   When the dot product is negative, it means that the two vectors point in opposite directions, so the entity is behind the player character. If the dot product is zero, the two vectors are perpendicular, meaning they form a 90-degree angle, and the entity is neither in front nor behind the player character.  

```C#
    private void ApplyOnePunchManForce(Entity target, float forceUpwards, float forceForwards)
    {
        target.ApplyForce(Game.Player.Character.UpVector * forceUpwards);
        target.ApplyForce(Game.Player.Character.ForwardVector * forceForwards);
        target.ClearLastWeaponDamage();
    }
```  

When all our calculation is done, we call the **ApplyForce method** on the **Entity target** to send it flying when hit.  

Then **clear** our **WeaponDamage** from the **target** so it won't be affected by the **force** before **attacked** again.  

## Conclusion
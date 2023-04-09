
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
1. In your **PlayerScript.cs** inside your **ProcessFunctioncs() method** - **Copy** and **Paste** the below  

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

2. **Create** the **ProcessOnePunchMan() method** like so  

**PlayerScript.cs**  
```C#
    /// <summary>
    ///     Processes OnePunchMan.
    ///     Hit an entity with a melee weapon and it will be pushed away with immense force.
    /// </summary>
    private void ProcessOnePunchMan()
    {
        if (!_playerService.IsOnePunchMan.Value || !Game.Player.Character.IsInMeleeCombat) return;

        var targetedEntity = GetClosestDamagedEntity();

        if (targetedEntity != null) ApplyOnePunchManForce(targetedEntity, 30.0f, 1000.0f);
    }

    /// <summary>
    ///     Gets the closest damaged entity to the player character.
    /// </summary>
    /// <returns>The closest damaged Entity object or null if no such entity is found.</returns>
    private Entity GetClosestDamagedEntity()
    {
        return World.GetAllEntities()
            .OrderBy(entity => entity.Position.DistanceTo(Game.Player.Character.Position))
            .FirstOrDefault(entity => entity.HasBeenDamagedBy(Game.Player.Character));
    }

    /// <summary>
    ///     Applies OnePunchMan force to the target entity.
    /// </summary>
    /// <param name="target">The Entity object to apply the force to.</param>
    /// <param name="forceUpwards">The upward force to apply to the target.</param>
    /// <param name="forceForwards">The forward force to apply to the target.</param>
    private void ApplyOnePunchManForce(Entity target, float forceUpwards, float forceForwards)
    {
        target.ApplyForce(Game.Player.Character.UpVector * forceUpwards);
        target.ApplyForce(Game.Player.Character.ForwardVector * forceForwards);
    }
```  

3. **Build**, **Reload**, **Activate One Punch Man** and try **Attacking** a **vehicle** or a **ped**  

### Code Breakdown  

**ProcessOnePunchMan() method**  
```C#
    /// <summary>
    ///     Processes OnePunchMan.
    ///     Hit an entity with a melee weapon and it will be pushed away with immense force.
    /// </summary>
    private void ProcessOnePunchMan()
    {
        if (!_playerService.IsOnePunchMan.Value || !Game.Player.Character.IsInMeleeCombat) return;

        var targetedEntity = GetClosestDamagedEntity();

        if (targetedEntity != null) ApplyOnePunchManForce(targetedEntity, 30.0f, 1000.0f);
    }
```  

```C#
if (!_playerService.IsOnePunchMan.Value || !Game.Player.Character.IsInMeleeCombat) return;
```  

If the OnePunchMan feature is not enabled or the Player.Character is not in any melee combat - return nothing. The second condition is just as important as the first, as the second condition prevents complex calculations when they're not needed.

```C#
var targetedEntity = GetClosestDamagedEntity();
```  

Gets the closest entity that has been damaged by the player and stores it in the targetEntity variable.  

```C#
if (targetedEntity != null) ApplyOnePunchManForce(targetedEntity, 30.0f, 1000.0f);
```

If the targetedEntity exists, call the ApplyOnePunchManForce() method.  

```C#
    private Entity GetClosestDamagedEntity()
    {
        return World.GetAllEntities()
            .OrderBy(entity => entity.Position.DistanceTo(Game.Player.Character.Position))
            .FirstOrDefault(entity => entity.HasBeenDamagedBy(Game.Player.Character));
    }
```  

Gets all entities currently rendered in the world and order them by the distance to the character position, placing the closest entity first, then it selects the First entity in the list that has been damaged by the character - if none are found returns null.  

```C#
    private void ApplyOnePunchManForce(Entity target, float forceUpwards, float forceForwards)
    {
        target.ApplyForce(Game.Player.Character.UpVector * forceUpwards);
        target.ApplyForce(Game.Player.Character.ForwardVector * forceForwards);
    }
```  

This method applies the One Punch Man force to a target entity, it takes three parameters: the target entity, the upward force, and the forward force.  

## Conclusion
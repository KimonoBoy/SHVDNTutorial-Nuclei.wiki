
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

        var meleeTarget = Game.Player.Character.MeleeTarget;
        var targetedEntity = GetClosestDamagedEntity();

        if (meleeTarget != null && Game.Player.Character.IsTouching(meleeTarget))
        {
            meleeTarget.Kill();
            ApplyOnePunchManForce(meleeTarget, 30.0f, 500.0f);
        }
        else if (targetedEntity != null)
        {
            ApplyOnePunchManForce(targetedEntity, 30.0f, 1000.0f);
        }
    }

    /// <summary>
    ///     Gets the closest damaged entity to the player character that is in front of the player and within a certain
    ///     distance.
    /// </summary>
    /// <returns>The closest damaged Entity object, or null if no such entity is found.</returns>
    private Entity GetClosestDamagedEntity()
    {
        return World.GetAllEntities()
            .Where(IsEntityInFrontOfPlayer)
            .OrderBy(entity => entity.Position.DistanceTo(Game.Player.Character.Position))
            .FirstOrDefault(entity =>
                ((entity.HasBeenDamagedBy(Game.Player.Character) && entity is GTA.Vehicle or Prop) ||
                 (entity.IsTouching(Game.Player.Character) && entity is Ped)) &&
                entity.Position.DistanceTo(Game.Player.Character.Position) <= 10.0f);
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
    }
```  

3. **Build**, **Reload**, **Activate One Punch Man** and try **Attacking** a **vehicle** or a **ped**  

### Code Breakdown  



## Conclusion
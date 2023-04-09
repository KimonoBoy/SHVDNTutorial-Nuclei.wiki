
## The Enum

### The Code
1. In your **Enums/Player Folder** add a new **Enum** named **SuperSpeedHash.cs**  

![image](https://user-images.githubusercontent.com/126190439/230799521-315a8c43-8fe7-40bc-911d-7989ccac294a.png)  

2. Inside your **SuperSpeedHash.cs** add the following  

**SuperSpeedHash.cs**  
```C#
using System.ComponentModel;

namespace Nuclei.Enums.Player;

public enum SuperSpeedHash
{
    [Description("Move at a normal pace.")]
    Normal,

    [Description("Move at a slightly faster pace.")]
    Fast,

    [Description("Move at a much faster pace.")]
    Faster,

    [Description("Move as fast as Sonic the Hedgehog.")]
    Sonic,

    [Description("Move as fast as The Flash himself.")]
    TheFlash
}
```

## The Service

### The Code
1. In your **IPlayerService.cs** add a new **BindableProperty<SuperSpeedHash>**  

**IPlayerService.cs**  
```C#
BindableProperty<SuperSpeedHash> SuperSpeed { get; }
```  

2. In your **PlayerService.cs** implement the new **BindableProperty**  

**PlayerService.cs**  
```C#
    /// <summary>
    ///     A property that can set the super speed hash.
    /// </summary>
    public BindableProperty<SuperSpeedHash> SuperSpeed { get; } = new();
```

## The Menu

### The Code
1. In your **PlayerMenu.cs** replace your **SuperSpeed() method** with the following  

```C#
    private void SuperSpeed()
    {
        var allSuperSpeeds = Enum.GetValues(typeof(SuperSpeedHash)).Cast<SuperSpeedHash>().ToList();

        var listItemSuperSpeed = AddListItem(PlayerItemTitles.SuperSpeed,
            (selected, index) => { _playerService.SuperSpeed.Value = (SuperSpeedHash)index; },
            ListItemEventType.ItemChanged, allSuperSpeeds.Select(s => s.ToPrettyString()).ToArray());
    }
```

## The Script

### The Code
1. In your **PlayerScript.cs** inside your **ProcessFunctions() method**   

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
        ProcessOnePunchMan();
        ProcessSuperSpeed();
    }
```  

2. **Create** the **ProcessSuperSpeed() method** like so  

**PlayerScript.cs**  
```C#
    /// <summary>
    ///     Processes the different SuperSpeeds.
    ///     If the player is not sprinting, the SuperSpeed is disabled.
    ///     If the entityForceMultiplier is 0.0f, the entities the player is touching will not be affected.
    /// </summary>
    private void ProcessSuperSpeed()
    {
        int maxSpeed;
        float entityForceMultiplier;

        Game.Player.SetRunSpeedMultThisFrame(1.49f);

        switch (_playerService.SuperSpeed.Value)
        {
            case SuperSpeedHash.Faster:
                maxSpeed = 30;
                entityForceMultiplier = 0.0f;
                break;
            case SuperSpeedHash.Sonic:
                maxSpeed = 70;
                entityForceMultiplier = 300.0f;
                break;
            case SuperSpeedHash.TheFlash:
                maxSpeed = 120;
                entityForceMultiplier = 1000.0f;
                break;
            default:
                Game.Player.SetRunSpeedMultThisFrame(1.0f); // 1.0f is the default speed.
                return;
        }

        ProcessSuperSpeedTicks(maxSpeed, entityForceMultiplier);
    }

    /// <summary>
    ///     Processes the different SuperSpeeds.
    ///     If the player is not sprinting, the SuperSpeed is disabled.
    ///     If the entityForceMultiplier is 0.0f, the entities the player is touching will not be affected.
    /// </summary>
    /// <param name="maxSpeed">The maximum movement speed.</param>
    /// <param name="entityForceMultiplier">The force of which entities the player is touching will be pushed away.</param>
    private void ProcessSuperSpeedTicks(int maxSpeed, float entityForceMultiplier = 0.0f)
    {
        /*
         * We will rework this code later. We will add a few more functionality, such as WallRunning, FlashTime (SlowMotion when Flash), Improved SuperJump.
         *
         * Should also prevent the player from falling over, and make him collision proof.
         * For now you can activate: RideOnCars and Invincible
         *
         * We'll also add a menu, where the user can select the different values of forces and speeds.
         */

        if (!Game.IsControlPressed(Control.Sprint) || Game.Player.Character.IsJumping) return;

        Game.Player.Character.MaxSpeed = maxSpeed;
        Game.Player.Character.ApplyForce(Game.Player.Character.ForwardVector * maxSpeed);

        // Raycast to find ground position below character (more accurate than using Z coordinate (HeightAboveGround))
        var characterPosition = Game.Player.Character.Position;
        var raycastResult = World.Raycast(characterPosition, characterPosition - new Vector3(0, 0, 50.0f),
            IntersectFlags.Everything);

        if (raycastResult.DidHit)
        {
            // Calculate the distance to the ground
            var distanceToGround = characterPosition.Z - raycastResult.HitPosition.Z;

            // Apply a force proportional to the distance to the ground to keep the character on the ground
            if (distanceToGround >= 0.2f)
                Game.Player.Character.ApplyForce(Game.Player.Character.UpVector *
                                                 (-maxSpeed * (1 + distanceToGround)));
        }

        if (entityForceMultiplier <= 0.0f) return;

        // Gets all entities that are touching the player.
        var touchingEntities = World.GetAllEntities()
            .OrderBy(entity => entity.Position.DistanceTo(Game.Player.Character.Position))
            .Where(entity =>
                entity != Game.Player.Character && entity.IsTouching(Game.Player.Character));

        // Pushes the entities away from the player.
        touchingEntities.ToList().ForEach(entity =>
            entity.ApplyForce(Game.Player.Character.ForwardVector * maxSpeed * entityForceMultiplier));
    }
```

### Code Breakdown
Code breakdown will be added when we've reworked the script and finished it.

## Conclusion

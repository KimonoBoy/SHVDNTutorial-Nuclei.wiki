
## The Service

### The Code
1. In your **IPlayerService.cs** add a new **BindableProperty**  

```C#
BindableProperty<bool> CanSuperJump { get; }
```

2. In your **PlayerService.cs** add the implementation  

```C#
    /// <summary>
    ///     A property that defines whether or not the player can super jump.
    /// </summary>
    public BindableProperty<bool> CanSuperJump { get; } = new();
```

## The Menu

### The Code
1. In your **PlayerMenu.cs** inside your **SuperJump() method** add the following  

```C#
    private void SuperJump()
    {
        var checkBoxSuperJump = AddCheckbox(PlayerItemTitles.SuperJump, false,
            @checked => { _playerService.CanSuperJump.Value = @checked; });
    }
```  

## The Script

### The Code
1. In your **PlayerScript.cs** update your **ProcessFunctions() method** with the following  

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
    }
```  

2. **Create** the **ProcessSuperJump() method** like so  

```C#
    /// <summary>
    ///     Allows the player to jump as high as a building.
    /// </summary>
    private void ProcessSuperJump()
    {
        if (!_playerService.CanSuperJump.Value) return;

        Game.Player.SetSuperJumpThisFrame();
    }
```

### Code Breakdown

## Conclusion
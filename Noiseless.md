
## The Service

### The Code
1. **Update** your **IPlayerService.cs** file with a new **BindableProperty<bool> IsNoiseless { get; }**  

```C#
BindableProperty<bool> IsNoiseless { get; }
```

2. **Update** your **PlayerService.cs** with the implementation of the updated interface  

**PlayerService.cs**  
```C#
    /// <summary>
    ///     A property that defines whether or not the player is noiseless.
    /// </summary>
    public BindableProperty<bool> IsNoiseless { get; } = new();
```

## The Menu

### The Code
1. **Update** your **SetNoiseless() method** in your **PlayerMenu.cs** with the following  

**PlayerMenu.cs**  
```C#
    private void SetNoiseless()
    {
        var checkBoxNoiseless = AddCheckbox(PlayerItemTitles.Noiseless, false,
            @checked => { _playerService.IsNoiseless.Value = @checked; });
    }
```

## The Script

### The Code
1. **Update** your **PlayerScript.cs** inside the **ProcessFunctions method** to the following  

```C#
    /// <summary>
    ///     Game changes that need to be processed each frame.
    /// </summary>
    private void ProcessFunctions()
    {
        ProcessInfiniteStamina();
        ProcessInfiniteSpecialAbility();
        ProcessNoiseless();
    }
```  

2. **Create** the **ProcessNoiseless() method** like so  

```C#
    /// <summary>
    ///     The noise level increases slowly over time. This prevents that.
    /// </summary>
    private void ProcessNoiseless()
    {
        if (!_playerService.IsNoiseless.Value) return;

        Function.Call(Hash.SET_PLAYER_NOISE_MULTIPLIER, Game.Player, 0.0f);
        Function.Call(Hash.SET_PLAYER_SNEAKING_NOISE_MULTIPLIER, Game.Player, 0.0f);
    }
```

### Code Breakdown

### Conclusion
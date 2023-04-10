
## The Service

### The Code
1. In your **IPlayerService.cs** add a **BindableProperty<bool> IsInvisible**  

**IPlayerService.cs**  
```C#
    BindableProperty<bool> IsInvisible { get; }
```

2. In your **PlayerService.cs** implement the interface  

**PlayerService.cs**  
```C#
    /// <summary>
    ///     A property that defines whether or not the player is invisible.
    /// </summary>
    public BindableProperty<bool> IsInvisible { get; } = new();
```

## The Menu

### The Code
1. In your **PlayerMenu.cs** update the **Invisible() method** to the following  

**PlayerMenu.cs**
```C#
    private void Invisible()
    {
        var checkBoxInvisible = AddCheckbox(PlayerItemTitles.Invisible, false,
            @checked => { _playerService.IsInvisible.Value = @checked; });

        _playerService.IsInvisible.ValueChanged += (sender, e) => { checkBoxInvisible.Checked = e.Value; };
    }
```

## The Script

### The Code
1. In your **PlayerScript.cs** update your **SubscribeToEvents() method** to **subscribe** to the new **Invisible state**  

**PlayerScript.cs**
```C#
_playerService.IsInvisible.ValueChanged += OnIsInvisibleChanged;
```  

2. **Create** the **OnInvisibleChanged method** like so  

**PlayerScript.cs**
```C#
    private void OnIsInvisibleChanged(object sender, ValueEventArgs<bool> e)
    {
        Game.Player.Character.IsVisible = !e.Value;
        Game.Player.Character.CanBeTargetted = !e.Value;
        Game.Player.IgnoredByEveryone = e.Value;
    }
```  

3. Remember to update the state through the **UpdateStates() method**  

**PlayerScript.cs**  
```C#
    /// <summary>
    ///     Updates the different states in the service.
    /// </summary>
    private void UpdateStates()
    {
        /*
         * Until we add save & load functionality, we'll just update the states here.
         */

        UpdateInvincible();
        UpdateWantedLevel();
        UpdateInfiniteBreath();
        UpdateRideOnCars();
        UpdateInvisible();
    }
```  

4. **Create** the **UpdateInvisible() method**  

**PlayerScript.cs**  
```C#
    private void UpdateInvisible()
    {
        if (_playerService.IsInvisible.Value == Game.Player.Character.IsVisible)
            _playerService.IsInvisible.Value = !Game.Player.Character.IsVisible;
    }
```

### Code Breakdown
```C#
    private void UpdateInvisible()
    {
        if (_playerService.IsInvisible.Value == Game.Player.Character.IsVisible)
            _playerService.IsInvisible.Value = !Game.Player.Character.IsVisible;
    }
```

This looks a bit different from what we're used to, when updating a state. This is because we want the **Invisible state** to be **true** when the **Game.Player.Character.IsVisible** is **not**. We want the **Invisible state** to be that of the opposite of the **IsVisible state**.

## Conclusion

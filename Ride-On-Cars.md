

## The Service

### The Code
1. **Create** a new **BindableProperty<bool> CanRideOnCars** in your **IPlayerService.cs**  

**IPlayerService.cs**  
```C#
BindableProperty<bool> CanRideOnCars { get; }
```  

2. **Implement** the updated interface in your **PlayerService.cs**  

**PlayerService.cs**  
```C#
    /// <summary>
    ///     A property that defines whether or not the player can ride on cars without falling over.
    /// </summary>
    public BindableProperty<bool> CanRideOnCars { get; } = new();
```

## The Menu

### The Code
1. **Update** your **SetRideOnCars() method** inside your **PlayerMenu.cs** with the following  

```C#
    private void SetRideOnCars()
    {
        var checkBoxRideOnCars = AddCheckbox(PlayerItemTitles.RideOnCars, false,
            @checked => { _playerService.CanRideOnCars.Value = @checked; });
    }
```  

## The Script

### The Code
1. In your **PlayerScript.cs** inside your **SubscribeToEvents() method** - **Subscribe** to the **CanRideOnCars.ValueChanged**  

```C#
    private void SubscribeToEvents()
    {
        Tick += OnTick;
        KeyDown += OnKeyDown;
        _playerService.PlayerFixed += OnPlayerFixed;
        _playerService.IsInvincible.ValueChanged += OnInvincibleChanged;
        _playerService.WantedLevel.ValueChanged += OnWantedLevelChanged;
        _playerService.CashInputRequested += OnCashInputRequested;
        _playerService.HasInfiniteBreath.ValueChanged += OnInfiniteBreathChanged;
        _playerService.CanRideOnCars.ValueChanged += OnCanRideOnCarsChanged;
    }
```  

2. **Create** the **OnCanRideOnCarsChanged method**  

```C#
    private void OnCanRideOnCarsChanged(object sender, ValueEventArgs<bool> e)
    {
        // False means the player won't fall over.
        Game.Player.Character.CanRagdoll = !e.Value;
    }
```

### Code Breakdown


## Conclusion
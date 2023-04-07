We want to allow the **user** to **lock** the **wanted level** and then set the **wanted level** manually through the **Wanted Level List Item** - the **Player's Wanted Level** can't **increase** or **decrease** when **comitting crimes** or trying to **clear wanted level** once **locked**  

## The Service

### The Code
1. In your **IPlayerService.cs** define **two** new **BindableProperties**  

**IPlayerService.cs**  
```C#
    BindableProperty<int> LockedWantedLevel { get; }
    BindableProperty<bool> IsWantedLevelLocked { get; }
```  

2. Implement the updated interface in your **PlayerService.cs**  

**PlayerService.cs**  
```C#
    /// <summary>
    ///     A property that defines whether or not the Wanted Level
    ///     will be locked at its current value.
    /// </summary>
    public BindableProperty<bool> IsWantedLevelLocked { get; } = new();

    /// <summary>
    ///    The Wanted Level to default to when the IsWantedLevelLocked is true.
    /// </summary>
    public BindableProperty<int> LockedWantedLevel { get; } = new();
```  

## The Menu

### The Code
1. In your **PlayerMenu.cs** update the **LockWantedLevel method** to the following  

```C#
    private void LockWantedLevel()
    {
        var checkBoxLockWantedLevel = AddCheckbox(PlayerItemTitles.LockWantedLevel, false,
            @checked => { _playerService.IsWantedLevelLocked.Value = @checked; });
    }
```  

2. Then update your **AdjustWantedLevel method** to the following  

```C#
    private void AdjustWantedLevel()
    {
        var listItemWantedLevel = AddListItem(PlayerItemTitles.WantedLevel,
            (item, index) =>
            {
                _playerService.WantedLevel.Value = item;
                _playerService.LockedWantedLevel.Value = item;
            }, 0, 1, 2, 3, 4, 5);

        _playerService.WantedLevel.ValueChanged += (sender, e) =>
        {
            if (!_playerService.IsWantedLevelLocked.Value)
                listItemWantedLevel.SelectedItem = e.Value;
        };
    }
```  

### Code Breakdown  

## The Script

### The Code
1. In your **PlayerScript.cs** file update the **OnWantedLevelChanged method** to the following  

```C#
    private void OnWantedLevelChanged(object sender, ValueEventArgs<int> e)
    {
        Game.Player.WantedLevel =
            !_playerService.IsWantedLevelLocked.Value ? e.Value : _playerService.LockedWantedLevel.Value;
    }
```

### Code Breakdown

## Conclusion
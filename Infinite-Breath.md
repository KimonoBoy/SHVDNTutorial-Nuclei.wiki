Let's **create** a **simple script** that allows the **Player** to **breath underwater** indefinitely!

## Important Note
If I feel it is necessary or if there are new instructions, I may provide the complete code for each class on occasion. However, going forward, only the necessary code will be provided and not the entire class. For example, if I add a new method to the PlayerService, I will only give the method. The reason for this is that our Wiki is becoming very large, and our code is becoming more complex. It may eventually become too difficult to understand if we include every class each time.  

So this is the new procedure:

* The file to edit is specified at every code piece.  
* If a change happens to a **method/property/field/etc** that specific feature will be provided.  
* Step-by-step instructions will still be provided.  
* If you encounter hiccups, you can always look at the [Source Code](https://github.com/KimonoBoy/SHVDNTutorial-Nuclei) for that specific feature.  

Alright, feel free to continue.  

## Infinite Breath  
The Infinite Breath Script allows the Player to basically breath underwater. We'll be using something called ConfigFlags to change this state.  

### The Service

### The Code
1. In your **IPlayerService.cs** add a new **BindableProperty<bool> HasInfiniteBreath**  

**IPlayerService.cs**  
```C#
BindableProperty<bool> HasInfiniteBreath { get; }
```  

2. In your **PlayerService.cs** implement the updated **IPlayerService Interface**  

**PlayerService.cs**  
```C#
    /// <summary>
    ///     A property that defines whether or not the player has infinite underwater breath.
    /// </summary>
    public BindableProperty<bool> HasInfiniteBreath { get; } = new();
```  

### The Menu

### The Code
1. In your **PlayerMenu.cs** inside your **SetInfiniteBreath() method** set the **action** to **change** the **Value** of your newly defined **HasInfiniteBreath Property**  

**PlayerMenu.cs** 
```C#
    private void SetInfiniteBreath()
    {
        var checkBoxInfiniteBreath = AddCheckbox(PlayerItemTitles.InfiniteBreath, false,
            @checked => { _playerService.HasInfiniteBreath.Value = @checked; });
    }
```  

### The Script

### The Code
1. In your **PlayerScript.cs** inside your **SubScribeToEvents() method** - **Subscribe** to the **HasInfiniteBreath.ValueChanged event**  

```C#
_playerService.HasInfiniteBreath.ValueChanged += OnInfiniteBreathChanged;
```  

2. **Create** the **OnInfiniteBreathChanged method**  

```C#
    private void OnInfiniteBreathChanged(object sender, ValueEventArgs<bool> e)
    {
        /*
         * PED_CONFIG_FLAG 3 is "DrownsInWater" thus setting it to false.
         *
         * False: Can't drown in water. (InfiniteBreath)
         * True: Can drown in water. (!InfiniteBreath)  
         */
        Game.Player.Character.SetConfigFlag(3, !e.Value);
    }
```  

3. **Build**, **Reload**, **Activate Infinite Breath** and try drowning yourself - your breath meter should stay static.  

### Code Breakdown
```C#
Game.Player.Character.SetConfigFlag(3, !e.Value);
```  

A config-flag is like a **state** of a **player** - **IsInAir**, **IsUnderwater**, **InVehicle**, etc. These **flags** are associated with a **flagId** which is the one we reference in our **method** above as **3**.  

We want to set that **flagId** to the **opposite** of the **checked state** from our **checkbox**, because **Infinite Breath** would be the opposite of **DrownsInWater**  

Out there are some heroes, who dedicate their time to find these different **flagIds** - here are a few different lists of which you can see the **flagId** and its associated **config flag**  

[Ped Config Flags](https://nativedb.dotindustries.dev/natives/0x1913FE4CBF41C463?search=Config)  
[Ped Config Flags](https://docs.altv.mp/gta/articles/ped/flags.html)  
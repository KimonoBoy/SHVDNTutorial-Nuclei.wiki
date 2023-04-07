This topic might seem hard to grasp, but once you've created a few scripts using Native Functions, you'll find that the hardest part is actually finding the **Native** you need.  

The **Function.Call method** in **ScriptHookVDotNet** is used to call **Native GTA V functions** from your **.NET script**. It serves as an **interface** between the **native game functions** and your **custom script**, allowing you to manipulate various aspects of the game world, characters, vehicles, and more.

To use the Function.Call method, you need to pass in a GTA.Native.Hash enumeration value representing the native function's hash, followed by any required arguments. The Hash enumeration contains all available native functions, which are identified by their hash values.  

The **Function.Call(Hash.RESET_PLAYER_STAMINA, Game.Player);** is one such **Function** - in fact, all the **Classes** we've called through our **ScriptHookVDotNet library** is actually just a **Native Call** behind the scenes - take **Game.Player.WantedLevel** for instance  

```C#
    public int WantedLevel
    {
      get => Function.Call<int>(Hash.GET_PLAYER_WANTED_LEVEL, (InputArgument) this.Handle);
      set
      {
        Function.Call(Hash.SET_PLAYER_WANTED_LEVEL, (InputArgument) this.Handle, (InputArgument) value, (InputArgument) false);
        Function.Call(Hash.SET_PLAYER_WANTED_LEVEL_NOW, (InputArgument) this.Handle, (InputArgument) false);
      }
    }
```  

## Note
The definition for the code is present in the source code. While ScriptHookVDotNet provides several pre-built features to conveniently modify common functionalities, it doesn't encompass all possible ways to alter the game's state. Essentially, it covers more than just the basics, but you may still need to resort to the Native Database and utilize Function.Call, as you will come to realize.

## How to use Function.Call
Function.Call is a method provided by the ScriptHookVDotNet library that allows developers to call functions that are defined in the game's native code.

To use Function.Call, you need to know the hash of the function you want to call and the parameters it requires. You can find this information at [Native Reference](https://nativedb.dotindustries.dev/natives)  

The first parameter of Function.Call is always the hash of the function you want to call, followed by the parameters required by the function.

The parameters you pass to Function.Call must match the types expected by the function you are calling. If you pass the wrong type, an exception will be thrown.

If the function you are calling returns a value, you can capture it by assigning the result of Function.Call to a variable.  

Consider the following **Native Reference**  

```C#
void SET_​TIME_​SCALE(float timeScale)
```  

To use it in **ScriptHookVDotNet** we would call it with the following

```C#
Function.Call(Hash.SET_TIME_SCALE, 0.5f);
```  

In this example, we are calling the SET_TIME_SCALE function and passing a float value of 0.5 as its parameter. This function controls the speed of the game's clock, so calling it with a value of 0.5 will slow down time by half.  

Here is a an example with a return type  

```C#
Blip ADD_​BLIP_​FOR_​COORD(float x, float y, float z)
```  

We would make a Function.Call that would look like the following  

```C#
Blip blip = Function.Call<Blip>(Hash.ADD_BLIP_FOR_COORD, 0f, 0f, 0f);
```  

We are calling the ADD_BLIP_FOR_COORD function and passing three float values that represent the X, Y, and Z coordinates of the blip. This function returns a Blip object, which we capture by specifying its type in the angle brackets after the function name **<Blip>**.

Once we have the Blip object, we can set its properties and use it to display a marker on the game's map.  

### Referencing the Pointer
A pointer is a variable that stores the memory address of another variable. In other words, a pointer "points" to a specific memory location where a value is stored.

Pointers are used to reference and manipulate data structures dynamically at runtime. By using pointers, you can pass references to data structures to functions or manipulate data structures directly in memory. This can provide a more efficient and flexible way of working with data than using static variables or arrays.

Pointers can also be used to implement dynamic memory allocation, which allows you to allocate and free memory at runtime as needed. This can be particularly useful when working with data structures that have variable sizes or when you don't know how much memory you will need until runtime.

However, pointers can be complex to work with and require careful handling to avoid memory leaks, null pointer errors, and other issues. As a result, it's important to have a solid understanding of memory management and pointer usage when working with them in C or C++.  

Pointers are specified with an asterix (*) next to the type.

With the above in mind, pointers can still be necessary, we should stray away from them when possible, but they can be required, for instance, consider the below Native Function  

```C#
BOOL GET_​ENTITY_​PROOFS(Entity entity, BOOL* bulletProof, BOOL* fireProof, BOOL* explosionProof, BOOL* collisionProof, BOOL* meleeProof,BOOL* steamProof, BOOL* smokeProof, BOOL* waterProof)
```

Let's say we want to get the **boolean value** of each of these **proofs** provided, we can make a **pointer reference** with the **& operator** in **C#**, but this needs to be placed inside an **unsafe-block**  

Consider the below  

```C#
    private void OnKeyDown(object sender, KeyEventArgs e)
    {
        if (e.KeyCode == Keys.T && e.Control)
            Game.Player.Character.TeleportToBlip(BlipSprite.Waypoint);

        if (e.KeyCode == Keys.NumPad4)
            Function.Call(Hash.SET_ENTITY_PROOFS, Game.Player.Character, false, true, true, true, true, true, true,
                true);

        if (e.KeyCode == Keys.NumPad5)
        {
            bool isAnyProofActive;
            bool bulletProof;
            bool fireProof;
            bool explosionProof;
            bool collisionProof;
            bool meleeProof;
            bool steamProof;
            bool smokeProof;
            bool drownProof;
            unsafe
            {
                isAnyProofActive = Function.Call<bool>(Hash.GET_ENTITY_PROOFS, Game.Player.Character, &bulletProof,
                    &fireProof, &explosionProof, &collisionProof, &meleeProof, &steamProof, &smokeProof,
                    &drownProof);
            }

            Notification.Show($"isAnyProofActive: {isAnyProofActive}");
            Notification.Show($"isBulletProof: {bulletProof}");
        }
    }
```  

![image](https://user-images.githubusercontent.com/126190439/230600060-6155e488-4ee8-4814-a5c6-eb13470ceab3.png)  

Meaning that the following code  

```C#
isAnyProofActive = Function.Call<bool>(Hash.GET_ENTITY_PROOFS, Game.Player.Character, &bulletProof,
                    &fireProof, &explosionProof, &collisionProof, &meleeProof, &steamProof, &smokeProof,
                    &drownProof);
```  

returns **true** if **one** of the **proofs** are set - but the pointer can be used to be more specific as to which **proof** is active.

To Summarize: We can have multiple **return values** by using the **pointer reference**, which can be useful to further control the flow of our software - keep in mind that only **Native Functions** that specifically uses the **asterix pointer operator (*)** can be **pointer-referenced**!  

### Unsafe Error
You might see the following error message:  
**Error CS0227 Unsafe code may only appear if compiling with /unsafe**  

To fix this follow the procedure below  

1. Enter your **Project Properties** - **Right-Click** your **Project**  

2. **Select** the **Properties**  

![image](https://user-images.githubusercontent.com/126190439/230601083-fe27ed70-093d-4c1e-8c4c-c963823c3911.png)  

3. In the **Properties Panel** - Go to **Build** and **Check** the **Allow unsafe code**  

![image](https://user-images.githubusercontent.com/126190439/230601183-1da5d336-b708-4f52-a5ca-ec652322b1cf.png)  

**Note**: You might also need to check it for the **release version** by selecting it in the **Configuration Dropdown** at the top. 

4. **Save** and **Build** and your code should now compile succesfully.  

## Infinite Special Ability using Function.Call
We can add another straightforward script to our menu called the InfiniteSpecialAbility Script. Its purpose is to refill the Player's Special Ability Meter when it reaches a specific value. Even though the ScriptHookVDotNet Library offers user-friendly resources for accomplishing this task, we will employ Native Calls instead.  

### Note
The code provided this far was only meant for educational purpose and to test some **Native Functions** - you should not update your code with any of the above!

### The Service  

### The Code
1. **Add** a new **BindableProperty<bool>** **HasInfiniteSpecialAbility** - You can **Copy** and **Paste** the below **code** to your **IPlayerService.cs**  

**IPlayerService.cs**
```C#
using System;
using Nuclei.Helpers.Utilities;

namespace Nuclei.Services.Player;

public interface IPlayerService
{
    BindableProperty<bool> IsInvincible { get; }
    BindableProperty<bool> HasInfiniteSpecialAbility { get; }
    BindableProperty<bool> HasInfiniteStamina { get; }
    BindableProperty<int> WantedLevel { get; }

    event EventHandler PlayerFixed;
    void FixPlayer();

    event EventHandler CashInputRequested;
    void RequestCashInput();
}
```  

2. **Update** your **PlayerService.cs** to reflect these new changes - **Copy** and **Paste** the below **Code** to your **PlayerService.cs**  

**PlayerService.cs**  
```C#
using System;
using Nuclei.Helpers.Utilities;

namespace Nuclei.Services.Player;

/// <summary>
///     This class represents the PlayerService and serves as a layer between the PlayerMenu and the PlayerScript.
///     The primary responsibility of this class is state management.
/// </summary>
public class PlayerService : IPlayerService
{
    /// <summary>
    ///     A singleton instance of the PlayerService class.
    /// </summary>
    public static readonly PlayerService Instance = new();

    /// <summary>
    ///     A property that defines whether or not the player has infinite special ability.
    /// </summary>
    public BindableProperty<bool> HasInfiniteSpecialAbility { get; } = new();

    /// <summary>
    ///     A property that defines whether or not the player has infinite stamina.
    /// </summary>
    public BindableProperty<bool> HasInfiniteStamina { get; } = new();

    /// <summary>
    ///     A property that determines whether the player is invincible or not.
    /// </summary>
    public BindableProperty<bool> IsInvincible { get; } = new();

    /// <summary>
    ///     A property that represents the wanted level of the player.
    /// </summary>
    public BindableProperty<int> WantedLevel { get; } = new();

    /// <summary>
    ///     An event that is invoked when the player is fixed.
    /// </summary>
    public event EventHandler PlayerFixed;

    /// <summary>
    ///     A method that invokes the `PlayerFixed` event.
    /// </summary>
    public void FixPlayer()
    {
        PlayerFixed?.Invoke(this, EventArgs.Empty);
    }

    /// <summary>
    ///     An event that is invoked when the RequestCashInput is called.
    /// </summary>
    public event EventHandler CashInputRequested;

    /// <summary>
    ///     A method that invokes the `CashInputRequested` event.
    /// </summary>
    public void RequestCashInput()
    {
        CashInputRequested?.Invoke(this, EventArgs.Empty);
    }
}
```  

### The Menu

### The Code
1. **Update** your **SetInfiniteSpecialAbility() method** in your **PlayerMenu.cs** to the following  

**PlayerMenu.cs**  
```C#
    private void SetInfiniteSpecialAbility()
    {
        var checkBoxInfiniteSpecialAbility = AddCheckbox(PlayerItemTitles.InfiniteSpecialAbility, false,
            @checked => { _playerService.HasInfiniteSpecialAbility.Value = @checked; });
    }
```  

### The Script

### The Code
1. **Update** your **ProcessFunctions() method** in your **PlayerScript.cs** with the following  

**PlayerScript.cs**  
```C#
    /// <summary>
    ///     Game changes that need to be processed each frame.
    /// </summary>
    private void ProcessFunctions()
    {
        ProcessInfiniteStamina();
        ProcessInfiniteSpecialAbility();
    }

```  

2. **Add** the **ProcessInfiniteSpecialAbility() method** to your **PlayerScript.cs** file with the following content  

```C#
    /// <summary>
    ///     Restores Special Ability Meter to full.
    /// </summary>
    private void ProcessInfiniteSpecialAbility()
    {
        if (!_playerService.HasInfiniteSpecialAbility.Value) return;
        var isAbilityMeterFull = Function.Call<bool>(Hash.IS_SPECIAL_ABILITY_METER_FULL, Game.Player);

        if (isAbilityMeterFull) return;

        Function.Call(Hash.SPECIAL_ABILITY_FILL_METER, Game.Player, true);
    }
```  

3. **Build**, **Reload**, **Check** the **Infinite Special Ability Checkbox** and **Activate** your **Special Ability** you should see it **refill** every frame.  

### Code Breakdown
```C#
if (!_playerService.HasInfiniteSpecialAbility.Value) return;
```

If the **HasInfiniteSpecialAbility** is **not true** do nothing.

```C#
var isAbilityMeterFull = Function.Call<bool>(Hash.IS_SPECIAL_ABILITY_METER_FULL, Game.Player);
```  

Creates a **variable** that **stores** the **state** of the **IS_SPECIAL_ABILITY_METER_FULL** which is a **Native Hash** - this **Hash** is of type **bool** and checks whether the **Player's Ability Meter** is currently **full** or **not**.  

The **<bool>** is the **return type** of the **hash** so the **isAbilityMeterFull** is of type **bool**  

```C#
if (isAbilityMeterFull) return;
```

If the meter is currently filled, do nothing.  

```C#
Function.Call(Hash.SPECIAL_ABILITY_FILL_METER, Game.Player, true);
```  

This **Function.Call** fills the meter back up with the **SPECIAL_ABILITY_FILL_METER Hash**  

## List of all Natives
You can find all **Natives** at [GTA5 Native Reference](https://nativedb.dotindustries.dev/natives/), this list is constantly updated as new **Natives** are found.  
In this section we'll **create** the **script** and the **service event** associated with the **Set Cash Item** in our **Player Menu**  

## The Code
(Will be updated soon, for clearer process)  

1. **Copy** and **Paste** the below **code** to your **IPlayerService.cs Interface**  

**IPlayerService.cs**  
```C#
using System;
using Nuclei.Helpers.Utilities;

namespace Nuclei.Services.Player;

public interface IPlayerService
{
    BindableProperty<bool> IsInvincible { get; }
    BindableProperty<int> WantedLevel { get; }

    event EventHandler PlayerFixed;
    void FixPlayer();

    event EventHandler CashInputRequested;
    void RequestCashInput();
}
```  

2. Now **Visual Studio** will complain inside your **PlayerService.cs** that you didn't **implement** the **interface** properly  

![image](https://user-images.githubusercontent.com/126190439/229614258-8c94b5ac-f5af-422b-97ec-909ed1ffa085.png)  

3. **Put** your **cursor** on the **word** with the **red squiggly line**  
4. **Press** the following **CTRL + .**  
5. In the pop-up that appears select **Implement Interface**  
  
![image](https://user-images.githubusercontent.com/126190439/229614569-44be5d3f-eac0-428c-abd1-d3d58d5da8cf.png)  

The **event** and the **method** from your **IPlayerService.cs** should now be implemented in your **PlayerService.cs**  

![image](https://user-images.githubusercontent.com/126190439/229615400-0c40a297-a39c-495f-8711-ece917b8a42c.png)  

6. **Invoke** the **event** inside the **RequestCashInput() method** with an **empty argument** like so (just like we did FixPlayer)  

```C#
    public void RequestCashInput()
    {
        CashInputRequested?.Invoke(this, EventArgs.Empty);
    }
```

7. In your **PlayerMenu.cs class** inside the **SetCash() method** call the **RequestCashInput()** from the **PlayerService** like so  

```C#
    private void SetCash()
    {
        var itemAddCash = AddItem(PlayerItemTitles.SetCash, () => { _playerService.RequestCashInput(); });
    }
```  

8. In your **PlayerScript.cs** you must **subscribe** to the **CashInputRequested event** like so  

```C#
    public PlayerScript()
    {
        Tick += OnTick;
        KeyDown += OnKeyDown;
        _playerService.PlayerFixed += OnPlayerFixed;
        _playerService.IsInvincible.ValueChanged += OnInvincibleChanged;
        _playerService.WantedLevel.ValueChanged += OnWantedLevelChanged;
        _playerService.CashInputRequested += OnCashInputRequested;
    }
```  

9. The **OnCashInputRequested method** looks like the following  

```C#
    private void OnCashInputRequested(object sender, EventArgs e)
    {
        RequestCashInput();
    }
```  

10. The **RequestCashInput() method** is defined like this  

```C#
    /// <summary>
    ///    Requests a UserInput Window for setting Player Money.
    /// </summary>
    private static void RequestCashInput()
    {
         var maxLength = 12;
         var cashInput = Game.GetUserInput(WindowTitle.EnterMessage20, "", 20);
         if (cashInput.Length > maxLength)
             cashInput = cashInput.Substring(0, maxLength);

         var cashInputAsULong = ulong.TryParse(cashInput, out var result);

         if (cashInputAsULong)
             Game.Player.Money = result > int.MaxValue ? int.MaxValue : (int)result;
    }
```  

11. **Build** and **Reload** and **activate** the **Set Cash item**  

![image](https://user-images.githubusercontent.com/126190439/229618287-678c409a-5e68-4d09-a005-dc5975f9082f.png)  

![image](https://user-images.githubusercontent.com/126190439/229618334-fd81d81c-8b71-4208-add6-5203b2f1cbf9.png)  

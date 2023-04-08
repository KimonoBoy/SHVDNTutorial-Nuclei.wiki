LINQ (Language-Integrated Query) is a feature of the C# programming language that makes it easy to ask questions about data. It allows you to query data from different sources such as collections (lists or arrays), databases, XML documents, and more. You can use LINQ to perform various operations on this data, such as filtering, sorting, grouping, and projecting.

LINQ expressions are written in C# code and provide a way to express queries using a fluent and declarative syntax. This syntax is easy to read and understand because it focuses on what data should be retrieved, rather than how it should be retrieved. With LINQ, you can chain together different operations to build complex queries that are concise and readable.

Loops, on the other hand, are used to iterate over collections of data and perform a specific action for each element in the collection. For example, you might use a loop to add up all the numbers in an array or find the largest number in a list. Loops are simple and straightforward, but they can be limited when you need to perform more complex operations on data.

The advantages of using LINQ over loops are that it allows you to write code that is easier to read and maintain, especially when dealing with complex data queries. LINQ queries are also usually more concise than equivalent loop-based code, making them faster to write and debug. However, loops are still useful when you need to perform simple tasks or when you need to iterate over data in a specific order.

One of the main advantages of LINQ expressions over loops is their ability to improve code readability and reduce the amount of boilerplate code needed to perform complex operations on data. For example, consider the following loop that sums up the even numbers in an array:  

```C#
int[] numbers = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
int sum = 0;
for (int i = 0; i < numbers.Length; i++)
{
    if (numbers[i] % 2 == 0)
    {
        sum += numbers[i];
    }
}
Notification.Show(sum.ToString());
```  

![image](https://user-images.githubusercontent.com/126190439/230715885-976ae528-b437-4d9b-95d8-9533d6ebc7d4.png)  

Using a LINQ expression, we can accomplish the same task with much less code:  

```C#
int[] numbers = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
int sum = numbers.Where(n => n % 2 == 0).Sum();
Notification.Show(sum.ToString());
```

![image](https://user-images.githubusercontent.com/126190439/230715906-2edd256e-2f10-40dc-ad9c-54db3c4f0ef6.png)  

You can learn more about LINQ-Expressions here [LINQ](https://learn.microsoft.com/en-us/dotnet/csharp/linq/)  

# Add Cash by CashHash with LINQ
We'll use a few different LINQ-Expressions in this section, to iterate over an **Enum Array** convert it to a List and perform queries on this List.  

## The Service

### The Code
1. **Update** your **IPlayerService.cs Interface** with the following  

**IPlayerService.cs**  
```C#
    event EventHandler<CashHash> AddCashRequested;
    void RequestCashResult(CashHash cashHash);
```  

2. **Implement** the interface in the **PlayerService.cs**  

**PlayerService.cs**  
```C#
    /// <summary>
    ///     An event that is invoked when the RequestCashResult is called.
    /// </summary>
    public event EventHandler<CashHash> AddCashRequested;

    /// <summary>
    ///     A method that invokes the `ÀddCashRequested` event.
    /// </summary>
    /// <param name="cashHash">The hash to get the Cash Amount from.</param>
    public void RequestCashResult(CashHash cashHash)
    {
        AddCashRequested?.Invoke(this, cashHash);
    }
```  

### Code Breakdown

## Updating our MenuBase to be more Generic
We want our **AddCash** to be called when the **ListItem** is **activated** rather than when the **ValueChanged** - so we'll have to **update** a few things so that we can **select** between these **two** types of **events** when calling the **method**  

### ListItemEventTypes Enum
1. In your **Enums/UI Folder** create a new **Enum** called **ListItemEventType.cs** and **update** it with the following **code**  

**ListItemEventType.cs**  
```C#
namespace Nuclei.Enums.UI;

public enum ListItemEventType
{
    Activated,
    ValueChanged,
}
```  

### Update the MenuBase and Menu

### The Code
1. Locate your **AddListItem methods** and **Replace** them with the following **code**  

**MenuBase.cs**
```C#
    /// <summary>
    ///     Adds a new list item to the menu with a given title, description, action, event type, and items.
    /// </summary>
    /// <typeparam name="T">The object type of the values.</typeparam>
    /// <param name="title">The 'title' of the item.</param>
    /// <param name="description">The description when the item is selected (optional).</param>
    /// <param name="action">The action to perform when the event type is triggered (optional).</param>
    /// <param name="eventType">The event type that triggers the action (default is ItemChanged).</param>
    /// <param name="items">The items array.</param>
    /// <returns>The list item.</returns>
    protected NativeListItem<T> AddListItem<T>(string title, string description = "",
        Action<T, int> action = null,
        ListItemEventType eventType = ListItemEventType.ItemChanged, params T[] items)
    {
        var item = new NativeListItem<T>(title, description, items);

        if (eventType == ListItemEventType.ItemChanged)
            item.ItemChanged += (sender, args) => { action?.Invoke(item.SelectedItem, item.SelectedIndex); };
        else if (eventType == ListItemEventType.Activated)
            item.Activated += (sender, args) => { action?.Invoke(item.SelectedItem, item.SelectedIndex); };

        Add(item);
        return item;
    }

    /// <summary>
    ///     Adds a new list item to the menu with a given enum, action, event type, and items.
    /// </summary>
    /// <typeparam name="T">The object type of the values.</typeparam>
    /// <param name="enum">The enum to get the Title and the Description from.</param>
    /// <param name="action">The action to perform when the event type is triggered (optional).</param>
    /// <param name="eventType">The event type that triggers the action (default is ItemChanged).</param>
    /// <param name="items">The items array.</param>
    /// <returns>The list item.</returns>
    protected NativeListItem<T> AddListItem<T>(Enum @enum, Action<T, int> action = null,
        ListItemEventType eventType = ListItemEventType.ItemChanged, params T[] items)
    {
        return AddListItem(@enum.ToPrettyString(), @enum.GetDescription(), action, eventType, items);
    }
```  

2. **Update** the different **ListItems** in the **PlayerMenu.cs** to reflect these changes  
  * **Update** the **AdjustWantedLevel() method**  

**PlayerMenu.cs**  
```C#
    private void AdjustWantedLevel()
    {
        var listItemWantedLevel = AddListItem(PlayerItemTitles.WantedLevel,
            (item, index) =>
            {
                _playerService.WantedLevel.Value = item;
                _playerService.LockedWantedLevel.Value = item;
            }, ListItemEventType.ItemChanged, 0, 1, 2, 3, 4, 5);

        _playerService.WantedLevel.ValueChanged += (sender, e) =>
        {
            if (!_playerService.IsWantedLevelLocked.Value)
                listItemWantedLevel.SelectedItem = e.Value;
        };
    }
```  
  * **Update** the **AddCash() method**  

**PlayerMenu.cs**  
```C#
    private void AddCash()
    {
        var allCashHash = Enum.GetValues(typeof(CashHash)).Cast<CashHash>().ToList();

        var listItemAddCash = AddListItem(PlayerItemTitles.AddCash,
            (selected, index) => { _playerService.RequestCashResult((CashHash)index); }, ListItemEventType.Activated,
            allCashHash.Select(c => c.GetDescription()).ToArray());
    }
```  

  * **Update** the **SetSuperSpeed() method**  

**PlayerMenu.cs**  
```C#
    private void SuperSpeed()
    {
        // Will be updated later to use enums instead.
        var listItemSuperSpeed = AddListItem(PlayerItemTitles.SuperSpeed, (selected, index) => { },
            ListItemEventType.ItemChanged, "Normal", "Fast",
            "Faster", "Sonic", "The Flash");
    }
```

### Code Breakdown

## The CashHash Enum

## The Code
1. In your **Enums Folder** create a new **Folder** named **Player** - this folder contains all **Player Related Enums**  

2. In your **Enums/Player Folder** create a new **Enum** called **CashHash.cs** 

![image](https://user-images.githubusercontent.com/126190439/230719852-a570c9cb-f739-423a-9102-5b38e2593fd9.png)  

3. **Copy** and **Paste** the below **code** to the **CashHash.cs**  

**CashHash.cs** 
```C#
using System.ComponentModel;

namespace Nuclei.Enums.Player;

public enum CashHash
{
    [Description("$10.000")] TenThousand,
    [Description("$100.000")] HundredThousand,
    [Description("$1.000.000")] OneMillion,
    [Description("$10.000.000")] TenMillion,
    [Description("$100.000.000")] OneHundredMillion,
    [Description("$1.000.000.000")] OneBillion
}
```

## The Script

### The Code
1. In your **PlayerScript.cs** update your **SubscribeToEvents() method** with the following content  

**PlayerScript.cs**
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
        _playerService.AddCashRequested += OnAddCashRequested;
    }
```  

2. **Create** the **OnAddCashRequested method**  

**PlayerScript.cs**  
```C#
    private void OnAddCashRequested(object sender, CashHash cashHash)
    {
        AddCash(cashHash);
    }
```  

3. **Create** the **AddCash(CashHash cashHash) method** like so  

**PlayerScript.cs**  
```C#
    /// <summary>
    ///     Adds the CashHash value to the player's current money amount.
    /// </summary>
    /// <param name="cashHash">The cashHash.</param>
    private static void AddCash(CashHash cashHash)
    {
        var descriptionToInt = new string(cashHash.GetDescription().Where(char.IsDigit).ToArray());

        var parseSuccess = int.TryParse(descriptionToInt, out var result);

        if (!parseSuccess)
            return;

        var newMoney = (long)Game.Player.Money + result;

        if (newMoney > int.MaxValue)
            Game.Player.Money = int.MaxValue;
        else
            Game.Player.Money = (int)newMoney;
    }
```

### Code Breakdown

## Conclusion
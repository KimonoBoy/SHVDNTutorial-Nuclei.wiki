We have completed the initial setup process of our menus, organized the different layers and file structure of our code. While we plan to delve deeper into the concepts we've learned so far, it's important that we think ahead and ensure the stability of our code before continuing on our development journey. It's worth keeping in mind that there are various factors that can cause errors in any application, with end-users being a primary reason. End-users may attempt actions that we never thought possible, not out of curiosity but due to different levels of familiarity with the system. In addition, we need to consider that end-users may have different computer systems with varying speeds, and as developers, we must account for these differences.  

## Note
This is undoubtedly one of the most challenging topics to comprehend. Don't worry if you find it difficult to understand, or if you're unsure about when to throw and catch exceptions. From here on, we will consistently apply these concepts to enhance the user experience. If you're not yet ready to delve into the intricacies of exception handling, feel free to simply copy the code and set aside the understanding of the underlying principles for now.

## Handling Exceptions
In programming, an exception is an unexpected event that disrupts the normal flow of a program. Exceptions can occur for various reasons, such as input errors, hardware failures, network issues, and programming errors.

Exception handling is the process of detecting, catching, and responding to exceptions in a program. When an exception occurs, the program execution is stopped, and the exception is propagated up the call stack until it is caught by an exception handler. The exception handler can then take appropriate actions, such as logging the error, retrying the operation, or displaying an error message to the user.

Exception handling is important for several reasons. First, it helps to ensure the stability and reliability of a program by preventing it from crashing when unexpected errors occur. Second, it makes it easier to debug and maintain a program by providing information about the cause of the error. Finally, it allows for graceful error recovery and better user experience by providing meaningful feedback to users when errors occur.

### The ExceptionService
Let's **create** a **basic error handling service**, that **allows** our other **classes** to **subscribe** to an **event** that **receives notifications** when an **error occurs**, using a **method** that can **trigger** the **event** and **pass** the **error message** to the **subscribers**  

#### The Code

1. In your **Services Folder** create a new folder called **Exception**  

2. In your **Exception Folder** create a new file called **ExceptionService.cs**  

![image](https://user-images.githubusercontent.com/126190439/229311535-1bae06fc-564e-4a4b-827c-404362365b2c.png)  

3. **Copy** and **Paste** the below code to your newly created **ExceptionService.cs**  

**ExceptionService.cs**
```C#
using System;

namespace Nuclei.Services.Exception;
public class ExceptionService
{
    public static readonly ExceptionService Instance = new();

    public event EventHandler<string> ErrorOccurred;

    public void RaiseError(string errorMessage)
    {
        ErrorOccurred?.Invoke(this, errorMessage);
    }
}
``` 

#### Code Breakdown
Will be updated later  

### The MenuBase
In our current implementation, the MenuBase class serves as a base class for creating menus and providing common functionality to handle menu items and events. In this case, it makes sense for the MenuBase class to be responsible for handling the UI-related aspects, like creating menu items, handling events, and invoking actions.

However, it is important to ensure that the class does not become too bloated with responsibilities that are not directly related to menu handling. In our case, the ExceptionService is being used to handle errors raised by menu actions, and this is an acceptable level of responsibility for the MenuBase class.

While we can **abstract** our responsibility of each **class** even more (which we might do), as long as it makes sense for the piece of software we're developing, keep it simple - don't try to overcomplicate things.  

#### The Code
1. **Copy** and **Paste** the below code to your **MenuBase.cs** file  

**MenuBase.cs**  
```C#
using System;
using System.Drawing;
using System.Linq;
using System.Windows.Forms;
using GTA;
using GTA.UI;
using LemonUI;
using LemonUI.Menus;
using Nuclei.Helpers.ExtensionMethods;
using Nuclei.Services.Exception;
using Nuclei.UI.Items;
using Font = GTA.UI.Font;

namespace Nuclei.UI.Menus.Abstracts;

public abstract class MenuBase : NativeMenu
{
    /// <summary>
    ///    Whether the user is navigating up (true) or down (false).
    /// </summary>
    private bool _isMovingUp;

    /// <summary>
    ///     The pool of menus.
    /// </summary>
    public static ObjectPool Pool = new();

    /// <summary>
    ///     The latest active menu. This is used to determine which menu to return to when closing a menu.
    /// </summary>
    public static MenuBase LatestMenu { get; set; }

    /// <summary>
    ///     This service helps with handling exceptions.
    /// </summary>
    private readonly ExceptionService _exceptionService = ExceptionService.Instance;

    /// <summary>
    ///     Creates a new menu.
    /// </summary>
    /// <param name="subtitle">The subtitle to display below the header.</param>
    /// <param name="description">The description of the menu.</param>
    protected MenuBase(string subtitle, string description) : base("Nuclei", subtitle, description)
    {
        SubtitleFont = Font.Pricedown;
        Banner.Color = Color.Black;

        Shown += OnShown;
        SelectedIndexChanged += OnSelectedIndexChanged;

        _exceptionService.ErrorOccurred += OnErrorOccurred;

        Pool.Add(this);
    }

    /// <summary>
    ///     Creates a new menu.
    /// </summary>
    /// <param name="enum">The Enum to get the Sub Title and Description from.</param>
    protected MenuBase(Enum @enum) : this(@enum.ToPrettyString(), @enum.GetDescription())
    {
    }

    private void OnSelectedIndexChanged(object sender, SelectedEventArgs e)
    {
        SkipHeader();
    }

    /// <summary>
    /// Header Items are meant to only categorize items, not be selectable.
    /// So when a header item is selected, we skip it, selecting the next item (depending on user-input) instead.
    /// </summary>
    private void SkipHeader()
    {
        // If the menu contains 0 items or the selected item is not a header item, return.
        if (Items.Count < 1 || SelectedItem is not NativeHeaderItem) return;

        // If the menu contains only header items, return. (This is to prevent an infinite loop)
        if (Items.All(i => i is NativeHeaderItem)) return;

        // Set the state of the menus latest navigation to up or down.
        if (Game.IsKeyPressed(Keys.Up))
            _isMovingUp = true;
        else if (Game.IsKeyPressed(Keys.Down))
            _isMovingUp = false;

        // Get the index of the next item.
        var nextIndex = _isMovingUp ? SelectedIndex - 1 : SelectedIndex + 1;
        if (nextIndex >= 0 && nextIndex < Items.Count)
            SelectedIndex = nextIndex;
        else
            SelectedIndex = nextIndex < 0 ? Items.Count - 1 : 0;
    }

    /// <summary>
    ///     Toggles the visibility of the menu.
    /// </summary>
    public void Toggle()
    {
        Visible = !Visible;
    }

    /// <summary>
    ///     Adds a new item to the menu.
    /// </summary>
    /// <param name="title">The 'title' of the item.</param>
    /// <param name="description">The description when the item is selected.</param>
    /// <param name="action">The action to perform when activated.</param>
    /// <returns>The item.</returns>
    protected NativeItem AddItem(string title, string description = "", Action action = null)
    {
        var item = new NativeItem(title, description);

        // anonymous method to handle the event
        item.Activated += (sender, args) => { action?.Invoke(); };

        Add(item);
        return item;
    }

    /// <summary>
    ///     Adds a new item to the menu.
    /// </summary>
    /// <param name="enum">The Enum to get the Title and the Description from.</param>
    /// <param name="action">The action to perform when activated.</param>
    /// <returns>The item.</returns>
    protected NativeItem AddItem(Enum @enum, Action action = null)
    {
        return AddItem(@enum.ToPrettyString(), @enum.GetDescription(), action);
    }

    /// <summary>
    ///     Adds a new checkbox item to the menu.
    /// </summary>
    /// <param name="title">The 'title' of the item.</param>
    /// <param name="description">The description when the item is selected.</param>
    /// <param name="defaultValue">The default value of the checkbox Checked state.</param>
    /// <param name="action">The action to perform when the checkbox Checked state changes.</param>
    /// <returns>The checkbox item.</returns>
    protected NativeCheckboxItem AddCheckbox(string title, string description = "", bool defaultValue = false,
        Action<bool> action = null)
    {
        var item = new NativeCheckboxItem(title, description, defaultValue);

        // anonymous method to handle the event
        item.CheckboxChanged += (sender, args) => { action?.Invoke(item.Checked); };

        Add(item);
        return item;
    }

    /// <summary>
    ///     Adds a new checkbox item to the menu.
    /// </summary>
    /// <param name="enum">The enum to get the Title and the Description from.</param>
    /// <param name="defaultValue">The default checked state of the checkbox.</param>
    /// <param name="action">The action to perform when the checkbox Checked state changes.</param>
    /// <returns>The checkbox item.</returns>
    protected NativeCheckboxItem AddCheckbox(Enum @enum, bool defaultValue = false, Action<bool> action = null)
    {
        return AddCheckbox(@enum.ToPrettyString(), @enum.GetDescription(), defaultValue, action);
    }

    /// <summary>
    ///     Adds a new list item to the menu.
    /// </summary>
    /// <typeparam name="T">The object type of the values.</typeparam>
    /// <param name="title">The 'title' of the item.</param>
    /// <param name="description">The description when the item is selected.</param>
    /// <param name="action">The action to perform when the selected item of the list changes.</param>
    /// <param name="items">The items array.</param>
    /// <returns>The list item.</returns>
    protected NativeListItem<T> AddListItem<T>(string title, string description = "", Action<T, int> action = null,
        params T[] items)
    {
        var item = new NativeListItem<T>(title, description, items);
        item.ItemChanged += (sender, args) => { action?.Invoke(item.SelectedItem, item.SelectedIndex); };
        Add(item);
        return item;
    }

    /// <summary>
    ///     Adds a new list item to the menu.
    /// </summary>
    /// <typeparam name="T">The object type of the values.</typeparam>
    /// <param name="enum">The enum to get the Title and the Description from.</param>
    /// <param name="action">The action to perform when the selected item of the list changes.</param>
    /// <param name="items">The items array.</param>
    /// <returns>The list item.</returns>
    protected NativeListItem<T> AddListItem<T>(Enum @enum, Action<T, int> action = null, params T[] items)
    {
        return AddListItem(@enum.ToPrettyString(), @enum.GetDescription(), action, items);
    }

    /// <summary>
    ///     Adds a new submenu and associated item to the menu.
    /// </summary>
    /// <param name="subMenu">The Sub Menu to add.</param>
    /// <returns>The item associated with the sub menu.</returns>
    protected NativeSubmenuItem AddMenu(MenuBase subMenu)
    {
        var subMenuItem = AddSubMenu(subMenu);
        subMenuItem.AltTitle = "Menu";
        subMenuItem.AltTitleFont = Font.ChaletComprimeCologne;
        return subMenuItem;
    }

    /// <summary>
    ///     Adds a new NativeHeaderItem it to the menu.
    /// </summary>
    /// <param name="title">The title of the header item.</param>
    /// <returns>The header item.</returns>
    protected NativeHeaderItem AddHeader(string title)
    {
        var headerItem = new NativeHeaderItem(title);
        Add(headerItem);
        return headerItem;
    }

    private void OnShown(object sender, EventArgs e)
    {
        LatestMenu = this;
        SkipHeader();
    }

    private void OnErrorOccurred(object sender, string message)
    {
        Notification.Show($"~r~{message}");
    }
}
```   

#### Code Breakdown
The **code** is actually **quite simple** and doesn't really do anything we haven't seen yet, but let's have a look anyways  

```C#
    /// <summary>
    ///     This service helps with handling exceptions.
    /// </summary>
    private readonly ExceptionService _exceptionService = ExceptionService.Instance;
```  

Gains **access** to the **ExceptionService**  

```C#
    /// <summary>
    ///     Creates a new menu.
    /// </summary>
    /// <param name="subtitle">The subtitle to display below the header.</param>
    /// <param name="description">The description of the menu.</param>
    protected MenuBase(string subtitle, string description) : base("Nuclei", subtitle, description)
    {
        SubtitleFont = Font.Pricedown;
        Banner.Color = Color.Black;

        Shown += OnShown;
        SelectedIndexChanged += OnSelectedIndexChanged;

        ExceptionService.ErrorOccurred += OnErrorOccurred;

        Pool.Add(this);
    }
```  

Our **MenuBase** now **subscribes** to the **ErrorOccured event** from the **ExceptionService**, meaning that all of our **Menus** now has this **subscribtion** as well - the **OnErrorOccurred method** looks like the following  

```C#
    private void OnErrorOccurred(object sender, string message)
    {
        Notification.Show($"~r~{message}");
    }
```  

So basically when an **Error Occurs** the **Error** is **Passed** to the **Menu** and the **Menu** displays a **Notification** on **Screen** telling the **User** what the **Error** is  

### The Script (VehicleSpawnerScript)

#### The Code
In your **VehicleSpawnerScript.cs** do the following  

1. **Copy** and **Paste** the below code  

**VehicleSpawnerScript.cs**
```C#
using GTA;
using GTA.UI;
using Nuclei.Services.Vehicle.VehicleSpawner;
using System;
using Nuclei.Services.Exception;

namespace Nuclei.Scripts.Vehicle.VehicleSpawner;

public class VehicleSpawnerScript : Script
{
    private readonly VehicleSpawnerService _vehicleSpawnerService = VehicleSpawnerService.Instance;

    public VehicleSpawnerScript()
    {
        _vehicleSpawnerService.VehicleSpawned += OnVehicleSpawned;
    }

    private void OnVehicleSpawned(object sender, VehicleHash vehicleHash)
    {
        SpawnVehicle(vehicleHash);
    }

    /// <summary>
    ///     Spawns a Vehicle from the given VehicleHash.
    /// </summary>
    /// <param name="vehicleHash">The vehicle to be spawned.</param>
    private void SpawnVehicle(VehicleHash vehicleHash)
    {
        // Create a model from the VehicleHash.
        var vehicleModel = new Model(vehicleHash);

        // Ensure the model IsValid
        if (vehicleModel is { IsValid: true, IsInCdImage: true })
        {
            // Request the associated asset with a 1-second timeout.
            if (!vehicleModel.Request(1000))
            {
                throw new Exception($"Loading of vehicle model timed out: {vehicleHash}");
            }
        }
        else
        {
            throw new Exception($"Invalid Vehicle Model: {vehicleHash}");
        }

        // 1st parameter - Create the Vehicle from the model.
        // 2nd parameter - Position the Vehicle 5.0f in front of the player.
        // 3rd parameter - Set the Vehicle's heading to Character.Heading + 90 degrees. (Making the Driver seat be right in front of the Player)
        var vehicle = World.CreateVehicle(vehicleModel,
            Game.Player.Character.Position + Game.Player.Character.ForwardVector * 5.0f,
            Game.Player.Character.Heading + 90);

        // Ensure the vehicle is actually spawned
        if (vehicle != null && vehicle.Exists())
        {
            // Places the Vehicle on all wheels
            vehicle.PlaceOnGround();
        }
        else
        {
            throw new Exception($"Failed to Spawn the actual Vehicle object: {vehicleHash}");
        }

        // Remove the model from resources.
        vehicleModel.MarkAsNoLongerNeeded();
    }
}
```  

2. **Build** and **Reload** and **Spawn** a **Vehicle**  

**Note**: _This should work as intended, spawning a **vehicle** with no issues._  

3. **Change** the first **if**-statement to a statement that is not **true** to execute the **throw block** e.g.  

```C#
using GTA;
using Nuclei.Services.Vehicle.VehicleSpawner;
using System;

namespace Nuclei.Scripts.Vehicle.VehicleSpawner;

public class VehicleSpawnerScript : Script
{
    private readonly VehicleSpawnerService _vehicleSpawnerService = VehicleSpawnerService.Instance;

    public VehicleSpawnerScript()
    {
        _vehicleSpawnerService.VehicleSpawned += OnVehicleSpawned;
    }

    private void OnVehicleSpawned(object sender, VehicleHash vehicleHash)
    {
        SpawnVehicle(vehicleHash);
    }

    /// <summary>
    ///     Spawns a Vehicle from the given VehicleHash.
    /// </summary>
    /// <param name="vehicleHash">The vehicle to be spawned.</param>
    private void SpawnVehicle(VehicleHash vehicleHash)
    {
        // Create a model from the VehicleHash.
        var vehicleModel = new Model(vehicleHash);

        // Ensure the model IsValid
        // if (vehicleModel is { IsValid: true, IsInCdImage: true })
        if(false)
        {
            // Request the associated asset with a 1-second timeout.
            if (!vehicleModel.Request(1000))
            {
                throw new Exception($"Loading of vehicle model timed out: {vehicleHash}");
            }
        }
        else
        {
            throw new Exception($"Invalid Vehicle Model: {vehicleHash}");
        }

        // 1st parameter - Create the Vehicle from the model.
        // 2nd parameter - Position the Vehicle 5.0f in front of the player.
        // 3rd parameter - Set the Vehicle's heading to Character.Heading + 90 degrees. (Making the Driver seat be right in front of the Player)
        var vehicle = World.CreateVehicle(vehicleModel,
            Game.Player.Character.Position + Game.Player.Character.ForwardVector * 5.0f,
            Game.Player.Character.Heading + 90);

        // Ensure the vehicle is actually spawned
        if (vehicle != null && vehicle.Exists())
        {
            // Places the Vehicle on all wheels
            vehicle.PlaceOnGround();
        }
        else
        {
            throw new Exception($"Failed to Spawn the actual Vehicle object: {vehicleHash}");
        }

        // Remove the model from resources.
        vehicleModel.MarkAsNoLongerNeeded();
    }
}
```  

![image](https://user-images.githubusercontent.com/126190439/229316568-5a513964-6768-4c6c-a217-50011946c2f7.png)  

**Note**: REMEMBER TO CHANGE IT BACK! If you messed up, **Copy** and **Paste** the **code** provided earlier!!  

#### Code Breakdown
A lot of things is happening here. Let's break it down.

#### Try-Catch block 

```C#
        try
        {
            SpawnVehicle(vehicleHash);
        }
        catch (Exception ex)
        {
            ExceptionService.Instance.RaiseError($"Failed to Spawn Vehicle:\n\n{ex.Message}");
        }
```  

In C#, a try-catch block is used for error handling. It allows you to define a block of code that may potentially throw an exception, and then handle that exception if it occurs. The try-catch block consists of a try block (the code you want to "try" to see if it works) followed by one or more catch blocks (what to do if the "try" failed).  

The try block contains the code that might throw an exception. If an exception is thrown within this block, the program's execution will immediately jump to the appropriate catch block.  

The catch block is used to handle the exception. It can catch a specific exception type, or catch multiple exception types using multiple catch blocks. When the appropriate catch block is reached, the code inside that block will be executed, allowing you to handle the exception and take appropriate action (e.g., logging the error, displaying a message to the user, or attempting to recover from the error).  

Basically translates to: "Try Spawning this Vehicle, if something goes wrong, call the **RaiseError() method** defined in our **ExceptionService** - this will **trigger** the **event** that **MenuBase** has **subscribed** to."  

You can learn more about [Try-Catch](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/try-catch)  

#### Throwing an Exception
```C#
    /// <summary>
    ///     Spawns a Vehicle from the given VehicleHash.
    /// </summary>
    /// <param name="vehicleHash">The vehicle to be spawned.</param>
    private void SpawnVehicle(VehicleHash vehicleHash)
    {
        // Create a model from the VehicleHash.
        var vehicleModel = new Model(vehicleHash);

        // Ensure the model IsValid
        if (vehicleModel is { IsValid: true, IsInCdImage: true })
        {
            // Request the associated asset with a 1-second timeout.
            if (!vehicleModel.Request(1000))
            {
                throw new Exception($"Loading of vehicle model timed out: {vehicleHash}");
            }
        }
        else
        {
            throw new Exception($"Invalid Vehicle Model: {vehicleHash}");
        }

        // 1st parameter - Create the Vehicle from the model.
        // 2nd parameter - Position the Vehicle 5.0f in front of the player.
        // 3rd parameter - Set the Vehicle's heading to Character.Heading + 90 degrees. (Making the Driver seat be right in front of the Player)
        var vehicle = World.CreateVehicle(vehicleModel,
            Game.Player.Character.Position + Game.Player.Character.ForwardVector * 5.0f,
            Game.Player.Character.Heading + 90);

        // Ensure the vehicle is actually spawned
        if (vehicle != null && vehicle.Exists())
        {
            // Places the Vehicle on all wheels
            vehicle.PlaceOnGround();
        }
        else
        {
            throw new Exception($"Failed to Spawn the actual Vehicle object: {vehicleHash}");
        }

        // Remove the model from resources.
        vehicleModel.MarkAsNoLongerNeeded();
    }
```

The throw keyword helps us gain more control of the flow of the code and its associated errors that might occur. In C# the throw keyword is used to explicitly raise an exception in your code. When you use the throw keyword followed by an exception object, the runtime will stop executing the current method, and the control will be passed to the nearest catch block in the call stack. If no suitable catch block is found, the application will terminate. 

The throw keyword is often used in the following scenarios:

* To signal that an error has occurred that cannot be handled within the current method or block.  

* To propagate an exception caught in a catch block when you want to perform some actions (e.g., logging) but still allow the exception to be handled further up the call stack (e.g. from our **Script Classes** to our **UI** to display a message to the user).  

Consider the below example  

**Example**  
```C#
public void ValidateAge(int age)
{
    if (age < 0)
    {
        throw new ArgumentOutOfRangeException("Age cannot be negative.");
    }
}
```  

In this example, the ValidateAge method checks if the provided age is negative. If it is, an ArgumentOutOfRangeException is thrown, signaling that an invalid argument has been passed to the method.

When using the throw keyword, it's essential to handle the exceptions properly in your code, either by using try-catch blocks or by allowing the exceptions to propagate up the call stack to be caught and handled at an appropriate level.  

You can learn more about throwing an Exception [throw keyword](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/throw)  

## Custom Exceptions
In object-oriented programming, the "Exception" class is a fundamental class that serves as the parent or "superclass" for all other exception classes. This means that any exception that is thrown in a program will ultimately be an instance of a subclass of "Exception".

In some cases, we may know in advance which specific exceptions could be thrown and we can catch them explicitly. However, in other cases, we may not be able to anticipate all possible exceptions, which is where the "Exception" superclass comes in handy.

By catching "Exception", we essentially catch any potential exception that could occur during program execution, regardless of its specific subclass. This is a useful catch-all mechanism, but it is important to handle each exception appropriately based on its specific type and context.

Therefore, when designing exception handling for a program, it's crucial to consider all possible scenarios and prepare for potential exceptions that may arise. If all of the specific exceptions we have anticipated fail to handle an error, catching "Exception ex" will ensure that the program still handles the error appropriately. Consider the **Exception Superclass** to be the one that **catches exceptions** we did not calculate for.  

In this section of the guide, we will dive deeper into this concept and explore how to create custom exceptions instead of relying solely on catch-all mechanisms. By throwing our own custom exceptions, we can better control the flow of exceptions, differentiate between those shown to the user and those logged in a file for sharing with the developer. Furthermore, exceptions can be used to alter the code flow and attempt automatic fixes, such as implementing a retry mechanism before the exception is ultimately handled. We will discuss more about logging and error handling strategies later in the guide.  

### Creating a Custom Exception Class
Let's **create** a **class** that can handle **custom exceptions** defined by us. This **class** is responsible for all **exceptions** we **might encounter** when **spawning a vehicle**.  

#### The Code

1. **Add** a new **Folder** to your **Services/Exception** named **CustomExceptions**  

![image](https://user-images.githubusercontent.com/126190439/229349657-3da82b92-c2ae-438f-a659-c95f7f0eddbd.png)  

2. **Inside** your **CustomExceptions Folder** create a new **class** called **VehicleException.cs**  

![image](https://user-images.githubusercontent.com/126190439/229349693-564aad6e-ea18-4620-828b-9db31257b669.png)  

3. **Copy** and **Paste** the below **code**  

**VehicleException.cs**
```C#
namespace Nuclei.Services.Exception.CustomExceptions;

public class VehicleException : System.Exception
{
    public VehicleException() : base() { }
    public VehicleException(string message) : base(message) { }
    public VehicleException(string message, System.Exception innerException) : base(message, innerException) { }

    public override string ToString()
    {
        return $"~h~Failed to Spawn Vehicle:~h~\n\n{Message}";
    }
}

public class VehicleModelRequestTimedOutException : VehicleException
{
    public VehicleModelRequestTimedOutException() : base("Loading of vehicle model timed out.") { }
    public VehicleModelRequestTimedOutException(string message) : base(message) { }
}

public class VehicleModelNotFoundException : VehicleException
{
    public VehicleModelNotFoundException() : base("Vehicle model not found.") { }
    public VehicleModelNotFoundException(string message) : base(message) { }
}

public class VehicleSpawnFailedException : VehicleException
{
    public VehicleSpawnFailedException() : base("Failed to spawn the vehicle object.") { }
    public VehicleSpawnFailedException(string message) : base(message) { }
}
```

This file contains custom exception classes that extend the base System.Exception class, specifically tailored for vehicle-related errors. I'll explain the purpose and implementation of each class step-by-step.  

#### Code Breakdown

```C#
public class VehicleException : System.Exception
{
    public VehicleException() : base() { }
    public VehicleException(string message) : base(message) { }
    public VehicleException(string message, System.Exception innerException) : base(message, innerException) { }

    public override string ToString()
    {
        return $"~h~Failed to Spawn Vehicle:~h~\n\n{Message}";
    }
}
```  

This is the base class for all custom vehicle-related exceptions. It inherits from System.Exception, which is the base class for all .NET exceptions.  

```C#
public VehicleException() : base() { }
```  

This is the default constructor that initializes a new instance of the VehicleException class.  

```C#
public VehicleException(string message) : base(message) { }
```  

This constructor takes a custom error message and passes it to the base System.Exception class.  

```C#
public VehicleException(string message, System.Exception innerException) : base(message, innerException) { }
```  

This constructor takes a custom error message and an inner exception. The inner exception typically represents the cause of this exception.  

```C#
    public override string ToString()
    {
        return $"~h~Failed to Spawn Vehicle:~h~\n\n{Message}";
    }
```  

This method overrides the ToString() method of the System.Exception class to provide a custom string representation for the VehicleException class. In this case, it formats the error message with a header and displays the original exception message.  

```C#
public class VehicleModelRequestTimedOutException : VehicleException
{
    public VehicleModelRequestTimedOutException() : base("Loading of vehicle model timed out.") { }
    public VehicleModelRequestTimedOutException(string message) : base(message) { }
}
```  

This class represents an exception that occurs when the loading of a vehicle model times out. It inherits from VehicleException.  

```C#
public VehicleModelRequestTimedOutException() : base("Loading of vehicle model timed out.") { }
```  

This constructor initializes a new instance of the VehicleModelRequestTimedOutException class with a default error message.  

```C#
public VehicleModelRequestTimedOutException(string message) : base(message) { }
```  

This constructor allows for a custom error message to be provided.  

```C#
public class VehicleModelNotFoundException : VehicleException
{
    public VehicleModelNotFoundException() : base("Vehicle model not found.") { }
    public VehicleModelNotFoundException(string message) : base(message) { }
}
```  

This class represents an exception that occurs when a requested vehicle model is not found. It also inherits from VehicleException.

```C#
public VehicleModelNotFoundException() : base("Vehicle model not found.") { }
```  

This constructor initializes a new instance of the VehicleModelNotFoundException class with a default error message.  

```C#
public VehicleModelNotFoundException(string message) : base(message) { }
```

This constructor allows for a custom error message to be provided.  

```C#
public class VehicleSpawnFailedException : VehicleException
{
    public VehicleSpawnFailedException() : base("Failed to spawn the vehicle object.") { }
    public VehicleSpawnFailedException(string message) : base(message) { }
}
```  

This class represents an exception that occurs when spawning a vehicle object fails. It inherits from VehicleException.  

```C#
public VehicleSpawnFailedException() : base("Failed to spawn the vehicle object.") { }
```  

This constructor initializes a new instance of the VehicleSpawnFailedException class with a default error message.  

```C#
public VehicleSpawnFailedException(string message) : base(message) { }
```  

This constructor allows for a custom error message to be provided.  

By creating these custom exception classes, you can catch and handle vehicle-related errors more specifically and provide tailored error messages and handling logic in your code.  

### Implementing the Custom Exception
Having developed several custom exception classes tailored to handle vehicle-related errors and their associated models, we can now leverage these classes to enhance our error handling strategy. By using these custom exceptions, we can streamline the process of identifying, catching, and managing specific vehicle-related issues that may arise during code execution. This targeted approach to exception handling allows for improved efficiency and greater control over the program's behavior when errors are encountered.  

#### The Code
1. **Copy** and **Paste** the below **code** to your **VehicleSpawnerScript.cs**  

**VehicleSpawnerScript.cs**
```C#
using GTA;
using Nuclei.Services.Vehicle.VehicleSpawner;
using System;
using Nuclei.Services.Exception;
using Nuclei.Services.Exception.CustomExceptions;

namespace Nuclei.Scripts.Vehicle.VehicleSpawner;

public class VehicleSpawnerScript : Script
{
    private readonly VehicleSpawnerService _vehicleSpawnerService = VehicleSpawnerService.Instance;

    public VehicleSpawnerScript()
    {
        _vehicleSpawnerService.VehicleSpawned += OnVehicleSpawned;
    }

    private void OnVehicleSpawned(object sender, VehicleHash vehicleHash)
    {
        try
        {
            SpawnVehicle(vehicleHash);
        }
        catch (VehicleException vehicleSpawnerException)
        {
            ExceptionService.Instance.RaiseError($"{vehicleSpawnerException}");
            // Here we write all relevant info to the log. Where the exception happened, the type of exception thrown, etc.
            // Logging will be implemented later.
        }
        catch (Exception ex)
        {
            ExceptionService.Instance.RaiseError($"Something went wrong:\n\n{ex.Message}\n\nSee log for more info!");
            // Here we write all relevant info to the log. Where the exception happened, the type of exception thrown, etc.
            // Logging will be implemented later.
        }
    }

    /// <summary>
    ///     Spawns a Vehicle from the given VehicleHash.
    /// </summary>
    /// <param name="vehicleHash">The vehicle to be spawned.</param>
    private void SpawnVehicle(VehicleHash vehicleHash)
    {
        // Create a model from the VehicleHash.
        var vehicleModel = new Model(vehicleHash);

        // Ensure the model IsValid
        if (vehicleModel is { IsValid: true, IsInCdImage: true })
        {
            // Request the associated asset with a 1-second timeout.
            if (!vehicleModel.Request(1000))
            {
                throw new VehicleModelRequestTimedOutException($"Loading of vehicle model timed out: {vehicleHash}\n\nTry again.");
            }
        }
        else
        {
            throw new VehicleModelNotFoundException($"Invalid vehicle model: {vehicleHash}\n\nAre you sure this model exists?");
        }

        // 1st parameter - Create the Vehicle from the model.
        // 2nd parameter - Position the Vehicle 5.0f in front of the player.
        // 3rd parameter - Set the Vehicle's heading to Character.Heading + 90 degrees. (Making the Driver seat be right in front of the Player)
        var vehicle = World.CreateVehicle(vehicleModel,
            Game.Player.Character.Position + Game.Player.Character.ForwardVector * 5.0f,
            Game.Player.Character.Heading + 90);

        // Ensure the vehicle is actually spawned
        if (vehicle != null && vehicle.Exists())
        {
            // Places the Vehicle on all wheels
            vehicle.PlaceOnGround();
        }
        else
        {
            throw new VehicleSpawnFailedException($"Failed to spawn the actual vehicle object: {vehicleHash}\n\nThe model was loaded successfully, but the object failed to spawn.\n\nTry again.");
        }

        // Remove the model from resources.
        vehicleModel.MarkAsNoLongerNeeded();
    }
}
```  

2. **Build** and **Reload**  

#### Test
To test the different **thrown exceptions** we can change the different **if-statements** to something that results to **false** e.g. the below 

```C#
if (vehicleModel is { IsValid: true, IsInCdImage: true })
```  

To  

```C#
if (false)  
```  

**Invalid Vehicle Model**  
![image](https://user-images.githubusercontent.com/126190439/229351788-051d886a-f4d0-4789-b136-97452a91c75a.png)  

Here are all the results  

**Request Timed Out**  
![image](https://user-images.githubusercontent.com/126190439/229351885-c8dbc51e-6f47-4bce-8d2d-fbdcedc79dff.png)  

**Vehicle Spawn Fail**  
![image](https://user-images.githubusercontent.com/126190439/229351979-291fc707-0276-406b-909b-1719f133e9a4.png)  

**Any other Exception Caught**  
![image](https://user-images.githubusercontent.com/126190439/229352070-7c28a320-6fd0-4776-aa53-e3daecd60a03.png)  

#### Code Breakdown
Let's break down the code step-by-step  

```C#
    private void OnVehicleSpawned(object sender, VehicleHash vehicleHash)
    {
        try
        {
            SpawnVehicle(vehicleHash);
        }
        catch (VehicleException vehicleSpawnerException)
        {
            ExceptionService.Instance.RaiseError($"{vehicleSpawnerException}");
            // Here we write all relevant info to the log. Where the exception happened, the type of exception thrown, etc.
            // Logging will be implemented later.
        }
        catch (Exception ex)
        {
            ExceptionService.Instance.RaiseError($"Something went wrong:\n\n{ex.Message}\n\nSee log for more info!");
            // Here we write all relevant info to the log. Where the exception happened, the type of exception thrown, etc.
            // Logging will be implemented later.
        }
    }
```  

Inside the OnVehicleSpawned method, a try-catch block is implemented to handle exceptions that may be thrown during the vehicle spawning process:

```C#
catch (VehicleException vehicleSpawnerException)
        {
            ExceptionService.Instance.RaiseError($"{vehicleSpawnerException}");
            // Here we write all relevant info to the log. Where the exception happened, the type of exception thrown, etc.
            // Logging will be implemented later.
        }
```

* If a custom VehicleException is caught (such as VehicleModelRequestTimedOutException, VehicleModelNotFoundException, or VehicleSpawnFailedException), the ExceptionService instance is used to raise the error, passing the exception's ToString() result as a message, which includes the specific error message and details.  

```C#
        catch (Exception ex)
        {
            ExceptionService.Instance.RaiseError($"Something went wrong:\n\n{ex.Message}\n\nSee log for more info!");
            // Here we write all relevant info to the log. Where the exception happened, the type of exception thrown, etc.
            // Logging will be implemented later.
        }
```

* If a general Exception is caught, the ExceptionService instance is used to raise the error with a generic message, informing the user that something went wrong and they should consult the log for more information.  

```C#
    /// <summary>
    ///     Spawns a Vehicle from the given VehicleHash.
    /// </summary>
    /// <param name="vehicleHash">The vehicle to be spawned.</param>
    private void SpawnVehicle(VehicleHash vehicleHash)
    {
        // Create a model from the VehicleHash.
        var vehicleModel = new Model(vehicleHash);

        // Ensure the model IsValid
        if (vehicleModel is { IsValid: true, IsInCdImage: true })
        {
            // Request the associated asset with a 1-second timeout.
            if (!vehicleModel.Request(1000))
            {
                throw new VehicleModelRequestTimedOutException($"Loading of vehicle model timed out: {vehicleHash}\n\nTry again.");
            }
        }
        else
        {
            throw new VehicleModelNotFoundException($"Invalid vehicle model: {vehicleHash}\n\nAre you sure this model exists?");
        }

        // 1st parameter - Create the Vehicle from the model.
        // 2nd parameter - Position the Vehicle 5.0f in front of the player.
        // 3rd parameter - Set the Vehicle's heading to Character.Heading + 90 degrees. (Making the Driver seat be right in front of the Player)
        var vehicle = World.CreateVehicle(vehicleModel,
            Game.Player.Character.Position + Game.Player.Character.ForwardVector * 5.0f,
            Game.Player.Character.Heading + 90);

        // Ensure the vehicle is actually spawned
        if (vehicle != null && vehicle.Exists())
        {
            // Places the Vehicle on all wheels
            vehicle.PlaceOnGround();
        }
        else
        {
            throw new VehicleSpawnFailedException($"Failed to spawn the actual vehicle object: {vehicleHash}\n\nThe model was loaded successfully, but the object failed to spawn.\n\nTry again.");
        }

        // Remove the model from resources.
        vehicleModel.MarkAsNoLongerNeeded();
    }
```  

```C#
        if (vehicleModel is { IsValid: true, IsInCdImage: true })
        {
            // Request the associated asset with a 1-second timeout.
            if (!vehicleModel.Request(1000))
            {
                throw new VehicleModelRequestTimedOutException($"Loading of vehicle model timed out: {vehicleHash}\n\nTry again.");
            }
        }
        else
        {
            throw new VehicleModelNotFoundException($"Invalid vehicle model: {vehicleHash}\n\nAre you sure this model exists?");
        }

```  

If the model is valid and present in the game's CD image, a request is made to load the model with a 1-second timeout. If the model fails to load within the timeout, a VehicleModelRequestTimedOutException is thrown with a custom error message.  

If the model is not valid or not present in the game's CD image, a VehicleModelNotFoundException is thrown with a custom error message.  

```C#
        // Ensure the vehicle is actually spawned
        if (vehicle != null && vehicle.Exists())
        {
            // Places the Vehicle on all wheels
            vehicle.PlaceOnGround();
        }
        else
        {
            throw new VehicleSpawnFailedException($"Failed to spawn the actual vehicle object: {vehicleHash}\n\nThe model was loaded successfully, but the object failed to spawn.\n\nTry again.");
        }
```  

If the vehicle is successfully created and exists, it is placed on the ground.

If the vehicle is not created or does not exist, a VehicleSpawnFailedException is thrown with a custom error message.  

### Using a retry-mechanism
With the current approach in handling exceptions, we provide users with informative error messages and encourage them to retry the action. However, we can further enhance our code by incorporating preventive measures that attempt to resolve the issue before throwing an exception message to the user. One such measure is implementing a retry mechanism, which could, for instance, try the operation three times before conceding defeat and displaying an error message.  

#### The Code
1. **Copy** and **Paste** the following **code** to your **VehicleSpawnerScript.cs**  

**VehicleSpawnerScript.cs**  
```C#
using GTA;
using Nuclei.Services.Vehicle.VehicleSpawner;
using System;
using GTA.UI;
using Nuclei.Services.Exception;
using Nuclei.Services.Exception.CustomExceptions;

namespace Nuclei.Scripts.Vehicle.VehicleSpawner;

public class VehicleSpawnerScript : Script
{
    private readonly VehicleSpawnerService _vehicleSpawnerService = VehicleSpawnerService.Instance;

    public VehicleSpawnerScript()
    {
        _vehicleSpawnerService.VehicleSpawned += OnVehicleSpawned;
    }

    private void OnVehicleSpawned(object sender, VehicleHash vehicleHash)
    {
        try
        {
            SpawnVehicle(vehicleHash);
        }
        catch (VehicleException vehicleSpawnerException)
        {
            ExceptionService.Instance.RaiseError($"{vehicleSpawnerException}");
            // Here we write all relevant info to the log. Where the exception happened, the type of exception thrown, etc.
            // Logging will be implemented later.
        }
        catch (Exception ex)
        {
            ExceptionService.Instance.RaiseError($"Something went wrong:\n\n{ex.Message}\n\nSee log for more info!");
            // Here we write all relevant info to the log. Where the exception happened, the type of exception thrown, etc.
            // Logging will be implemented later.
        }
        
    }

    /// <summary>
    ///     Spawns a Vehicle from the given VehicleHash.
    /// </summary>
    /// <param name="vehicleHash">The vehicle to be spawned.</param>
    private void SpawnVehicle(VehicleHash vehicleHash)
    {
        const int maxAttempts = 3;
        int currentAttempt = 1;

        while (currentAttempt <= maxAttempts)
        {
            try
            {
                // Create a model from the VehicleHash.
                var vehicleModel = new Model(vehicleHash);

                // Ensure the model IsValid
                if (vehicleModel is { IsValid: true, IsInCdImage: true })
                {
                    // Request the associated asset with a 1-second timeout.
                    if (!vehicleModel.Request(1000))
                    {
                        throw new VehicleModelRequestTimedOutException($"Loading of vehicle model timed out: {vehicleHash}");
                    }
                }
                else
                {
                    throw new VehicleModelNotFoundException($"Invalid Vehicle Model: {vehicleHash}");
                }

                // Create the Vehicle from the model, position it 5.0f in front of the player, and set its heading.
                var vehicle = World.CreateVehicle(vehicleModel,
                    Game.Player.Character.Position + Game.Player.Character.ForwardVector * 5.0f,
                    Game.Player.Character.Heading + 90);

                // Remove the model from resources.
                vehicleModel.MarkAsNoLongerNeeded();

                // Ensure the vehicle is actually spawned
                if (vehicle != null && vehicle.Exists())
                {
                    // Places the Vehicle on all wheels
                    vehicle.PlaceOnGround();
                    break; // Exit the loop since the vehicle was successfully spawned
                }
            }
            catch (VehicleException)
            {
                currentAttempt++;
                
                if (currentAttempt == maxAttempts)
                {
                    throw; // Rethrow the exception if all attempts have been exhausted
                }
            }
        }
    }
}
```  

With this implementation, the SpawnVehicle method will attempt to spawn the vehicle up to 3 times. If an exception of type VehicleException (or its subclasses) occurs during any of the attempts, it will retry until the maximum number of attempts is reached. If the vehicle cannot be spawned after 10 attempts, the exception will be rethrown and caught by the appropriate catch block in the OnVehicleSpawned method.  

#### Refactoring
Our code is getting cluttered, and also we want to be able to call the **SpawnVehicle Method** from e.g. a **KeyPress** without having to **duplicate** the use of a **try-catch block**, so let's do the following  

* Split our code into smaller digestable pieces.
* Make the method call handle the associated try-catch to reduce duplicates on later use.  

#### The Refactored Code  
1. **Copy** and **Paste** the below code to your **VehicleSpawnerScript.cs**  

```C#
using System;
using GTA;
using Nuclei.Services.Exception;
using Nuclei.Services.Exception.CustomExceptions;
using Nuclei.Services.Vehicle.VehicleSpawner;

namespace Nuclei.Scripts.Vehicle.VehicleSpawner;

public class VehicleSpawnerScript : Script
{
    private readonly VehicleSpawnerService _vehicleSpawnerService = VehicleSpawnerService.Instance;

    public VehicleSpawnerScript()
    {
        _vehicleSpawnerService.VehicleSpawned += OnVehicleSpawned;
    }

    private void OnVehicleSpawned(object sender, VehicleHash vehicleHash)
    {
        SpawnVehicle(vehicleHash);
    }

    /// <summary>
    ///     Attempts to spawn a vehicle with the given VehicleHash up to a maximum number of attempts.
    /// </summary>
    /// <param name="vehicleHash">The VehicleHash of the vehicle to be spawned.</param>
    private void SpawnVehicle(VehicleHash vehicleHash)
    {
        const int maxAttempts = 3;
        var currentAttempt = 1;

        while (currentAttempt <= maxAttempts)
            try
            {
                var vehicleModel = CreateVehicleModel(vehicleHash);
                var vehicle = CreateAndPositionVehicle(vehicleModel, vehicleHash);

                if (vehicle != null)
                {
                    // Places the Vehicle on all wheels
                    vehicle.PlaceOnGround();
                    break; // Exit the loop since the vehicle was successfully spawned
                }
            }
            catch (VehicleException vehicleSpawnerException)
            {
                currentAttempt++;

                if (currentAttempt == maxAttempts)
                {
                    ExceptionService.Instance.RaiseError($"{vehicleSpawnerException}");
                    // Logging will be implemented later.
                    break;
                }
            }
            catch (Exception ex)
            {
                ExceptionService.Instance.RaiseError(
                    $"Something went wrong:\n\n{ex.Message}\n\nSee log for more info!");
                // Logging will be implemented later.
                break;
            }
    }

    /// <summary>
    ///     Creates a Model object from the given VehicleHash and validates its existence in the game files.
    ///     Throws a VehicleModelNotFoundException if the model is invalid.
    ///     Throws a VehicleModelRequestTimedOutException if the model fails to load within the specified timeout.
    /// </summary>
    /// <param name="vehicleHash">The VehicleHash of the vehicle model to be created.</param>
    /// <returns>A validated Model object corresponding to the given VehicleHash.</returns>
    /// <exception cref="VehicleModelNotFoundException">Thrown when the model is invalid.</exception>
    /// <exception cref="VehicleModelRequestTimedOutException">
    ///     Thrown when the model fails to load within the specified
    ///     timeout.
    /// </exception>
    private Model CreateVehicleModel(VehicleHash vehicleHash)
    {
        // Create a model from the VehicleHash.
        var vehicleModel = new Model(vehicleHash);

        // Ensure the model IsValid and in CdImage
        if (vehicleModel is { IsValid: true, IsInCdImage: true })
        {
            // Request the associated asset with a 1-second timeout.
            if (!vehicleModel.Request(1000))
                throw new VehicleModelRequestTimedOutException($"Loading of vehicle model timed out: {vehicleHash}");
        }
        else
        {
            throw new VehicleModelNotFoundException($"Invalid Vehicle Model: {vehicleHash}");
        }

        return vehicleModel;
    }

    /// <summary>
    ///     Creates and positions a vehicle using the provided Model object.
    ///     Throws a VehicleSpawnFailedException if the vehicle object is not created successfully or does not exist.
    /// </summary>
    /// <param name="vehicleModel">The Model object of the vehicle to be created.</param>
    /// <returns>The spawned vehicle.</returns>
    /// <exception cref="VehicleSpawnFailedException">
    ///     Thrown when the vehicle object is not created successfully or does not
    ///     exist.
    /// </exception>
    private GTA.Vehicle CreateAndPositionVehicle(Model vehicleModel, VehicleHash vehicleHash)
    {
        // Create the Vehicle from the model, position it 5.0f in front of the player, and set its heading.
        var vehicle = World.CreateVehicle(vehicleModel,
            Game.Player.Character.Position + Game.Player.Character.ForwardVector * 5.0f,
            Game.Player.Character.Heading + 90);

        // Remove the model from resources.
        vehicleModel.MarkAsNoLongerNeeded();

        // Ensure the vehicle is actually spawned
        if (vehicle == null || !vehicle.Exists())
            throw new VehicleSpawnFailedException($"Failed to spawn the actual vehicle object: {vehicleHash}");

        return vehicle;
    }
}
```  

2. **Build** and **Reload** and **Spawn** a **Vehicle**  

#### Code Breakdown
```C#
    private void SpawnVehicle(VehicleHash vehicleHash)
    {
        const int maxAttempts = 3;
        var currentAttempt = 1;

        while (currentAttempt <= maxAttempts)
            try
            {
                var vehicleModel = CreateVehicleModel(vehicleHash);
                var vehicle = CreateAndPositionVehicle(vehicleModel, vehicleHash);

                if (vehicle != null)
                {
                    // Places the Vehicle on all wheels
                    vehicle.PlaceOnGround();
                    break; // Exit the loop since the vehicle was successfully spawned
                }
            }
            catch (VehicleException vehicleSpawnerException)
            {
                currentAttempt++;

                if (currentAttempt == maxAttempts)
                {
                    ExceptionService.Instance.RaiseError($"{vehicleSpawnerException}");
                    // Logging will be implemented later.
                    break;
                }
            }
            catch (Exception ex)
            {
                ExceptionService.Instance.RaiseError(
                    $"Something went wrong:\n\n{ex.Message}\n\nSee log for more info!");
                // Logging will be implemented later.
                break;
            }
    }
```

This method attempts to spawn a vehicle from a given VehicleHash. It employs a retry mechanism, which is controlled by the maxAttempts constant (set to 3) and the currentAttempt variable (initialized to 1). A while loop is used to execute the vehicle spawning logic up to maxAttempts times.  

Inside the while loop, a try block is used to attempt the vehicle spawning process. If any exceptions occur, they will be caught by the appropriate catch blocks:

```C#
            catch (VehicleException vehicleSpawnerException)
            {
                currentAttempt++;

                if (currentAttempt == maxAttempts)
                {
                    ExceptionService.Instance.RaiseError($"{vehicleSpawnerException}");
                    // Logging will be implemented later.
                    break;
                }
            }
```

This block catches custom VehicleException types. If an exception occurs, it increments currentAttempt. If currentAttempt exceeds maxAttempts, it raises the error through the ExceptionService, which will display the error message to the user and log the error (once logging is implemented).  

```C#
            catch (Exception ex)
            {
                ExceptionService.Instance.RaiseError($"Something went wrong:\n\n{ex.Message}\n\nSee log for more info!");
                // Logging will be implemented later.
                break;
            }
```  

This block catches any other exceptions not derived from VehicleException. If an exception occurs, it raises the error through the ExceptionService, similar to the previous catch block.  

```C#
    private Model CreateVehicleModel(VehicleHash vehicleHash)
    {
        // Create a model from the VehicleHash.
        var vehicleModel = new Model(vehicleHash);

        // Ensure the model IsValid and in CdImage
        if (vehicleModel is { IsValid: true, IsInCdImage: true })
        {
            // Request the associated asset with a 1-second timeout.
            if (!vehicleModel.Request(1000))
                throw new VehicleModelRequestTimedOutException($"Loading of vehicle model timed out: {vehicleHash}");
        }
        else
        {
            throw new VehicleModelNotFoundException($"Invalid Vehicle Model: {vehicleHash}");
        }

        return vehicleModel;
    }
```  

This method creates a Model object from a given VehicleHash. It checks whether the model is valid and exists in the game files. If the model is invalid, it throws a VehicleModelNotFoundException. If the model is valid but fails to load within the specified timeout (1 second), it throws a VehicleModelRequestTimedOutException.  

```C#
    private GTA.Vehicle CreateAndPositionVehicle(Model vehicleModel, VehicleHash vehicleHash)
    {
        // Create the Vehicle from the model, position it 5.0f in front of the player, and set its heading.
        var vehicle = World.CreateVehicle(vehicleModel,
            Game.Player.Character.Position + Game.Player.Character.ForwardVector * 5.0f,
            Game.Player.Character.Heading + 90);

        // Remove the model from resources.
        vehicleModel.MarkAsNoLongerNeeded();

        // Ensure the vehicle is actually spawned
        if (vehicle == null || !vehicle.Exists())
            throw new VehicleSpawnFailedException($"Failed to spawn the actual vehicle object: {vehicleHash}");

        return vehicle;
    }
```  

This method creates a vehicle object using the provided Model object and positions it relative to the player's character. If the vehicle object is not created successfully or does not exist, it throws a VehicleSpawnFailedException.  

## Conclusion
In conclusion, exception handling is a fundamental aspect of software development, as it helps maintain the robustness and stability of a program when unexpected issues arise. The two main components of exception handling are throw and try-catch - we can then take measures when an exception are caught and try to handle it before throwing the exception to the end user.

* **throw** is used to signal that an exceptional condition has occurred, often in the form of an exception object. This can be a built-in exception type, or a custom one, like the VehicleException hierarchy we created in this example.

* **try-catch** is a block of code where the try section contains operations that may potentially throw exceptions. If an exception is thrown, the code execution is transferred to the corresponding catch block, where the exception is handled appropriately. In our example, we used try-catch blocks to handle various vehicle-related exceptions that could occur during the vehicle spawning process.

* **A retry mechanism** is an optional but useful approach to handling exceptions in cases where the operation might succeed if retried a few more times. We implemented a retry mechanism in the SpawnVehicle method, attempting to spawn a vehicle up to a maximum number of attempts before giving up and propagating the exception.

Throughout our example, we have leveraged these exception handling techniques to create a more robust and user-friendly vehicle spawning system. By defining custom exceptions, handling them with try-catch blocks, and incorporating a retry mechanism, we've ensured that our code can gracefully handle unexpected issues while providing informative feedback to the user. This not only enhances the user experience but also helps maintain the stability and reliability of the application.  

As we update our different sections we'll add appropriate **exception handling** and **create** our own **ExceptionTypes**.  
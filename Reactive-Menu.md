Currently, our menu is configured to trigger a modification, relay the data to the service, and prompt the script to respond accordingly. However, we aim to enhance the menu's functionality to also react to modifications made by the script within the game, as well as changes that occur organically during gameplay. Similar to how the script can listen for events raised by the service, the menu can also respond to events triggered by the service.  

## Updating our Current Implementation
Before we **create** more **scripts** and **menus**, let's define a **common structure** in our **services** that will **raise events** that both the **menu** and the **scripts** can **react** to - we'll **create** something called a **bindable bidirectional property**, the **changes** to this **property** can be **listened** to and **applied** in both our **menus** and our **script** or anywhere else in our **code** where we need it by accessing it through the **services**.  

### Creating a Bidirectional Bindable Property
1. **Inside** your **Helpers Folder** - **Create** a new **Folder** called **Utilities**  

![image](https://user-images.githubusercontent.com/126190439/229364797-0c5aabed-bd64-4ee2-a0cf-b7b24c09b5b3.png)  

2. **Inside** your **Utilities Folder** - **Create** a new **class** called **BindableProperty.cs**  

![image](https://user-images.githubusercontent.com/126190439/229364825-e4970d0d-2ae3-469e-958a-d77fe4b19f76.png)  

3. **Copy** and **Paste** the below **code** to your newly created **BindableProperty.cs** file  

**BindableProperty.cs**
```C#
using System;
using System.Collections.Generic;

namespace Nuclei.Helpers.Utilities;

public class BindableProperty<T>
{
    private T _value;

    public T Value
    {
        get => _value;
        set
        {
            if (EqualityComparer<T>.Default.Equals(_value, value)) return;

            _value = value;
            ValueChanged?.Invoke(this, new ValueEventArgs<T>(value));
        }
    }

    public event EventHandler<ValueEventArgs<T>> ValueChanged;
}

public class ValueEventArgs<T> : EventArgs
{
    public ValueEventArgs(T value)
    {
        Value = value;
    }

    public T Value { get; }
}
```  

Before we **implement** the changes to our **system**, let's break it down  

#### Code Breakdown
```C#
public class BindableProperty<T>
```  

Defines a **BindableProperty class** of type **T** where **T** is a **Generic Type** that is specified when **called**  

```C#
private T _value;
```

This field holds the current value of the property. It's a private field of type T.  

```C#
public T Value
    {
        get => _value;
        set
        {
            if (EqualityComparer<T>.Default.Equals(_value, value)) return;

            _value = value;
            ValueChanged?.Invoke(this, new ValueEventArgs<T>(value));
        }
    }
```  

This is the main property that provides access to the encapsulated value. It's a public property of type T with a getter and a setter.  

```C#
get => _value;
```

The getter simply returns the value of the _value field.  

```C#
        set
        {
            if (EqualityComparer<T>.Default.Equals(_value, value)) return;

            _value = value;
            ValueChanged?.Invoke(this, new ValueEventArgs<T>(value));
        }
```  

The setter is responsible for updating the _value field and triggering the change notification event (ValueChanged). It first checks if the new value is equal to the current value using the EqualityComparer<T>.Default.Equals method. If the values are equal, it returns without doing anything. Otherwise, it updates the _value field and invokes the ValueChanged event, passing a new ValueEventArgs<T> instance containing the new value.  

```C#
public event EventHandler<ValueEventArgs<T>> ValueChanged;
```  

This event is triggered when the value of the property changes. It's an event of type EventHandler<ValueEventArgs<T>>, where ValueEventArgs<T> is a custom event argument class that holds the new value of the property.  

```C#
public class ValueEventArgs<T> : EventArgs
{
    public ValueEventArgs(T value)
    {
        Value = value;
    }

    public T Value { get; }
}
```
   
This class is derived from EventArgs and holds the new value of the property. It has a constructor that takes a value of type T and a read-only property Value that returns the value.
 
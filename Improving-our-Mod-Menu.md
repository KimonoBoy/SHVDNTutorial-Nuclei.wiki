# Introduction
We've set up a very basic mod menu. But as you can probably imagine, adding more and more sub menus, with lots of items in each, will make our code hard to read, maintain and update. We need to start thinking more abstract, and be more Objected Oriented, after all **C#** is a Object-Oriented-Programming language, meaning that responsibility should be split into smaller objects/classes.

So before adding a bunch of features to our Mod Menu, we will define how a menu should behave and then create new menus using this blueprint.

## Abstract Classes
An abstract class, in **C#**, is a class which cannot be instantiated - meaning you cannot call the ```new``` keyword on it. However we can extend the class and all of its behavior, to ensure that all menus gain the same functionality.

You can read more about Abstract Classes here [Abstract Classes](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/abstract-and-sealed-classes-and-class-members)  

### Abstract Menu Class
1. **Add** a new Class named **MenuBase** to your **Project**
2. **Copy** and **Paste** the code below into your new class  
```C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using LemonUI.Menus;

namespace Nuclei
{
    public abstract class MenuBase : NativeMenu
    {
        protected MenuBase(string title, string subtitle, string description) : base(title, subtitle, description)
        {
        }
    }
}
```
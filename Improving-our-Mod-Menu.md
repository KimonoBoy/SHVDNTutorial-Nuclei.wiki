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
using LemonUI.Menus;

namespace Nuclei
{
    public abstract class MenuBase : NativeMenu
    {
        protected MenuBase(string subtitle, string description) : base("Nuclei", subtitle, description)
        {
        }
    }
}
```
```C#
protected MenuBase(string subtitle, string description) : base("Nuclei", subtitle, description)
```
**protected**: _This keyword marks the class as protected, meaning that only classes that directly extends this class can access it_  
**Note**: _Learn more about access modifiers at [Access Modifiers](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/access-modifiers)_ 

**: base("Nuclei", subtitle, description)**: _We are extending the **base** class which is of type **NativeMenu** - we want the **title** to be **Nuclei** for all menus (the "Header") and only define the **subtitle** and the **description** of each menu_  
**Note**: _You can learn more about **base** classes and **derived** classes at [base](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/base)_
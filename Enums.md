# Enums
In C#, an enum (short for enumeration) is a value type that is used to represent a collection of named constants. An enum is declared using the "enum" keyword, followed by the name of the enum and a set of named constants enclosed in braces. The named constants are called "enum members". You'll see as we improve our Mod that **Enums** is an essential part for us to organize our mod.  

You can read more about Enums at [Enums](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/enum)  

## Optimizing Code with Enums
Let's start by making a very simple **Enum** collection called **MenuTitles** - this collection holds all the **Titles** of our **Menus** e.g. **MainMenu**, **PlayerMenu** or any other menu.  

1.  **Create** a new file and replace it with the following content  
```C#
namespace Nuclei.Enums;

public enum MenuTitles
{
    MainMenu,
    PlayerMenu,
    VehicleMenu,
    WeaponMenu,
}
```
# First Mod Menu
In this section we'll set up our very first menu.

## The Code
First let's create a class called **Main.cs** this can be considered our entry point for our mod.  

1. In your **Solution Explorer**, **right-click** on **Class1.cs** and select **Delete** (or select it and hit **Del**)  
2. **Select** your **Project** (in my case **Nuclei**), **right-click**, select **Add** -> **New Item**  
![image](https://user-images.githubusercontent.com/126190439/222961206-dd51d6c2-a340-4132-b1ad-b3893d6af6d4.png)
3. A new window appears. **Select** **Class** and give it a **Name** in our case **Main.cs** and click **Add**  
![image](https://user-images.githubusercontent.com/126190439/222961256-08bd3c09-55dc-4099-87c2-8a0dbd836162.png)
4. You should now have the class **Main.cs** with the following content  
```C#
namespace Nuclei;

public class Main
{
    public Main()
    {

    }
}
```

**Note**: You might not have changed your **C#** version to the latest. You might see the following code instead
```C#
namespace Nuclei;
{
    public class Main
    {
        public Main()
        {

        }
    }
}
```  

Where your class is surrounded by curly braces ```{}``` - if you want to update to the latest **C#** version, go to [Update C# to latest version](https://github.com/KimonoBoy/SHVDN-Tutorial/wiki/Setting-up-your-Development-Environment#applying-latest-c-language-support), but you don't have to, just make sure you add the ```{}``` in your code, if you don't.

See more about classes at [Classes in C#](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/classes)
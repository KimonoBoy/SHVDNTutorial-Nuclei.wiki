# Introducing Nuclei
We've gone through all the basics, the tideous setup process, we've even created two scripts... boring ones, but scripts none the less.  

Now the jouney to developing an actual usable **GTA V Mod Menu** will begin.

## What you can expect
We'll develop a complete Mod Menu together using **ScriptHookVDotNet** and **LemonUI**. I will share with you my ideas as we go through the development process, I will also add comments and documentation to my code. You can see the changes we make by looking at the [Code History](https://github.com/KimonoBoy/SHVDN-Tutorial/commits/main). (Later it will be split into smaller digestable parts) Each new feature added will be a resource in the **Wiki** - feel free to ask questions, correct me or suggest improvements (to both the **Code** and the **Wiki**).

# LemonUI
**LemonUI** is a library for **ScriptHookVDotNet** developed by **Lemon** based on the **NativeUI** by **Guad**. **LemonUI** is free, open-source and in my opinion one of the best and easiest ways to create a modern **Menu** in **Grand Theft Auto V**

You can see more at [LemonUI](https://github.com/LemonUIbyLemon/LemonUI)  

## Implementing LemonUI Library in Visual Studio
We've already implemented **ScriptHookVDotNet** using **NuGet Package Manager**, we can implement **LemonUI** doing the exact same.

1. **Tools** -> **NuGet Package Manager** -> **Manage NuGet Packages for Solution...**  
![image](https://user-images.githubusercontent.com/126190439/222960251-793a31c3-406a-4c0f-952e-2d1611a09f3c.png)  

2. In the **Browse** tab, **search** for **LemonUI** (See image below)  
3. **Select** the **LemonUI.SHVDN3** (See image below)  
4. In the **Window** to the right, **Check** the **Project** (Nuclei in my case) and hit **Install** (See image below)  

![image](https://user-images.githubusercontent.com/126190439/222960366-d1b45e6c-00d2-4eec-a9bd-85f3d2ef46e9.png)

Once **installed** ensure that the **LemonUI** is properly implemented by **clicking** the **Reference Arrow** in the **Solution Explorer**
![image](https://user-images.githubusercontent.com/126190439/222960468-15c29ff2-0105-4d2c-ba5f-5c9a267299d4.png)

Congratulations, **LemonUI** is now implemented.
# Visual Studio and NuGet Packages
We’re almost there, but in order for our IDE to understand our ScriptHookVDotNet library, we need to add some reference to it – there are a few ways to add reference to external libraries, but we’ll use something called **NuGet Package Manager** which is a built in tool for **Visual Studio**.

# Implementing ScriptHookVDotNet Library
1. Select Tools -> NuGet Package Manager -> Manage NuGet Packages for Solution...
![image](https://user-images.githubusercontent.com/126190439/222800028-537d104c-0b78-4e13-b91d-a7af33e49521.png)
2. In the **Browse** section, **Search** for **ScriptHookVDotNet** and select **ScriptHookVDotNet3** or whatever version is the latest available to you.
![image](https://user-images.githubusercontent.com/126190439/222800450-5b3f0fbf-ea38-48a2-a949-f677754ae1ef.png)
3. A new window will appear to the right, select your projects name, in this case
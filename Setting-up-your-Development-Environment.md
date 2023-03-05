# Development Environment
Your game is ready to accept scripts, but we also need some software to develop these scripts. There are a lot of powerful tools out there called IDE’s (Integrated Development Environment). For our specific purpose of developing GTA V Scripts using **ScriptHookVDotNet** I recommend:  

• Free: [Microsoft Visual Studio](https://visualstudio.microsoft.com/free-developer-offers/)  

**Note**: _Microsoft often change their URL route for downloading Visual Studio so if the link is broken search for “Visual Studio Community Edition” on Google and find the link from Microsoft._  

Normally I prefer **Rider** (by JetBrains), however for developing mods for Grand Theft Auto V, Visual Studio seems like the overall better pick that helps speed up the process of building scripts directly into our GTA V ‘scrips’ folder. The team behind **ScriptHookVDotNet** also recommends **Visual Studio**, and Visual Studio Community is 100% Free for private developers or open-source code.

## Setting up Visual Studio
1. Run the Visual Studio Installer you've just downloaded.
2. In the **Available** tab find **Visual Studio Community** and select **Install**.
![image](https://user-images.githubusercontent.com/126190439/222792495-3b21f627-4d44-48ed-8f03-d9abbe2a8c9e.png)
3. A new window appears, under the **Workloads** section find **.NET Desktop Development** and select it. You can unselect any of the other **Workloads** if some are selected. Then **Install**
![image](https://user-images.githubusercontent.com/126190439/222792714-96600286-415e-4887-87c9-de8c1be3bb5f.png)
4. **IMPORTANT!**: While installing **Visual Studio**, go grab some **coffee** or some snacks.
5. Once installed, open **Visual Studio** and select **Create a new project**
6. A huge list of different templates to base your project on is now available. To narrow it down select **C#** from the **Languages** dropdown, **Windows** from the **Platforms** dropdown and **Library** from the **Project Types** dropdown(see image in next step, you can also search for the library)
7. Select the template **Class Library (.NET Framework)** and hit **Next**
![image](https://user-images.githubusercontent.com/126190439/222793366-9543e94c-3ade-493c-9bf0-b6775803dc06.png)
8. Give the Project a **name**, select a **location**(select a location that is easy for you to find), select the **.NET Framework** that was installed previously in the **Requirements** section (in my case **.NET Framework 4.8**) and hit **Create**
![Create Project](https://user-images.githubusercontent.com/126190439/222807412-63d54586-b5aa-43d1-8d12-fce3d1c8ff84.png)
9. Once created you should be taken to **Class1**  

### Applying latest C# language support  
I prefer to use the latest stable version of C# for all of my projects. You don't have to, but if you want to, you can follow the steps below

1. Locate your mod folder. e.g. _C:\Users\username\Desktop\GTA V Mod Tutorials\Tutorial\Nuclei\Nuclei_
2. **Open** your **.csproj** file, in my case **Nuclei.csproj**
3. Add the following **```<LangVersion>11.0</LangVersion>```** to the first **```<PropertyGroup>```** section, like so
```XML
  <PropertyGroup>
    <Configuration Condition=" '$(Configuration)' == '' ">Debug</Configuration>
    <Platform Condition=" '$(Platform)' == '' ">AnyCPU</Platform>
    <ProjectGuid>{E4275E9C-9F97-481C-BDF4-71C86111FB08}</ProjectGuid>
    <OutputType>Library</OutputType>
    <AppDesignerFolder>Properties</AppDesignerFolder>
    <RootNamespace>Nuclei</RootNamespace>
    <AssemblyName>Nuclei</AssemblyName>
    <TargetFrameworkVersion>v4.8</TargetFrameworkVersion>
    <LangVersion>11.0</LangVersion> <!--This line-->
    <FileAlignment>512</FileAlignment>
    <Deterministic>true</Deterministic>
  </PropertyGroup>
```
4. **Save** the file.
5. **Visual Studio** will now prompt you for making changes outside the environment, click the **Reload All**  
![image](https://user-images.githubusercontent.com/126190439/222962955-f65cf665-7313-4f84-9f1f-f687cd0c82ae.png)

**C#** is now updated to the latest version.  

## Integrating ScriptHookVDotNet in Visual Studio
# Visual Studio and NuGet Packages
We’re almost there, but in order for our IDE to understand our ScriptHookVDotNet library, we need to add some reference to it – there are a few ways to add reference to external libraries, but we’ll use something called **NuGet Package Manager** which is a built in tool for **Visual Studio**.

### Implementing ScriptHookVDotNet Library
1. Select Tools -> NuGet Package Manager -> Manage NuGet Packages for Solution...  
![image](https://user-images.githubusercontent.com/126190439/222800028-537d104c-0b78-4e13-b91d-a7af33e49521.png)  

2. In the **Browse** section, **Search** for **ScriptHookVDotNet** and select **ScriptHookVDotNet3** or whatever version is the latest available to you.  
![image](https://user-images.githubusercontent.com/126190439/222800450-5b3f0fbf-ea38-48a2-a949-f677754ae1ef.png)  

3. A new window will appear to the right, select your projects name, in my case I've called my mod **Nuclei**, then hit **Install** - click **OK** and **Accept** to the pop-up windows about making changes to **Visual Studio** if they appear.  
![image](https://user-images.githubusercontent.com/126190439/222802152-bc3247c8-a86c-4c97-837f-1c2e1a150b7c.png)  

4. Close the **NuGet - Solution** tab  
![Close NuGet](https://user-images.githubusercontent.com/126190439/222803177-10853858-0a11-482b-aeb7-c910e014e8fa.png)  

5. In your **Solution Explorer** to the right, click **References** and make sure that **ScriptHookVDotNet3** is now part of your references  
![image](https://user-images.githubusercontent.com/126190439/222803471-27d1cf9c-d449-4853-97df-9ccb71beb4ba.png)  

**Note**: _If you accidentally closed your **Solution Explorer** you can open it again by going to **View > Solution Exploderer**_  
![image](https://user-images.githubusercontent.com/126190439/222803740-186495e1-d9b3-40e4-8b25-be73f6337321.png)  

6. **Right-Click** **References** in the **Solution Explorer** under your Project (Nuclei)  
![image](https://user-images.githubusercontent.com/126190439/222812398-4be7762f-4a50-45e8-92e9-d2f3a6a16b38.png)  

7. Click **Add Reference...**
8. Under **Assemblies** click the **Search Bar** and search for **System.Windows.Forms** and check it and hit **OK**  
![image](https://user-images.githubusercontent.com/126190439/222812264-42fdbc16-b406-4326-ac89-a89e534c85db.png)  

Congratulations, you've now successfully setup **Visual Studio** to work with **ScriptHookVDotNet**, now the most tedious part is over and you're ready to develop your first mod.  

## Conclusion
In this section we've set up **Visual Studio** - this is where all our code is produced. As we begin to develop our **Scrip** we'll go through the features used in **Visual Studio** throughout this course.

[Previous](https://github.com/KimonoBoy/SHVDN-Tutorial/wiki/Installing-ScriptHookVDotNet) [Next](https://github.com/KimonoBoy/SHVDN-Tutorial/wiki/Integrating-ScriptHookVDotNet-in-Visual-Studio)
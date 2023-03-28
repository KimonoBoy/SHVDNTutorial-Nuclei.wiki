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
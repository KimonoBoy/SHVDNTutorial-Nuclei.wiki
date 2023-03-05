# Visual Studio and NuGet Packages
We’re almost there, but in order for our IDE to understand our ScriptHookVDotNet library, we need to add some reference to it – there are a few ways to add reference to external libraries, but we’ll use something called **NuGet Package Manager** which is a built in tool for **Visual Studio**.

# Implementing ScriptHookVDotNet Library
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

[Previous](https://github.com/KimonoBoy/SHVDN-Tutorial/wiki/Setting-up-your-Development-Environment) [Next](https://github.com/KimonoBoy/SHVDN-Tutorial/wiki/Your-First-Script)

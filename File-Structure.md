In order to **organize our code**, we need to set up some sort of **File Structure**, there is no **ONE** way to do it, but I like to **organize** my **code** in **folders** with **associated names**.  

**UI**: _Containing all **User Interface Elements** such as **Menus**, **TextElements** and other **Elements**_   

**Services**: _Containing all services_  

**Scripts**: _Containing all scripts_  

**Enums**: _Containing all enums_  

**Helpers**: _Containing all Helper Classes such as Extension Classes and other useful utilities_  

And in each section divide them into smaller pieces such as **Vehicle**, **Player**, **Weapons**, etc. And in e.g. my **Vehicle** folder inside my **Menu** folder I add all **Menu** classes associated with **Vehicles** including my **VehicleSpawnerMenu**  

So for now let's just create the folders  

![image](https://user-images.githubusercontent.com/126190439/223243757-3c70fca3-4486-4e0a-aa71-69556d4c0aec.png)  

**Note**: _Remember to change the namespace when moving classes to new folders, e.g. ```namespace Nuclei;``` for **PlayerMenu** would be ```namespace Nuclei.UI.Menus.Player;```, but **Visual Studio** should notify you about this by the squickly lines beneath the namespace after moving the class_  

![image](https://user-images.githubusercontent.com/126190439/223245322-7e142517-e133-49ea-a16f-7a8c615641dd.png)

You can always reference the [Code](https://github.com/KimonoBoy/SHVDN-Tutorial) for the full file structure of our **Mod Menu**
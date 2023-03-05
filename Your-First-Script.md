# Hello GTA V
We'll create a very basic script that simply displays the message: "Hello GTA V" as a notification in the game.

## The Code
Open your **Class1.cs** file. (We don't care about the Class name for now)

Type in the following code in the **Class1.cs**

**Note**: _We'll break down the code later_

```C# 
using System.Windows.Forms;
using GTA;
using GTA.UI;

namespace Nuclei
{
    public class Class1 : Script
    {
        public Class1()
        {
            KeyDown += OnKeyDown;
        }

        private void OnKeyDown(object sender, KeyEventArgs e)
        {
            if (e.KeyCode == Keys.T) Notification.Show("Hello World!");
        }
    }
}
```

## Building The Script
Every time we make changes to our code and we want to update the game with the new Script, we'll have to build it.

To build the Script is easy.  
1. Click **Build** -> **Build Solution** (or hit **CTRL + SHIFT + B**)  
![image](https://user-images.githubusercontent.com/126190439/222813312-6f3de668-2f19-4083-b80e-9e3a0210b14c.png)  

### Locating the build **.dll** File
1. Right-Click your **Project (Nuclei)** -> **Open Folder in File Explorer**  
![image](https://user-images.githubusercontent.com/126190439/222816054-cbe63993-e483-49ad-afb5-a962a6665d34.png)  
2. Go to the **bin** -> **debug** and your path should look something like the following:  
**C:\Users\username\Desktop\GTA V Mod Tutorials\Tutorial\Nuclei\Nuclei\bin\Debug**

## Testing The Script
1. If **GTA V** is running, close it.
2. **Copy** the files inside the **bin/debug** folder.
3. **Navigate** to your **GTA V** folder.
4. Go to the **scripts** folder inside the GTA V folder.  
**Note**: _if **scripts** does not already exist, create a new folder named **scripts**_
5. Inside the **scripts** folder place all the files you've copied.
6. Start **GTA V** in **Story Mode**.
7. Press **T** and you should see the following  
![image](https://user-images.githubusercontent.com/126190439/222815261-2124450e-89f6-41ca-b15c-e8266cf3e963.png)  

[Previous](https://github.com/KimonoBoy/SHVDN-Tutorial/wiki/Integrating-ScriptHookVDotNet-in-Visual-Studio) [Next](https://github.com/KimonoBoy/SHVDN-Tutorial/wiki/Speed-up-your-development-process)
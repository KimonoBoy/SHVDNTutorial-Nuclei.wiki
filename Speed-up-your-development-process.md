# Easy there Adele
You can probably imagine that having to **build** the **script**, **copy** the **files**, **paste** the **files** in your **GTA V** **scripts** folder and **restarting** the **game** every time we make changes to our code is a tideous and time consuming task, but there's hope, we don't actually have to do any of the above.

## Reloading Scripts HotKey
We can reload our Scripts everytime we make changes, by applying a hotkey to our **ScriptHookVDotNet.ini** file  

1. Go to your **Grand Theft Auto V** folder where your **ScriptHookVDotNet** is installed.  

2. Find the **ScriptHookVDotNet.ini** and open it using any text editor such as **Notepad**.  

**Note**: The **ScriptHookVDotNet.ini** file might not show its extension, you might just see it as **ScriptHookVDotNet** and under the **Type** tab it's defined as a **Configuration File** or **Initialization File**  

3. Once opened, set the **ReloadKey** to a **HotKey** you know you'll never use for your mod. I prefer **Insert**  

![image](https://user-images.githubusercontent.com/126190439/222926754-944e96ae-8256-44b9-92ca-8eeed3a3a21a.png)  

4. **Save** the file.  

Now whenever you update your **.dll** files inside your **scripts** folder, you can simply reload all the scripts in the folder by hitting **Insert** (or whatever key you've picked)

## Reloading Scripts using the Console
We can also reload our **scripts** with no **HotKeys**  

1. **Press** the **F4** key to bring up the **Console**  

2. **Type** the following exactly **Reload()** and hit **Enter**  

Your **scripts** should now reload.

## Building directly to your scripts folder
Another neat thing we can do to help speed up our implementation stage, is to build the **.dll** files directly into our **scripts** folder from **Visual Studio**, with this we can make changes to our code, hit **CTRL + SHIFT + B**, tab back in to **GTA V**, hit **Insert** and see our updated mod changes.

1. In your **Solution Explorer**, **right-click** your **Project** (in my case **Nuclei**) and go to **Properties**  

![Properties](https://user-images.githubusercontent.com/126190439/222927023-bc97d3d0-422a-4bac-8728-f865c10d9372.png)  

2. A new Window should have appeared. To the far left, go to the **Build** tab, then under **Output** -> **Output Path** hit the **Browse** button.  

![image](https://user-images.githubusercontent.com/126190439/222927216-9b24a256-0465-493b-b1ab-6cfa66ba7fc9.png)  

3. Navigate to your **scripts** folder inside your **Grand Theft Auto V** folder and select the **scripts** folder.  

4. Hit **CTRL + S** to save the file and close the **ProjectName (Nuclei)** tab.

### Test
1. Make the following changes to your **First Script**  

**Class1.cs**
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
            if (e.KeyCode == Keys.T) Notification.Show("Hello GTA V - Adele Mania");
        }
    }
}
```  

2. **Build** the script - hit **CTRL + SHIFT + B** or **build** it from the **build** panel at the top.  

3. Tab back in to **GTA V** and hit **Insert**  

4. Press **T** - the game will freeze for a very short period (scripts are reloading) and then should display the new notification message.  

[Previous](https://github.com/KimonoBoy/SHVDN-Tutorial/wiki/Your-First-Script) [Next](https://github.com/KimonoBoy/SHVDN-Tutorial/wiki/Fix-Player-Script)  

## Note
We'll cover post-build events later 👍 

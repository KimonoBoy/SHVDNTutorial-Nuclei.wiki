# Fix Player Script
Previously we created a very boring **Script** that simply displays some text as a Notification in-game. Now we want to actually change something that is relevant for our Character, that is - restoring Health and Armor back to full.

## The Code
Replace your **Class1** code with the following  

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
            if (e.KeyCode == Keys.T)
            {
                Game.Player.Character.Health = Game.Player.Character.MaxHealth;
                Game.Player.Character.Armor = Game.Player.MaxArmor;
            }
        }
    }
}
```  

1. Build it: **CTRL + SHIFT + B**
2. Tab in to **GTA V** and **Reload** the script **Insert**
3. Press **T**

Your character's health and armor should now replenish.  

[Previous](https://github.com/KimonoBoy/SHVDN-Tutorial/wiki/Speed-up-your-development-process) [Next](https://github.com/KimonoBoy/SHVDN-Tutorial/wiki/The-real-Jouney)
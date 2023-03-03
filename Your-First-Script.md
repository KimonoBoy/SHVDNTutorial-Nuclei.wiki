# First Script
We'll create a very basic script that simply displays the message: "Hello GTA V" as a notification in the game.

## The Code
Open your **Class1.cs** file. (We don't care about the Class name for now)

Type in the following code in the **Class1.cs**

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
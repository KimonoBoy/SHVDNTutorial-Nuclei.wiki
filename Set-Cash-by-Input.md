In this section we'll **create** the **script** and the **service event** associated with the **Set Cash Item** in our **Player Menu**  

## The Code
1. **Copy** and **Paste** the below **code** to your **IPlayerService.cs Interface**  

**IPlayerService.cs**  
```C#
using System;
using Nuclei.Helpers.Utilities;

namespace Nuclei.Services.Player;

public interface IPlayerService
{
    BindableProperty<bool> IsInvincible { get; }
    BindableProperty<int> WantedLevel { get; }

    event EventHandler PlayerFixed;
    void FixPlayer();

    event EventHandler CashInputRequested;
    void RequestCashInput();
}
```  

2. Now **Visual Studio** will complain inside your **PlayerService.cs** that you didn't **implement** the **interface** properly  

![image](https://user-images.githubusercontent.com/126190439/229614258-8c94b5ac-f5af-422b-97ec-909ed1ffa085.png)  

    a. **Put** your **cursor** on the **word** with the **red squiggly line**  
    b. **Press** the following **CTRL + .**  
    c. In the pop-up that appears select **Implement Interface**  
  
  ![image](https://user-images.githubusercontent.com/126190439/229614569-44be5d3f-eac0-428c-abd1-d3d58d5da8cf.png)


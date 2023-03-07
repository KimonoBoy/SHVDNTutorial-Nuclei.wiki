# Services (& Interfaces)
A service is a class that provides a centralized way of managing various properties and actions related to a specific task. We use **Services** in our mod to act as a layer between our **User Interface (UI)** and the underlying **GTA V Game Engine**, this provides us with a convenient and consistent interface for other parts of our application to interact with a feature e.g. the Player or the currently **Character** being played.

## Creating our First Service
We'll create a **Service** for each **Feature** in our **Mod Menu**, when I say **Feature** I refer to e.g. **Player**, **Vehicle**, **VehicleSpawner**, **Weapon**, etc.  

In your **Services/Player** folder create a new class **PlayerService.cs**  

![image](https://user-images.githubusercontent.com/126190439/223262604-8dceb820-670e-4f12-a0b6-a616a5096f32.png)  

### Interfaces
Interfaces are "classes" with no functionality, they cannot be instantiated and do absolutely nothing - however they can define a blueprint for key features of the class deriving from it. Everything defined inside a **Interface** must be implemented by the **class** inheriting from it  

It's easier to grasp with an example

#### Example
**IPlayerService.cs**
```C#
namespace Nuclei.Services.Player;

public interface IPlayerService
{
    void FixPlayer();
    void SetInvincible(bool isInvincible);
    void SetWantedLevel(int wantedLevel);
}
```
**PlayerService.cs**
```C#
namespace Nuclei.Services.Player;

public class PlayerService : IPlayerService
{
}
```
![image](https://user-images.githubusercontent.com/126190439/223256146-0c989d29-5ef7-46eb-87bc-f8768d2c34d3.png)  

1. Try placing your cursor at the red squickly line, then clicking the small **Icon** to the left  

![image](https://user-images.githubusercontent.com/126190439/223259463-1bac8839-f1c3-4dae-9ba2-41e6098887df.png)

2. Then select **Implement Missing Members**  

![image](https://user-images.githubusercontent.com/126190439/223260017-f54ed7e3-b2f8-4e83-b1b1-b4cb16f14227.png)  

3. Make sure all **Interface Members** are checked and click **Finish**  

![image](https://user-images.githubusercontent.com/126190439/223260861-a61171bc-3386-4b85-9186-b9ef20508cf3.png)  

#### Conclusion
So the **Interface** defines the blueprint and the class implements the functionality of this blueprint.  

### Implementation
The **Service** main purpose in our case is to just 
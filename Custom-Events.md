# Events
In C#, events are a communication mechanism between objects, where one object (the publisher) notifies other objects (the subscribers) of something important. Events allow objects to communicate without being tightly coupled to each other.  

To create an event, you first declare a delegate, which is like a blueprint for a function. The delegate defines the signature of the methods that will handle the event. Next, you declare an event based on that delegate. When the publisher raises the event, all of the subscribers are notified and their event handlers are executed.  

You can learn more about events at [Events & Delegates](https://learn.microsoft.com/en-us/dotnet/csharp/events-overview)  

## Our First Custom Event
We'll create a very basic **Custom Event** that notifies the **PlayerScript** class when the **Fix Player** item has been activated, and then the **PlayerScript** class will react on this and **Restore Player Health and Armor**  

1. **Add** the following code to your **IPlayerService.cs** class  
**IPlayerService.cs**  
```C#
public interface IPlayerService
{
    event EventHandler FixPlayerActivated;
    void FixPlayer();
    void SetInvincible(bool isInvincible);
    void SetWantedLevel(int wantedLevel);
}
```  
**PlayerService.cs**  
Your **PlayerService** now complains about not implementing all **Interface Members** so implement them by putting your cursor at the red suickly line, wait for the **icon** to the left to appear, click it and select **Implement Missing Members**
2. I
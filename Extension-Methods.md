# Extension Methods
In **C#**, **Extension Methods** is the termonology of extending a **Class's** functionality without changing the **Class** itself. **Extension Methods** are helpful when we use different libraries such as **ScriptHookVDotNet** or **LemonUI** and we want to improve the functionality of these libraries without changing the source code. **Extension Methods** are static methods defined in a static class that extend the functionality of an existing class. They are defined by using the "this" keyword as the first parameter in the method definition, followed by the type of the class being extended. This allows extension methods to be called as if they were instance methods on the extended class.

You can read more about Extension Methods at [Extension Methods](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/extension-methods)  

To get a better understanding of **Extension Methods** let's go through an example  

## Example of a Extension Method
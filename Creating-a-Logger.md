Logging is an essential aspect of software development that helps developers monitor the application's behavior, detect and fix issues, and ensure its reliability and security. Therefore, it's highly recommended to include logging functionality in any software development project.  

In our software, the logger automatically records important information in a file, specifically logging any exceptions encountered by the user while interacting with our menu. If a severe exception occurs, the user may be prompted to consult the logs to identify the issue's root cause and when it occurred. However, it's important to note that the logs are intended for developers to diagnose and resolve errors and may not be user-friendly.  

## Creating a Log Class
Let's create a class that handles the task of logging to a file.

## The Code

1. In your **Helpers/Utilities Folder** create a new file called **Logger.cs**  

2. **Copy** and **Paste** the below **code** to your newly created **Logger.cs**  

```C#
using System;
using System.IO;

namespace Nuclei.Helpers.Utilities;

public class Logger
{
    private readonly string _logFilePath;

    public Logger(string logFilePath)
    {
        // Create the logs folder if it doesn't exist
        var logDirectory = Path.GetDirectoryName(logFilePath);
        if (!string.IsNullOrEmpty(logDirectory) && !Directory.Exists(logDirectory))
            Directory.CreateDirectory(logDirectory);

        _logFilePath = logFilePath;
        InitializeLogFile();
    }

    private void InitializeLogFile()
    {
        if (!File.Exists(_logFilePath))
            using (var file = File.Create(_logFilePath)) { }
    }

    public void Log(string message)
    {
        var timestamp = DateTime.Now.ToString("yyyy-MM-dd HH:mm:ss.fff");
        var logMessage = $"{timestamp} - {message}";

        using var streamWriter = new StreamWriter(_logFilePath, true);
        streamWriter.WriteLine(logMessage);
    }

    public void LogException(Exception exception)
    {
        Log($"Exception: {exception}");
    }
}
```  

## Code Breakdown
This is a simple logger class called Logger. This class is responsible for creating and writing logs to a file.

```C#
using System.IO;
```  

**System.IO** is an **Input/Output Library** for **.NET** that allows for **writing to** and **reading from** a file. 

```C#
private readonly string _logFilePath;
```

This is a private read-only field of type string that stores the file path of the log file.  

```C#
    public Logger(string logFilePath)
    {
        // Create the logs folder if it doesn't exist
        var logDirectory = Path.GetDirectoryName(logFilePath);
        if (!string.IsNullOrEmpty(logDirectory) && !Directory.Exists(logDirectory))
            Directory.CreateDirectory(logDirectory);

        _logFilePath = logFilePath;
        InitializeLogFile();
    }
```  

```C#
var logDirectory = Path.GetDirectoryName(logFilePath);
```  

The **Path.GetDirectoryName method** is called to **extract** the **directory path** from the **input logFilePath**. The **extracted directory path** is **stored** in the **logDirectory variable**.  

```C#
if (!string.IsNullOrEmpty(logDirectory) && !Directory.Exists(logDirectory))
```

The **!string.IsNullOrEmpty(logDirectory) method** checks **if** the **logDirectory variable** is **not null** or an **empty string** and the **!Directory.Exists(logDirectory) method** checks **if** the **directory specified** in **logDirectory** does **not exist**, **if it doesn't** it **proceeds** to **create the directory** below.

```C#
Directory.CreateDirectory(logDirectory)
```  

**Creates** a new **Directory**, but **only if** one does **not already exist**  

```C#
InitializeLogFile();
```

```C#
    private void InitializeLogFile()
    {
        if (!File.Exists(_logFilePath))
            using (var file = File.Create(_logFilePath)) { }
    }
```

This method is responsible for creating the log file at the specified path if it doesn't already exist. 

The using block ensures that the file stream created by File.Create(_logFilePath) is properly disposed of, which means the file is closed and any used resources are released after the file is created.  

"Wait a minute? I thought the using statement is for importing libraries?"  

Well, yes and no, I actually often interchange that myself, but e.g. **using System;** is a **using-directive**  

The using keyword in C# is used to define a scope for an object for which the object is properly disposed of after it has been used (removed from resources). The using statement is particularly useful when working with objects that implement the IDisposable interface, which provides a way to release unmanaged resources like file handles, network connections, or database connections.

When you use the using statement, the C# compiler automatically generates a try-finally block, and in the finally block, the Dispose() method is called on the object created within the using block. This ensures that the object's resources are properly released even if an exception is thrown within the block.

You can learn more about the using statement here [using statement](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/using)  

```C#
    public void Log(string message)
    {
        var timestamp = DateTime.Now.ToString("yyyy-MM-dd HH:mm:ss.fff");
        var logMessage = $"{timestamp} - {message}";

        using var streamWriter = new StreamWriter(_logFilePath, true);
        streamWriter.WriteLine(logMessage);
    }
``` 

```C#
var timestamp = DateTime.Now.ToString("yyyy-MM-dd HH:mm:ss.fff");
```  

The **DateTime.Now.ToString("yyyy-MM-dd HH:mm:ss.fff")** expression retrieves the current date and time as a DateTime object, and formats it into a string representation with the pattern "yyyy-MM-dd HH:mm:ss.fff". This pattern results in timestamps like "2023-04-05 15:30:10.123", where yyyy is the year, MM is the month, dd is the day, HH is the hour (00-23), mm is the minute (00-59), ss is the second (00-59), and fff is the fraction of a second (000-999).  

```C#
var logMessage = $"{timestamp} - {message}";
```

Formats the **log-output** 

**Example**  
```
2023-04-06 00:27:21.396 - Exception: Nuclei.Services.Exception.CustomExceptions.VehicleModelRequestTimedOutException: Loading of vehicle model timed out.
   at Nuclei.Scripts.Vehicle.VehicleSpawner.VehicleSpawnerScript.SpawnVehicle(VehicleHash vehicleHash) in \Nuclei\Scripts\Vehicle\VehicleSpawner\VehicleSpawnerScript.cs:line 38
```  

```C#
using var streamWriter = new StreamWriter(_logFilePath, true);
```  

This line creates a new StreamWriter object named streamWriter. The StreamWriter constructor takes two arguments: the first is the log file path (_logFilePath), and the second is a boolean that specifies whether to append the log data to the file or overwrite it. The value true is passed for the second argument, meaning the log data will be appended to the existing file.  

StreamWriter is a class in C# that belongs to the System.IO namespace. It is derived from the TextWriter abstract class and is used for writing characters to a stream, typically a file, in a specific encoding, such as UTF-8 or Unicode. StreamWriter is particularly useful for writing text-based data, like logs or configuration files.

```C#
streamWriter.WriteLine(logMessage);
```  

Writes the formatted log message (logMessage) to the log file. The WriteLine() method automatically appends a newline character at the end of the message.

And guess what the class for **Reading** files is named?

You're correct: **StreamReader** and we'll user it later!  
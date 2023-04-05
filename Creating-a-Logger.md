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


```C#
    public void Log(string message)
    {
        var timestamp = DateTime.Now.ToString("yyyy-MM-dd HH:mm:ss.fff");
        var logMessage = $"{timestamp} - {message}";

        using var streamWriter = new StreamWriter(_logFilePath, true);
        streamWriter.WriteLine(logMessage);
    }
``` 




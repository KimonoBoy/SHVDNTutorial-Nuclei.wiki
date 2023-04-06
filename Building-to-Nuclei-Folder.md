## Building to Nuclei Folder
So we've set-up a **logger** that **logs**, this **logs** to the **Nuclei/Logs** folder, but our **.dll** is placed in **scripts** - we want to place **everything** related to **Nuclei** in its own folder respectively.  

### Updating our Post-Build Events
1. **Right-Click** your **Project** and select **Properties**  

![image](https://user-images.githubusercontent.com/126190439/230352947-39078919-aefa-4e98-93e0-824c1cf6c7fe.png)  

2. In the **Build Events** under **Post-Build event command line** - **Copy** and **Paste** the following  

```
if not exist "C:\Program Files (x86)\Steam\steamapps\common\Grand Theft Auto V\scripts\Nuclei" mkdir "C:\Program Files (x86)\Steam\steamapps\common\Grand Theft Auto V\scripts\Nuclei"
COPY "$(TargetPath)" "C:\Program Files (x86)\Steam\steamapps\common\Grand Theft Auto V\scripts\Nuclei"
xcopy /y "$(TargetDir)$(TargetName).pdb" "C:\Program Files (x86)\Steam\steamapps\common\Grand Theft Auto V\scripts\Nuclei"
```  

![image](https://user-images.githubusercontent.com/126190439/230353176-2c4bb2ac-4c76-4104-8249-eeee179295c3.png)  

3. **Save** and **Build** your **solution**(See image below)  

4. **Remove** the old **Nuclei.dll** from your **scripts** folder(See image below)  

![image](https://user-images.githubusercontent.com/126190439/230353349-bfebbb89-94f1-4cc6-a631-1026e51a581a.png)  

![image](https://user-images.githubusercontent.com/126190439/230353562-7b1fd3e8-4ba7-4384-8334-bfd56930f968.png)  

## Note
In a .NET application, a .pdb (Program Database) file contains debugging and symbol information that is used by the debugger to help developers understand and troubleshoot issues in their code. The .pdb file is generated during the build process of a .NET application and contains information about the code structure, line numbers, variable names, and function names.

Advantages of including a .pdb file in a release of a .dll:

* Debugging: If an error occurs in the application, the .pdb file can help identify the exact location and nature of the problem, making it easier to fix.

* Faster Troubleshooting: Having a .pdb file available can speed up the debugging process and reduce the time it takes to diagnose and fix errors.

* Third-Party Debugging: The .pdb file can be used by third-party debugging tools to help diagnose issues in the application.

Disadvantages of including a .pdb file in a release of a .dll:

* Increased File Size: Including the .pdb file in a release of a .dll can increase the size of the file, which may cause performance issues, especially in cases where the .dll is frequently loaded and unloaded.  

* Security: Including the .pdb file in a release of a .dll can reveal sensitive information about the application's internal workings, such as function and variable names, making it easier for attackers to understand and exploit vulnerabilities in the code.  

In summary, including a .pdb file in a release of a .dll can be helpful for debugging and troubleshooting issues in the application, but it can also increase file size and reveal sensitive information about the code. It's important to carefully consider the trade-offs and determine if including the .pdb file is necessary for your specific use case.

Our code is **open-source** and therefor I include it - the **.PDB** might also expose information about the **developers** system and **username**  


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




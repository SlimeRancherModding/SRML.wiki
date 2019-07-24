# Introduction
Once you have an IDE setup, and SRML installed on an instance of Slime Rancher, you're ready to create your first mod!


## Creating the project
**If you already have a project you can skip to the section [Setting up the project](#setting-up-the-project)**

The first step in creating a mod is creating a **.NET Framework Class Library** Project

![.NET Framework Class Library](https://i.imgur.com/sZM0kAw.png)

Next, give your project a name and set it to target **.NET Framework 3.5** (if this option is not present, make sure you selected .NET Framework Class Library when creating your library, and not .NET Core or .NET Standard)

![.NET Framework 3.5](https://imgur.com/OYuTYCd.png)

## Setting up the project

Once you have your class library project targeting .NET 3.5 you can start setting it up for modding.

### Importing the references

The first step is importing all the DLLs that are required for mod development 
In the solution explorer on the right side of the screen, you'll find an option called **References**

![References](https://imgur.com/elvAhqo.png) 

Right click on this option and click **Add Reference...**

![Right click on references](https://imgur.com/ySzAnUr.png)

Once you get to this menu select the **Browse...** option in the bottom right corner

![Browse](https://imgur.com/jPHUlQF.png)

The DLLs you will need are located in `<slime rancher game folder>/SlimeRancher_Data/Managed` as well as `<slime rancher game folder>/SRML/Libs` and they include, **Assembly-CSharp.dll (NOT Assembly-CSharp-firstpass.dll), SRML.dll, 0Harmony.dll** and any UnityEngine DLLs you'll need for your mod (We'll start with  **UnityEngine.CoreModule.dll** for now)

![Managed](https://imgur.com/s1oPDxZ.png)

![Libs](https://imgur.com/d1lCnwH.png)

### Setting up the modinfo.json

Now that you have the correct DLLs imported it's time to make the file that allows SRML to recognize your mod as a mod.
This file is known as the **modinfo.json**

To create a modinfo.json, right click on your project in the solution explorer and select **Add->New Item...**

![Add Item](https://imgur.com/5eCIGcj.png)

Next, it'll ask you for the name and type of your new item. Make sure you select **Text File** and set the name to **modinfo.json** (make sure the extension is **.json** and not **.txt**)

![Create New File](https://imgur.com/soNmf8a.png)

As evidenced by it's name, the modinfo.json uses the **JSON File Format** which means you need to use JSON syntax when filling it out
Here's a sample modinfo.json:
![Sample modinfo](https://imgur.com/RPH1qb9.png)

If you'd like to copy and paste it as a template, it can be found right here (NOTE: DO **NOT** PUT COMMENTS IN YOUR FINAL MODINFO.JSON (comments are the // prefixed strings after each entry)):
```json
{
  "id": "myfirstmod",
  "name": "My First Mod", 
  "author": "veesus mikel heir", 
  "description": "This is the first mod I have ever made!", 
  "version":  "1.0" 
}
```

After you've filled out your modinfo.json to your liking, save it, and select it in your solution explorer. At the bottom of the solution explorer, you'll find a bunch of information about the file, as well as an option that reads, **Build Action**, click on it and select **Embedded Resource**. This will make the C# compiler include your modinfo.json in your mods final .dll, and allow it to be recognized by SRML

![Setting modinfo Build Action](https://imgur.com/FDZCAGq.png)

### Creating the ModEntryPoint

Your first mod is almost ready to run! But first you need to create an entry point for your mod to start execution at. SRML provides an abstract class for this called **ModEntryPoint** in the SRML namespace. SRML will auto-detect a class extending ModEntryPoint and run the code found in certain methods inside it, **PreLoad, Load, and PostLoad**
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

The first step is importing all the DLLs that are required for mod development 
In the solution explorer on the right side of the screen, you'll find 


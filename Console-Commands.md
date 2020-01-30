# Introduction

Sometimes, you will want to add a console command to your mod. This page will show you a method you can use when making a new console command.

# Setting Up the Class

Create a brand new class. The typical naming convention for command classes is a one or two word statement that describes the command, followed by Command. In this case, we will be naming ours "ExampleCommand"

![img1](https://i.imgur.com/KauEdN3.png)

# Creating the Command

For a command, there are three things used. The variables, Execute, and GetAutoComplete.

![img2](https://i.imgur.com/Dm3NRjN.png)

![img3](https://i.imgur.com/cdidhpA.png)

![img4](https://i.imgur.com/CwBCygp.png)

The sample code can be found here:

```csharp
using SRML.Console;
using System.Collections.Generic;

namespace MyFirstMod
{
    class ExampleCommand : ConsoleCommand
    {
        // The command's command ID; how someone using the console will call your command.
        public override string ID => "example";

        // What will appear when the command is used incorrectly or viewed via the help command.
        // Remember, <> is a required argument while [] is an optional one.
        public override string Usage => "example <argument>";

        // A description of the command that will appear when using the help command.
        public override string Description => "Does stuff and things.";

        // The code that the command runs. Requires you to return a bool.
        public override bool Execute(string[] args)
        {
            bool result = false;
            // Checks if the code has enough arguments.
            bool flag = args != null || args.Length == 1;
            if (flag)
            {
                SRML.Console.Console.Log("Hello World!", true);
                result = true;
            }
            else
            {
                SRML.Console.Console.LogError("Incorrect amount of arguments!", true);
                result = false;
            }
            return result;
        }

        // A list that the autocomplete references from. You must return a List<string>.
        public override List<string> GetAutoComplete(int argIndex, string argText)
        {
            // Checks which argument you're on.
            bool flag = argIndex == 0;
            List<string> result;
            if (flag)
            {
                result = new List<string>();
                result.Add("hello");
            }
            else
            {
                // If you don't need arguments, replace the if statement with this line of code.
                result = base.GetAutoComplete(argIndex, argText);
            }
            return result;
        }
    }
}
```

# Registering the Command

After writing the class for your new command, you will need to place a line of code registering your command within your ModEntryPoint.

![img5](https://i.imgur.com/CwBCygp.png)

`SRML.Console.Console.RegisterCommand(new ExampleCommand());`

# Testing Your Command

Build your mod, and then once you get into the game, check the console to make sure your command has registered correctly. If you have done it right, you will see your command in action!

![img6](https://i.imgur.com/VRFGhza.png)

Congratulations! You have built your first console command!
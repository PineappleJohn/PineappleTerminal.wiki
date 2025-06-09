# From scratch

Now you have your project setup, it's time to setup your command. <br>
* First, create a new script and add this:
```csharp
using PineappleMod.Console;
using System;
using System.Collections.Generic;
using System.Text;

namespace <YourNamespace>
{
    public class <YourClassName> : Command
    {
    }
}

```
> You will get an error about not implementing a method.

Then add these methods
```csharp
public override string GetCommandName() => "MyCommandName"; // The name of your command
public override string Namespace => "MyNamespaceName";
public override string GetOutput() 
{ 
     return "Hello, world"; // The output of your command
}
public override void OnExecute(string[] args) // This is when your command runs
{
}

```

If you build your Addon now and play, you'll notice that if you run <br>
```MyNamespaceName MyCommandName``` <br>
It will say "Hello, world"

# Examples
```csharp
using PineappleMod.Console;

namespace Time
{
    public class Set : Command
    {
        public override int RequiredArgs => 1;

        public override string Namespace => "Time";
        public override bool Enabled => NetworkSystem.Instance.GameModeString.Contains("MODDED_");
        public override string GetCommandName() => "set";
        public override string GetOutput()
        {
            return "Set time";
        }

        public override void OnExecute(string[] args)
        {
            var manager = BetterDayNightManager.instance;
            string timeString = args[0].ToLower();

            switch (timeString) {
                case "day":
                    manager.SetTimeOfDay(3);
                    manager.currentTimeIndex = 3;
                    break;
                case "night":
                    manager.SetTimeOfDay(0);
                    manager.currentTimeIndex = 0;
                    break;
                case "evening":
                    manager.SetTimeOfDay(7);
                    manager.currentTimeIndex = 7;
                    break;
            }
        }
    }
}
```
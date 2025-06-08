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

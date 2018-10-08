## Creating The Handler Class

Now that we created some commands, we need to create a handler to call the commands. This handler will take care of initialization and the calling of the commands.

The most important field in the class will be an object of type `CommandService`. This service is where the command lookup is stored, searched and handled.

```cs
public class MyCommandHandler
{
    private readonly CommandService _service;

    public MyCommandHandler()
    {
        _service = new CommandService();
    }
}
```

Next, we have to tell the service which modules to install. Every type that **derives from CommandModule**, is **public** and **non-static** will be treated as a module. See [[Defining Commands|Defining Commands]] for a valid example.

Since types are contained in assemblies, we have to tell the service from which assembly to install from. Most of the time this is either the **entry** or the **executing** assembly. We'll install the modules right after we initialize our service in the constructor.

```cs
_service.AddModulesAsync(Assembly.GetExecutingAssembly());
```

Now we successfully installed our commands!

What we need now is to actually handle the messages that get sent to the handler. We'll create a method that takes an `IMessage`, where data about messages is stored, and just execute it.

```cs
private void HandleCommand(IMessage msg)
{
    IExecutionResult result = _service.Execute(msg, 0);
    if (!result.IsSuccess)
    {
        Console.WriteLine($"{ result.Error }: { result.ErrorReason }");
    }
}
```

Okay, great! We execute the command that is passed inside the `IMessage`, and if an error occurrs we print it to the console.

## Creating Prefixed Commands

In some cases you might want to define prefixes for the commands, for example when implementing a chat system. In that case you can check if the message starts with a string prefix, and if it doesn't, just `return;`.

```cs
const string PREFIX = "/";

private void HandleCommand(IMessage msg)
{
    int argPos = 0;
    if (!msg.HasStringPrefix(PREFIX, ref argPos))
        return;

    IExecutionResult result = _service.Execute(msg, argPos);
    if (!result.IsSuccess)
    {
        Console.WriteLine($"{ result.Error }: { result.ErrorReason }");
    }
}
```

Note the addition of our `argPos` variable here. It tells the service where the actual command starts, after the prefix.

## Calling Commands

Since our `HandleCommand` method requires a parameter of type `IMessage`, we have to parse the string message that we want to handle.

```cs
string input = Console.ReadLine();
IMessage msg = new CommandMessage(input);

HandleCommand(msg);
```

And we're all done!
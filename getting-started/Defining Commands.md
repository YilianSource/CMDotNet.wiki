## Creating a module

CMDotNet uses a **module-based command system**, to make it easy to control your custom commands. To create a new command, add a new class and derive it from `CommandModule`. This tells the library that the commands from this class should be added to the command lookup when installing commands.

```cs
using CMDotNet;

public class ExampleModule : CommandModule
{

}
```

## Creating a command

To create the actual commands, **Attributes** will be used.  
The most important attribute for command definition is the `CommandAttribute`.

```cs
[Command("ping")]
public void Ping() 
{
    Console.WriteLine("Pong!");
}
```

Here we defined a new command called **ping**, that will print "Pong!" to the console when invoked. The command attribute takes one parameter, that will define the name of the command.

Another attribute that can be useful, is the `AliasAttribute`. This defines an array of aliases that can be used instead of the command name.

```cs
[Command("hello"), Alias("hi", "hey")]
public void SayHello() 
{ 
    Console.WriteLine("Hello!"); 
}
```

_Note that creating commands and aliases that share the same name will result in unexpected and faulty behaviours._

---

Continue with [[Creating Parametrized Commands|Creating Parametrized Commands]] to learn how to create commands that can be called with arguments!
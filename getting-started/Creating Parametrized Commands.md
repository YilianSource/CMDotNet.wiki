## Using Parametrized Commands

CMDotNet has the functionality of automatically parsing arguments that get passed into a method into primitive data types. This is absolutely essential, if you want to pass additional data to a command.

Primitive types ([built-in types](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/built-in-types-table)) are supported by default, meaning that you can pass the string representation of the type and it will be converted into the parameter.

For example:

```cs
[Command("square")]
public void Square(int n)
{
    int result = n * n;
    Console.WriteLine("The result was " + result + "!");
}
```

This command would be called via `square 5`, or any number that can be converted into an `int`.

Note that now the command `square` (without the passed argument) will no longer function, as it requires a parameter.

## Using Remainder Parameters

If you need an argument to stretch over several spaces, you can decorate the corresponding parameter with a `Remainder`-attribute.  
**Note that only the last parameters of a method will be detected as a remainder parameter!**

```cs
[Command("print")]
public void Print([Remainder]string text)
{
    Console.WriteLine(text);
}
```

This can now be called via `print hello!` or `print hello, this is a longer text`, anything that stretches over 1 or more arguments.

## Using `params`-Arrays

Another useful feature is the implemention of the `params`-arrays. It basically functions like the `Remainder`-attribute, but it feeds the remaining arguments into a typed array.

```cs
[Command("sum")]
public void SumNumbers(params int[] nums)
{
    int sum = 0;
    for (int i = 0; i < nums.Length; i++)
        sum += nums[i];
    Console.WriteLine($"The sum of the numbers is { sum }!");
}
```

---

What if we would want to use more advanced types for our methods though? We'll go through this topic in [[Creating custom argument types|Creating Custom Argument Types]].
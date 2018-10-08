## Creating The Custom Argument Type

Creating the custom argument type is as easy as creating a new class.

```cs
public class MyNumber
{
    public int Number { get; set; }
}
```

In order to be able to parse an argument to an object of type `MyNumber` now, we have to create a `TypeConverter`.

```cs
[TypeConverter(typeof(MyNumConverter))]
public class MyNumber
{
    public int Num { get; set; }

    public class MyNumberConverter : TypeConverter
    {
        public override bool CanConvertFrom(ITypeDescriptorContext context, Type sourceType)
        {
            return sourceType == typeof(string);
        }
        public override object ConvertFrom(ITypeDescriptorContext context, CultureInfo culture, object value)
        {
            return new MyNumber { Number = int.Parse(value.ToString()) };
        }
    }
}
```

In the method `CanConvertFrom` we check if the object can be converted from the specified type. Since the arguments will always have the type `string`, we can just check for that.

In the method `ConvertFrom` we define the actual conversion. Note that you have to treat `value` as a string in this context.

This allows you to use pretty much any type as a command parameter, as long as the type has a corresponding type converter.

---

Now that we learned how to create commands, we will create our first command handler in [[Creating Your First Command Handler|Creating Your First Command Handler]].
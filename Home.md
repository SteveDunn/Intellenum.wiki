Welcome to the Intellenum wiki!

# Creating items

You can specify instances of enums using either:

* `[Instance]` attributes, e.g. `[Instance("Standard", 1)]`
* `Instance` method calls in your static constructor, e.g.
```csharp
    [Intellenum]
    public partial class CustomerType
    {
        static CustomerType()
        {
            Instance("Standard", 1);
            Instance("Gold", 2);
        }
    }
```
* Inline static field definitions, e.g. `public static readonly CustomerType Standard = new("Standard", 1);`

Using the `Instance` attribute and method, you you specify the **Field Name** and the **Value** of the instance. The Field Name must be a valid C# field name.

Using inline field declarations (`new CustomerType...`), the **Field Name** is the name of the field, e.g. `Standard`.
You can also specify an **Enum Name** as the first parameter of the constructor. For instance, the example above could be: `public static readonly CustomerType Standard = new("Entry Level Customer", 1);`
You can then use the `FromName("Entry Level Customer")` method to find the entry, but still use `CustomerType.Standard` to access it.

For the instance methods, there will be an overload where you can provide both the **Property Name**, and the **Enum Name**, but this isn't done yet.

[todo: more to come]
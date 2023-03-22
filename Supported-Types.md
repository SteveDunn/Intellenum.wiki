C# enums support the following types:

`byte, sbyte, short, ushort, int, uint, long, ulong`

All of these can be represented as compile time constants in C#.

`decimal` is a bit different; it can be represented as a constant, but can't be fully evaluated at compile-time.

Unlike tranditional enums, Intellenum supports `decimal`, as well as other types that implemented `IComparable`. 

Things to note with custom types:

* lookup is slower - if the type is a compile time constant, Intellenum generates a switch expression which is faster than a hash lookup, but for non compile time constants, a hash-based lookup is needed

If you have a type `Foo`, then a lookup of that would be...

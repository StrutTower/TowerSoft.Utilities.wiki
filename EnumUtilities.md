# EnumUtilities
Utilities to help working with Enums. The following examples will use this enum for the examples.

```csharp
public enum TestEnum {
    [Display(Name = "Value 1")]
    Value1 = 1,
    [Display(Name = "Value 2")]
    Value2,
    Value3,
    [EnumOrder(52)]
    Value5,
    [EnumOrder(53)]
    Value6,
    [EnumOrder(51)]
    Value4,
}
```

## GetEnumDisplayName()
If the enum value has the DisplayAttribute Name set, it will return the display name otherwise it returns the normal .ToString() value for the enum.

```csharp
string displayName = EnumUtilities.GetEnumDisplayName(TestEnum.Value1);
// return 'Value 1'

string displayName = EnumUtilities.GetEnumDisplayName(TestEnum.Value3);
// return 'Value3'
```

## EnumGetOrderedValues()

```csharp
List<TestEnum> values = EnumUtilities.EnumGetOrderedValues<TestEnum>();
// returns
//    Value1
//    Value2
//    Value3
//    Value4
//    Value5
//    Value6

// Compared to the standard way to get enum values in C#
List<TestEnum> values = Enum.GetValues<TestEnum>().ToList();
// returns
//    Value1
//    Value2
//    Value3
//    Value5
//    Value6
//    Value4
```
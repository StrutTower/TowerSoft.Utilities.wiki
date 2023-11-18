# Object Extensions

## TrimProperties()
Detects any string properties on the object and runs the [SafeTrim()](String%20Extensions#safetrim) function on them. Does not run recursively.

```csharp
Person person = new() {
    FirstName = " John ",
    LastName = "Smith   "
};

person.TrimProperties();

// person.FirstName == "John"
// person.LastName == "Smith"
```

## IsGenericList()
Check if the object is a List<> without checking the generic type of the list

```csharp
List<Person> people = new();
bool isList = people.IsGenericList();
// returns true;

string testString = "Test String;
bool isList = testString.IsGenericList();
// returns false;
```
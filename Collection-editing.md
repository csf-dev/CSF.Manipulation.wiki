When a specification edits a collection, that collection must implement `ICollection<T>`.

# Notes
* When performing operations upon collections, it is expected that some of the operations may need to use extension methods, since for editing-and-removing items, there must be a way of selecting the item(s) that are to be manipulated.  The standard implementation of `ICollection<T>` won't do that though.

# Modifications
## Add item to collection
This adds a new item (value) to the collection.  This can be handled without need for an extension method, since the `.Add(T)` method gives us everything that we need.

## Edit item in collection
This edits an existing item (or potentially items) within the collection.
* It will need some mechanism of specifying a predicate for selecting the item(s) that are to be edited.
  * This would have to be an extension method, such as `.EditWhere(Func<T,bool> predicate, MatchCount expectedCount)`.
  * That `MatchCount` type refers to the predicate match count section (below).
* The return value is a specification of the type that the collection contains.
* That specification tracks the modifications to be made to the object(s).

## Remove item from collection
This removes all of the matched items (matched by a predicate) from the collection.
* Like editing, it will need a mechanism of specifying the predicate, such as an extension method like `.RemoveWhere(Func<T,bool> predicate, MatchCount expectedCount)`.
  * That `MatchCount` is a reference to the predicate match count section (below).

# Predicate match count
When matching items to edit/remove using a predicate, for safety it will be possible to indicate how many matches are expected, using the `MatchCount` type.  This is a value type (an immutable `struct`) with a design similar to:

```csharp
public struct MatchCount
{
  int _lowerBound, _upperBound;

  private MatchCount(int lowerBound, upperBound)
  {
    _lowerBound = lowerBound;
    _upperBound = upperBound;
  }

  public bool IsInExpectedRange(int actualCount)
  {
    // Checks that actualCount is between the lower and upper bounds.
    // Any negative value in the bounds indicates that the bound is to be ignored.
    // The bounds are inclusive.
  }
}
```

This type should have static convenience methods that create instances of MatchCount (and the corresponding values of lower/upper bound):
* `One()` (1, 1)
* `NoMoreThanOne()` (0, 1) - this is the default
* `Any()` (0, -1)
* `AtLeast(int x)` (x, -1)
* `AtMost(int x)` (0, x)
* `Between(int x, int y)` (x, y)

If, when running a preview or an 'execute', the correct number of items are not matched then an exception is raised.

When a specification edits a collection, that collection must implement `ICollection<T>`.

# Notes
* When performing operations upon collections, it is expected that some of the operations may need to use extension methods, since for editing-and-removing items, there must be a way of selecting the item(s) that are to be manipulated.  The standard implementation of `ICollection<T>` won't do that though.

# Modifications
## Add item to collection
This adds a new item (value) to the collection.  This can be handled without need for an extension method, since the `.Add(T)` method gives us everything that we need.

## Edit item in collection
This edits an existing item (or potentially items) within the collection.

### Selecting the item(s) to edit
There will need to be some mechanism of specifying a predicate for selecting the item(s) that are to be edited, this would have to be an extension method.  Most of the time we want to be descending into collections, what we actually want to edit is an entity that we will identify by its identity.  Because of this, we can provide a shortcut/convenience extension method:

```csharp
public static class CollectionExtensions
{
  ISpecification<TContained> EditWhere<TContained>(this ICollection<TContained> collection,
                                                   Func<TContained,bool> predicate,
                                                   MatchCount expectedCount);

  ISpecification<TContained> EditEntity<TContained>(this ICollection<TContained> collection,
                                                    object id)
    where TContained : IEntity;

  ISpecification<TEdited> EditWhere<TEdited,TContained>(this ICollection<TContained> collection,
                                                        Func<TEdited,bool> predicate,
                                                        MatchCount expectedCount)
    where TEdited : TContained;

  ISpecification<TEdited> EditEntity<TEdited,TContained>(this ICollection<TContained> collection,
                                                         object id)
    where TContained : IEntity, TEdited : TContained;
}
```


The `EditEntity` method calls `.EditWhere` behind the scenes but the `predicate` parameter can already be filled in with `x => x.Id == id` and `expectedCount` can be pre-filled with the `NoMoreThanOne()` option, since we are expecting to identify a single instance.

The `expectedCount` parameter (and the `MatchCount` type) refers to the predicate match count section (below).

The return value of the `.EditWhere` and `.EditEntity` methods is a modification specification itself.  It is of the type of object contained within the collection.  There is also need to provide generic overloads of these methods that coerce the specification type to a derived type of the collection type (`TEdited` in the examples above).  For example, if we were descending into an `ICollection<IPerson>` then we might know that the person with identity = 5 is in fact an instance of `Manager`, and we may wish to use the functionality of a manager type when we edit its specification.  So, we need to provide a generic type parameter in order to force that cast and force the creation of an appropriate specification instance.

## Remove item(s) from a collection
This removes all of the matched items (matched by a predicate) from the collection.

### Selecting the item(s) to remove
The mechanism for selecting items to remove can work in exactly the same way as when editing, except that no specification is generated or returned.

Two methods can be provided, working in essentially the same way as above:

`.RemoveWhere(Func<T,bool> predicate, MatchCount expectedCount)` and `.RemoveEntity(object id)`.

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
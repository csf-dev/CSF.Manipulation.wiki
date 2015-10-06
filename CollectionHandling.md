Collections are problematic, because:

* They tend to be read-only properties (not set in the same way as others)
* They are manipulated via method calls (Add/Remove)
* There are sometimes multiple methods which can be called to Add/Remove
* The app logic will select elements to be removed, or may insert elements at a specific position in an ordered list
* The app logic may select elements from the collection to be modified

# Functionality to handle
The use-cases that I must be able to handle are:
* `ICollection<T>.Add(T)`
* `ICollection<T>.Remove(T)`
* `IList<T>.get_Item[int]`: _this is the standard indexer getter_
* `IList<T>.set_Item[int]`: _this is the standard indexer setter_
* _Some way of using Linq to select elements to modify_
* _others?_

# Selecting elements
Here are some ideas I have had for the selecting of elements to work with:

## Custom Linq provider
I can write my own Linq provider, which I can use for querying collections which
I am to modify.

This would look something like:

```csharp
myEntity.SomeCollection
    .CreateQuery()
    .Where(x => x.Foo == "Bar");
```

The `CreateQuery` method would return an `IQueryable` implementation which uses my
custom Linq provider. This then returns a special proxy upon enumeration which tracks
the edits performed upon it.

### Pros
* The API is similar to how we would manipulate the real instance.
* We have functionality like .Where, .First and the like ready-written.

### Cons
* Things like the following wouldn't work as expected:

```csharp
var coll = myEntity.SomeCollection
  .CreateQuery()
  .Where(x => x.Foo == "Bar");
int i = 0;
foreach(var ent in coll)
{
  ent.Thing = i++;
}
```

The increment variable would only ever increment once and every resultant instance
would be set to the same value. The problem is that we only execute the loop once
because we have no idea how many matches we will receive when we iterate over the real
collection.

The core issue is that this is an implied closure. Because it isn't declared properly
it doesn't behave as it should.

## Linq with custom method
Like the previous idea, but using a custom method, which provides an `Action<T>`
delegate, which may be used to perform the edit action upon the instances.  It would
look something like:

```csharp
myEntity.SomeCollection
    .CreateQuery()
    .Where(x => x.Foo == "Bar")
    .Edit(x => {/* Edit action */});
```

### Pros
* Using an action, closures work as expected.

### Cons
* API is a bit alien, compared to how we would normally edit a collection.

## Extension method
Back to the original plan, we could use an extension method to do this work:

```
myEntity.SomeCollection
   .Edit(x => x.Foo == "Bar",
         x => {/* Edit action */});
```

The first parameter expresses a predicate by which elements are selected for
editing. The second is an action delegate executed upon the items. An additional
overload can be provided, taking three parameters (the extra coming between the two
existing ones) indicating an order by which to sort elements before executing the action
upon them.

This could be improved upon by making that edit method available to non-proxy types. In
that case it would perform the action upon the collection items immediately. For a proxy
type, it would store the edit action against the predicate for deferred execution.

### Pros
* Everything that this API exposes works as it would be expected to.
* The action delegate can be applied to a specification instance for examination.

### Cons
* The user has to use a non-standard API to make the edits.
* The edits have to be contained in an action delegate.

# Predicate match counting
An idea I had some time ago was to ensure that the correct number of elements is matched
when a predicate is used to select elements.  This would use a system similar to Moq's
`Times` interface.  That way, if a predicate matches more or fewer elements than expected,
this can be intercepted and something done about it.
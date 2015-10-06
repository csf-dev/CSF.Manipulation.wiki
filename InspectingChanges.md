# In general
It must be possible to easily inspect the changes made to an object:

```csharp
public enum ModificationType
{
  // A property setter was called
  PropertySet,
  
  // A property getter was used, resulting in creation of a recursive
  // specification
  RecursiveModification,
  
  // A collection's state was altered (new/removed members, or order
  // changed)
  CollectionAlteration,
  
  // Elements within a collection were altered (editing members without
  // changing the collection itself)
  RecursiveCollectionItemModification,
  
  // A method was called upon the object
  MethodCall,
  
  // An action delegate was registered with the specification,
  // encapsulating an atomic series of changes
  Action,
}

public abstract class Modification<TModified> where TModified : class
{
  // Gets the type of modification represented by the current instance
  public abstract ModificationType ModificationType { get; }
  
  // Applies the modification to an object instance
  public abstract void Apply(TModified applyTo);
}
```

Implementations of `Modification` may define their own properties etc, but this
way it will be possible to provide a collection of all of the modifications made,
for inspecting the changes.  This might be something like:

```csharp
public IEnumerable<Modification<TModified>> GetAllModifications();
```

# Modifications

## Property setter
The implementation of `Modification` for a property setter must store the
`PropertyInfo` for the property which is modified, plus the value stored within.

The implementation should be generic to the property type.

## Recursive
The implementation of `Modification` for a recursive modification must store
the specification which was created, and in turn all of its own modifications.

The implementation should be generic to the property type.

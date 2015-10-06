# Concept
The core concept of a modification specification is to provide an API which may be
manipulated in such a way as to record the intention to modify an actual object instance.

The changes to _the modification object_ may be inspected and (for example) validated
and previewed.  Then - if the application deems that the change should go ahead _for real_,
the modifications may be automatically replayed onto the real object instance.

# Aims
The aims of a modification specification API are to provide an API which is as close as
possible to modifying the real object instance.  So - something like the following is possible:

```csharp
class Person
{
  public virtual int PrimaryKey { get; set; }

  public virtual string Name { get; set; }

  public virtual DateTime DateOfBirth { get; set; }
}

var personSpec = new ModificationSpecification<Person>();
personSpec.Stub.Name = "Fred";
personSpec.Stub.DateOfBirth = DateTime.Today;

// These changes may then be inspected, but they have not yet been applied to a real Person
// instance.

var realPerson = GetPersonFromDatabase(5);
personSpec.ApplyTo(realPerson);
```

The above is only pseudocode, and not an indication of the finalised API, but the idea is
still the same.  There should be a way of dynamically creating an object upon which the
changes may be performed.  This is the `Stub` object above.  The changes may then be
replayed/applied to a real instance with a single method call.

# Desired functionality
The core functionality desired can be expressed as:

* *Inspect* the changes made to an object instance
* *Preview* the state of the object, if those changes had been made for real
* *Apply* the changes to a real object instance
* *Create* a new object instance based on the specification

# High-level plan
The high-level plan is to leverage [Castle.DynamicProxy](https://github.com/castleproject/Core)
to provide that `Stub` object.  DynamicProxy can create a proxy type which overrides all virtual
members.  I may then intercept property access and method calls, in order to store what was done.

For the *Preview* functionality, I can overlay the stub over the real object in some manner.  Where
no change has been requested for a property, redirect any getter to the real object instance.  Where
a change has been requested, show the changed value.

# Technical planning
Here are some notes which I have made about specific aspects of the plan:

* [Creation of specification instances](CreatingSpecifications)
* [Handling collections](CollectionHandling)
* [Handling property getters and setters](PropertyHandling)
* [Handling other modifications](OtherModifications)
* [Capabilities of the API](ApiCapabilities)
* [Object model for inspecting changes](InspectingChanges)

# Origins of this project
This project had its origins in various places, including:

* This feature (before it was branched away as a new project) originally came to life on a [now-closed issue](https://github.com/csf-dev/CSF.Core/issues/9) of [CSF.Core](https://github.com/csf-dev/CSF.Core)
* ~~Some initial ideas for the project were created in an old [feature branch](https://github.com/csf-dev/CSF.Core/tree/feature_modification-request) of [CSF.Core](https://github.com/csf-dev/CSF.Core)~~ _this branch has been deleted, all useful information has been copied to this wiki_
* ~~Also, some notes and ideas were also recorded within [this gist](https://gist.github.com/craigfowler/5166385)~~ _this gist has been deleted, all useful information has been copied to this wiki_

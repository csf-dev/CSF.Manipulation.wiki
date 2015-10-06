I have decided that specifications will use a two-object solution.  That is, there
will be separate _controller_ and _stub_ objects.

The controller object will contain the functionality to inspect the changes, configure
the specification, apply changes and preview.  The stub object will (as much as
possible) mimic the functionality of the type that the specification manipulates.

The stub object would be available as a member of the controller object, and the
constructor would create a controller.  Thus, things would look similar to how
[Moq](https://github.com/Moq/moq4) works.

# Rationale
The rationale for this approach is:

* Providing a separate API for the object to be manipulated, and the controller object makes it easier for the developer to understand the API.
* It means no messing with interfaces and casting to get the right functionality.
* There is reduced danger of namespace clashes between member names.

## Using factories
I see no technical reasons why a constructor couldn't be used for creating specification
instances (just like Moq).  But - again like Moq - it might be beneficial to provide a
factory instantiation.  Probably there is only value in doing this if there is a
non-trivial amount of configuration which could be provided to a specification instance.
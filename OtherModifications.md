Other modifications that we might wish to handle:

_TODO: These notes are a little messy and need tidy-up._

# Method calls
Handling method calls could be performed by intercepting the call
and storing the method info plus a collection of the parameter values.

Any time a method is executed on a proxy, it should return the default
value for its return type.

## Side effects
It is impossible to know when a method has side-effects, so it should
generally be the policy that the actual method implementation is never
executed unless the user specifically requests so.  The method call is
always mocked and stubbed out by default.

For both the specification and the 'preview' functionality:

* The user can provide a static value to be returned
* The user can provide a Func<> to use in order to calculate a value to be returned

I see this working via a setup-based system, a bit like Moq.

# Thread safety
It has occurred to me that these proxy objects should never be considered
thread-safe.  Unless I add locking logic to them (for a number of things),
then they won't handle being modified by a number of different threads.
Personally I am swaying towards not adding that locking logic, and instead
documenting them as not-thread-safe.

# Action delegates
It should be possible to wrap modifications within an action delegate. When
this is done, a special mechanism should be used to create that delegate
instance and to ensure that associated modifications are associated with
that delegate. They should not be mingled with other modifications, but
kept using the delegate as a container.

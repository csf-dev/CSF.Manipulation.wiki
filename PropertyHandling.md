Simple property getters and setters are quite easy to handle.  If the setter is called
then the value set into the property is stored as part of the modification.

If a getter is called then:

* If the property type is a value type then:
  * If the setter has been called previously then return the value stored by the setter
  * Otherwise, return a new default instance of that value type
* If the property type is a reference type then:
  * If the property setter has been called previously, then return the value stored by the setter
  * Otherwise, if the property type is suitable for proxying (we can build a change specification for it) then return a new change specification instance (and store that instance as if it had been stored via a setter)
  * Otherwise, return a default value for that type

This way, we may provide recursive modification into child properties.


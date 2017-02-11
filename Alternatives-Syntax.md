### Alternatives syntax

__The Alternatives syntax has currently been removed. It will be reimplemented later (post 1.0)__


~~There is also a convenient syntax for declaring base classes directly, using the `alternatives` attribute of the 
`Field` annotation. `alternatives` takes a list of classes for which shortcut methods will be created. See the 
following example:~~
 

~~*Future plans for this are to automatically strip the base class name from the method names (i.e. when all subclasses
end with the name of the parent class - as in the example above - the base class name could be removed,
leading to `maven`, `gradle` and `project` as the allowed names.*~~

 
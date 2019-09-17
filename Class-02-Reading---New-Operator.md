The _new_ operator creates an instance of a built-in or user-generated object that has a constructor function. The object type is first defined by writing a function that includes the name of the object type and its properties. 
When you then declare a new instance of the object type, you can include a list of values as parameters to set up the object. 

It can be used to:
* Create a blank JS object
* Links an object to another object
* Pass a new object in a _this_ context
* Return _this_ if the function doesn't return its own object

Properties can be added or reassigned to these objects after they're defined. You can also add properties to previously defined types in general using the Function.prototype property. This will overwrite previously defined values the object might have for that property.  
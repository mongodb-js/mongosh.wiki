Here are errors specific to Mongosh that you might encounter. 

## MongoshWarning
A warning for the user that does not stop execution for when mongosh is unable to complete a non-critical task. For example, when a history file is not able to be created you will get a warning that history will not be persisted. This will not interrupt your current session.

## MongoshRuntimeError
A runtime error has occurred. Currently not thrown anywhere.

## MongoshInternalError
An internal error has occurred. If you see this error please file a bug report under our Jira project and attach the log file. Please see the Logging section to see how to obtain the log file.

## MongoshInvalidInputError
The input provided by the user is not valid. This is most often thrown when the user is trying to modify the Mongosh Shell API objects or their methods. It is also thrown when Mongosh is unable to infer the type of Mongosh API objects. See the following examples:

### Dynamic attribute access for shell API classes.

__Example of valid code:__
```shell
> db.coll.insertOne({})
> db[‘coll’].insertOne({})
```

__Example of invalid code:__
```shell
> function get_name(s) {
    return ‘coll’;
  }
```
or, 
```shell
> db[get_name()].insertOne({})
MongoshInvalidInputError: Cannot access Mongosh API types dynamically.
If you are accessing a collection try Database.get(get_name()).
```

__Explanation:__
It is not possible to access shell API attributes dynamically. Direct access, via dot-notation or bracket notation with strings or integers, is valid. This applies for all mongosh API objects, like db. If you need to dynamically generate collection names, please use the `db.getCollection(...)` function. 

### “this” keyword outside of class method
__Example of valid code:__
```shell
> .editor
// Entering editor mode (^D to finish, ^C to cancel)
class Test {
  constructor() {
    this.value = 'myValue';
  }
  myFunc() {
    this.value++;
  }
  myOtherFunc() {
    this.myFunc();
  }
}
```
__Example of invalid code:__
```shell
> this
MongoshUnimplementedError: Unable to handle 'this' keyword outside of method definition
```

__Explanation:__
Because Mongosh needs to be able to infer when API methods are called at compile-time, syntax in which that would be impossible is not allowed. Because the `this` keyword can be used before it is defined, it is not supported at this time.

### Pass a Mongosh API object, method or helper function that calls a Mongosh API helper method to a function.

__Example of valid code:__
Since all API objects are global, there should not be much need to pass them as arguments to functions. 

__Example of invalid code:__
```shell
> function customFunc() { }
> customFunc(db)
MongoshInvalidInputError: Cannot pass a Mongosh API object as an argument to a function
> customFunc(db.coll.insertOne)
MongoshInvalidInputError: Cannot pass a function that calls a Mongosh API method as an argument
> customFunc( () => db.coll.insertOne() )
MongoshInvalidInputError: Cannot pass a function that calls a Mongosh API method as an argument
```
__Explanation:__
Because Mongosh needs to be able to infer when API methods are called at compile-time, you cannot pass API methods to custom or outside functions because the type inferencer cannot guess what type arguments are if the function is defined via an earlier shell line input. This also applies to functions that call shell API methods.
### Reassign a Mongosh API object attribute
__Example of invalid code__
```shell
> db.coll = 'new_value'
MongoshInvalidInputError: Cannot modify Mongosh type db
```
__Explanation:__
Mongosh API objects are read-only and will error if you try to assign to their attributes.

### Conditionally return or assign different Mongosh API objects.
__Example of valid code__
```shell
> x = true ? db.coll : db.coll2 // both types are Collection
> if (true) {
  y = db.coll;
} else {
  y = db.coll2;
}
$ mongosh > switch (value) {
  case a: 
    z = db.coll;
  case b: 
    z = db.coll2;
  Default:
    z = db.coll3;
}
> if (true) {
  return db.coll;
} else {
  return db.coll2;
}
```

__Example of invalid code:__
```shell
> x = true ? db.coll : db // not the same type
MongoshInvalidInputError: Cannot conditionally assign different Mongosh API types.
> if (true) {
  y = db.coll;
} else {
  y = {};
}
> switch (value) {
  case a: 
    z = db.coll;
  case b: 
    z = db.coll2; // not exhaustive
}
> function x() {
  if (true) {
    return db.coll;
  }
}
```

__Explanation:__
If any variable or function evaluates to a different Mongosh API object depending on a conditional, the type of the API object will not be inferrable and an error will be thrown. If there is any chance at the end of execution that a value could contain a Mongosh API type sometimes but not always, it will error.

### Why do we do type inference on Shell API objects?
Mongosh is built on top of the MongoDB node driver which has an asynchronous API. The MongoDB shell, however, has a synchronous user experience. In order to build a synchronous frontend on top of an asynchronous Node.js backend, we determine at compile-time via type inference the places where asynchronous shell API methods are called and insert the `await` keyword in front of the call so that the call is synchronous. There are some limitations of type inference, which are where we throw these errors.

## MongoshUnimplementedError
Thrown when the requested functionality is not supported. Feel free to make a feature request in UserVoice to request prioritization of certain features.

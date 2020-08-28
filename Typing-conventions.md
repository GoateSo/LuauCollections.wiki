# Typing Conventions
## general
- Any usage of `()` is to indicate a function which does not return anything, (eg: f: A=>())
- Any usage of `=>X` where X is some type in type descriptions is an alias of `()=>X`, which takes no parameters, and yields a value of type X
- Any usage of `X*` where X is some type in type descriptions represents a sequence of 0+ values of type X
- Any usage of `X|Y` where X and Y are types refers to a type union, where a variables can be either type 
- Any usage of `X?` where X is a type refers to an Optional type, where a variables can be of type X or nil 
- Any usage of `T[...]` is a type constructor,a call to a type constructor is in form `T[X]` for some type `X`, and can be thought of as `"T" of "X"`, eg. (Option[A]) 
- Any usage of uppercase `A` in type descriptions refers to the type of the values inside current Object (eg: `LList[A]`), any additional variables used in self for non-unary type constructors are explicitly mentioned at the top of page

## docs in code
- Any free type variables within the documentation is to indicate a certain type; all instances of that variable __within the documentation for a particular method are to be thought off as the same type__.
   - for example: if the documentation for `C.toList` had a free type variable `X`, then all instances of X in `toList` refer to the same type.
   - however, if `C.toList` and `C.toOption` both had a free type variable `X`, they are to be considered independent of each other

## wiki docs
- Any free type variables within the documentation of a certain function is to be documented as the first codeblock of the expanded doc (see doc conventions)

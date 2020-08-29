# Typing Conventions
## general
- Any usage of `()` as the return/parameter type of a function indicates that said function does not return/take anything meaningful. (eg: f: Int=>())
- Any usage of `=>X` for some type x is an alias of `()=>X`, which takes no parameters, and yields a value of type X
- Any usage of `X*` for some type x represents a sequence of 0+ values of type X
- Any usage of `X|Y` where X and Y are types refers to a type union. Where a variable can be of either one type or the other  
- Any usage of `X?` where X is a type refers to an Optional type, where a variables can be of type X or nil 
- Any usage of `T[...]` is a [type constructor](https://en.wikipedia.org/wiki/Type_constructor) with the name `T`,which builds a new type, denoted `T[X]` from a given type argument denoted `X`. This new type can be thought of as `T of X` (eg Option[Int]) 
- Any usage of `A` refers to the type of the values within `self` (eg: `String` in `LList[String]`), any additional variables used in `self` (like Either[E,A]) for non-unary type constructors are explicitly mentioned at the top of page

## docs in code
- All instances of a free type variable __within the documentation for a particular method are to be thought off as the same type__.
   - for example: if the documentation for `C.toList` had a free type variable `X`, then all instances of X in `toList` refer to the same type.
   - however, if `C.toList` and `C.toOption` both had a free type variable `X`, they are to be considered independent of each other

## wiki docs
- Any free type variables within the documentation of a certain function is to be documented as the first codeblock of the expanded doc (see method-doc conventions)

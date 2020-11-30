# List
Recursive list data structure

Comprised of two types of nodes

a singleton denoting the empty type
```
Empty
```
and a cons type
```
Cons(
    head,
    tail
)
```
 which can be combined to create a list of any length
```lua
Cons(1,Cons(2,Cons(3,Empty)))
```
## Exported Functions
#### `mkList(elems: A*):List[A]`
**Constructs a list from a given list of elements, if none are given, the empty list is returned**
<details>
<summary>expanded</summary>

> ``` v      : the given value ```
> ``` 
> returns: a new BinaryTree of type Leaf, containing the given value , or emp if none is given 
> ```

</details>

***

## Methods
#### `prepend(x:A):List[A]`
**pretty much an alias for cons(x,self); prepends given value to list**
<details>
<summary>expanded</summary>

> ```
> x : element to prepend
> ``` 
> ```
> returns: resulting List
> ```

</details>

***

#### `removeFirst(x:A):List[A]`
**Removes the first instance of a value in the list**
<details>
<summary>expanded</summary>

> ```
> x : element to remove
> ```
> ```
> returns: resulting List
> ```

</details>

***

#### `tails():List[List[A]]`
**returns a list of all tails of the list**
<details>
<summary>expanded</summary>

> ```
> returns: the resulting string representation
> ```

</details>

***

#### `collect(partial:A=>B?):List[B]`
**creates a list from applying a partial function over its values**
<details>
<summary>expanded</summary>

> ```
> B      : possible result type of partial function
> ```
> ```
> partial: partial function to be applied
> ```
> ```
> returns: resulting List
> ```
</details>

***

#### `reverse():List[A]`
**Reverses a Lists**
<details>
<summary>expanded</summary>

> ```
> returns: resulting List
> ```
</details>

***
#### `getLength():Int`
**gets the number of elements in the List**
<details>
<summary>expanded</summary>

> ```
> returns: number of elements in the List
> ```
</details>

***
#### `__call(index:Int):A`
**Get the element at the specified index**
<details>
<summary>expanded</summary>

> ```
> index: index to get
> ```
> ```
> returns: the value at that index
> ```
</details>

***
#### `update(index:Int,newVal:A):List[A]`
**Updates the value of the list at the given index to a given value**
<details>
<summary>expanded</summary>

> ```
> index: given index
> ```
> ```
> newValue: replacement value
> ```
> ```
> returns: the resulting list
> ```
</details>

***
#### `take(n:Int):List[A]`
**takes the first n elements of a List, and discards the rest**
<details>
<summary>expanded</summary>

> ```
> n : amount of elements to take
> ```
> ```
> returns: resulting List
> ```
</details>

***
#### `drop(n:Int):List[A]`
**complement to take; discards the first n elements of a List, and takes the rest**
<details>
<summary>expanded</summary>

> ```
> n: amount of elements to drop
> ```
> ```
> returns: resulting List
> ```
</details>

***
#### `slice(from: Int,to: Int):List[A]`
**takes a sublist given a starting and ending point**
<details>
<summary>expanded</summary>

> ```
> from: starting index
> to: ending index
> ```
> ```
> returns: resulting List
> ```
</details>

***
#### `takeWhile(pred: A=>Bool):List[A]`
**takes the first n elements of a List which fulfill the given predicate, and discards the rest**
<details>
<summary>expanded</summary>

> ```
> pred: predicate to fulfill
> ```
> ```
> returns: resulting List
> ```
</details>

***

#### `dropWhile(pred: A=>Bool):List[A]`
**discards the first section of a List which fulfill the given predicate, and keeps the rest**
<details>
<summary>expanded</summary>

> ```
> pred: predicate to fulfill
> ```
> ```
> returns: resulting List
> ```
</details>

***

#### `span(pred: A=>Bool):(List[A],List[A])`
**Splits this list into a prefix/suffix pair according to a predicate**
<details>
<summary>expanded</summary>

> ```
> pred: predicate to fulfill
> ```
> ```
> returns: the longest prefix of this list whose elements all satisfy the predicate, and the rest of this list respectively
> ```
</details>

***

#### `partition(pred: A=>Bool):(List[A],List[A])`
**returns a pair of, first, all elements that satisfy the predicate and, second, all elements that do not.**
<details>
<summary>expanded</summary>

> ```
> pred: predicate to fulfill
> ```
> ```
> returns: list of elements that satisfy predicate pred and a list of all elements that do not
> ```
</details>

***

#### `foldl(init:B,f:(B,A)=>B):B`
**applies a binary operation on an initial value and all elements of the List, going from left → right**
<details>
<summary>expanded</summary>

> ```
> B      : result type of binary operator
> ```
> ```
> init   : initial Value 
> f      : binary operation to be applied
> ```
> ```
> returns: result after binary operation is applied to all members 
> ```
</details>

***

#### `foldr(init:B,f:(A,B)=>B):B`
**Applies a binary operation to all elements of this List and a starting value, going right → left.**
<details>
<summary>expanded</summary>

> ```
> B      : result type of binary operator
> ```
> ```
> init   : initial Value 
> f      : binary operation to be applied
> ```
> ```
> returns: result after binary operation is applied to all members 
> ```

</details>

***

#### `scanl(init:B,f:(B,A)=>B):List[B]`
**applies a binary operation on an initial value and all elements of the List, going from left → right, keeping a list of the intermediate results**
<details>
<summary>expanded</summary>

> ```
> B      : result type of binary operator
> ```
> ```
> init   : initial Value 
> f      : binary operation to be applied
> ```
> ```
> returns: list of intermediate results after binary operation is applied to all members 
> ```
</details>

***

#### `scanr(init:B,f:(A,B)=>B):List[B]`
**Applies a binary operation to all elements of this List and a starting value, going right → left, keeping a list of the intermediate results**
<details>
<summary>expanded</summary>

> ```
> B      : result type of binary operator
> ```
> ```
> init   : initial Value 
> f      : binary operation to be applied
> ```
> ```
> returns: list of intermediate results after binary operation is applied to all members 
> ```

</details>

***

#### `reduce(f:(A,A)=>A):A`
**Applies a binary operation to all elements of this List from left → right , starting at the head of the List**
<details>
<summary>expanded</summary>

> ```
> f      : binary operation to be applied
> ```
> ```
> returns: result after binary operation is applied to all members 
> ```
</details>

***

#### `exists(pred:A=>Bool):Bool`
**Tests whether at least one elements of the List fulfill a predicate**
<details>
<summary>expanded</summary>

> ```
> pred   : predicate in question
> ```
> ```
> returns: whether any elements fulfilled the predicate
> ```
</details>

***

#### `forall(pred:A=>Bool):Bool`
**Tests whether all elements of the List fulfill a predicate**
<details>
<summary>expanded</summary>

> ```
> pred   : predicate in question
> ```
> ```
> returns: whether all elements fulfilled the predicate
> ```
</details>

***
#### `map(f:A=>B):List[B]`
**Applies a function on all members of an List, and returns the result**
<details>
<summary>expanded</summary>

> ```
> B      : the element type of the returned list
> ```
> ```
> f      : function to be applied 
> ```
> ```
> returns: new List which results from applying f to all elements of the tree 
> ```
</details>

***

#### `append(l2:List[A]):List[A]`
**appends a given List to the current List, by prepending all elements of the current List to that List**
<details>
<summary>expanded</summary>

> ```
> l2     : List to append
> ```
> ```
> returns: resulting List
> ```
</details>

***

#### `flatten():List[A]`
**flattens a higher order List one level, 
(requires self to be a higher order List)
(referring to self's type as "List[List[A]]" for this function)**
<details>
<summary>expanded</summary>

> ```
> returns: flattened List
> ```
</details>

***
#### `find(x:A):List[A]`
**finds the sublist where the head of that sublist is a given value, or if no such sublist exists, the empty list is returned**
<details>
<summary>expanded</summary>

> ```
> x      : value to find
> ```
> ```
> returns: resulting list
> ```
</details>

***
#### `findOrElse(x:A,alt:A):List[A]`
**finds the sublist which contains a given value or an alternative if none is found**
<details>
<summary>expanded</summary>

> ```
> x      : value to find
> alt    : alternative value
> ```
> ```
> returns: alternative value/list
> ```
</details>

***

#### `flatMap(f:A=>List[B]):List[B]`
**Builds a new List by applying a function to all elements of this List and using the elements of the resulting List**
<details>
<summary>expanded</summary>

> ```
> f      : function to apply
> ```
> ```
> returns: resulting List
> ```
</details>

***
#### `filter(pred:A=>Bool):List[A]`
**Takes all members of a List which fulfills a given predicate**
<details>
<summary>expanded</summary>

> ```
> pred   : predicate in question
> ```
> ```
> returns: resulting List
> ```
</details>

***

#### `zipWith(l2:List[B],f:(A,B)=>C):List[C]`
**creates a List that is the result of a binary operation applies on corresponding elements of each List(to the end of the shorter List)**
<details>
<summary>expanded</summary>

> ```
> B      : type of values in other list
> C      : type of values in resulting list
> ```
> ```
> l2     : List to be zipped with
> f      : binary function to be applied
> ```
> ```
> returns: resulting List
> ```
</details>

***

#### `zip(l2:List[B]):List[(A,B)]`
**creates a List from this and another List, where the corresponding elements are paired (as 2 element lists)**
<details>
<summary>expanded</summary>

> ```
> B      : type of values in other list, and in the 2nd half of the resulting list
> ```
> ```
> l2     : List to be zipped with
> f      : binary function to be applied
> ```
> ```
> returns: resulting List
> ```
</details>

***
#### `sliding(width: Int,step: Int):List[List[A]]`
**Groups elements in fixed size Lists by passing a "sliding window" over them**
<details>
<summary>expanded</summary>

> ```
> width  : amount of elements in each List
> step   : the distance between the first elements of successive groups
> ```
> ```
> returns: resulting List of Lists
> ```
</details>

***
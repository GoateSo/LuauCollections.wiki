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
#### `foldl(init:B,f:(B,A)=>B):B`
**applies a binary operation on an initial value and all elements of the tree, prioritizing the Leftmost-Deepest node**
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
**applies a binary operation on all elements of the tree and the inital value, prioritizing the Rightmost-Deepest node**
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

#### `toList():List[A]`
**Converts a Tree into a List, with Leftmost-Deepest Node as head**
<details>
<summary>expanded</summary>

> ```
> returns: resulting list
> ```

</details>

***

#### `forEach(f:A=>()):()`
**Applies a function on all elements of the tree for their side effects, Prioritizes leftmost - deepest node**
<details>
<summary>expanded</summary>

> ```
> f      : function to be applied
> ``` 

</details>

***

#### `__eq(that:Tree[A]):Boolean`
**checks type and value equivalence on two trees**
<details>
<summary>expanded</summary>

> ```
> that   : Tree to be compared to
> ``` 
> ```
> returns: whether the two trees are equivalent
> ```

</details>
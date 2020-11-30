# Binary Tree
Binary Tree data structure, provides abstractions for tree traversals, mappings, etc. 
> Module exports a table of 3 values, the first being the Tree object, the second being the Branch Constructor, the third being the Leaf constructor

represented as a recursive binary tree with two types of nodes,

Branches:
```
Branch(value,
    Left?,
    Right?
)
```
and Leaves:
```
Leaf(value?)
```
which can be combined to create a binary tree of any shape, for example:
```lua
local tree = Branch(1,
    Branch(5,
        Leaf(10)
    ),
    Leaf(1)
)
```
## Exported Functions
#### `mkLeaf(v:A):Tree[A]`
**Constructs a leaf from a given value, if none is given, it defaults to the empty leaf `emp`**
<details>
<summary>expanded</summary>

> ``` v      : the given value ```
> ``` 
> returns: a new BinaryTree of type Leaf, containing the given value , or emp if none is given 
> ```

</details>

***

#### `mkBranch(v:A,l:Tree[A]?,r:Tree[A]?):Tree[A]`

**Constructs a Branch from a given value and two subtrees, if subtrees are not provided, they default to `emp`**
<details>
<summary>expanded</summary>

> ```
> v      : the given value
> l      : the left subtree (emp if left empty)
> r      : the right subtree (emp if left empty)
> ```
> ```
> returns: a new BinaryTree of type Branch, containing the given value , and two subtrees
> ```

</details>

***

## Methods
#### `GetDepth():Int`
**Gets the maximum depth of the tree (not counting empty leaves)**
<details>
<summary>expanded</summary>

> ```
> returns: depth of the tree 
> ```

</details>

***

#### `GetSize():Int`
**Gets the number of elements in the tree (not counting empty leaves)**
<details>
<summary>expanded</summary>

> ```
> returns: number of elements in the tree
> ```

</details>

***

#### `__tostring():String`
**Converts the tree into a string representation**
<details>
<summary>expanded</summary>

> ```
> returns: the resulting string representation
> ```

</details>

***

#### `map(f:A=>B):Tree[B]`
**Maps a function to all elements of the tree**
<details>
<summary>expanded</summary>

> ```
> B      : the element type of the returned tree
> ```
> ``` 
> f      : function to be applied 
> ```
> ```
> returns: new Tree which results from applying f to all elements of the tree 
> ```
</details>

***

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
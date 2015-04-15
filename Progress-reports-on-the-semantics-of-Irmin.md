## 14th April Meeting
_with KC, Thomas and Guillain_

#### Characterizing the merge properties

<!-- [Basic Diagram] -->
![Basic merge operation from two diverging states](http://i.imgur.com/4R9FNHU.png)

Here we have two diverging states A and B with a common ancestor O that we are trying to merge in C. `ea` and `eb` are given but we need to find out what the merging effects `ma` and `mb` should be.

The first thing we want the merge operation to satisfy is that __the effects on any path from the origin to a given state are equivalent__.
Here it means that `ea;ma = eb;mb`

We also want that __the effects on those paths represent exactly what occured on each of the branches that we are merging__. Informally it would mean something like `ea;ma = ea||eb` for a suitable notion of parallel composition `||`.

We propose a more concrete and precise definition :

_For any execution on the concurrent datastructure (DAG of states with transitions labelled by effects), all paths between two states have equivalent effects. Furthermore there exists a linearization of the effects (excluding merge effects), representing the history of a valid execution on the corresponding sequential datastructure, and the final state of the concurrent execution can represent the final state of the sequential one._

#### Sharing effects from different branches

This looks good but there is a problem. On this example with a queue we are popping the same element on both side :

![](http://i.imgur.com/jVKEerU.png)

When we remove an element from the common ancestor structure, we can only remove it once. Hence it's not possible to have a linearization of `pop(0)||pop(0)` on a sequential datastructure representing the execution.

This happens for all effects that we would want to "share" across the branches. Most of those effects are removing an element that was added before thee common ancestor.

We have two ideas to solve this :  
*  We can consider the effects to be shared as prefixes of both `ea` and `eb`, and merge them one with each other. this defines a new virtual lowest common ancestor from which none of the effects to the current branches tips are to be shared. The effects removing elements from the common ancestor can always be placed first and in the same order (to be justified more formally).
* We can say that branching is actually duplicating all previous history, then each remove effect on a branch matches the add effect from the duplicate history. At merge time we must merge again the duplicated effects that are not matched.

The first choice involves no duplication of history (even if it's only for semantics purposes) and closer to what would happen in the actual implementation of the state of the concurrent structure, so we go with it.

There is an additional case of effect-sharing we might want to use, but that does not go as well. When we add the same value on each branch, we by default consider them to be fresh and distinct, and they're added twice in the resulting merged state. But we might want to share them (for instance in a queue of tasks, we don't want to compute a task twice). We then can have the following problem :

<!-- insert example (push1;push(2)|push(2);push(1)) -->
![](http://i.imgur.com/buPEFQL.png)

1 and 2 are added in each branch. But they are added in a conflicting order and we can't preserve the order intended by each branch, and at the same time share both of the elements.

In that case we might want the user to specify the order (or lack of) she wants to enforce, and then raise an error if there is a conflict (conflicting assumptions on the order of shared elements in each branch).

#### Implementation strategies

A strategy for implementing the state of concurrents datastructures such as queues is to use a DAG where a branch is a pointer to an element and everything that is reachable from that element. Forking from a state is just adding elements with pointers to the forked state, and the forked state can't see those elements. Because the store is immutable each branch can behave as if the other branches did not exist.

* Explain the strategy for popping elements in such a queue. We maintain a set of head elements with the number of parents still in the graph. When this number reaches 0 the element can be popped. Elements can only have 1 or 2 parents depending if they are normal or merge nodes, and we need to remmeber only this bit of information on each one of them.

* When merging we might want to do operations that are not allowed in the sequential datastructure, eg. removing an element from the middle of a stack. This can happpen if on one branch an element is popped while on the other many are pushed, and we want to merge. [Insert diagram to make that clearer].

#### Other points discussed

* Can we represent a graph of task with a similar implementation, or something else ?

* Here we consider only a shared object with methods (of signature t -> v -> t) but we could have something more, like unions on sets (of signature t -> t -> t). What could we do then ?

* How to justify that the recursive merge algorithm used when we have multiple lowest common ancestors is valid ?
The left diagram represent what is done in Irmin, but L is technically not an ancestor of E nor of F. The diagram on the right would be a technically correct wway of doing it, but it would require four merges instead of two.

![](http://i.imgur.com/j0Mcoik.png)



## 10th April meeting
_with KC, Thomas and Guillain_

When we talk about the effects, it is the operations and their arguments/results, so popping an element from an empty queue actually is a noop. Furthermore branches are not aware of other branches and can only have effects on their own state.
For instance on a set those two examples are not valid:

 ```
  /-> add 1 ----\            /-> add 1 ----\
{}               -> ?      {1}              -> ?  
  \-> remove 1 -/            \-> remove 1 -/
```

And they should be instead:

 ```
  /-> add 1 ----\            /-> noop -----\
{}               -> {1}    {1}              -> {}  
  \-> noop -----/            \-> remove 1 -/
```

A question that remains unclear is which property we want from a consistent merged state. We have two candidate specifications:    
1. Any **linearization** l of the history of effects should give the same current state when applied to the initial state.  
2. The effects on any **path** from the origin should give the same current state when applied to the initial state.  

Both options seem doable and the effects of a merge operation will have to be different depending on that choice. As KC points out, there is also a tradeoff on those merge effects:  
* We can force the merge to totally order the history, possibly with the help of a datatype-specific merging policy. Then the semantics of our datatype will be simple and based on that linear history. 
* We can keep more information in the state about the branches where the effects took place, for instance elments of a queue pushed in different branchs won't be ordered. This scheme takes away some responsability from the merging function, which is good. On the other hand the operations of the datatype will have a more complex semantics to deal with the more complex state. For instance we can have a queue (1 || 2) with two elements that can both be popped because they were added in different branches that were merged. 

We want to try the latter scheme for now because it is more general and we don't see why it wouldn't work.

We should have several datatypes to experiment on and find the corner cases as we go. For now we can use:
* queues 
* sets (see [here](https://github.com/kayceesrk/irmin-datatypes) for the implementation of queues and sets)
* logs as in [the custom merge example](https://github.com/mirage/irmin/blob/master/examples/custom_merge.ml#L37)
* the prefix trees used in Irmin, built on top of [association lists](http://mirage.github.io/irmin/Irmin.Merge.html#VALalist) with [this function](https://github.com/mirage/irmin/blob/master/lib/ir_node.ml#L308) called recursively on every node of the tree.
* graph of tasks as in the CIEL [paper](http://www.cl.cam.ac.uk/~dgm36/publications/2011-murray2011ciel.pdf). This is the kind of thing we want to have eventually.

Next meeting is on Tuesday at 10AM.
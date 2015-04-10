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
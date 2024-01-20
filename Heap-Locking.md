# The Benefits of Locking

Our first extension to the basic garbage-collector is "heap-locking". At any point (but almost always after a garbage-collection) the heap is "locked", meaning that all the objects in the main-enclosure are protected from relocation and protected from being deallocated as well. The benefit is that locked objects only need to be scanned and not relocated, which is very helpful from a performance viewpoint.

Furthermore locked objects that are also marked as immutable do not need to be scanned - the garbage collector can simply skip them! This is because when they are locked all reachable objects were locked as well. And being immutable, the references cannot have changed.

# Simple Locking

This is implemented by adding an extra pointer into the header of the main-enclosure, below which all objects are locked. This divides the heap into 4 portions rather than 3:

 1. Locked objects area: from `block_start` to `locked_level`.
 2. Allocated objects area: from `locked_level` to `working_tip`.
 3. Available area: from `working_tip` to `working_limit`.
 4. Reserved area: from `working_limit` to `block_end`. Reserved for use by the garbage collector.

To handle locked objects, two adjustments need to be made to the garbage collector:

- When the garbage collector finds a pointer into the locked part of the heap, it ignores it.
- The locked objects are considered to be another queue of objects that need adjusting. And two further pointers are used:
  - `scan_locked_queue_start`, which is advanced object by object through the locked area
  - `scan_locked_queue_end`, which is a synonym for `locked_level`
- For garbage collection to complete, both scan queues need to be empty.

# Layering Locks

If the heap is already locked, locking the heap again will save the previous locked values onto a stack. This allows unlocking to be done in an orderly fashion, which each layer of the lock being released in turn.
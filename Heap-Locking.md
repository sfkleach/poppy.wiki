Our first extension to the basic garbage-collector is heap-locking. At any point (but almost always after a garbage-collection) the main-enclosure is "locked", meaning that all the objects in the heap are protected from relocation and protected from being deallocated as well. This is implemented by adding an extra pointer to the header of the main-enclosure, below which all objects are locked.

This divides the heap into 4 portions rather than 3:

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
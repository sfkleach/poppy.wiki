Pools are an extension to the garbage collector. These are enclosures where objects that must not move will be allocated or are "pinned". All objects that do not reside in the main-enclosure are considered to be pinned.

Pools only have a single zone, which is a packed sequence of objects. 

- Pool area: from `block_start` to `block_end`

Pools contain two types of objects: pinned-objects and freed-objects. Freed-objects are array-like objects that represent available space but have the format of a pointer-less object. New pinned-objects are created by reallocating the store of a free-object.

Pinned-objects that are discovered during a garbage-collection are not relocated. However they are marked as visited. If a pinned object is newly discovered then it is added into a special "pinned object" scan-queue. Like the other scan queues this must be fully drained by the garbage-collector.

The visited marks must be cleared during a final pool-specific, garbage-collection phase. This phase iterates over all the pools and has several jobs to do:

- It resets the 'visited marks' in preparation for the next garbage collection
- It counts the number of surviving objects in the pool
- If the pool is marked as "reusable":
  - It converts non-reachable objects into freed objects
  - It merges adjacent freed objects together
  - It chains freed objects into freed-object lists


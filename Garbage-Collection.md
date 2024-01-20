WORK IN PROGRESS ... please skip over for now

Unused store in the heap is reclaimed by the garbage-collector. On this page we develop a practical garbage collector for Poppy in several steps. This will be a Cheney-style, stop-and-copy garbage collector loosely based on Poplog's own garbage collector. 

In our design the heap manages a small number of large storage areas called "enclosures". In the basic design there is just a single enclosure called the "main-enclosure". In each design step we add complexities to this basic scheme.

# Basic Algorithm

The heap manages a large storage area called the "main-enclosure". The main-enclosure consists of a header record and a large block of memory that is aligned on 8-byte boundaries. The heap, header record and block are all allocated in C/C++ using the standard memory management routines.

The header record includes the following fields:

- a pointer to the start of the memory block (block_start)
- another to the end of the memory block (block_end)
- a pointer into the memory block at the start of the next location an object would be allocated (working_tip)
- a pointer to a threshold (working_limit)

These divide the main-closure into three areas:

 1. Allocated objects area: from `block_start` to `working_tip`.
 2. Available area: from `working_tip` to `working_limit`.
 3. Reserved area: from `working_limit` to `block_end`. Reserved for use by the garbage collector.

New objects are allocated at the end of the allocated-area, advancing `working_tip`, and reducing the size of the available-area. When the available-area is not big enough, a garbage collection will be triggered. 

When a garbage-collection is triggered, the reserved-area comes into play. The rough idea is that objects that are still in play are copied into the reserved-area as they are discovered, forming a last-in-last-out (LILO) queue of new objects that need to be further adjusted. The main work cycle of the garbage collector is the sequential adjustment of objects in the queue, which may well add more objects to the queue. This work cycle continues until the queue is empty. At that point the new objects in the reserved-area are copied back to the start of the block. Note that this means that all the adjusted pointers must account for this offset (i.e. `working_limit - block_start`). 

To implement this, there are a couple of extra pointers in the header of the main-enclosure to define the queue:

 - `scan_queue_start`: a pointer to the start of the scan queue
 - `scan_queue_end`: a pointer to the end of the scan queue

[Aside: You may be wondering why it is a good idea to copy back from the reserved-area? Why not simply switch the roles of the working area and reserved areas? If you are happy with the basic algorithm, you can. But later design iterations make copying back look more attractive.]

# Heap Locking

Our first extension to the basic scheme is heap-locking. At any point (but almost always after a garbage-collection) the main-enclosure is "locked", meaning that all the objects in the heap are protected from relocation and protected from being deallocated as well. This is implemented by adding an extra pointer to the header of the main-enclosure, below which all objects are locked.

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

## Relocatable (main) enclosures

One of the enclosure is marked as the main enclosure. (Potentially there can be more than one of these but there is a performance penalty for this.) The majority of objects are relocatable and will be allocated in this enclosure. Main enclosures have some extra fields in the header.

- a pointer into the memory block at the start of the next location an object would be allocated (working_tip)
- a pointer to a threshold (working_limit) that acts as a trigger. When an attempt to allocate an object would bump the `working_tip` beyond the `working_limit` either a garbage collection is initiated or an additional enclosure is created and added to the heap.
- a pointer into the memory block below which all objects are locked (`locked_level`).
- a pointer to the start and end of the evacuation-queue (`scan_queue_start` and `scan_queue_end`).

These fields divide up their block into 4 areas:

- Locked area: from `block_start` to `locked_level`
- Allocated area: from `locked_level` to `working_tip`
- Available area: from `working_tip` to `working_limit`
- Reserved area: from `working_limit` to `block_end`

New objects are allocated at the end of the allocated-area, reducing the size of the available-area. When the available-area is not big enough, a garbage collection will always be required. 

During a garbage-collection, relocatable objects are identified by having an address between `locked_level` and `working_limit`. Discovered relocatable objects are evacuated to the reserved area. The old object's key-pointer is replaced by a specially tagged-pointer that points to the location of the new object. At the end of garbage-collection the evacuated objects are moved en-masse back to the `locked_level`. The reserved-area is normally as large as the sum of the allocated and available areas, so it is always large enough to hold all evacuated objects - unless the enclosure is unlocked.

Locked objects are identified by having an address between `block_start` and `locked_level`. When these objects are discovered, no action is taken. Instead, at the start of garbage collection, the objects in the locked-area are sequentially processed. Immutable objects are skipped (!) but mutable objects are scanned.

## Pools 

Pools are enclosures where objects that must not move will be allocated. These only have a single area which is a packed sequence of objects.

- Pool area: from `block_start` to `block_end`

Pools contain two types of objects: pinned-objects and freed-objects. Freed-objects represent available space but have the format of a pointer-less object and, in the simplest case, are chained together in a free-list. New pinned-objects are created by allocating some or all of a freed-object.

Pinned-objects that are discovered during a garbage-collection are specially marked; the tag of the object's key-pointer is modified to indicate it has been discovered. 

At an appropriate point, the objects in the pool are sequentially processed. When two adjacent freed-objects are found they are merged into a single freed-object - and the free-list adjusted accordingly. If the entire pool is occupied by a single freed-object the pool may be deallocated.

## Kennels

Kennels are enclosures that contain a single pinned-object. In fact they are just a pool that does not maintain a free-list. The main use-case is for allocating exceptionally large objects so that they are not moved around during garbage collection. (Of course they are still scanned but moving is much more expensive than scanning.)

Kennels are freed when all their occupants become unreachable. Because of this, it is normal to only allocate a kennel for objects with the same lifetime. 

# Basic Algorithm

TO BE WRITTEN

## Phase A: Start of garbage collection

- The roots are sequentially visited
- Then all locked objects are sequentially scanned

The effect of this is to populate the scan-queue. 

## Phase B: 

During this phase, the next object in the scan-queue is selected, the `scan_start` pointer is advanced (removing the object from the queue) and internally scanned for tagged-pointers. This repeats until the scan-queue is exhausted. At that point we move to Phase C.

## Phase C:

During this phase, the pinned object queue is scanned

Root pointers are scanned. Every tagged-pointer discovered is either evacuated to the end of the active scanning queue _or_ pushed onto the pinned-object queue _or_ ignored. Root pointers to relocated objects are replaced.

Then the scanning queues are processed. One object is selected, scanned for tagged pointers, and the scan pointer is advanced. When the scanning queues are exhausted the pinned object queues are processed in a similar way. This may generated new scanning queues. This process of alternating between the two queues continues until both are exhausted.

Finally the pinned object spaces need tidying up. We iterate across all the Pinned Enclosures. For each enclosure we perform a forward crawl of all the pinned objects in the space, resetting the discovery marks of those that were discovered and placing the undiscovered objects into the graveyard (free-list).


# Enclosures

Unused store in the heap is reclaimed by the garbage-collector. The heap is a collection of storage areas termed Enclosure. Each enclosure is a large block of memory that is aligned on 8-byte boundaries and a header record includes 

- a pointer to the start of the memory block (block_start)
- another to the end of the memory block (block_end)
- a pointer into the memory block at the start of the next location an object would be allocated (working_tip)
- a pointer to a threshold (working_limit) that acts as a trigger. When an attempt to allocate an object would bump the `working_tip` beyond the `working_limit` either a garbage collection is initiated or an additional enclosure is created and added to the heap.
- a pointer into the memory block below which all objects are locked (`locked_level`).

# Relocatable (main) enclosures

One of the enclosure is marked as the main enclosure. (Potentially there can be more than one of these but there is a performance penalty for this.) The majority of objects are relocatable and will be allocated in this enclosure. Main enclosures divide up their block into 4 areas:

- Locked area: from `block_start` to `locked_level`
- Allocated area: from `locked_level` to `working_tip`
- Available area: from `working_tip` to `working_limit`
- Reserved area: from `working_limit` to `block_end`

New objects are allocated at the end of the allocated-area, reducing the size of the available-area. When the available-area is not big enough, a garbage collection will always be required. The reserved-area is as large as the sum of the allocated and available areas, so that it can 

# Pools 

Pools are enclosures where objects that must not move will be allocated. These only have a single area:

- Pool area: from `block_start` to `block_end`

Pools contain pinned-objects that are separated by freed-objects. Freed-objects have the format of a pointer-less object and, in the simplest case, are chained together in a free-list. New pinned-objects are created by allocating some or all of a freed-object.


# Special Types of Enclosure

Enclosures are marked with their intended role:

- Relocatable: Used for allocating new unpinned/unlocked objects (will have locked objects below the `locked_level`)
- Pinned: Used for allocating new pinned objects (will have locked objects below the `locked_level`). These enclosures will typically be associated with a particular range of object sizes and allocate objects in such a way as to moderate fragmentation.
- Blob: Used for allocating exceptionally large objects, which will always be pinned. These will be single-object enclosures. Once the object becomes unreachable the enclosure is reclaimed.

These enclosures are differentiated so that the garbage collector can manage them appropriately:

- On discovery, relocatable (not-pinned) objects are evacuated to a new target space. The old object's key-pointer is replaced by a specially tagged-pointer that points to the location of the new object.
- On discovery, pinned objects are added to a pinned-object queue and the tag of the object's key-pointer is modified to indicate it has been discovered. At the end of garbage collection, there is a pinned-object scan that marks unreachable objects as "graveyards" and performs any required store management.
- On discovery, locked objects are ignored. The locked objects of all enclosures will have no outgoing pointers and are left in place.

# Basic Algorithm

At the start of garbage collection an enclosure is selected (or newly allocated) as the target for relocatable objects. This may fill during garbage collection and a new enclosure is selected (or newly allocated) as the target. The target enclosure will maintain an additional pointer into its memory block during the garbage-collection: the pointer to the start-of-scanning-queue (`scanning_queue`). The implied queue of objects runs up to `working_tip`. Note that when the target enclosure switches over to a new enclosure, this may leave us with multiple enclosures with active scanning queues.

Root pointers are scanned. Every tagged-pointer discovered is either evacuated to the end of the active scanning queue _or_ pushed onto the pinned-object queue _or_ ignored. Root pointers to relocated objects are replaced.

Then the scanning queues are processed. One object is selected, scanned for tagged pointers, and the scan pointer is advanced. When the scanning queues are exhausted the pinned object queues are processed in a similar way. This may generated new scanning queues. This process of alternating between the two queues continues until both are exhausted.

Finally the pinned object spaces need tidying up. We iterate across all the Pinned Enclosures. For each enclosure we perform a forward crawl of all the pinned objects in the space, resetting the discovery marks of those that were discovered and placing the undiscovered objects into the graveyard (free-list).


# Enclosures

Unused store in the heap is reclaimed by the garbage-collector. The heap is a collection of storage areas termed Enclosure. Each enclosure is a large block of memory that is aligned on 8-byte boundaries and a header record includes 

- a pointer to the start of the memory block (block_start)
- another to the end of the memory block (block_end)
- a pointer into the memory block at the start of the next location an object would be allocated (working_tip)
- a pointer into the memory block below which all objects are locked (locked_level).

Each enclosure has a capacity, which is the number of cells in the block (`block_end - block start`), and a working size, which is the number of cells allocated so far (`working_tip - block_end`).

# Special Types of Enclosure

Enclosures are marked with their intended role:

- Free: Used for allocating new unpinned/unlocked objects (will have locked objects below the `locked_level`)
- Pinned: Used for allocating new pinned objects (will have locked objects below the `locked_level`). These enclosures will typically be associated with a particular range of object sizes and allocate objects in such a way as to moderate fragmentation.
- Blob: Used for allocating exceptionally large objects. These will be single-object enclosures. Once the object becomes unreachable the enclosure is reclaimed.

These enclosures are differentiated so that the garbage collector can manage them appropriately:

- On discovery, free (not-pinned) objects are evacuated to a new target space. The old object's key-pointer is replaced by a specially tagged-pointer that points to the location of the new object.
- On discovery, pinned objects are added to a pinned-object queue and the tag of the object's key-pointer is modified to indicate it has been discovered. At the end of garbage collection, there is a pinned-object scan that marks unreachable objects as "graveyards" and performs any required store management.
- On discovery, locked objects are ignored. The locked objects of all enclosures will have no outgoing pointers and are left in place.




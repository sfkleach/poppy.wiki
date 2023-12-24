# Enclosures

Unused store in the heap is reclaimed by the garbage-collector. The heap is a collection of storage areas termed Enclosure. Each enclosure is a large block of memory that is aligned on 8-byte boundaries and a header record includes 

- a pointer to the start of the memory block (block_start)
- another to the end of the memory block (block_end)
- a pointer into the memory block at the start of the next location an object would be allocated (working_tip)
- a pointer into the memory block below which all objects are locked (locked_level).

Each enclosure has a capacity, which is the number of cells in the block (`block_end - block start`), and a working size, which is the number of cells allocated so far (`working_tip - block_end`).

# Special Types of Enclosure

Enclosures are marked with their intended role:

- Used for allocating new unpinned/unlocked objects (will have locked objects below the `locked_level`)
- Used for allocating new pinned objects (will have locked objects below the `locked_level`)
- Used for allocating new locked objects (will consist entirely of locked objects).

These enclosures are differentiated so that the garbage collector can manage them appropriately:

- All heaps are scanned for their locked objects, which are treated as a set of roots.





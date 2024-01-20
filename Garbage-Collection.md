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



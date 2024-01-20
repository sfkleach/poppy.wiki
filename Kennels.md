## Kennels

Kennels are an extension to the basic garbage collection. They are enclosures that contain a small number of pinned-objects - typically one very large 'beast object'. 

They are just a [pool](Pools) that does not maintain a free-list. Kennels are only freed when all their occupants become unreachable. Because of this, it is normal to only allocate a kennel for objects with the same lifetime. 
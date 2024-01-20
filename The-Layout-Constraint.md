All objects are allocated sequentially and contiguously within an enclosure. One field of the object must be a tagged pointer to the Key of the object. It is a requirement that it is possible to perform a forward scan of all the objects in the enclosure. (Backward scans are not required.)

In order to satisfy the scanning requirement, we impose the following layout constraint that ensures we can find the key field and, from that, determine the layout of the object.

 - From the start of the object, the first cell that is potentially a Key is in fact the Key.
 - No fields that precede the Key may be confusable with a key (no raw values!).
 - Given the location of the Key of an object:
   - The start and end of the object can be found, and
   - All pointer fields within the object can reliably be identified, and
   - The start of the next object in the Enclosure can be found.

Pinned/Locked objects always start with a special extra-info field. This is guaranteed not to be confusable with the key-field in order to satisfy [[the Layout Constraint]]. Normal ('free') objects do not require this field.

The extra-field includes these bit-fields:

- the lower 8-bits are dedicated to the special extra-field wide-tag.
- a mutable bit that marks the object as having been scanned, which must be reset after garbage collection. Only used for unlocked stables.
- 7 unused bits for future expansion.
- a 48-bit offset to the start of the enclosure, where other meta-info such as pinned/locked bits are stored.

 
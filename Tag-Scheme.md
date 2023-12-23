
* **000** 61-bit signed integer
* **001** normal pointer
* **010** 61-bit floating point
* **011** key-pointer for a pinned/locked object
* **100** evacuated key-pointer
* **101** key-pointer for a normal, immutable object
* **110** special values
* **111** key-pointer for a pinned/locked, immutable object

# Test Candidate Cells for Key-ness

When scanning objects the layout principle requires that we find the first slot that can be interpreted as a key. This means being a pointer (cell & 0x1 == 1), whose upper 61-bits point to the KeyKey object. 

The KeyKey object can be recognised because it will be a locked object. Alternatively it can be recognised via its serial number, which will be zero.

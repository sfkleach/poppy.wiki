
* _000_ 61-bit signed integer
* _001_ normal pointer
* _010_ 61-bit floating point
* _011_ key-pointer for a pinned/locked object
* _100_ evacuated key-pointer
* _101_ key-pointer for a normal, immutable object
* _110_ special values
* _111_ key-pointer for a pinned/locked, immutable object

# Test Candidate Cells for Key-ness

When scanning objects the layout principle requires that we find the first slot that can be interpreted as a key. This means being a pointer (cell & 0x1 == 1), whose upper 61-bits point to the KeyKey object. 

The KeyKey object can be recognised because it will be a locked object. Alternatively it can be recognised via its serial number, which will be zero.

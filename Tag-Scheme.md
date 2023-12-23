# 3-bit Tagging Scheme, with all Cell aligned on 8-byte boundaries


| Bits  | Description |
|-------|-------------|
| 000 | 61-bit signed integer |
| 001  | normal pointer. |
| 010  | key-pointer for a pinned object |
| 011  | key-pointer for a locked object |
| 100  | 61-bit floating point. |
| 101  | evacuated key-pointer, use the upper 61-bits to find the relocated object. |
| 110  | key-pointer for a queued, pinned object. |
| 111  | special values, including meta-info for pinned/locked objects. |

# Test Candidate Cells for Key-ness

When scanning objects the layout principle requires that we find the first slot that can be interpreted as a key. This means being a pointer (001, 010, 011), whose upper 61-bits point to the KeyKey object. 

The KeyKey object can be recognised because it will be a locked object. Alternatively it can be recognised via its serial number, which will be zero.

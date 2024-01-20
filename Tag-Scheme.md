# 3-bit Tagging Scheme, with all Cell aligned on 8-byte boundaries


| Bits  | Description |
|-------|-------------|
| 000 | 61-bit signed integer |
| 001  | A normal pointer. |
| 010  | 61-bit floating point number |
| 011  | A key |
| 100  | Special values |
| 101  | Evacuated pointer |
| 110  | Unused - available |
| 111  | Marked as visited but not evacuated |

# Test Candidate Cells for Key-ness

When scanning objects the layout principle requires that we find the first slot that can be interpreted as a key. With this scheme we simply look for slots whose lower 3-bits match (0b011).

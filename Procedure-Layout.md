# Layout of Procedure Objects

The length N of the procedure object is defined such that the start of the next object is at: key + N.

```
-2  : K, Offset from the key to the q-ptr-offsets
-1  : Length of the procedure object in boxed format = N
 0  : ProcedureKey <---<<
 1  : Number of locals in raw format
 2  : Start of instruction #1
 ...
 K-1: Last instruction #N
 K  : offset to 1st q-pointer (if any)
 K+1: offset to 2nd q-pointer (if any)
 ...
 L-1: offset to last q-pointer (if any)
 L  : start of next object
```

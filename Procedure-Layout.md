# Layout of Procedure Objects

```
-1: Length of the procedure object in boxed format = N
 0: ProcedureKey <---<<
 1: PUSHQ/CALLQ-pointer-offsets
 2: Number of locals in raw format
 3: Start of instruction #1
 4: ...
 ?: Last instruction #N
```
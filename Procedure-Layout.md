# Layout of Procedure Objects

```
-1: Length of the procedure object in boxed format = N
 0: ProcedureKey <---<<
 1: Number of locals in raw format
 2: Start of instruction #1
 3: ...
 ?: Last instruction #N
```
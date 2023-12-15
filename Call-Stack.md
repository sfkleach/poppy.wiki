# Layout of the Call Stack

Prior to a CALL instruction:
```
Cell local#0
Cell local#1 
...
Cell local#N-1
.
. More frames in post-CALL layout
.
```

After a CALL instruction:
```
Cell * pc
Cell * procedure (no longer current)
Cell local#0
Cell local#1 
...
Cell local#N-1
.
. More frames in post-CALL layout
.
```
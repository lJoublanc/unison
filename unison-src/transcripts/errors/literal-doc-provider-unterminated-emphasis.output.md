# literal-doc-provider: unterminated emphasis is an error

Phase 6 (deviation 1d): an emphasis opening run with no
closing run is a segment-attributed expansion error from the
Doc2 provider, not a silent fall back to ordinary words (the
phase 3 behaviour). Only a run that does not open emphasis at
all (for example a run followed by a space) still falls back
to the word leaf.

``` ucm :hide
scratch/main> builtins.mergeio

scratch/main> load unison-src/transcripts-using-base/doc-provider.u

scratch/main> add
```

``` unison
badEmphasisDoc : Doc2
badEmphasisDoc = {{Hello **world end}}
```

🛑

The transcript failed due to an error in the stanza above. The error is:

``` 
Literal expansion failed: {{...}}: 💔💥 The program halted with an
unhandled exception: [0m[95m#r29dja8j9d#0[0m
([0m[95mtypeLink #k90nc4iaot[0m) "unterminated emphasis"
([0m[95m##Any.Any[0m ([0m[95m#k90nc4iaot#0[0m 6 7)) Stack
trace: [0m[95m##raise[0m (at line 2, columns 18-39)
```

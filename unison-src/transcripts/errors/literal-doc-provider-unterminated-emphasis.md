# literal-doc-provider: unterminated emphasis is an error

Phase 6 (deviation 1d): an emphasis opening run with no
closing run is a segment-attributed expansion error from the
Doc2 provider, not a silent fall back to ordinary words (the
phase 3 behaviour). Only a run that does not open emphasis at
all (for example a run followed by a space) still falls back
to the word leaf.

```ucm :hide
scratch/main> builtins.mergeio
scratch/main> load unison-src/transcripts-using-base/doc-provider.u
scratch/main> add
```

```unison
badEmphasisDoc : Doc2
badEmphasisDoc = {{Hello **world end}}
```

```ucm
scratch/main> add
```

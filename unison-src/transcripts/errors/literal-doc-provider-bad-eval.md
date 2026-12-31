# literal-doc-provider: a malformed @eval segment is attributed

Phase 3 (`tlm/doc-literal-migration-plan.md` §9 item 3): the
Doc2 provider claims the `@eval{...}` segment as a term splice;
the compiler reports the segment parse failure at the exact
segment span.

```ucm :hide
scratch/main> builtins.mergeio
scratch/main> load unison-src/transcripts-using-base/doc-provider.u
scratch/main> add
```

```unison
badEvalDoc : Doc2
badEvalDoc = {{value: @eval{1 +} end}}
```

```ucm
scratch/main> add
```

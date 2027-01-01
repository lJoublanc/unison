# literal-doc-provider: an unknown term link (accepted limitation)

Phase 6 (deviation 1d, accepted limitation): term links in
the Doc2 provider splice as ordinary terms (a `Link.Term`
reference splice would substitute a `termLink` node that the
renderers do not pattern-match; see phase 3). An unknown
term-link name therefore fails final typechecking with an
ordinary unresolved-variable error instead of the
segment-attributed resolution error a reference splice would
give. Type links keep the segment-attributed form
(`literal-doc-link-type-unknown.md`).

```ucm :hide
scratch/main> builtins.mergeio
scratch/main> load unison-src/transcripts-using-base/doc-provider.u
scratch/main> add
```

```unison
badLinkDoc : Doc2
badLinkDoc = {{See {noSuchDocTerm} for details}}
```

```ucm
scratch/main> add
```

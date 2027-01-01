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

``` ucm :hide
scratch/main> builtins.mergeio

scratch/main> load unison-src/transcripts-using-base/doc-provider.u

scratch/main> add
```

``` unison
badLinkDoc : Doc2
badLinkDoc = {{See {noSuchDocTerm} for details}}
```

🛑

The transcript failed due to an error in the stanza above. The error is:

``` 
I couldn't figure out what noSuchDocTerm refers to here:

    1 | badLinkDoc : Doc2

I also don't know what type it should be.

Some common causes of this error include:
  * Your current namespace is too deep to contain the definition
    in its subtree
  * The definition is part of a library which hasn't been added
    to this project
  * You have a typo in the name
```

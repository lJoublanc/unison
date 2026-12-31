# literal-doc-link-type-unknown: unresolved Link.Type splice

A `Link.Type` splice whose name does not resolve in the client
context fails expansion with a segment-attributed error at the
exact segment span (Doc-to-literal migration phases 1-2).

``` ucm :hide
scratch/main> builtins.mergeio
```

``` unison
toyLength : [a] -> Nat
toyLength xs =
  match xs with
    [] -> 0
    _ +: rest -> 1 Nat.+ toyLength rest

toyEmpty : Set meta.Name
toyEmpty = Set.Set Map.Tip

toyRefTy : Text -> meta.Term meta.TypeF
toyRefTy name =
  meta.Term.Term toyEmpty
    (meta.ABT.Tm (meta.TypeF.Ref (meta.Reference.ReferenceBuiltin name)))

toySplice : Nat -> Nat -> meta.Term meta.TypeF -> meta.Term meta.TermF
toySplice start end expected =
  $unison{{ $spliced{{meta.literal.Segment.literal.Segment start end, expected}} }}

toyStarts : [Char] -> [Char] -> Boolean
toyStarts chars prefix =
  match (chars, prefix) with
    (_, []) -> true
    (c +: cs, p +: ps) -> if c == p then toyStarts cs ps else false
    _ -> false

toyAnyProto : Nat -> Nat -> meta.Term meta.TypeF -> meta.Term meta.TermF
toyAnyProto start end expected = $unison{{ Any.Any {{toySplice start end expected}} }}

toyAnyExpand : Text -> meta.Term meta.TermF
toyAnyExpand body =
  if toyStarts (Text.toCharList body) [?l, ?i, ?n, ?k, ?t, ?y, ?p, ?e]
    then toyAnyProto 9 (toyLength (Text.toCharList body)) (toyRefTy "Link.Type")
    else toyAnyProto 0 (toyLength (Text.toCharList body)) (toyRefTy "Link.Type")

Any.toy : Request {abilities.Literal Any} a -> {Exception} a
Any.toy = cases
  { abilities.Literal.parseExpression body -> k } ->
    handle (k (toyAnyExpand body)) with Any.toy
  { abilities.Literal.formatExpression _term -> k } ->
    handle (k Pretty.empty) with Any.toy
  { abilities.Literal.parsePattern _body -> k } ->
    handle (k meta.Pattern.PUnbound) with Any.toy
  { abilities.Literal.formatPattern _pat -> k } ->
    handle (k Pretty.empty) with Any.toy
  { a } -> a
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + Any.toy      : Request {abilities.Literal Any} a
                   ->{Exception} a
  + toyAnyExpand : Text -> meta.Term TermF
  + toyAnyProto  : Nat
                   -> Nat
                   -> meta.Term TypeF
                   -> meta.Term TermF
  + toyEmpty     : Set Name
  + toyLength    : [a] -> Nat
  + toyRefTy     : Text -> meta.Term TypeF
  + toySplice    : Nat
                   -> Nat
                   -> meta.Term TypeF
                   -> meta.Term TermF
  + toyStarts    : [Char] -> [Char] -> Boolean

  Run `update` to apply these changes to your codebase.
```

``` ucm :hide
scratch/main> add
```

``` unison
badTypeLink : Any
badTypeLink = {{linktype:NoSuchType}}
```

🛑

The transcript failed due to an error in the stanza above. The error is:

``` 
Literal expansion failed: {{...}}: could not resolve reference
segment [9, 19) `NoSuchType` as Link.Type: unknown name (at line
2, columns 26-36)
```

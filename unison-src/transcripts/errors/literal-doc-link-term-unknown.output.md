# literal-doc-link-term-unknown: unresolved Link.Term splice

A `Link.Term` splice whose name does not resolve in the client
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

toyLinkTermProto : Nat -> meta.Term meta.TermF
toyLinkTermProto len =
  $unison{{ Link.Term.toText {{toySplice 9 len (toyRefTy "Link.Term")}} }}

toyTextExpand : Text -> meta.Term meta.TermF
toyTextExpand body =
  if toyStarts (Text.toCharList body) [?l, ?i, ?n, ?k, ?t, ?e, ?r, ?m]
    then toyLinkTermProto (toyLength (Text.toCharList body))
    else toySplice 0 (toyLength (Text.toCharList body)) (toyRefTy "Text")

Text.toy : Request {abilities.Literal Text} a -> {Exception} a
Text.toy = cases
  { abilities.Literal.parseExpression body -> k } ->
    handle (k (toyTextExpand body)) with Text.toy
  { abilities.Literal.formatExpression _term -> k } ->
    handle (k Pretty.empty) with Text.toy
  { abilities.Literal.parsePattern _body -> k } ->
    handle (k meta.Pattern.PUnbound) with Text.toy
  { abilities.Literal.formatPattern _pat -> k } ->
    handle (k Pretty.empty) with Text.toy
  { a } -> a
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + Text.toy         : Request {abilities.Literal Text} a
                       ->{Exception} a
  + toyEmpty         : Set Name
  + toyLength        : [a] -> Nat
  + toyLinkTermProto : Nat -> meta.Term TermF
  + toyRefTy         : Text -> meta.Term TypeF
  + toySplice        : Nat
                       -> Nat
                       -> meta.Term TypeF
                       -> meta.Term TermF
  + toyStarts        : [Char] -> [Char] -> Boolean
  + toyTextExpand    : Text -> meta.Term TermF

  Run `update` to apply these changes to your codebase.
```

``` ucm :hide
scratch/main> add
```

``` unison
badLink : Text
badLink = {{linkterm:noSuchTerm}}
```

🛑

The transcript failed due to an error in the stanza above. The error is:

``` 
Literal expansion failed: {{...}}: could not resolve reference
segment [9, 19) `noSuchTerm` as Link.Term: unknown name (at line
2, columns 22-32)
```

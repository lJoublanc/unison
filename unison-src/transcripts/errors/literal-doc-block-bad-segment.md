# literal-doc-block-bad-segment: malformed block splice

A `literal.BlockTerm a` splice whose segment is not a well-formed
block fails expansion with a segment-attributed error at the
exact segment span (Doc-to-literal migration phases 1-2).

```ucm :hide
scratch/main> builtins.mergeio
```

```unison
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

toyBlockTy : meta.Term meta.TypeF
toyBlockTy =
  meta.Term.Term toyEmpty
    (meta.ABT.Tm (meta.TypeF.App (toyRefTy "literal.BlockTerm") (toyRefTy "Nat")))

toySplice : Nat -> Nat -> meta.Term meta.TypeF -> meta.Term meta.TermF
toySplice start end expected =
  $unison{{ $spliced{{meta.literal.Segment.literal.Segment start end, expected}} }}

toyStarts : [Char] -> [Char] -> Boolean
toyStarts chars prefix =
  match (chars, prefix) with
    (_, []) -> true
    (c +: cs, p +: ps) -> if c == p then toyStarts cs ps else false
    _ -> false

toyBlockProto : Nat -> meta.Term meta.TermF
toyBlockProto len = $unison{{ Nat.toText {{toySplice 6 len toyBlockTy}} }}

toyTextExpand : Text -> meta.Term meta.TermF
toyTextExpand body =
  if toyStarts (Text.toCharList body) [?b, ?l, ?o, ?c, ?k]
    then toyBlockProto (toyLength (Text.toCharList body))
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

```ucm :hide
scratch/main> add
```

```unison
badBlock : Text
badBlock = {{block:x = 40
x +}}
```

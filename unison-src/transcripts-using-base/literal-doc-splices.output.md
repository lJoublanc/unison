# literal-doc-splices: block, reference, and unconstrained splices

Phases 1-2 of the Doc-to-literal migration
(`tlm/doc-literal-migration-plan.md` §3/§5/§6, decisions
D1-D13 in §10, issue lJoublanc/unison\#34): splice segments in a
proto-expansion are parsed in a mode inferred from the segment's
expected type, with `literal.Segment` unchanged as `(Nat, Nat)`.

  - A `literal.BlockTerm a` expected-type head parses a
    multi-statement block segment and annotates it with `a`.
  - `Link.Term`/`Link.Type` expected types resolve the segment text
    as a name (including `#hash` forms) in the client context and
    build a term/type-link term.
  - Every other expected type parses an ordinary term. A fresh
    `forall a. a` expected type (the `@eval` case) leaves
    the segment unannotated, so the surrounding proto-expansion
    constrains it during final-expansion typechecking: annotating
    with the forall type instead would treat `a` as rigid.
  - A `literal.ExampleTerm a` expected-type head (phase 6) parses
    an example term and builds the whole `syntax.docExample`
    leaf, abstracting its application arguments' free variables.

The toy providers below (`Text.toy` and `Any.toy`) dispatch on a
body prefix purely to exercise each mode. Bare `{{...}}` forms
with no known expected type (unannotated definitions and
watches) default to the registered `Doc2` handler (decision
D11, loaded for case (d) below), while annotated positions
select the handler for the annotated type.

``` ucm :hide
scratch/main> builtins.mergeio
```

``` unison
toyTarget : Nat
toyTarget = 7

type ToyType = ToyType Nat
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + type ToyType

  + toyTarget : Nat

  Run `update` to apply these changes to your codebase.
```

``` ucm :hide
scratch/main> add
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

toyBlockTy : meta.Term meta.TypeF
toyBlockTy =
  meta.Term.Term toyEmpty
    (meta.ABT.Tm (meta.TypeF.App (toyRefTy "literal.BlockTerm") (toyRefTy "Nat")))

toyFreshTy : meta.Term meta.TypeF
toyFreshTy =
  meta.Term.Term toyEmpty
    (meta.ABT.Tm (meta.TypeF.Forall
      (meta.Term.Term toyEmpty (meta.ABT.Abs (meta.Name.Name "a")
        (meta.Term.Term toyEmpty (meta.ABT.Var (meta.Name.Name "a")))))))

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

toyLinkTermProto : Nat -> meta.Term meta.TermF
toyLinkTermProto len =
  $unison{{ Link.Term.toText {{toySplice 9 len (toyRefTy "Link.Term")}} }}

toyTextExpand : Text -> meta.Term meta.TermF
toyTextExpand body =
  if toyStarts (Text.toCharList body) [?b, ?l, ?o, ?c, ?k]
    then toyBlockProto (toyLength (Text.toCharList body))
    else if toyStarts (Text.toCharList body) [?l, ?i, ?n, ?k, ?t, ?e, ?r, ?m]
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

toyAnyProto : Nat -> Nat -> meta.Term meta.TypeF -> meta.Term meta.TermF
toyAnyProto start end expected = $unison{{ Any.Any {{toySplice start end expected}} }}

toyAnyExpand : Text -> meta.Term meta.TermF
toyAnyExpand body =
  if toyStarts (Text.toCharList body) [?e, ?v, ?a, ?l]
    then toyAnyProto 5 (toyLength (Text.toCharList body)) toyFreshTy
    else if toyStarts (Text.toCharList body) [?l, ?i, ?n, ?k, ?t, ?y, ?p, ?e]
      then toyAnyProto 9 (toyLength (Text.toCharList body)) (toyRefTy "Link.Type")
      else toyAnyProto 0 (toyLength (Text.toCharList body)) toyFreshTy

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

  + Any.toy          : Request {abilities.Literal Any} a
                       ->{Exception} a
  + Text.toy         : Request {abilities.Literal Text} a
                       ->{Exception} a
  + toyAnyExpand     : Text -> meta.Term TermF
  + toyAnyProto      : Nat
                       -> Nat
                       -> meta.Term TypeF
                       -> meta.Term TermF
  + toyBlockProto    : Nat -> meta.Term TermF
  + toyBlockTy       : meta.Term TypeF
  + toyEmpty         : Set Name
  + toyFreshTy       : meta.Term TypeF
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

(a) Block splices: a multi-statement segment parses as a block,
annotated with the `BlockTerm` argument type (`Nat` here), also
when it mentions an enclosing local binder:

``` unison
blockResult : Text
blockResult = {{block:x = 40
x + 2}}

> blockResult

blockLocal : Text
blockLocal =
  y = 41
  {{block:x = y + 1
x}}

> blockLocal
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + blockLocal  : Text
  + blockResult : Text

  Run `update` to apply these changes to your codebase.

    5 | > blockResult
          ⧩
          "42"

    13 | > blockLocal
           ⧩
           "42"
```

(b) Reference splices: `Link.Term` and `Link.Type` segments
resolve in the client context, by name and by short hash:

``` unison
linkTermResult : Text
linkTermResult = {{linkterm:toyTarget}}

> linkTermResult

linkHashResult : Text
linkHashResult = {{linkterm:#v388cs9}}

> linkHashResult

linkTypeResult : Any
linkTypeResult = {{linktype:ToyType}}

> linkTypeResult

linkBuiltinResult : Any
linkBuiltinResult = {{linktype:Optional}}

> linkBuiltinResult
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + linkBuiltinResult : Any
  + linkHashResult    : Text
  + linkTermResult    : Text
  + linkTypeResult    : Any

  Run `update` to apply these changes to your codebase.

    4 | > linkTermResult
          ⧩
          "#03i96tj2lmbge1u8ps01mpneuaq0jqg6cc6c7hcdbmdshmj0kcda8"

    9 | > linkHashResult
          ⧩
          "#03i96tj2lmbge1u8ps01mpneuaq0jqg6cc6c7hcdbmdshmj0kcda8"

    14 | > linkTypeResult
           ⧩
           Any (typeLink ToyType)

    19 | > linkBuiltinResult
           ⧩
           Any (typeLink Optional)
```

(c) Unconstrained splices: a fresh `forall a. a` expected type
accepts segments of any type, constrained only by the
proto-expansion around them (`Any.Any` here), as with `@eval`
terms in the real provider:

``` unison
evalNat : Any
evalNat = {{eval:42}}

evalText : Any
evalText = {{eval:"hi"}}

> evalNat

> evalText
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + evalNat  : Any
  + evalText : Any

  Run `update` to apply these changes to your codebase.

    7 | > evalNat
          ⧩
          Any 42

    9 | > evalText
          ⧩
          Any "hi"
```

(d) Bare forms: with no recoverable expected type they default
to the registered `Doc2` provider (loaded here; even though
`Text.toy` is registered), while an annotated position selects
the handler for that type:

``` ucm :hide
scratch/main> load unison-src/transcripts-using-base/doc-provider.u

scratch/main> add
```

``` unison
docBare = {{Hello **world**}}

> docBare

> {{Hello **world**}}

ordinaryText : Text
ordinaryText = {{"plain hello"}}

> ordinaryText

> ({{block:x = 1
x + 1}} : Text)
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + docBare      : Doc2
  + ordinaryText : Text

  Run `update` to apply these changes to your codebase.

    3 | > docBare
          ⧩
          Paragraph
            [Word "Hello", Doc2.Bold (Paragraph [Word "world"])]

    5 | > {{Hello **world**}}
          ⧩
          Paragraph
            [Word "Hello", Doc2.Bold (Paragraph [Word "world"])]

    10 | > ordinaryText
           ⧩
           "plain hello"

    12 | > ({{block:x = 1
           ⧩
           "2"
```

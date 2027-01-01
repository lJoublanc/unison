# literal-spin-fuel: a divergent provider fails on fuel, not on a timer

Phase 5.5 (issue \#22): literal evaluation runs under a
`KnownLimits` fuel bound, so a provider whose `parseExpression`
never returns fails with the fuel diagnostic at the literal
form, instead of hanging elaboration or racing the old
executor-local 10-second wall-clock timer (issue \#10). The
spin shape follows issue \#10's demonstration, adapted to the
type-directed handler registration the typed-directed pass
uses: the handler is registered for `Text` as `Text.spin`.

``` ucm :hide
scratch/main> builtins.mergeio
```

``` unison
forever : Text -> meta.Term meta.TermF
forever body = forever body

Text.spin : Request {abilities.Literal Text} a -> {Exception} a
Text.spin = cases
  { abilities.Literal.parseExpression body -> k } ->
    handle (k (forever body)) with Text.spin
  { abilities.Literal.parsePattern _body -> k } ->
    handle (k meta.Pattern.PUnbound) with Text.spin
  { abilities.Literal.formatExpression _term -> k } -> handle (k Pretty.empty) with Text.spin
  { abilities.Literal.formatPattern _pat -> k } -> handle (k Pretty.empty) with Text.spin
  { a } -> a
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + forever   : Text -> meta.Term TermF
  + Text.spin : Request {abilities.Literal Text} a
                ->{Exception} a

  Run `update` to apply these changes to your codebase.
```

``` ucm :hide
scratch/main> add
```

``` unison
spinning : Text
spinning = {{Hello}}
```

🛑

The transcript failed due to an error in the stanza above. The error is:

``` 
Literal expansion failed: {{...}}: notation evaluation ran out
of fuel; the handler may not terminate (at line 2, columns
12-21)
```

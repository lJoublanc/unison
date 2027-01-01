# literal-doc-provider: a malformed @eval segment is attributed

Phase 3 (`tlm/doc-literal-migration-plan.md` §9 item 3): the
Doc2 provider claims the `@eval{...}` segment as a term splice;
the compiler reports the segment parse failure at the exact
segment span.

``` ucm :hide
scratch/main> builtins.mergeio

scratch/main> load unison-src/transcripts-using-base/doc-provider.u

scratch/main> add
```

``` unison
badEvalDoc : Doc2
badEvalDoc = {{value: @eval{1 +} end}}
```

🛑

The transcript failed due to an error in the stanza above. The error is:

``` 
Literal expansion failed: {{...}}: could not parse spliced
segment [13, 16) `1 +`: TrivialError 3 (Just (Tokens (Token
{payload = Close, start = Pos {line = 1, column = 4}, end = Pos
{line = 1, column = 4}} :| []))) (fromList [Label ('a' :| "
field of the record being updated"),Label ('b' :| "ang"),Label
('b' :| "are literal"),Label ('d' :| "o"),Label ('f' :|
"alse"),Label ('f' :| "orce"),Label ('g' :| "eneralized
literal"),Label ('h' :| "andle"),Label ('i' :| "f"),Label ('l'
:| "et"),Label ('n' :| "ewline or semicolon"),Label ('q' :|
"uasiquote"),Label ('q' :| "uote"),Label ('r' :| "ecord
section"),Label ('s' :| "plice"),Label ('t' :| "ermLink"),Label
('t' :| "rue"),Label ('t' :| "uple"),Label ('t' :| "ypeLink")])
(at line 2, columns 29-32)
```

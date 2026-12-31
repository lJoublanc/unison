# literal-doc-provider: the Doc2 provider's parse half

Phase 3 of the Doc-to-literal migration
(`tlm/doc-literal-migration-plan.md` §9 item 3, issue
lJoublanc/unison#34): a registered `Doc2.*` handler now handles
bare `{{...}}` forms in `Doc2`-typed positions (the `Doc2`
exclusion in `scanTypedHandler` is removed). `Doc2.provider`,
defined in `doc-provider.u` next to this transcript (a vendored
subset of `@rlmark/parsing` 3.0.0 plus the provider), parses the
body on the `Parse` ability and claims splices for the
code-bearing forms: transclusions, `@eval` (inline and fenced),
`@typecheck` fences, examples, and type links. Term links splice
as ordinary terms, which parse to the same delayed reference
terms the built-in parser stores. `formatExpression` declines
(`Pretty.empty`), so stored documents keep printing through the
built-in `prettyDoc2_` until phase 4; refreshing a definition
below therefore shows the same facsimile either way, and the
watches here compare evaluated values instead.

Before the provider is loaded, bare forms keep their built-in
meaning (the fallback stays until a later phase):

```unison
fallbackBare = {{Hello **world**}}

fallbackAnnotated : Doc2
fallbackAnnotated = {{Hello **world**}}
```

```ucm
scratch/main> add
```

```unison
> fallbackBare
> fallbackAnnotated
> fallbackBare == fallbackAnnotated
```

```ucm :hide
scratch/main> load unison-src/transcripts-using-base/doc-provider.u
scratch/main> add
```

The provider is registered now. Link and transclusion targets:

```unison
eqTarget : Nat
eqTarget = 7

eqDoc : Doc2
eqDoc = {{ yo }}

type EqType = EqType Nat
```

```ucm :hide
scratch/main> add
```

Inline formatting, headings, lists, and code spans:

````unison
basic : Doc2
basic = {{Hello **world** and _italic_ and ~~gone~~ text}}

headingDoc : Doc2
headingDoc = {{
# Heading

para under heading

## Sub heading

more text
}}

listDoc : Doc2
listDoc = {{
* one
* two words
  * nested
* three

1. first
2. second
}}

codeSpans : Doc2
codeSpans = {{Use `x + 1` and ``[1, 2]`` and ''mono words'' here}}

exampleDoc : Doc2
exampleDoc = {{try ``1 + 2`` now}}
````

```ucm
scratch/main> add
```

```unison
> basic
> headingDoc
> listDoc
> codeSpans
> exampleDoc
```

Links, transclusion, and evaluation:

````unison
linksDoc : Doc2
linksDoc = {{Term {eqTarget} and type {type Optional} and ability {ability IO} and named [the site](https://example.org) end}}

transcludeDoc : Doc2
transcludeDoc = {{before {{eqDoc}} after}}

evalInlineDoc : Doc2
evalInlineDoc = {{result: @eval{1 Nat.+ 2} done}}

evalFenceDoc : Doc2
evalFenceDoc = {{
Before

```
40 + 2
```

After
}}

typecheckDoc : Doc2
typecheckDoc = {{
@typecheck
```
x = 40
x + 2
```
}}
````

```ucm
scratch/main> add
```

```unison
> linksDoc
> transcludeDoc
> evalInlineDoc
> evalFenceDoc
> typecheckDoc
```

Source and signature forms (annotations splice as terms):

````unison
sourceDoc : Doc2
sourceDoc = {{
@source{eqTarget, type EqType @eqTarget {{eqDoc}}}

@signature{eqTarget}

@inlineSignature{eqTarget}
}}
````

```ucm
scratch/main> add
```

```unison
> sourceDoc
```

Fences are pass-through shapes (plan §4): other languages
(including mermaid) become `CodeBlock lang body`, and a latex
fence becomes the `EmbedInline (LaTeXInline body)` stub shape.
Ability forwarding to builtin fence handlers comes in a later
phase, so no forwarding happens here yet.

````unison
fenceDoc : Doc2
fenceDoc = {{
Text before

```unison
x = 1
```

```haskell
y = 2
```

```mermaid
graph TD; A-->B
```
}}

latexDoc : Doc2
latexDoc = {{
```latex
x^2 + y^2
```
}}

verbatimDoc : Doc2
verbatimDoc = {{
'''
  indented code
    more indent
'''
}}

emptyDoc : Doc2
emptyDoc = {{}}

unicodeDoc : Doc2
unicodeDoc = {{café **wörld** ☃ snow}}
````

```ucm
scratch/main> add
```

```unison
> fenceDoc
> latexDoc
> verbatimDoc
> emptyDoc
> unicodeDoc
```

The provider's value for a rich document is equal to the
built-in parser's value for the same text (the unannotated
definition still takes the built-in fallback):

```unison
richAnnotated : Doc2
richAnnotated = {{Hello **world** {eqTarget} @eval{1 Nat.+ 2} @source{eqTarget, type EqType} end}}

richBare = {{Hello **world** {eqTarget} @eval{1 Nat.+ 2} @source{eqTarget, type EqType} end}}
```

```ucm
scratch/main> add
```

```unison
> richAnnotated == richBare
```

Refreshing a definition parsed by the provider reprints it
through `prettyDoc2_` (no marker is earned while
`formatExpression` declines), so view output is unchanged:

```ucm
scratch/main> view richAnnotated
```

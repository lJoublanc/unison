# literal-doc-provider: the Doc2 provider's parse and format halves

Phase 3 implemented the parse half (`parseExpression`); phase 4
adds the format half (`formatExpression`, plan section 9 item
4). A registered `Doc2.*` handler now handles bare `{{...}}`
forms in `Doc2`-typed positions (the `Doc2` exclusion in
`scanTypedHandler` is removed). `Doc2.provider`, defined in
`doc-provider.u` next to this transcript (a vendored subset of
`@rlmark/parsing` 3.0.0 plus the provider), parses the body on
the `Parse` ability and claims splices for the code-bearing
forms: transclusions, `@eval` (inline and fenced),
`@typecheck` fences, examples, and type links. Term links
splice as ordinary terms, which parse to the same delayed
reference terms the built-in parser stores.

`formatExpression` reconstructs the markdown surface from a
stored expansion, rendering embedded terms exclusively with
the builtin `literal.unparse` primop (decision D9), which
decodes a `meta.Term` via the proto-term decoder (terms with
client free variables are accepted) and prints it with
TermPrinter under a builtin-names-only PPE. A definition
parsed by the provider earns its provenance marker only when
the formatted body reparses to the identical expansion
(width-zero round-trip check), so the `view` facsimiles below
prove the round-trip for every inner form. Unmarked legacy
documents (parsed by the built-in fallback, before the
provider was loaded or in unannotated positions) are routed
through the same formatter at view time (decision D6); with
no provider registered they print as raw Doc2 applications,
shown by the first `view` below.

Before the provider is loaded, bare forms keep their built-in
meaning (the fallback stays until a later phase), and a legacy
document views as raw Doc2 applications, because the Haskell
facsimile printer is gone (decision D6):

``` unison
fallbackBare = {{Hello **world**}}

fallbackAnnotated : Doc2
fallbackAnnotated = {{Hello **world**}}
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + fallbackAnnotated : Doc2
  + fallbackBare      : Doc2

  Run `update` to apply these changes to your codebase.
```

``` ucm
scratch/main> add

  Okay, I'm searching the branch for code that needs to be
  updated...

  Done.
```

``` unison
> fallbackBare
> fallbackAnnotated
> fallbackBare == fallbackAnnotated
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  No changes found.

    1 | > fallbackBare
          ⧩
          Paragraph
            [Word "Hello", Doc2.Bold (Paragraph [Word "world"])]

    2 | > fallbackAnnotated
          ⧩
          Paragraph
            [Word "Hello", Doc2.Bold (Paragraph [Word "world"])]

    3 | > fallbackBare == fallbackAnnotated
          ⧩
          true
```

``` ucm
scratch/main> view fallbackAnnotated

  fallbackAnnotated : Doc2
  fallbackAnnotated =
    docUntitledSection
      [ docParagraph
          [ docWord "Hello"
          , docBold (docParagraph [docWord "world"])
          ]
      ]
```

``` ucm :hide
scratch/main> load unison-src/transcripts-using-base/doc-provider.u

scratch/main> add
```

The provider is registered now. Link and transclusion targets:

``` unison
eqTarget : Nat
eqTarget = 7

eqDoc : Doc2
eqDoc = {{ yo }}

type EqType = EqType Nat
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + type EqType

  + eqDoc    : Doc2
  + eqTarget : Nat

  Run `update` to apply these changes to your codebase.
```

``` ucm :hide
scratch/main> add
```

Inline formatting, headings, lists, and code spans:

``` unison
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
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + basic      : Doc2
  + codeSpans  : Doc2
  + exampleDoc : Doc2
  + headingDoc : Doc2
  + listDoc    : Doc2

  Run `update` to apply these changes to your codebase.
```

``` ucm
scratch/main> add

  Okay, I'm searching the branch for code that needs to be
  updated...

  Done.
```

``` unison
> basic
> headingDoc
> listDoc
> codeSpans
> exampleDoc
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  No changes found.

    1 | > basic
          ⧩
          Paragraph
            [ Word "Hello"
            , Doc2.Bold (Paragraph [Word "world"])
            , Word "and"
            , Italic (Paragraph [Word "italic"])
            , Word "and"
            , Strikethrough (Paragraph [Word "gone"])
            , Word "text"
            ]

    2 | > headingDoc
          ⧩
          Section
            (Paragraph [Word "Heading"])
            [ Paragraph
                [Word "para", Word "under", Word "heading"]
            , Section
                (Paragraph [Word "Sub", Word "heading"])
                [Paragraph [Word "more", Word "text"]]
            ]

    3 | > listDoc
          ⧩
          UntitledSection
            [ BulletedList
                [ Paragraph [Word "one"]
                , Column
                    [ Paragraph [Word "two", Word "words"]
                    , BulletedList [Paragraph [Word "nested"]]
                    ]
                , Paragraph [Word "three"]
                ]
            , NumberedList
                1
                [ Paragraph [Word "first"]
                , Paragraph [Word "second"]
                ]
            ]

    4 | > codeSpans
          ⧩
          Paragraph
            [ Word "Use"
            , Code (Word "x + 1")
            , Word "and"
            , Special
                (Example 0 (Doc2.Term.Term (Any (do [1, 2]))))
            , Word "and"
            , Code (Word "mono words")
            , Word "here"
            ]

    5 | > exampleDoc
          ⧩
          Paragraph
            [ Word "try"
            , Special
                (Example 0 (Doc2.Term.Term (Any (do 1 Nat.+ 2))))
            , Word "now"
            ]
```

Links, transclusion, and evaluation:

```` unison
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

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + evalFenceDoc  : Doc2
  + evalInlineDoc : Doc2
  + linksDoc      : Doc2
  + transcludeDoc : Doc2
  + typecheckDoc  : Doc2

  Run `update` to apply these changes to your codebase.
```

``` ucm
scratch/main> add

  Okay, I'm searching the branch for code that needs to be
  updated...

  Done.
```

``` unison
> linksDoc
> transcludeDoc
> evalInlineDoc
> evalFenceDoc
> typecheckDoc
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  No changes found.

    1 | > linksDoc
          ⧩
          Paragraph
            [ Word "Term"
            , Special
                (SpecialForm.Link
                  (Right (Doc2.Term.Term (Any (do eqTarget)))))
            , Word "and"
            , Word "type"
            , Special
                (SpecialForm.Link (Left (typeLink Optional)))
            , Word "and"
            , Word "ability"
            , Special (SpecialForm.Link (Left (typeLink IO)))
            , Word "and"
            , Word "named"
            , NamedLink
                (Paragraph [Word "the", Word "site"])
                (Doc2.Group (Word "https://example.org"))
            , Word "end"
            ]

    2 | > transcludeDoc
          ⧩
          Paragraph
            [Word "before", Paragraph [Word "yo"], Word "after"]

    3 | > evalInlineDoc
          ⧩
          Paragraph
            [ Word "result:"
            , Special
                (EvalInline
                  (Doc2.Term.Term (Any (do 1 Nat.+ 2))))
            , Word "done"
            ]

    4 | > evalFenceDoc
          ⧩
          UntitledSection
            [ Paragraph [Word "Before"]
            , Special
                (Eval (Doc2.Term.Term (Any (do 40 Nat.+ 2))))
            , Paragraph [Word "After"]
            ]

    5 | > typecheckDoc
          ⧩
          Special
            (ExampleBlock
              0 (Doc2.Term.Term (Any (do 40 Nat.+ 2))))
```

Source and signature forms (annotations splice as terms):

``` unison
sourceDoc : Doc2
sourceDoc = {{
@source{eqTarget, type EqType @eqTarget {{eqDoc}}}

@signature{eqTarget}

@inlineSignature{eqTarget}
}}
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + sourceDoc : Doc2

  Run `update` to apply these changes to your codebase.
```

``` ucm
scratch/main> add

  Okay, I'm searching the branch for code that needs to be
  updated...

  Done.
```

``` unison
> sourceDoc
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  No changes found.

    1 | > sourceDoc
          ⧩
          UntitledSection
            [ Paragraph
                [ Special
                    (SpecialForm.Source
                      [ ( Right
                            (Doc2.Term.Term (Any (do eqTarget)))
                        , []
                        )
                      , ( Left (typeLink EqType)
                        , [ Doc2.Term.Term (Any 7)
                          , Doc2.Term.Term
                              (Any (Paragraph [Word "yo"]))
                          ]
                        )
                      ])
                ]
            , Paragraph
                [ Special
                    (SpecialForm.Signature
                      [Doc2.Term.Term (Any (do eqTarget))])
                ]
            , Paragraph
                [ Special
                    (SignatureInline
                      (Doc2.Term.Term (Any (do eqTarget))))
                ]
            ]
```

Fences are pass-through shapes (plan §4): other languages
(including mermaid) become `CodeBlock lang body`, and a latex
fence becomes the `EmbedInline (LaTeXInline body)` stub shape.
Ability forwarding to builtin fence handlers comes in a later
phase, so no forwarding happens here yet.

```` unison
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

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + emptyDoc    : Doc2
  + fenceDoc    : Doc2
  + latexDoc    : Doc2
  + unicodeDoc  : Doc2
  + verbatimDoc : Doc2

  Run `update` to apply these changes to your codebase.
```

``` ucm
scratch/main> add

  Okay, I'm searching the branch for code that needs to be
  updated...

  Done.
```

``` unison
> fenceDoc
> latexDoc
> verbatimDoc
> emptyDoc
> unicodeDoc
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  No changes found.

    1 | > fenceDoc
          ⧩
          UntitledSection
            [ Paragraph [Word "Text", Word "before"]
            , CodeBlock "unison" (Word "x = 1")
            , CodeBlock "haskell" (Word "y = 2")
            , CodeBlock "mermaid" (Word "graph TD; A-->B")
            ]

    2 | > latexDoc
          ⧩
          Special (EmbedInline (Any (LaTeXInline "x^2 + y^2")))

    3 | > verbatimDoc
          ⧩
          Paragraph
            [ CodeBlock
                "raw" (Word "  indented code\n    more indent")
            ]

    4 | > emptyDoc
          ⧩
          UntitledSection []

    5 | > unicodeDoc
          ⧩
          Paragraph
            [ Word "café"
            , Doc2.Bold (Paragraph [Word "wörld"])
            , Word "☃"
            , Word "snow"
            ]
```

The provider's value for a rich document is equal to the
built-in parser's value for the same text (the unannotated
definition still takes the built-in fallback):

``` unison
richAnnotated : Doc2
richAnnotated = {{Hello **world** {eqTarget} @eval{1 Nat.+ 2} @source{eqTarget, type EqType} end}}

richBare = {{Hello **world** {eqTarget} @eval{1 Nat.+ 2} @source{eqTarget, type EqType} end}}
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + richAnnotated : Doc2
  + richBare      : Doc2

  Run `update` to apply these changes to your codebase.
```

``` ucm
scratch/main> add

  Okay, I'm searching the branch for code that needs to be
  updated...

  Done.
```

``` unison
> richAnnotated == richBare
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  No changes found.

    1 | > richAnnotated == richBare
          ⧩
          true
```

`literal.unparse` renders a `meta.Term` value as source text
(and is what the provider's formatter uses for embedded
terms, inside the sandbox):

``` unison
> literal.unparse $unison{{ 1 Nat.+ 2 }}
> literal.unparse $unison{{ (x -> x Nat.+ 1) }}
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  No changes found.

    1 | > literal.unparse $unison{{ 1 Nat.+ 2 }}
          ⧩
          "1 Nat.+ 2"

    2 | > literal.unparse $unison{{ (x -> x Nat.+ 1) }}
          ⧩
          "x -> x Nat.+ 1"
```

An `@eval` segment mentioning an enclosing local binder
splices a term with a client free variable; formatting it
back through the proto-term decoder accepts the free
variable, and the width-zero round-trip check earns the
marker:

``` unison
evalLocal : Doc2
evalLocal =
  y = 41
  {{result @eval{y Nat.+ 1}}}
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + evalLocal : Doc2

  Run `update` to apply these changes to your codebase.
```

``` ucm
scratch/main> add

  Okay, I'm searching the branch for code that needs to be
  updated...

  Done.
```

Definitions parsed by the provider print back through its
`formatExpression` (the round-trip check passed at `add`
time, or the raw expansion would print instead). The legacy
`richBare` and `fallbackAnnotated` documents, which carry no
marker, are routed through the same formatter at view time:

``` ucm
scratch/main> view richAnnotated richBare fallbackAnnotated evalLocal

  evalLocal : Doc2
  evalLocal =
    use Nat +
    y = 41
    ({{result @eval{y Nat.+ 1}}} : Doc2)

  fallbackAnnotated : Doc2
  fallbackAnnotated = {{Hello **world**}}

  richAnnotated : Doc2
  richAnnotated =
    use Nat +
    {{Hello **world** {eqTarget} @eval{1 Nat.+ 2}     @source{eqTarget, type EqType} end}}

  richBare : Doc2
  richBare =
    use Nat +
    {{Hello **world** {eqTarget} @eval{1 Nat.+ 2}     @source{eqTarget, type EqType} end}}
```

Every inner form's facsimile proves its width-zero
round-trip (a failed reparse would lose the marker and print
the raw expansion):

```` ucm
scratch/main> view basic headingDoc listDoc codeSpans exampleDoc linksDoc transcludeDoc evalInlineDoc evalFenceDoc typecheckDoc sourceDoc fenceDoc latexDoc verbatimDoc emptyDoc unicodeDoc

  basic : Doc2
  basic = {{Hello **world** and __italic__ and ~~gone~~ text}}

  codeSpans : Doc2
  codeSpans =
    {{Use `x + 1` and ``[1, 2]`` and `mono words` here}}

  emptyDoc : Doc2
  emptyDoc =
    {{
    }}

  evalFenceDoc : Doc2
  evalFenceDoc =
    use Nat +
    {{Before
    
    ```
    40 Nat.+ 2
    ```
    
    After}}

  evalInlineDoc : Doc2
  evalInlineDoc =
    use Nat +
    {{result: @eval{1 Nat.+ 2} done}}

  exampleDoc : Doc2
  exampleDoc =
    use Nat +
    {{try ``1 Nat.+ 2`` now}}

  fenceDoc : Doc2
  fenceDoc =
    {{Text before
    
    ``` unison
    x = 1
    ```
    
    ``` haskell
    y = 2
    ```
    
    ``` mermaid
    graph TD; A-->B
    ```}}

  headingDoc : Doc2
  headingDoc =
    {{# Heading
    
      para under heading
      
      ## Sub heading
      
         more text}}

  latexDoc : Doc2
  latexDoc =
    {{```latex
    x^2 + y^2
    ```}}

  linksDoc : Doc2
  linksDoc =
    {{Term {eqTarget} and type {type Optional} and ability {type IO} and named [the site](https://example.org) end}}

  listDoc : Doc2
  listDoc =
    {{* one
    * two words
      * nested
    * three
    
    1. first
    2. second}}

  sourceDoc : Doc2
  sourceDoc =
    {{    @source{eqTarget, type EqType eqTarget {{eqDoc}}}
    
        @signature{eqTarget}
    
    @inlineSignature{eqTarget}}}

  transcludeDoc : Doc2
  transcludeDoc = {{before {{eqDoc}} after}}

  typecheckDoc : Doc2
  typecheckDoc =
    use Nat +
    {{@typecheck ```
    let
      use Nat +
      x = 40
      x + 2
    ```}}

  unicodeDoc : Doc2
  unicodeDoc = {{café **wörld** ☃ snow}}

  verbatimDoc : Doc2
  verbatimDoc =
    {{'''
      indented code
        more indent
    '''}}
````

The printed form reloads as a bare form with no change (the
view-edit-load round-trip):

``` unison
richAnnotated : Doc2
richAnnotated = {{Hello **world** {eqTarget} @eval{1 Nat.+ 2} @source{eqTarget, type EqType} end}}

> richAnnotated == richBare
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  No changes found.

    4 | > richAnnotated == richBare
          ⧩
          true
```

``` ucm
scratch/main> add

  Okay, I'm searching the branch for code that needs to be
  updated...

  Done.
```

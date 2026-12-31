This transcript explains a few minor details about doc parsing and pretty-printing, both from a user point of view and with some implementation notes.  The later stuff is meant more as unit testing than for human consumption.  (The ucm `update` commands and their output are hidden for brevity.)

Docs can be used as inline code comments.

``` ucm :hide
> builtins.mergeio
```

``` ucm :hide
> load unison-src/transcripts-using-base/doc-provider.u

> add
```

``` unison
foo : Nat -> Nat
foo n =
  _ = {{ do the thing }}
  n + 1
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + foo : Nat -> Nat

  Run `update` to apply these changes to your codebase.
```

``` ucm :hide
> add
```

``` ucm
> view foo

  foo : Nat -> Nat
  foo n =
    use Nat +
    _ = {{do the thing}}
    n + 1
```

Note that `{{` and `}}` must be escaped within docs.

``` unison
escaping : Doc2
escaping = {{ Docs look `{{ like {this} }}` }}
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + escaping : Doc2

  Run `update` to apply these changes to your codebase.
```

``` ucm :hide
> add
```

``` ucm
> view escaping

  escaping : Doc2
  escaping = {{Docs look `{{ like {this} }}`}}
```

(Alas you can't have `\}}` in your doc, as there's currently no way to 'unescape' it.)

``` unison
-- Note that -- comments are preserved within doc literals.
commented : Doc2
commented = {{
  example:

    -- a comment
    f x = x + 1
}}
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + commented : Doc2

  Run `update` to apply these changes to your codebase.
```

``` ucm :hide
> add
```

``` ucm
> view commented

  commented : Doc2
  commented =
    {{example:
    
    -- a comment f x = x + 1}}
```

### Indenting, and paragraph reflow

Handling of indenting in docs between the parser and pretty-printer is a bit fiddly.

``` unison
-- The leading and trailing spaces are stripped from the stored Doc by the
-- lexer, and one leading and trailing space is inserted again on view/edit
-- by the pretty-printer.
doc1 : Doc2
doc1 = {{   hi   }}
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + doc1 : Doc2

  Run `update` to apply these changes to your codebase.
```

``` ucm :hide
> add
```

``` ucm
> view doc1

  doc1 : Doc2
  doc1 = {{hi}}
```

``` unison
-- Lines (apart from the first line, i.e. the bit between the {{ and the
-- first newline) are unindented until at least one of
-- them hits the left margin (by a post-processing step in the parser).
-- You may not notice this because the pretty-printer indents them again on
-- view/edit.
doc2 : Doc2
doc2 = {{ hello

            - foo
            - bar
          and the rest. }}
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + doc2 : Doc2

  Run `update` to apply these changes to your codebase.
```

``` ucm :hide
> add
```

``` ucm
> view doc2

  doc2 : Doc2
  doc2 =
    {{hello
    
    * foo
    * bar
    
    and the rest.}}
```

``` unison
doc3 : Doc2
doc3 = {{ When Unison identifies a paragraph, it removes any newlines from it before storing it, and then reflows the paragraph text to fit the display window on display/view/edit.

For these purposes, a paragraph is any sequence of non-empty lines that have zero indent (after the unindenting mentioned above.)

 - So this is not a paragraph, even
   though you might want it to be.

   And this text  | as a paragraph
   is not treated | either.

Note that because of the special treatment of the first line mentioned above, where its leading space is removed, it is always treated as a paragraph.
   }}
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + doc3 : Doc2

  Run `update` to apply these changes to your codebase.
```

``` ucm :hide
> add
```

``` ucm
> view doc3

  doc3 : Doc2
  doc3 =
    {{When Unison identifies a paragraph, it removes any newlines from it before storing it, and then reflows the paragraph text to fit the display window on display/view/edit.
    
    For these purposes, a paragraph is any sequence of non-empty lines that have zero indent (after the unindenting mentioned above.)
    
    * So this is not a paragraph, even though you might want it to be.
    
    And this text | as a paragraph is not treated | either.
    
    Note that because of the special treatment of the first line mentioned above, where its leading space is removed, it is always treated as a paragraph.}}
```

``` unison
doc4 : Doc2
doc4 = {{ Here's another example of some paragraphs.

          All these lines have zero indent.

            - Apart from this one. }}
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + doc4 : Doc2

  Run `update` to apply these changes to your codebase.
```

``` ucm :hide
> add
```

``` ucm
> view doc4

  doc4 : Doc2
  doc4 =
    {{Here's another example of some paragraphs.
    
    All these lines have zero indent.
    
    * Apart from this one.}}
```

``` unison
-- The special treatment of the first line does mean that the following
-- is pretty-printed not so prettily.  To fix that we'd need to get the
-- lexer to help out with interpreting doc literal indentation (because
-- it knows what columns the `{{` was in.)
doc5 : Doc2
doc5 = {{   - foo
            - bar
          and the rest. }}
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + doc5 : Doc2

  Run `update` to apply these changes to your codebase.
```

``` ucm :hide
> add
```

``` ucm
> view doc5

  doc5 : Doc2
  doc5 =
    {{* foo
      * bar
    
    and the rest.}}
```

``` unison
-- You can do the following to avoid that problem.
doc6 : Doc2
doc6 = {{
            - foo
            - bar
          and the rest.
       }}
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + doc6 : Doc2

  Run `update` to apply these changes to your codebase.
```

``` ucm :hide
> add
```

``` ucm
> view doc6

  doc6 : Doc2
  doc6 =
    {{* foo
    * bar
    
    and the rest.}}
```

### More testing

``` unison
-- Check empty doc works.
empty : Doc2
empty = {{}}

expr = foo 1
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + empty : Doc2
  + expr  : Nat

  Run `update` to apply these changes to your codebase.
```

``` ucm :hide
> add
```

``` ucm
> view empty

  empty : Doc2
  empty =
    {{
    }}
```

``` unison
test1 : Doc2
test1 = {{
The internal logic starts to get hairy when you use the reference features, for example referencing a name like {List.take}.  Internally, the text between each such usage is its own blob (blob ends here --> {List.take}), so paragraph reflow has to be aware of multiple blobs to do paragraph reflow (or, more accurately, to do the normalization step where newlines with a paragraph are removed.)

Para to reflow: lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor ending in ref {List.take}

{List.take} starting para lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor.

Middle of para: lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor {List.take} lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor.

  - non-para line ({List.take}) with ref {List.take}
  Another non-para line

  {List.take} starting non-para line

  - non-para line with ref {List.take}
before a para-line lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor.

  - non-para line followed by a para line starting with ref
{List.take} lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor.

a para-line ending with ref lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor {List.take}

  - non-para line

para line lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor lorem ipsum dolor

  {List.take} followed by non-para line starting with ref.

@signature{List.take}

@source{foo}

@eval{expr}

{{doc1}}

-- note the leading space below

  @signature{List.take}

}}
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + test1 : Doc2

  Run `update` to apply these changes to your codebase.
```

``` ucm :hide
> add
```

``` ucm
> view test1

  test1 : Doc2
  test1 =
    use List take
    docUntitledSection
      [ docParagraph
          [ docWord "The"
          , docWord "internal"
          , docWord "logic"
          , docWord "starts"
          , docWord "to"
          , docWord "get"
          , docWord "hairy"
          , docWord "when"
          , docWord "you"
          , docWord "use"
          , docWord "the"
          , docWord "reference"
          , docWord "features,"
          , docWord "for"
          , docWord "example"
          , docWord "referencing"
          , docWord "a"
          , docWord "name"
          , docWord "like"
          , docGroup
              (docJoin
                [ docLink (docEmbedTermLink do take)
                , docWord "."
                ])
          , docWord "Internally,"
          , docWord "the"
          , docWord "text"
          , docWord "between"
          , docWord "each"
          , docWord "such"
          , docWord "usage"
          , docWord "is"
          , docWord "its"
          , docWord "own"
          , docWord "blob"
          , docWord "(blob"
          , docWord "ends"
          , docWord "here"
          , docWord "-->"
          , docGroup
              (docJoin
                [ docLink (docEmbedTermLink do take)
                , docWord "),"
                ])
          , docWord "so"
          , docWord "paragraph"
          , docWord "reflow"
          , docWord "has"
          , docWord "to"
          , docWord "be"
          , docWord "aware"
          , docWord "of"
          , docWord "multiple"
          , docWord "blobs"
          , docWord "to"
          , docWord "do"
          , docWord "paragraph"
          , docWord "reflow"
          , docWord "(or,"
          , docWord "more"
          , docWord "accurately,"
          , docWord "to"
          , docWord "do"
          , docWord "the"
          , docWord "normalization"
          , docWord "step"
          , docWord "where"
          , docWord "newlines"
          , docWord "with"
          , docWord "a"
          , docWord "paragraph"
          , docWord "are"
          , docWord "removed.)"
          ]
      , docParagraph
          [ docWord "Para"
          , docWord "to"
          , docWord "reflow:"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "ending"
          , docWord "in"
          , docWord "ref"
          , docLink (docEmbedTermLink do take)
          ]
      , docParagraph
          [ docLink (docEmbedTermLink do take)
          , docWord "starting"
          , docWord "para"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor."
          ]
      , docParagraph
          [ docWord "Middle"
          , docWord "of"
          , docWord "para:"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docLink (docEmbedTermLink do take)
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor."
          ]
      , docBulletedList
          [ docColumn
              [ docParagraph
                  [ docWord "non-para"
                  , docWord "line"
                  , docWord "({List.take})"
                  , docWord "with"
                  , docWord "ref"
                  , docLink (docEmbedTermLink do take)
                  ]
              ]
          ]
      , docParagraph
          [ docWord "Another"
          , docWord "non-para"
          , docWord "line"
          ]
      , docParagraph
          [ docLink (docEmbedTermLink do take)
          , docWord "starting"
          , docWord "non-para"
          , docWord "line"
          ]
      , docBulletedList
          [ docColumn
              [ docParagraph
                  [ docWord "non-para"
                  , docWord "line"
                  , docWord "with"
                  , docWord "ref"
                  , docLink (docEmbedTermLink do take)
                  ]
              ]
          ]
      , docParagraph
          [ docWord "before"
          , docWord "a"
          , docWord "para-line"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor."
          ]
      , docBulletedList
          [ docColumn
              [ docParagraph
                  [ docWord "non-para"
                  , docWord "line"
                  , docWord "followed"
                  , docWord "by"
                  , docWord "a"
                  , docWord "para"
                  , docWord "line"
                  , docWord "starting"
                  , docWord "with"
                  , docWord "ref"
                  ]
              ]
          ]
      , docParagraph
          [ docLink (docEmbedTermLink do take)
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor."
          ]
      , docParagraph
          [ docWord "a"
          , docWord "para-line"
          , docWord "ending"
          , docWord "with"
          , docWord "ref"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docLink (docEmbedTermLink do take)
          ]
      , docBulletedList
          [ docColumn
              [ docParagraph
                  [docWord "non-para", docWord "line"]
              ]
          ]
      , docParagraph
          [ docWord "para"
          , docWord "line"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          , docWord "lorem"
          , docWord "ipsum"
          , docWord "dolor"
          ]
      , docParagraph
          [ docLink (docEmbedTermLink do take)
          , docWord "followed"
          , docWord "by"
          , docWord "non-para"
          , docWord "line"
          , docWord "starting"
          , docWord "with"
          , docWord "ref."
          ]
      , docParagraph
          [docSignature [docEmbedSignatureLink do take]]
      , docParagraph
          [ docSource
              [docSourceElement (docEmbedTermLink do foo) []]
          ]
      , docParagraph [docEvalInline do expr]
      , docParagraph [docTransclude doc1]
      , docParagraph
          [ docWord "--"
          , docWord "note"
          , docWord "the"
          , docWord "leading"
          , docWord "space"
          , docWord "below"
          ]
      , docParagraph
          [docSignature [docEmbedSignatureLink do take]]
      ]
```

``` unison
-- Regression test for #1363 - preservation of spaces after @ directives in first line when unindenting
reg1363 : Doc2
reg1363 = {{ `{List.take} foo` bar
  baz }}
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + reg1363 : Doc2

  Run `update` to apply these changes to your codebase.
```

``` ucm :hide
> add
```

``` ucm
> view reg1363

  reg1363 : Doc2
  reg1363 = {{`{List.take} foo` bar baz}}
```

``` unison
-- Demonstrate doc display when whitespace follows a `@source` or @eval`
-- whose output spans multiple lines.

test2 : Doc2
test2 = {{
  Take a look at this:

  @source{foo}    ▶    bar
}}
```

``` ucm :added-by-ucm
  Loading changes detected in scratch.u.

  + test2 : Doc2

  Run `update` to apply these changes to your codebase.
```

``` ucm :hide
> add
```

View is fine.

``` ucm
> view test2

  test2 : Doc2
  test2 =
    {{Take a look at this:
    
        @source{foo} ▶ bar}}
```

But note it's not obvious how display should best be handling this.  At the moment it just does the simplest thing:

``` ucm
> display test2

  Take a look at this:

      foo : Nat -> Nat
      foo n =
        use Nat +
        _ =
          docUntitledSection
            [ docParagraph
                [docWord "do", docWord "the", docWord "thing"]
            ]
        n + 1 ▶ bar
```
